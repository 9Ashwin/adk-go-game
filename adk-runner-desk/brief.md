# ADK Runner 值班室 (ADK Runner Desk)

## Original Request & Clarify Record

```text
https://github.com/HKUDS/Game-Anything  想学 agent 原理和面试，学习 adk-go的源码

[clarify reply]
A1: (Recommended) Runner 调度值班室（room-management / production-chain）：接管 adk-go 运行时工位，排布 RequestProcessor 顺序、路由多 Agent、在 Callback/HITL 闸口拦截风险并控制 Token/Cache/MaxLLMCalls
A2: (Recommended) 核心运行时闭环（首版最全面试主线）：Runner + iter.Seq2 流、14 段 RequestProcessor（Compaction/Contents/ContextCache 顺序）、Callback 短路语义、Tool 与 HITL 确认、StateDelta/Branch 隔离、Transfer vs AgentTool vs WorkflowAgents
A3: (Recommended) 扁平工程矢量（flat-vector）：信息层次最清晰，适合管线、事件流与状态面板
A4: (Recommended) 克隆 Game-Anything 到 ~/workspaces/github/Game-Anything，游戏项目建在独立目录 ~/workspaces/github/adk-go-game（保持 adk-go-learning 纯 Go 代码整洁）
A5: (Recommended) 完整 Game-Anything 流程（克隆安装 harness → 冻结契约 → 风格稿 Checkpoint → Greybox → 完整可玩 Slice + ga verify），开启 claims.knowledge: true 与 claims.agents: true

[options chosen]
- 核心玩法：Runner 调度值班室（接管 adk-go 运行时工位，排布 RequestProcessor 顺序、路由多 Agent、在 Callback/HITL 闸口拦截风险并控制 Token/Cache/MaxLLMCalls）
- 首版范围：核心运行时闭环（Runner + iter.Seq2 流、RequestProcessor 顺序、Callback 短路语义、HITL 确认、StateDelta/Branch 隔离、TransferToAgent vs AgentTool vs WorkflowAgents）
- 美术风格：flat-vector（扁平工程矢量）
- 目录布局：克隆 HKUDS/Game-Anything 到 ~/workspaces/github/Game-Anything，游戏项目建在独立目录 ~/workspaces/github/adk-go-game
- 验证路径：完整 Game-Anything 流程，开启 claims.knowledge: true 与 claims.agents: true
```

## Domain Boundary & Ground Truth Source

- **Truth Source**: `google/adk-go` v2 (`https://github.com/google/adk-go/tree/b7491dac`, commit `b7491dac`).
- **In Scope (Slice 1)**:
  1. `Runner` & `iter.Seq2[*session.Event, error]` loop (`runner/runner.go`).
  2. `LLMAgent` `DefaultRequestProcessors` ordering: `CompactionRequestProcessor` → `ContentsRequestProcessor` → `ContextCacheRequestProcessor` (`internal/llminternal/base_flow.go:92-116`).
  3. Context Compaction strategies: Sliding Window (`CompactionInterval`, `OverlapSize`) vs Tail Retention (`TokenThreshold`, `EventRetentionSize`) (`session/compaction/compaction.go:71-266`).
  4. Callback short-circuit semantics: `BeforeAgentCallback` vs `BeforeModelCallback` / `BeforeToolCallback` (`agent/agent.go:135-149`, `internal/llminternal/base_flow.go:60-70,1164-1175,1875-1887`).
  5. HITL tool confirmation (`tool.ErrConfirmationRequired`, `RequestConfirmationRequestProcessor`) and `AgentTool` limitation (`tool/tool.go:32-33,213`, `internal/llminternal/request_confirmation_processor.go:176-265`, `tool/agenttool/agent_tool.go:207-260`).
  6. Multi-agent routing & isolation: `TransferToAgentTool`, `ParallelAgent` hierarchical `Branch`, `LoopAgent` `Escalate` exit, and `MaxLLMCalls` budget (`internal/llminternal/agent_transfer.go:79-192`, `agent/workflowagents/parallelagent/agent.go:122-209`, `agent/workflowagents/loopagent/agent.go:82-120`, `internal/agent/runconfig/limits.go:26-71`).
  7. Event-sourced `StateDelta` commit and key prefixes (`session/session.go:104-120,347-382,547-558`, `runner/runner.go:1391`).
- **Out of Scope (Slice 1)**: Vertex AI / Cloud Run remote deployment, Live audio WebSocket reconnect, A2A cross-network protocol, `memory/` RAG & `artifact/` binary version storage (deferred to future expansions).
- **Anti-Quiz Rule**: Gameplay must never present passive multiple-choice quiz screens. All 6 domain rules directly determine runtime routing, token load, cache hits, budget consumption, or integrity failures. Interview follow-up prompts and exact `file:line` source references appear in the post-shift debrief drawer.

