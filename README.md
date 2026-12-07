# ADK Runner Desk · ADK Runner 值班室

基于 [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) 构建的 **3D 互动浏览器游戏与无头 Agent 沙盒**，把 [google/adk-go](https://github.com/google/adk-go)（v2 `@b7491dac`）的核心源码机制直接编码为决定胜负的工位调度规则，用于吃透 **Agent 运行时原理与高频面试考点**。

> An interactive Three.js 3D toon-shaded browser game & deterministic headless RL environment built with [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) to master AI Agent architecture principles, senior interview topics, and [google/adk-go](https://github.com/google/adk-go) v2 (`b7491dac`) runtime internals.

---

## Visual Direction · 3D 霓虹夜城立体机房 (Style Checkpoint Rev 2)

| 简体中文 (`zh-CN`) | English (`en`) |
| --- | --- |
| ![ADK Runner 值班室 zh-CN 3D 预览](adk-runner-desk/production/evidence/target-desktop-zh-CN.png) | ![ADK Runner Desk en 3D Preview](adk-runner-desk/production/evidence/target-desktop-en.png) |

---

## Core `adk-go` v2 Rules Encoded (`K1`–`K6`)

1. **K1 · `RequestProcessor` Pipeline Order** — `CompactionRequestProcessor` must run before `ContentsRequestProcessor` for summaries to take effect in the current turn; `ContextCacheRequestProcessor` sits after `ContentsRequestProcessor` so prefix stability governs KV cache reuse ([`base_flow.go`](https://github.com/google/adk-go/blob/b7491dac/internal/llminternal/base_flow.go#L92-L116)).
2. **K2 · Sliding Window vs. Tail Retention** — Sliding window (`CompactionInterval`, `OverlapSize`) shrinks prompt length by a constant factor without bounding growth; only tail retention (`TokenThreshold`, `EventRetentionSize`) bounds prompt size ([`compaction.go`](https://github.com/google/adk-go/blob/b7491dac/session/compaction/compaction.go#L71-L94), [`runner.go`](https://github.com/google/adk-go/blob/b7491dac/runner/runner.go#L73-L88)).
3. **K3 · Callback Short-Circuit Asymmetry** — `BeforeModelCallback` and `BeforeToolCallback` short-circuit on non-nil result **or** non-nil `error`, whereas `BeforeAgentCallback` short-circuits **only** on non-nil `Content` ([`agent.go`](https://github.com/google/adk-go/blob/b7491dac/agent/agent.go#L135-L149), [`base_flow.go`](https://github.com/google/adk-go/blob/b7491dac/internal/llminternal/base_flow.go#L60-L70)).
4. **K4 · HITL `ErrConfirmationRequired` vs. `AgentTool`** — `RequestConfirmationRequestProcessor` resumes parked calls deterministically via `TransferToAgent`, whereas `AgentTool` discards its ephemeral sub-session and fails on unresolved confirmations ([`tool.go`](https://github.com/google/adk-go/blob/b7491dac/tool/tool.go#L32-L33), [`request_confirmation_processor.go`](https://github.com/google/adk-go/blob/b7491dac/internal/llminternal/request_confirmation_processor.go#L176-L265), [`agent_tool.go`](https://github.com/google/adk-go/blob/b7491dac/tool/agenttool/agent_tool.go#L227-L260)).
5. **K5 · `ParallelAgent` `Branch` Isolation & `LoopAgent` `Escalate`** — Peer sub-agents isolate history via `parent.child` `Branch` strings; `LoopAgent` terminates early only on `Actions.Escalate = true`, bounded globally by `RunConfig.MaxLLMCalls` ([`parallelagent/agent.go`](https://github.com/google/adk-go/blob/b7491dac/agent/workflowagents/parallelagent/agent.go#L122-L209), [`loopagent/agent.go`](https://github.com/google/adk-go/blob/b7491dac/agent/workflowagents/loopagent/agent.go#L82-L120), [`limits.go`](https://github.com/google/adk-go/blob/b7491dac/internal/agent/runconfig/limits.go#L26-L71)).
6. **K6 · Event-Sourced `StateDelta` & Prefix Scopes** — Mutations commit via `Event.Actions.StateDelta` using `temp:`, unprefixed (session), `user:`, and `app:` scopes ([`session.go`](https://github.com/google/adk-go/blob/b7491dac/session/session.go#L104-L120), [`session.go#L547-L558`](https://github.com/google/adk-go/blob/b7491dac/session/session.go#L547-L558)).

---

## Local Setup with Game-Anything

1. Clone and install [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything):
   ```bash
   git clone https://github.com/HKUDS/Game-Anything.git ../Game-Anything
   cd ../Game-Anything && npm install
   ```
2. Install the Game-Anything harness into this repository workspace:
   ```bash
   bash ../Game-Anything/scripts/install.sh /path/to/adk-go-game
   cd /path/to/adk-go-game
   npx --no-install ga spec-check adk-runner-desk --lint
   ```

## License

[MIT](LICENSE)
