# Three Peer-Agents — Phase 1 / Sub-plan 1: Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refactor DeepSeek-GUI's single-runtime kun agent into a multi-backend peer-agent foundation — a source-agnostic `RuntimeEventSink`, a re-exported shared agent-sdk lib, and an `AgentProvider` registry factory with per-thread `backend` selection — WITHOUT yet implementing the Claude/Codex providers. kun stays fully functional end-to-end; all existing tests green.

**Architecture:** Three unlock-only changes: (1) extract the SSE batching/backpressure/ack core out of the kun-HTTP-specific `runtime-sse-ipc.ts` into a reusable `RuntimeEventSink` that any event source (HTTP fetch OR CLI stdout) can feed; (2) re-export kun's agent-sdk runtime (`AgentSdkRuntime` + `SdkRuntimeDeps` port + `SdkEventMapper` + `assembleSdkOptions`) from a shared barrel so the future `ClaudeCodeRuntimeProvider` (sub-plan #3) reuses it without duplicating; (3) widen `AgentProvider.id` from literal `'kun'` to `'kun' | 'claude' | 'codex'` and turn `getProvider()` into `getProvider(backendId)` (default `'kun'`), adding a `backend` field to threads. No user-facing behavior change.

**Tech Stack:** TypeScript, Electron (main/renderer/preload), vitest, zod. Aliases `@renderer`→`src/renderer/src`, `@shared`→`src/shared`. Tests: node env, `KUN_DISABLE_OS_CREDENTIAL_STORE=1`, co-located `src/**/*.test.ts`. Run one file: `npx vitest run <path> -t '<pattern>'` (or `npx vitest run <path>`).

## Global Constraints (from spec §1–§5)
- **Single-runtime divergence:** this fork diverges from `docs/kun-architecture.md` ("单运行时方案") / `AGENTS.md:60` ("Do not restore the agent switcher"). Reconciliation = **per-thread backend selection** (NOT a global switcher), leveraging the existing `providerId`/`model`/`accountId` fields already on `createThread`/`sendUserMessage` (`src/renderer/src/agent/types.ts:532,547`).
- **Common event contract unchanged:** every backend emits `CoreRuntimeEventJson` (`kind` discriminator, `kun-contract.ts:639`) → `dispatchKunRuntimeEvents` (`kun-mapper.ts:1585`) → `ChatBlock[]`. Foundation MUST NOT alter this contract.
- **Foundation ships kun only.** `getProvider('claude')`/`getProvider('codex')` throw `NotImplementedError` until sub-plans #2/#3.
- TDD + frequent commits. Test pattern: `vi.stubGlobal('window', { kunGui: { …vi.fn()… } })` + `afterEach(() => vi.unstubAllGlobals())`.

## File Structure (Foundation)

**Create:**
- `src/main/runtime/runtime-event-sink.ts` — source-agnostic sink (batch/ack/emit `runtime:sse-event`/`-end`/`-error`).
- `src/main/runtime/runtime-event-sink.test.ts` — unit tests for the sink.
- `src/shared/agent-sdk/index.ts` — barrel re-exporting from `kun/src/runtime/agent-sdk/`.
- `src/renderer/src/agent/registry.test.ts` — factory tests.

**Modify:**
- `src/main/runtime-sse-ipc.ts` — instantiate `RuntimeEventSink`; the fetch loop (lines 213–363) calls `sink.enqueue`/`sink.flush` instead of inline `flushEvents`/`enqueueParsedEvent` (250–314); `runtime:sse:ack` (382–388) → `sink.ack`; `runtime:sse:stop` (390–399) → `sink.stop`.
- `src/renderer/src/agent/types.ts:521` — `readonly id: 'kun'` → `readonly id: BackendId`.
- `src/renderer/src/agent/registry.ts` — singleton → `getProvider(backendId: BackendId = 'kun')`.
- Thread store type — add `backend?: BackendId` (default `'kun'`).
- `src/renderer/src/agent/kun-runtime.test.ts:1462–1463` — singleton-identity assertion → factory assertion.

**Unchanged in foundation:** the ~30 `getProvider()` call sites (item 6 of the gather) — no-arg `getProvider()` still returns kun. They gain a `backendId` arg only in sub-plans #2/#3 where a thread selects Claude/Codex.

