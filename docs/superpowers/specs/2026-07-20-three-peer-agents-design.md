# 三 Peer-Agent 集成设计（Claude Code + Codex + kun）

- 日期：2026-07-20
- 状态：Draft（待 review）
- 仓库：`XingYu-Zhong/DeepSeek-GUI`（fork，HEAD `f65ac05c`）
- 关联文档：`docs/kun-architecture.md`、`AGENTS.md`、`src/shared/model-provider-presets.ts`、`src/renderer/src/agent/types.ts`

## 1. 目标与背景

让用户在 DeepSeek-GUI 一个 app 内选用三种代码 agent——kun（自带）、Claude Code、Codex——作为 per-thread 后端；配一次"共享模型"（任意 OpenAI Chat Completions 兼容端点 + 一个模型 id）即可在三端复用。

调研确认：Claude Code 与 Codex 已作为 provider kind 接入 kun 的单运行时（Claude 走 `agent-sdk` + OAuth；Codex 走 HTTP→`chatgpt.com/backend-api/codex` Codex Cloud）。本设计把它们新增为**独立 peer-agent 后端**，与 kun 并列。

## 2. 硬约束（调研结论）

- **协议**：kun 两种都支持（`endpointFormat`）；Claude Code 只说 Anthropic Messages（`/v1/messages` + SSE）；Codex 当前版只说 OpenAI Responses（`/responses`）。`wire_api="chat"` 在 Codex 0.122（2026-02）已删，写 `chat` 启动硬错。
- **公共协议**：OpenAI Chat Completions（`/chat/completions`）是三 agent 唯一能收敛的公共协议。共享模型必须是 OpenAI-compat chat 端点。
- **单运行时护栏**：`docs/kun-architecture.md`（"单运行时方案"）+ `AGENTS.md:60` "Do not restore the agent switcher"。path B（多 loop）正面冲突。fork 内以 ADR 记录偏离、接受上游合并成本。
- **实测**：DashScope 的 `kimi/kimi-k3` 走 `/chat/completions` 可用（key 需有权限）；其 `/apps/anthropic` Anthropic 网关不提供 kimi-k3。故 Claude Code 要用 kimi-k3 必须夹翻译代理。

## 3. 架构与集成模型

- `AgentProvider.id` 从字面量 `'kun'` 扩成 `'kun' | 'claude' | 'codex'`（`types.ts:521`）。
- `registry.ts` 的 `getProvider()` 从单例改成工厂 `getProvider(backendId)`；~7 个调用点从 thread/store 读 backend 传入。
- 新增 `ClaudeCodeRuntimeProvider`、`CodexRuntimeProvider`（`implements AgentProvider`），各产 `CoreRuntimeEventJson`，复用 `MessageTimeline`（不改）。
- kun 的 agent-sdk 驱动代码（`kun/src/runtime/agent-sdk/*`）抽成共享 lib，`ClaudeCodeRuntimeProvider` 复用，不在 main 重写。
- `runtime-sse-ipc.ts` 抽出 source-agnostic 的 `RuntimeEventSink`（批处理/背压/重连留下）；kun 的 HTTP fetcher 和 CLI 的 stdout 解析器都喂它。
- 后端选择 = 每 thread 属性（复用 `createThread`/`sendUserMessage` 的 `providerId`/`model`/`accountId`，`types.ts:532,547`），非全局切换器。UI：composer 显示当前 thread backend，建 thread 时或 thread 设置里选。

## 4. 翻译层