## Genre, Template, Style & Reference Comparison

- **Genre & Template**: Production-line dispatch & workstation routing (`production-chain` template selected as Phase 2 adoption base, using `flat-vector` natively and providing headless `agents/` + `env-card.md` scaffolding).
- **Teardown & Reference**: `harness/skills/ga-game-design/teardowns/production-chain.md` and `harness/skills/ga-game-design/teardowns/management-sim.md`.
- **Reference Genre, Mechanism & Comparison Moment**: Top-down production-chain / logistics routing simulation (comparable to *Mini Motorways* route hierarchy and *Production Chain* finite-buffer stage bottlenecks). **Comparison moment**: Dispatching two contrasting incoming request tickets back-to-back—where rearranging `Compaction → Contents → ContextCache` or routing an HITL ticket away from `AgentTool` to `TransferToAgent` visibly changes conveyor flow, cache hit indicator, and queue clearance without failing the shift.
- **Style Pack**: `flat-vector` (superseded in `[round 01]`).

## [round 01] Visual Direction Revision

```text
怎么感觉界面挺丑的，他这个项目有好看的风格吗，可以结合图片生成模型吗

[round 01 options chosen]
A1: 霓虹夜城 2.5D 运行时机房（对标 circuits）：深靛蓝夜色机房 + 青/粉/琥珀发光光纤轨道 + 4 座立体机台与有表情的工程师/Agent 角色，极具科技与游戏感
A2: 全程启用 gen 生图线：先生成真正游戏级的新版中英风格样图，确认后在正式游戏里也用生图模型产出场景底图 + 4 座工位机台与角色透明精灵图
```

- **Revised Art Line & Style Direction**: `art.line: "gen"`, `look.style: "neon-vector"` (superseded by `[round 01b]` below due to image-generator 503 unavailability).

## [round 01b] Three.js 3D Toon-Shaded Neon Night Diorama (`code` Line + `gen` Slot)

```text
内置生图模型 503 无算力 -> 选择：改用高精度代码绘制的「霓虹夜城 2.5D/3D 立体机房」（参考官方 objection 的 Three.js 卡通低模 3D 或 Canvas 霓虹光影场景）：满屏立体机台、动画角色与发光光纤，彻底去掉卡片后台感，并预留 gen 贴图槽位后续可随时替换
```

- **Confirmed Visual Direction**: `art.line: "code"`, `look.dimension: "3d"`, `look.style: "low-poly"` (Three.js 3-step toon-shaded Neon Night Runtime Hall diorama with crisp `#091029` ink outlines, glowing `TubeGeometry` fiber-optic conduits, stylized 3D dispatcher character, and diegetic screen-space pins anchored directly to the 4 illuminated 3D machines, reserving `game/assets/gen/` for drop-in AI textures/portraits later).
- **Phase 2 Engine Strategy**: Adopt `--engine 3d` (with vendored `three.module.js` / `three.core.js`) or build over the 3D engine template while preserving our `production-chain` / ADK-Go runtime simulation rules & RL `window.__GA_AGENTS__` contract.

## Platform, Locales, RL Capability & Craft Routing

- **Platform & Input**: Desktop browser (`1280×800`), mouse + keyboard shortcuts (`1`–`4` stations, `Space`/`Enter` dispatch).
- **Locales**: `zh-CN` (default) and `en`, switchable via HUD toggle or `?lang=zh-CN` / `?lang=en`. Go types and `adk-go` symbol names remain verbatim across locales.
- **RL Capability**: Select optimal `RequestProcessor` pipeline ordering, multi-agent routing strategy (`TransferToAgent` vs `AgentTool` vs `ParallelAgent`/`LoopAgent`), callback/HITL gate handling, and `StateDelta` prefix scoping across unseen multi-turn request waves under strict Token, Context Cache, and `MaxLLMCalls` budgets.
- **Craft Routing**:
  - `economy-balance`: Balance Context Token ceiling, Context Cache hit bonus, and `MaxLLMCalls` budget before greybox tuning.
  - `procedural-content`: Deterministic seeded wave generator producing varied request mixes (`long-history`, `hitl-write`, `parallel-fanout`, `loop-refine`, `risky-prompt`, `state-scope`) across train (`100000–199999`) and held-out (`400000–499999`) splits.
  - `ux-designer` / `ui-designer`: Enforce zero text truncation across `zh-CN` and `en`, clear non-color status badges alongside `flat-vector` vermilion (`#ad402c`) highlights.