---

### Task 1: RuntimeEventSink (source-agnostic event sink)

**Files:**
- Create: `src/main/runtime/runtime-event-sink.ts`
- Test: `src/main/runtime/runtime-event-sink.test.ts`

**Interfaces:**
- Consumes: `SseEventPayload`/`SseEndPayload`/`SseErrorPayload` from `@shared/kun-gui-api` (`src/shared/kun-gui-api.ts:394-396`); `WebContents` from `electron`.
- Produces: `class RuntimeEventSink` with `register/enqueue/flush/ack/stop/end/error/dispose`. Consumed by Task 2 (runtime-sse-ipc wiring) and later by sub-plans #2/#3 (CLI stdout sources).

- [ ] **Step 1: Write the failing test**

`src/main/runtime/runtime-event-sink.test.ts`:
```ts
import { afterEach, describe, expect, it, vi } from 'vitest'
import { RuntimeEventSink } from './runtime-event-sink'

function fakeWebContents() {
  return {
    isDestroyed: () => false,
    send: vi.fn()
  } as unknown as import('electron').WebContents
}

afterEach(() => { vi.restoreAllMocks() })

describe('RuntimeEventSink', () => {
  it('batches events and emits runtime:sse-event, then awaits ack before the next flush', async () => {
    const wc = fakeWebContents()
    const sink = new RuntimeEventSink(wc)
    const streamId = 'st-1'
    sink.register(streamId, new AbortController())
    sink.enqueue(streamId, { seq: 1, kind: 'assistant_text_delta', text: 'a' })
    sink.enqueue(streamId, { seq: 2, kind: 'assistant_text_delta', text: 'b' })

    const flushP = sink.flush(streamId, { acknowledgedBatches: true })
    // first flush emits one batch with a batchId and waits for the ack
    await Promise.resolve()
    const send = wc.send as ReturnType<typeof vi.fn>
    expect(send).toHaveBeenCalledWith('runtime:sse-event', expect.objectContaining({
      streamId, batchId: expect.any(String), events: expect.arrayContaining([
        expect.objectContaining({ seq: 1 }), expect.objectContaining({ seq: 2 })
      ])
    }))
    // not flushed again until ack
    send.mockClear()
    sink.enqueue(streamId, { seq: 3, kind: 'assistant_text_delta', text: 'c' })
    const secondP = sink.flush(streamId, { acknowledgedBatches: true })
    await Promise.resolve()
    expect(send).not.toHaveBeenCalled()
    sink.ack(streamId, (wc.send as ReturnType<typeof vi.fn>).mock.calls.at(-1)?.[1]?.batchId)
    // The batchId captured above was from the FIRST flush; ack that to release it,
    // then the second flush can proceed on the next microtask.
    await Promise.all([flushP, secondP])
    expect((wc.send as ReturnType<typeof vi.fn>).mock.calls.some(c => c[0] === 'runtime:sse-event')).toBe(true)
    sink.dispose(streamId)
  })

  it('enforces the per-batch event cap and signals overflow', () => {
    const wc = fakeWebContents()
    const sink = new RuntimeEventSink(wc, { maxEventsPerBatch: 2 })
    const streamId = 'st-2'
    sink.register(streamId, new AbortController())
    expect(sink.enqueue(streamId, { seq: 1 })).toBe(true)
    expect(sink.enqueue(streamId, { seq: 2 })).toBe(true)
    expect(sink.enqueue(streamId, { seq: 3 })).toBe(false) // cap exceeded
    sink.dispose(streamId)
  })

  it('emits runtime:sse-end on end() and runtime:sse-error on error()', () => {
    const wc = fakeWebContents()
    const sink = new RuntimeEventSink(wc)
    const streamId = 'st-3'
    sink.register(streamId, new AbortController())
    sink.end(streamId)
    sink.error(streamId, 403, 'model_access_denied')
    const send = wc.send as ReturnType<typeof vi.fn>
    expect(send).toHaveBeenCalledWith('runtime:sse-end', { streamId })
    expect(send).toHaveBeenCalledWith('runtime:sse-error', { streamId, status: 403, message: 'model_access_denied' })
    sink.dispose(streamId)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/main/runtime/runtime-event-sink.test.ts`