### Phase 1（MVP，路线①）
- **Codex**：pre-0.122 旧 binary，`wire_api="chat"` 直连用户端点 `/chat/completions`，零代理。
- **Claude Code**：本地 TS 翻译 sidecar（自研，选 a；cc-switch 仅作参考、不 bundle），监听 127.0.0.1 随机端口，Anthropic Messages→OpenAI chat 双向流式 SSE + 工具调用映射（`tool_use`/`tool_result` ↔ `tool_calls`）。Claude 指向它：`ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN=<local-dummy>`、`ANTHROPIC_MODEL=<用户模型 id>`、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`。

### Phase 2（生产化，路线③）
- 先 spike **Responses→chat 单向翻译桥**（接 Codex `/responses` → 用户端点 `/chat/completions`，chat SSE→Responses SSE 回传）。全方案最大未知数，单独验证后再迁。
- 通过后：Codex 迁当前版 + 该桥；Claude 翻译器可演进为统一代理（路线②，同时吃 Anthropic Messages + Responses）。
- 可观察：盯用户端点是否上 Responses；若上，Phase 2 退化为 `wire_api="responses"` 直连、零桥。

### 共用基建
OpenAI chat 流式 SSE 客户端、SSE 输出翻译框架、keychain 读取 + 本地 dummy-token 鉴权。

## 5. 各 Provider 实现

### 共享 lib 抽取（先做）
- `kun/src/runtime/agent-sdk/*`（`AgentSdkRuntime` + `sdk-event-mapper` + `sdk-options-builder`）抽成可复用模块。
- `runtime-sse-ipc.ts` 抽出 `RuntimeEventSink`（见 §3）。

### ClaudeCodeRuntimeProvider（复用为主）
- 复用共享 agent-sdk lib 驱动 `@anthropic-ai/claude-agent-sdk`（SDK 自己 spawn 自带 `claude` 二进制；安装复用 kun 的 `agent-sdk-installer.ts`）。
- SDK 事件 → `CoreRuntimeEventJson`（复用 `sdk-event-mapper`）。
- `canUseTool` 回调 → IPC 走现有审批 UI（`onApproval`/`ApprovalRequestPayload`，`types.ts:504`）。
- spawn-env 注入：`ANTHROPIC_BASE_URL=127.0.0.1:<translator>`、`ANTHROPIC_AUTH_TOKEN=<local-dummy>`、`ANTHROPIC_MODEL=<用户模型 id>`、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`。**注**：与 kun 现有 Claude 路径（走 `CLAUDE_CODE_OAUTH_TOKEN`）不同，peer-agent 走自定义 base URL + 翻译器。
- 跑在哪：MVP 在 Electron main 驱动 SDK（`claude` 二进制本身是子进程，main 只搬事件）；要和 kun 隔离对齐再升级成独立 Node 子进程。

### CodexRuntimeProvider（新写为主）
- **Phase 1**：直接 spawn 旧 `codex` 跑 `codex exec --json --skip-git-repo-check --cd <workspace> --sandbox workspace-write`，stdio pipe，自解析 JSONL。不用 SDK，对 spawn 全控。
- 新写 `codex-jsonl-mapper`：`agent_message`→assistant text、`reasoning`→reasoning、`command_execution`→bash/tool、`file_change`→file edits、`mcp_tool_call`→tool，喂 `RuntimeEventSink`。
- 中断：SIGTERM 子进程（codex exec headless 默认 `approval=Never`，不卡人）。
- **Phase 2**：换当前 `codex` + `base_url` 指向 Responses→chat 桥，mapper 不变（JSONL 事件 schema 稳定）。
- 新写 `~/.codex/config.toml` emitter（参考 `claw-schedule-mcp-config.ts` 写 `~/.kun/config.toml` 的模式）：`[model_providers.<id>]` + `base_url`/`env_key`/`wire_api`（P1 `chat`，P2 `responses`+桥）/`model`。spawn 时从 keychain 取用户 key，注入到 app 控制的 env 名（如 `CODEX_PROVIDER_KEY`），config.toml 的 `env_key` 用同名——与用户实际 provider 无关，不写死 `DASHSCOPE_API_KEY`。

### KunRuntimeProvider（基本不动）
- 现有实现，唯一变化是 `id` 类型扩联合（类型层，运行时无变化）。kun 仍是单运行时，现在是三后端之一。

## 6. 共享配置 + 数据流

### 共享模型 = 用户自配的任意 OpenAI Chat Completions 兼容端点
DashScope + kimi-k3 只是预设之一。OpenAI chat 是三 agent 公共协议；用户端点对该模型提供 `/chat/completions` 即可三端通用，同一模型 id 流到三处。

### 配置页（UI）
Settings 加 **Peer Agents / Shared Model** 页（或扩展现有 provider 设置）：填 `label` / `baseUrl` / `apiKey` / `model id`，支持任意 OpenAI 兼容（不限于预设），内置几个预设 + 自定义，带**健康检查**按钮（发最小 chat 请求测通断）。复用 `ModelProviderProfileV1`（`endpointFormat=chat_completions`）+ keychain，不新建存储 schema。

### 分发（指向用户端点）
- **kun**：直接消费 profile。
- **Claude**：spawn 注入 `ANTHROPIC_BASE_URL`(翻译器) + `ANTHROPIC_MODEL`(用户模型 id)；翻译器把用户端点 baseUrl/key（spawn 时 env 注入）作后端。
- **Codex**：`~/.codex/config.toml` 写 `base_url`(用户) / `env_key` / `wire_api=chat`(P1) / `model`(用户)；spawn 注入 key env。P2 换 `responses`+桥。

### 凭据流（key 不落地明文）
key 只存 keychain 一份；spawn 时 main 从 keychain 读、按 agent 注入相应 env（翻译器 sidecar / Codex / kun）；`~/.codex/config.toml` 只留 `env_key` 名不存值；翻译器 sidecar 仅绑 127.0.0.1。呼应仓库在跑的 `harden-credential-store-isolation` 关注点。

### 数据流契约
每个后端产 `CoreRuntimeEventJson` → `RuntimeEventSink` → `runtime:sse-event` IPC → `dispatchKunRuntimeEvents`(`kun-mapper.ts:1585`) → `ChatBlock[]` → `MessageTimeline`（不改）。三 mapper（`sdk-event-mapper` 复用、`codex-jsonl-mapper` 新、kun 现有）是唯一后端特异代码。审批：Claude `canUseTool`→`onApproval`；Codex headless `approval=Never` + `--sandbox workspace-write`（MVP 不弹）；kun 现有。

### 假设声明
用户端点须对该模型提供 `/chat/completions`。只给 responses 不给 chat 的端点会让 Codex P1 与 Claude 翻译器失败——配置页健康检查提前暴露。

## 7. 错误处理 / 沙箱权限 / 许可 / 测试

### 错误处理
- 上游模型错（401/403/429/超时）→ 翻译器/Codex/kun 捕获映射成 `CoreRuntimeEventJson` error 事件 → chat 可见；配置页健康检查提前暴露 401/403。
- 进程生命周期：翻译器 sidecar 加 watchdog（崩溃重启、有限次重试、健康检查后才指给 Claude）；Codex 子进程崩溃→映射 `turn.failed`/`error` 项；`claude` 二进制由 SDK 管、main 监控存活。
- 取消/中断：Codex SIGTERM；Claude SDK `abortController`/`interrupt()`；复用现有中断路径。
- 流中断：turn 进行中流断→保留已产部分 + error（kun 复用 sink 重连；CLI 的 turn 绑进程，流断≈turn 失败）。
- 协议翻译错：翻译器遇无法映射的响应→记日志 + 通用 error，不崩。

### 沙箱与权限
- Claude：`canUseTool`→现有 `onApproval` UI；权限模式可配（默认安全档）；`--max-budget-usd` 控费。
- Codex：`--sandbox workspace-write`（MVP）、headless `approval=Never`；Phase 2 可把 `command_execution` 提为审批项；`--add-dir` 扩展可写目录。
- kun：现有沙箱/审批，不动。
- 凭据隔离：key 只 in-memory（翻译器）/spawn env（Codex），toml 不存值；renderer 拿不到 key；翻译器仅绑 127.0.0.1。

### 许可（发布级，必须合规）
- **Codex 二进制（Apache-2.0）**：可 bundle；resources 留 `LICENSE`+`NOTICE`，加 Third-Party Licenses 视图（§4(d) NOTICE 义务）；商标 §6——产品名别带 "Codex"/"OpenAI"。
- **Claude Agent SDK + 自带 claude 二进制（Anthropic Commercial Terms）**：bundled binary 再分发是官方支持模式；不能提供 claude.ai 登录；不能叫 "Claude Code"；key 持有方承担计费。
- **cc-switch**：仅作参考、不 bundle（选了 a）；若借用代码先查 license。
- **用户 provider key**：用户自负其 provider 条款。
- **单运行时偏离**：fork 内写 ADR 记录、标上游合并成本。

### 测试
- 单元：各 mapper（`codex-jsonl-mapper`、复用 `sdk-event-mapper`、翻译器 Anthropic↔chat 转换）用 fixture。翻译器协议转换最险——重点测：Anthropic Messages 请求→期望 OpenAI chat 请求；OpenAI 流式 chunk→期望 Anthropic SSE 事件；`tool_use`↔`tool_calls` 双向。
- 集成：mock OpenAI-compat server（假 `/chat/completions` 流式）→驱动各后端经 sink 端到端→断言 `ChatBlock[]`。无真 key 也能验"公共协议"契约。
- 契约测试：断言三 mapper 都产符合现有 shape 的 `CoreRuntimeEventJson`。
- 回归：共享 lib 抽取 + registry 重构后，kun 现有测试须全绿。
- E2E（手动/gated）：真 DashScope key + kimi-k3（已验证那把）→各后端真实出结果；Phase 2 门前加 Responses→chat 桥 round-trip 测试。
- Phase 2 门：Responses→chat 翻译桥 round-trip 通过前，不把 Codex 迁离旧 binary。

## 8. 分阶段计划

### Phase 1（MVP，路线①）
共享 lib 抽取 + registry 工厂化 + `RuntimeEventSink` + `ClaudeCodeRuntimeProvider`（复用 agent-sdk + 自研翻译 sidecar）+ `CodexRuntimeProvider`（旧 codex `exec --json` + `config.toml` emitter + mapper）+ 配置页 + 共享配置分发。
验收：同模型 id（如 DashScope kimi-k3）三端可用、kun 现有测试全绿。

### Phase 2（生产化，路线③）
Responses→chat 翻译桥 spike（门）→通过后 Codex 迁当前版 + 桥→评估统一代理(②)。持续：盯用户端点 Responses 支持、cc-switch 转换逻辑作参考。

## 9. 风险与未决

1. **单运行时偏离（#1，政策）**：需 fork owner 确认 + ADR。
2. **Responses→chat 翻译桥（最大未知）**：Phase 2 门前 spike。
3. **旧 Codex binary（Phase 1）**：无更新，仅过渡；发布级必须 Phase 2 迁出。
4. **claude/codex 二进制再分发许可与商标**：见 §7。
5. **翻译器协议跟随**：Claude Code/Codex 协议演进需跟踪。

## 10. 不做（YAGNI）

- 不集成 cc-switch（仅参考）。
- 不做全局 agent 切换器（用 per-thread 选择）。
- Phase 1 不做 Codex 审批 UI（headless `Never`）。
- 不做统一代理(②) 直到 Phase 2 验证后。
