# What's Better Where and Why

> For each difference between the three harnesses, which approach wins and why.

---

## D1: Loop Control

**Winner: Vercel AI SDK's `stopWhen` + Claude Code's named exits**

- Vercel's `stopWhen` is the cleanest API: composable predicates (`hasNoToolCalls()`, `stepCountIs(10)`, `tokenUsageExceeds(50000)`) that read like English.
- But Claude Code's 14 named exit reasons are essential for production observability. You always know *why* the agent stopped. Vercel gives you `finishReason` but it's coarser (`stop`, `length`, `tool-calls`, `error`).

**Take both.** Use `stopWhen`-style composable conditions but name every exit path.

---

## D2: Retry Strategy

**Winner: Claude Code, by far**

Vercel's `maxRetries: 2` is a toy. deepagentsjs has nothing. Claude Code's differentiated retry is the only production-ready approach:

- **429 vs 529 distinction matters**: 429 is "slow down", 529 is "we're overloaded." Retrying background work on 529 amplifies cascades — Claude Code's `FOREGROUND_529_RETRY_SOURCES` set is exactly right.
- **Auth recovery in the retry loop**: refresh tokens on 401, recreate client on 403/revoked — no other system does this.
- **Model fallback**: if the primary model keeps failing, fall back to a different model automatically.
- **Persistent retry for unattended**: indefinite retry with heartbeat keepalive for CI/automation.

**Take Claude Code's approach.** Build differentiated retry as a layer on top of Vercel's basic `maxRetries`.

---

## D3: Context/Token Management

**Winner: Hybrid — deepagentsjs architecture + Claude Code's operational hardening**

deepagentsjs has the better *design*:
- **Self-calibrating token estimation** — learns from overflow errors instead of static thresholds. Brilliant.
- **Safe cutoff points** — `findSafeCutoffPoint()` never orphans AI/Tool pairs during compaction.
- **Auto-eviction of large results** — prevents a single tool from blowing the context budget.

Claude Code has the better *operations*:
- **4-layer cascade** — graduated response to context pressure (snip → micro → collapse → full compact).
- **Circuit breaker** (`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`) — exists because real production data showed runaway compaction.
- **Reactive compact with spiral guard** — handles API rejections without infinite loops.

**Take both.** deepagentsjs's self-calibrating estimation + safe cutoffs + auto-eviction for the core logic. Claude Code's circuit breakers + spiral guards for operational safety.

---

## D4: Tool Execution Model

**Winner: Claude Code**

No contest. Stream-and-execute with concurrency control is strictly better than sequential execution:

- **Stream-and-execute**: starts the first tool while the LLM is still outputting the second. Saves entire tool execution latency.
- **Per-tool concurrency declaration**: `isConcurrencySafe()` lets read-only tools parallelize while mutating tools get exclusive access.
- **Result ordering**: buffered and emitted in original order regardless of completion order — the LLM sees a deterministic conversation.
- **Sibling abort**: only Bash errors cancel siblings (because Bash commands have implicit dependency chains). Read/Glob/Grep failures don't cascade.

Neither deepagentsjs nor Vercel AI SDK has anything comparable.

**Take Claude Code's approach.** This is the highest-impact performance optimization in any agent harness.

---

## D5: Abort Granularity

**Winner: Claude Code**

Three-level hierarchy is the right model:

```
Query abort (user cancels everything)
  └─ Batch abort (one tool failed, cancel siblings)
       └─ Per-tool abort (cancel individual tool)
```

Key insight: **a tool failure should cancel its siblings, not the entire query.** The LLM can recover from a failed tool batch by trying something else. Vercel's single `AbortSignal` and deepagentsjs's graph-level interrupt don't support this.

**Take Claude Code's approach.** Build hierarchical `AbortController` tree.

---

## D6: Middleware / Extensibility

**Winner: deepagentsjs for agent-level, Vercel AI SDK for model-level**

deepagentsjs's unified middleware pipeline is the cleanest agent-level extensibility:
- `beforeAgent` / `wrapModelCall` / `afterAgent` covers the full lifecycle
- Deterministic ordering prevents surprises
- Each middleware is self-contained and testable
- Adding/removing capabilities = adding/removing middleware

Vercel's `wrapLanguageModel` is the cleanest model-level extensibility:
- `transformParams` / `wrapGenerate` / `wrapStream` covers all model interactions
- Composable: `[first, second]` applies as `first(second(model))`
- Great for cross-cutting concerns (caching, logging, RAG injection)

Claude Code's ad-hoc approach (plugins + hooks + observers) works but is hard to reason about.