Expected: FAIL — `Cannot find module './runtime-event-sink'` (or `RuntimeEventSink is not defined`).

- [ ] **Step 3: Write minimal implementation**

`src/main/runtime/runtime-event-sink.ts`:
```ts
import type { WebContents } from 'electron'
import type { SseEndPayload, SseErrorPayload, SseEventPayload } from '@shared/kun-gui-api'

const DEFAULT_MAX_EVENTS_PER_BATCH = 128
const DEFAULT_MAX_BYTES_PER_BATCH = 512 * 1024
const DEFAULT_ACK_TIMEOUT_MS = 15_000

interface PendingAck {
  batchId: string
  resolve: (ok: boolean) => void
  timer: ReturnType<typeof setTimeout>
}
interface StreamState {
  abort: AbortController
  stoppedByClient: boolean
  pendingEvents: unknown[]
  pendingBytes: number
  pendingAck: PendingAck | null
}

export interface RuntimeEventSinkOptions {
  maxEventsPerBatch?: number
  maxBytesPerBatch?: number
  ackTimeoutMs?: number
}

/**
 * Source-agnostic sink for runtime SSE events. Owns batching, backpressure
 * (ack-before-next-flush), caps, and the main→renderer `runtime:sse-event`/
 * `-end`/`-error` IPC. Event SOURCES (kun HTTP fetcher in runtime-sse-ipc.ts;
 * future CLI stdout parsers in sub-plans #2/#3) call enqueue/flush after
 * parsing their own wire format into records.
 */
export class RuntimeEventSink {
  private readonly streams = new Map<string, StreamState>()
  constructor(
    private readonly wc: WebContents,
    opts: RuntimeEventSinkOptions = {}
  ) {
    this.maxEvents = opts.maxEventsPerBatch ?? DEFAULT_MAX_EVENTS_PER_BATCH
    this.maxBytes = opts.maxBytesPerBatch ?? DEFAULT_MAX_BYTES_PER_BATCH
    this.ackTimeoutMs = opts.ackTimeoutMs ?? DEFAULT_ACK_TIMEOUT_MS
  }
  private readonly maxEvents: number
  private readonly maxBytes: number
  private readonly ackTimeoutMs: number

  /** Allocate per-stream state. Evicts any prior controller for the same id. */
  register(streamId: string, abort: AbortController): void {
    this.streams.get(streamId)?.abort.abort()
    this.streams.set(streamId, {
      abort, stoppedByClient: false,
      pendingEvents: [], pendingBytes: 0, pendingAck: null
    })
  }

  /** Add one parsed event to the batch. Returns false if caps exceeded. */
  enqueue(streamId: string, event: unknown): boolean {
    const st = this.streams.get(streamId)
    if (!st || st.pendingAck) return false // no new events while waiting for ack
    const bytes = JSON.stringify(event).length
    if (st.pendingEvents.length >= this.maxEvents || st.pendingBytes + bytes > this.maxBytes) {
      return false
    }
    st.pendingEvents.push(event)
    st.pendingBytes += bytes
    return true
  }

  /** Drain the batch. If acknowledgedBatches, send a batchId and await ack. */
  async flush(streamId: string, options?: { acknowledgedBatches?: boolean }): Promise<void> {
    const st = this.streams.get(streamId)
    if (!st || st.pendingEvents.length === 0) return
    const events = st.pendingEvents
    st.pendingEvents = []
    st.pendingBytes = 0
    if (options?.acknowledgedBatches) {
      const batchId = crypto.randomUUID()
      await this.sendAckable(streamId, events, batchId, st)
    } else {
      this.send(streamId, { streamId, events })
    }
  }

  private sendAckable(streamId: string, events: unknown[], batchId: string, st: StreamState): Promise<void> {
    return new Promise<void>((resolve) => {
      const timer = setTimeout(() => { st.pendingAck = null; resolve() }, this.ackTimeoutMs)
      st.pendingAck = {
        batchId,
        resolve: (ok) => { clearTimeout(timer); st.pendingAck = null; resolve() },
        timer
      }
      this.send(streamId, { streamId, events, batchId })
    })
  }

  /** Renderer acked a batch — release the pending flush. */
  ack(streamId: string, batchId: string): void {
    const st = this.streams.get(streamId)
    if (st?.pendingAck?.batchId === batchId) st.pendingAck.resolve(true)
  }

  /** Client requested stop — abort + release any pending flush with false. */
  stop(streamId: string): void {
    const st = this.streams.get(streamId)
    if (!st) return
    st.stoppedByClient = true
    st.abort.abort()
    if (st.pendingAck) st.pendingAck.resolve(false)
  }

  end(streamId: string): void {
    const st = this.streams.get(streamId)
    if (!st) return
    if (!st.stoppedByClient && !st.abort.signal.aborted) {
      this.send(streamId, { streamId } satisfies SseEndPayload)
    }
  }

  error(streamId: string, status: number | undefined, message: string): void {
    this.send(streamId, { streamId, status, message } satisfies SseErrorPayload)
  }

  dispose(streamId: string): void {
    this.streams.get(streamId)?.abort.abort()
    this.streams.delete(streamId)
  }

  private send(streamId: string, payload: SseEventPayload | SseEndPayload | SseErrorPayload): void {
    if (!this.wc.isDestroyed()) this.wc.send('runtime:sse-event' in payload || 'events' in payload ? 'runtime:sse-event' : 'runtime:sse-end' in payload || (!('events' in payload) && !('status' in payload)) ? 'runtime:sse-end' : 'runtime:sse-error', payload)
  }
}
```
> Note: the `send()` discriminator above is intentionally explicit to keep the sink self-contained; if the repo already exports a `sendSseMessage(wc, channel, payload)` helper (`runtime-sse-ipc.ts:53-61`), prefer reusing it — replace `this.send(...)` bodies with calls to that helper imported from `runtime-sse-ipc` (or move the helper next to the sink). The channels and payloads MUST stay byte-identical to the current contract so the renderer pipeline is untouched.

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run src/main/runtime/runtime-event-sink.test.ts`
Expected: PASS (3 tests). If the `send()` discriminator is fiddly, simplify: split into `sendEvent`/`sendEnd`/`sendError` private methods each calling the right channel — the tests assert the exact channel names, so they will catch a mistake.

- [ ] **Step 5: Commit**

```bash
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI add src/main/runtime/runtime-event-sink.ts src/main/runtime/runtime-event-sink.test.ts
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI commit -m "feat(runtime): add source-agnostic RuntimeEventSink"
```

---

### Task 2: Wire RuntimeEventSink into runtime-sse-ipc (refactor, no behavior change)

**Files:**
- Modify: `src/main/runtime-sse-ipc.ts` (fetch loop 213–363; `flushEvents` 250–286; `enqueueParsedEvent` 288–314; `runtime:sse:ack` 382–388; `runtime:sse:stop` 390–399).
- Test: existing `src/renderer/src/agent/runtime-client.test.ts` (regression) + a new main-side sink-wiring test if one exists (check `src/main/*.test.ts`).

**Interfaces:**
- Consumes: `RuntimeEventSink` from Task 1.
- Produces: `registerRuntimeSseIpc` now owns a `RuntimeEventSink` per `WebContents`; the kun HTTP fetch loop feeds it parsed events. CLI sources (sub-plans #2/#3) will later feed the same sink.

- [ ] **Step 1: Write/extend a regression test asserting the SSE contract is unchanged**

The existing `src/renderer/src/agent/runtime-client.test.ts` already exercises `startSse`/`ackSse`/`onSseEvent` end-to-end through the preload bridge. Add one main-side test (co-locate at `src/main/runtime-sse-ipc.test.ts` if absent — check first) that fakes `WebContents`, runs `registerRuntimeSseIpc`, stubs `fetch` to return a minimal SSE chunk, and asserts `runtime:sse-event` is emitted with the parsed event. If a main-side test harness for the IPC handler doesn't exist (it currently fetches real kun HTTP), SKIP creating a brittle one — instead rely on the existing renderer-side `runtime-client.test.ts` + the sink unit tests from Task 1. Record the decision in the commit message.

- [ ] **Step 2: Refactor — replace inline batch/ack with sink calls**

In `src/main/runtime-sse-ipc.ts`:
- At the top of `registerRuntimeSseIpc` (line 177), construct `const sink = new RuntimeEventSink(webContents)` (import from `./runtime/runtime-event-sink`).
- In the `runtime:sse:start` body (184–380): after creating state + abort controller (198–200), call `sink.register(streamId, abortController)` instead of (or in addition to) the existing `sseControllers.set(...)`. Keep the existing `sseControllers` map ONLY if other code reads it; otherwise route through the sink.
- In `flushEvents` (250–286): replace the body with `await sink.flush(streamId, { acknowledgedBatches })`. Delete the inline `waitForSseBatchAck` call + `nextSinceSeq` bookkeeping (now internal to the sink). Keep `batchMaxSeq` derivation IF the fetch loop uses it for the `since_seq` URL param — the sink exposes `nextSinceSeq` via a new `sink.nextSeq(streamId)` accessor if needed; add it to the sink + a test.
- In `enqueueParsedEvent` (288–314): replace the caps-enforcement body with `return sink.enqueue(streamId, coercedEvent)`.
- In `runtime:sse:ack` handler (382–388): `sink.ack(streamId, batchId)`.
- In `runtime:sse:stop` handler (390–399): `sink.stop(streamId)`.
- In the `finally` (364–370): `sink.end(streamId)` (instead of raw `sendSseMessage('runtime:sse-end', ...)`), then `sink.dispose(streamId)`.
- Outer `catch` (347–362): `sink.error(streamId, status, message)` instead of raw `runtime:sse-error` send.

Leave `parseSseData`/`takeSseBlock`/`coerceSsePayload`/`fetchSseWithStartTimeout`/`sleepWithAbort`/`isFatalSseStatus`/`isTransientSseErrorMessage` in place — they're the HTTP-source parser and stay here (CLI sources in #2/#3 bring their own parsers).

- [ ] **Step 3: Run all SSE/runtime tests**

Run: `npx vitest run src/renderer/src/agent/runtime-client.test.ts src/main/runtime/runtime-event-sink.test.ts src/renderer/src/agent/kun-mapper.test.ts`
Expected: PASS — the SSE contract (channel names, payloads, ack) is byte-identical, so renderer tests are unaffected.

- [ ] **Step 4: Run the full test suite as a regression gate**

Run: `npx vitest run`
Expected: PASS (no regressions). If a previously-green test fails, the sink's behavior diverged from the old inline code — compare `flushEvents`/`enqueueParsedEvent` semantics and fix the sink, not the test.

- [ ] **Step 5: Commit**

```bash
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI add src/main/runtime-sse-ipc.ts
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI commit -m "refactor(runtime-sse): route SSE batch/ack through RuntimeEventSink"
```

---

### Task 3: Shared agent-sdk barrel (re-export for sub-plan #3)

**Files:**
- Create: `src/shared/agent-sdk/index.ts`
- Test: `src/shared/agent-sdk/index.test.ts`

**Interfaces:**
- Consumes: the four files under `kun/src/runtime/agent-sdk/` (already export `AgentSdkRuntime`, `SdkRuntimeDeps`, `SdkEventMapper`, `assembleSdkOptions`, `mapSdkUsage`, etc. — see gather item 5).
- Produces: a single import path `@shared/agent-sdk` re-exporting the orchestration + port + mapper + options-builder so `ClaudeCodeRuntimeProvider` (sub-plan #3) can `import { AgentSdkRuntime, type SdkRuntimeDeps } from '@shared/agent-sdk'` without reaching into `kun/src/...`.

- [ ] **Step 1: Write the failing test**

`src/shared/agent-sdk/index.test.ts`:
```ts
import { describe, expect, it } from 'vitest'
import * as AgentSdk from './index'

describe('shared agent-sdk barrel', () => {
  it('re-exports the orchestration, port, mapper, and options builder', () => {
    expect(typeof AgentSdk.AgentSdkRuntime).toBe('function')
    expect(typeof AgentSdk.assembleSdkOptions).toBe('function')
    expect(typeof AgentSdk.SdkEventMapper).toBe('function')
    // SdkRuntimeDeps is a type — assert it's at least referenced via a value export
    expect(AgentSdk.mapSdkUsage).toBeDefined()
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/shared/agent-sdk/index.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write the barrel**

`src/shared/agent-sdk/index.ts`:
```ts
/**
 * Shared re-export of kun's Claude Agent SDK orchestration. The orchestration
 * is already decoupled from kun-concrete services via the `SdkRuntimeDeps`
 * port (kun/src/runtime/agent-sdk/agent-sdk-runtime.ts:113-157); this barrel
 * lets the peer-agent `ClaudeCodeRuntimeProvider` (sub-plan #3) construct an
 * `AgentSdkRuntime` with its OWN `SdkRuntimeDeps` implementation (pointing at
 * the self-built translator + the user's OpenAI-compatible endpoint) instead
 * of kun's OAuth-bound factory.
 */
