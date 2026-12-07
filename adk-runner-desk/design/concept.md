# ADK Runner 值班室 — 游戏概念设计 (Concept Design)

## 1. 角色、舞台与核心闭环 (Activity First)

- **玩家身份**：`google/adk-go` v2 运行时节点的值班调度员（Runtime Dispatcher）。
- **核心重复动作（非选择题，纯工位调度）**：
  每波到达携带真实请求载荷的 `Invocation` 工单（例如：`长对话 + 敏感转账`、`双专家并行检索`、`迭代审校闭环`、`越权 Tool 注入`、`用户偏好写入`）。玩家在四个物理联通的运行时工位上拨动开关与排线，然后点击 **调度执行 (`Dispatch`)**，观察请求令牌沿着矢量轨道流过四个工位，实时生成 `iter.Seq2[*session.Event, error]` 事件流并刷新指标：
  1. **预处理台 (`Processor Bench`)**：
     - 切换 `Compaction` 位置（在 `ContentsRequestProcessor` 之前 vs 之后）与压缩策略（无 / 滑窗 `CompactionInterval` / 尾保留 `TokenThreshold + EventRetentionSize`）。
     - 切换 `ContextCache` 前缀锁（先于变长指令注入 / 固定系统前缀）。
  2. **Agent 路由台 (`Router Switch`)**：
     - 选择路由模式：`Direct LLMAgent`、`TransferToAgent`、`AgentTool`、`ParallelAgent (Branch)`、`LoopAgent`。
     - 对 `LoopAgent` 可拨动 `Escalate / exit_loop` 熔断开关与 `MaxLLMCalls` 限额帽。
  3. **Callback & HITL 闸口 (`Guardrail Gate`)**：
     - 配置拦截方式：`放行`、`BeforeAgent(return Content)`、`BeforeAgent(return Error)`、`BeforeTool(return Error)`。
     - 当工具触发 `tool.ErrConfirmationRequired` 时，开启或关闭 **HITL 挂起泊位 (`RequestConfirmationRequestProcessor`)**。
  4. **Session 提交台 (`Event Commit`)**：
     - 为写回的 `Event.Actions.StateDelta` 指定键前缀作用域：`temp:`（仅本轮临时）、无前缀（当前 Session）、`user:`（跨会话用户）、`app:`（全局应用）。

## 2. 真实源码驱动的物理失败与正反馈（K1–K6）

- **K1 (`RequestProcessor` 顺序)**：若把 `Compaction` 放到 `Contents` 之后，当轮 Token 载荷不会下降，直接爆出红色上下文溢出告警；若在 `ContextCache` 之前拼接易变内容，Cache 命中条掉至 `0%`。
- **K2 (压缩策略边界)**：长线程工单仅开滑窗（`CompactionInterval`）或 `EventRetentionSize` 过大时，Prompt 随轮次持续爬升直到超限；切到尾保留（`TokenThreshold` + 合理 `EventRetentionSize`）立即把 Token 稳在安全线内。
- **K3 (Callback 短路不对称)**：遇到高危请求若在 `BeforeAgentCallback` 只返回 `error` 而不返回 `Content`，闸口黄灯闪烁并继续放行调用链导致事故；改为 `BeforeAgent(Content)` 或 `BeforeTool(Error)` 才真正短路阻断。
- **K4 (HITL 与 `AgentTool` 互斥)**：带有 `ErrConfirmationRequired` 的敏感操作工单若被误送入 `AgentTool` 子轨道，子轨道立即卡死报错（`AgentTool` 丢弃临时子会话无法恢复长调用）；切回 `TransferToAgent` 才能正常进入 HITL 泊位等待审批后继续。
- **K5 (`Branch` 隔离与 `LoopAgent` 终止)**：并行专家未开启分层 `Branch` 会触发紫色“串话污染”警告；`LoopAgent` 未接入 `Escalate` 会在轨道内打转直至撞穿 `MaxLLMCalls` 预算上限。
- **K6 (`StateDelta` 前缀)**：临时草稿未加 `temp:` 会把冗余体积压进持久 Session；用户跨会话偏好未加 `user:` 会在下一班次丢失。

## 3. 局后“源码 + 面试复盘抽屉”

每完成或失败一个班次（6～8 张工单），结算弹窗提供可展开的 **源码与面试复盘卡**：
- 逐条对照本局触发的规则（`K1`–`K6`），列出实际执行的伪调用栈与对应 `adk-go` 真实路径及行号。
- 附上对应的真实面试高频追问（如“为什么 `BeforeAgentCallback` 返回 `err` 不短路？”、“为什么 `AgentTool` 不能套用需要人工确认的工具？”、“滑窗压缩和尾保留压缩有什么本质区别？”）与一句话核心结论。

## 4. 对标体验与验收参照

- **Genre & Teardown**: `production-chain` (`harness/skills/ga-game-design/teardowns/production-chain.md`) & `management-sim` (`management-sim.md`).
- **Comparison Moment**: 连续调度两张截然不同的工单（如“超长历史 + 敏感写工具”与“双路并行专家”）——调换 `Compaction → Contents → ContextCache` 顺序或把路由从 `AgentTool` 切至 `TransferToAgent` 后，界面轨道拥堵解除、Cache 命中升绿、HITL 泊位顺利恢复并输出干净的 `iter.Seq2` 事件流。

## 5. [round 01b] 霓虹夜城 3D 卡通立体机房视觉方案（Three.js `code` 线 + 预留 `gen` 槽位）

- **场景构图（满屏 3D 卡通立体舞台，拒绝卡片后台）**：
  - 采用 Three.js 3 阶卡通色阶（Toon Ramp）+ 背面挤出深靛墨线描边（参考官方 `objection` 渲染管线）与局部霓虹点光源 + 加法发光光晕（参考 `circuits` 夜景配色）。
  - 顶部极窄半透明玻璃 HUD 条（高度 ~46px），后方全屏深靛夜空与全景窗外霓虹城市剪影呼吸留白。
  - 左前景：块状卡通 3D 夜班工程师（护目镜耳机、微笑贴图表情、工具腰带）手扶调度拉杆，身旁矗立发光透明玻璃气动入站管道（叠放 `#04` / `#05` / `#06` 发光请求球）。
  - 主舞台 4 座 3D 立体发光机台通过平滑 `TubeGeometry` 发光光纤管相连：**① Context Compressor 压缩仓**、**② Agent Router 铁路分诊塔**（含 `AgentTool` 珊瑚红死胡同阻断桩、`Parallel` 双轨、`Loop` 环路）、**③ HITL 紧急闸门**（琥珀光罩审批泊位）、**④ Session Event 金库**（四色前缀柱排出事件晶体）。
  - 所有工位控制以 3D 投影贴身轻量标签挂靠在机台旁（占满 >= 75% 裸眼 3D 世界画面），底部电缆槽嵌入 `iter.Seq2` 事件脉冲与调度按钮。
- **Phase 2 预留 `gen` 槽位**：结构上预留 `game/assets/gen/` 贴图/立绘挂点，后续若生图服务恢复可无缝替换背景图、机台贴图或工程师三态立绘。