**Take both.** deepagentsjs-style agent middleware for agent concerns (tools, memory, compaction). Vercel-style model middleware for model concerns (caching, logging, prompt injection).

---

## D7: Permission / Safety

**Winner: Claude Code**

The only system with real permission gates:
- **Pre-execution check**: permission verified BEFORE tool runs, not after
- **Rules engine**: wildcard patterns (`Bash(git *)`) for auto-approval
- **Denial as feedback**: the LLM receives "Permission denied for rm -rf /" and can try a safer approach
- **Multiple modes**: `default` (prompt each), `plan` (batch), `auto` (ML classifier)

deepagentsjs has `interruptOn` for HITL but no per-tool rules. Vercel has nothing.

**Take Claude Code's approach.** At minimum: pre-execution check + denial feedback to LLM + configurable rules.

---

## D8: State Management

**Winner: deepagentsjs**

LangGraph's typed reducers + Command pattern is architecturally superior:
- **Predictable**: state transitions are explicit Command objects, not side-effects
- **Composable**: middleware declares state requirements, types merge automatically
- **Concurrent-safe**: reducers handle parallel subagent state merges

Claude Code's global mutable AppState (100+ fields) works but is hard to reason about at scale. Vercel's immutable steps array is too simple for real agent state.

**Take deepagentsjs's approach.** Typed state with reducers. But you don't need LangGraph — implement it as a simple store with typed update functions.

---

## D9: Backend Abstraction

**Winner: deepagentsjs**

The only system with pluggable backends:
- **Testing**: `StateBackend` (in-memory) for deterministic tests
- **Production**: `FilesystemBackend` for real operations
- **Safety**: `LangSmithSandbox` for untrusted code
- **Hybrid**: `CompositeBackend` routes by path prefix

Claude Code always operates on real filesystem. Vercel has no concept of backends.

**Take deepagentsjs's approach.** Define a backend protocol, implement StateBackend (testing) and FilesystemBackend (production) first.

---

## D10: Sub-Agent Orchestration

**Winner: Depends on use case**

| Need | Winner | Why |
|---|---|---|
| Simple delegation | deepagentsjs | Clean filtered-state model |
| Complex multi-agent | Claude Code | Teams + inter-agent messaging |
| Filesystem isolation | Claude Code | Git worktree pattern |
| Remote execution | deepagentsjs | Agent Protocol integration |

For most use cases, deepagentsjs's approach (parent → child with filtered state, result flows back) is sufficient and simpler. Claude Code's teams/messaging is only needed for complex collaborative workflows.

**Start with deepagentsjs's approach.** Filtered parent state, isolated conversations, result return. Add messaging later if needed.

---

## D11: Tool Call Parity

**Winner: deepagentsjs**

Explicit patching is more robust than implicit handling:
- Works across ALL providers (Gemini requires strict 1:1)
- Two enforcement layers (beforeAgent + wrapModelCall) catch edge cases
- Synthetic cancellation messages are better than silent drops

Claude Code's implicit approach (always produce a result) works for Anthropic-only but breaks with multi-provider. Vercel's `experimental_repairToolCall` fixes malformed calls but doesn't handle orphaned results.

**Take deepagentsjs's approach.** Explicit parity patching as middleware.

---

## D12: Memory System

**Winner: Tie (Claude Code and deepagentsjs are nearly identical)**

Both use markdown files for project/user memory, injected into system prompts. Claude Code has auto-extraction from conversations (`extractMemories`); deepagentsjs relies on the agent using `edit_file`.

**Take either.** Implement markdown-based memory files with system prompt injection.

---

## Summary Scorecard

| Difference | Winner | Confidence |
|---|---|---|
| D1: Loop control | Vercel + Claude Code (hybrid) | High |
| D2: Retry strategy | Claude Code | Very high |
| D3: Context management | deepagentsjs + Claude Code (hybrid) | High |
| D4: Tool execution | Claude Code | Very high |
| D5: Abort granularity | Claude Code | Very high |
| D6: Middleware | deepagentsjs + Vercel (two layers) | High |
| D7: Permissions | Claude Code | Very high |
| D8: State management | deepagentsjs | High |
| D9: Backend abstraction | deepagentsjs | High |
| D10: Sub-agents | Depends on use case | Medium |
| D11: Tool parity | deepagentsjs | High |
| D12: Memory | Tie | Medium |

---

## See Also

- [Three Systems Deep Dive](03_harness-deep-dive.md)
- [What's Similar vs Different](04_harness-comparison.md)
- [Best of All Worlds Architecture](07_harness-best-of-all-worlds.md)
- [Implementation Guide](11_harness-implementation-guide-legacy.md)