export {
  AgentSdkRuntime,
  type SdkRuntimeDeps,
  type SdkTurnContext,
  type TurnStatus
} from '../../../kun/src/runtime/agent-sdk/agent-sdk-runtime'
export { createAgentSdkRuntime, type AgentSdkRuntimeFactoryDeps } from '../../../kun/src/runtime/agent-sdk/agent-sdk-runtime-factory'
export {
  assembleSdkOptions,
  buildScopedEnv,
  buildCanUseTool,
  mapApprovalPolicyToPermissionMode,
  type ToolApprovalDecision,
  type ToolApprovalDecider
} from '../../../kun/src/runtime/agent-sdk/sdk-options-builder'
export { SdkEventMapper, mapSdkUsage, type SdkMessage } from '../../../kun/src/runtime/agent-sdk/sdk-event-mapper'
```
> Verify each named export exists in the source files (gather item 5 lists them). If a name differs, fix the barrel to match the real export names — the test will fail otherwise. The relative path `../../../kun/src/...` is from `src/shared/agent-sdk/index.ts` to `kun/src/...`; confirm against the repo's tsconfig path mappings (the `@shared` alias points at `src/shared`, so consumers import `from '@shared/agent-sdk'`).

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run src/shared/agent-sdk/index.test.ts`
Expected: PASS. If it fails on a missing export, the source name differs from the barrel — grep the source file (`grep -n 'export' kun/src/runtime/agent-sdk/<file>.ts`) and correct the barrel.

- [ ] **Step 5: Commit**

```bash
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI add src/shared/agent-sdk/index.ts src/shared/agent-sdk/index.test.ts
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI commit -m "feat(shared): re-export agent-sdk orchestration barrel for peer-agent reuse"
```

---

### Task 4: AgentProvider registry factory + BackendId union + thread.backend

**Files:**
- Modify: `src/renderer/src/agent/types.ts:521` (`id: 'kun'` → `id: BackendId`).
- Modify: `src/renderer/src/agent/registry.ts` (singleton → factory).
- Create: `src/renderer/src/agent/registry.test.ts`.
- Modify: `src/renderer/src/agent/kun-runtime.test.ts:1462–1463` (singleton-identity → factory assertion).
- Modify: thread store type (add `backend?: BackendId`).

**Interfaces:**
- Produces: `type BackendId = 'kun' | 'claude' | 'codex'`; `getProvider(backendId: BackendId = 'kun'): AgentProvider`. Foundation registers only `'kun'`; `'claude'`/`'codex'` throw `NotImplementedError`. ~30 existing `getProvider()` call sites are UNCHANGED (no-arg = kun).

- [ ] **Step 1: Write the failing test**

`src/renderer/src/agent/registry.test.ts`:
```ts
import { afterEach, describe, expect, it } from 'vitest'
import { getProvider, resetProviderCacheForTests } from './registry'

afterEach(() => resetProviderCacheForTests())

describe('AgentProvider registry (factory)', () => {
  it('returns the kun provider for the default / explicit kun backend', () => {
    const a = getProvider()
    const b = getProvider('kun')
    expect(a.id).toBe('kun')
    expect(b.id).toBe('kun')
    expect(a).toBe(b) // cached per backendId
  })

  it('throws NotImplementedError for backends not yet wired in foundation', () => {
    expect(() => getProvider('claude')).toThrow(/not implemented|claude/i)
    expect(() => getProvider('codex')).toThrow(/not implemented|codex/i)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/renderer/src/agent/registry.test.ts`
Expected: FAIL — `getProvider` takes no args / `'claude'` is not a valid arg.

- [ ] **Step 3: Implement the factory**

`src/renderer/src/agent/types.ts` — at the top of the file (near other shared types), add:
```ts
export type BackendId = 'kun' | 'claude' | 'codex'
```
and change line 521 from `readonly id: 'kun'` to:
```ts
  readonly id: BackendId
```

`src/renderer/src/agent/registry.ts` — replace the whole 15-line singleton with:
```ts
import type { AgentProvider, BackendId } from './types'
import { KunRuntimeProvider } from './kun-runtime'

const cache = new Map<BackendId, AgentProvider>()

class NotImplementedError extends Error {
  constructor(backend: BackendId) {
    super(`Agent backend '${backend}' is not implemented in this build`)
    this.name = 'NotImplementedError'
  }
}

export function getProvider(backendId: BackendId = 'kun'): AgentProvider {
  const cached = cache.get(backendId)
  if (cached) return cached
  let provider: AgentProvider
  switch (backendId) {
    case 'kun':
      provider = new KunRuntimeProvider()
      break
    case 'claude':
    case 'codex':
      throw new NotImplementedError(backendId)
    default: {
      // exhaustiveness guard
      const _exhaustive: never = backendId
      throw new Error(`Unknown backend: ${String(_exhaustive)}`)
    }
  }
  cache.set(backendId, provider)
  return provider
}

export function resetProviderCacheForTests(): void {
  cache.clear()
}
```

Add the `backend` field to the thread store type. Grep for the thread record/interface (e.g. `grep -rn 'interface.*Thread\b\|type.*Thread\b' src/renderer/src/store src/shared | head`) and add `backend?: BackendId` (default `'kun'` where threads are constructed — grep `grep -rn 'createThread\|NormalizedThread' src/renderer/src/store` for construction sites; add `backend: 'kun'` defaults or rely on `?? 'kun'` at `getProvider` call sites in #2/#3). Foundation does NOT need to set it anywhere new — the default arg handles it.

- [ ] **Step 4: Update the old singleton-identity test**

`src/renderer/src/agent/kun-runtime.test.ts` lines 1462–1463 currently assert `getProvider() === getProvider()`. Change to:
```ts
expect(getProvider()).toBe(getProvider('kun'))
expect(getProvider('kun')).toBe(getProvider('kun'))
```
(import `getProvider` from `./registry` as it already does). Leave the rest of that test file intact.

- [ ] **Step 5: Run the registry + kun-runtime tests**

Run: `npx vitest run src/renderer/src/agent/registry.test.ts src/renderer/src/agent/kun-runtime.test.ts`
Expected: PASS.

- [ ] **Step 6: Run the full suite (final foundation regression gate)**

Run: `npx vitest run`
Expected: PASS — the ~30 `getProvider()` no-arg call sites still return kun, so nothing else changes.

- [ ] **Step 7: Commit**

```bash
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI add src/renderer/src/agent/types.ts src/renderer/src/agent/registry.ts src/renderer/src/agent/registry.test.ts src/renderer/src/agent/kun-runtime.test.ts
git -C /Users/wilson/Documents/Code/code_assist/DeepSeek-GUI commit -m "feat(agent): factory-ize AgentProvider registry + BackendId union"
```

---

## Self-Review (run before handoff)

**Spec coverage:** spec §3 (architecture) → Tasks 1–4 (sink, sink-wiring, shared lib, registry). spec §6 data-flow contract unchanged → asserted by Task 2's regression gate. spec §1 per-thread backend selection → `thread.backend` field (Task 4) + factory default (call sites unchanged in foundation, gain backendId in #2/#3). No spec gap.
**Placeholders:** none — all new code is complete; refactor steps reference exact current path:line ranges.
**Type consistency:** `BackendId` defined in `types.ts`, consumed by `registry.ts` + thread store; `RuntimeEventSink` API matches Task 1 test + Task 2 wiring; barrel names match gather item 5 exports (verify in Task 3 Step 4). `NotImplementedError` thrown for `claude`/`codex` until #2/#3.
**Scope:** foundation only — 4 tasks, each independently testable. Sub-plans #2 (Codex), #3 (Claude+translator), #4 (config page) follow separately.
