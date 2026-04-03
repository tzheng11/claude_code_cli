# Agent Lifecycle

> How a single user message flows through Claude Code's agentic loop — from input to final response.

---

## High-Level Flow

```
User Input → CLI Parser → Init & Prefetch → REPL (React/Ink)
    → QueryEngine (LLM API) → Tool Execution Loop → Response Rendering
```

The entire app is a React terminal application (Ink), but the core logic is an imperative streaming loop inside the QueryEngine.

---

## Phase 1: Bootstrap & Prefetch

**Files:** `src/entrypoints/cli.tsx` → `src/main.tsx`

Before heavy imports, three side-effects fire **in parallel** to hide latency:

| Side-effect | Purpose | Latency saved |
|---|---|---|
| `startMdmRawRead()` | MDM policy via `plutil`/registry subprocess | ~65ms |
| `startKeychainPrefetch()` | OAuth + legacy API key reads | ~65ms |
| GrowthBook init | Feature flag initialization | Variable |

`cli.tsx:main()` checks for fast-path exits first (`--version` exits with zero imports). Otherwise it loads the full CLI via dynamic `import()`.

---

## Phase 2: Initialization

**File:** `src/entrypoints/init.ts`

`init()` runs config loading, telemetry setup, OAuth, MDM policy application, and environment variable setup. Key parallel work:

- `enableConfigs()` + `applySafeConfigEnvironmentVariables()`
- `setupGracefulShutdown()`
- Background: 1P event logging, OAuth account info, JetBrains detection, GitHub repo detection
- `preconnectAnthropicApi()` — warm the connection
- Remote-managed settings + policy limits (promises, resolved later)

---

## Phase 3: Session Start & State

**Files:** `src/state/AppStateStore.ts`, `src/state/store.ts`, `src/utils/sessionStart.ts`

### AppState

A global mutable state object (100+ fields) passed into tool contexts:

```
AppState
├── settings: SettingsJson
├── mainLoopModel: string
├── toolPermissionContext
│   ├── mode: 'default' | 'plan' | 'bypassPermissions' | 'auto'
│   ├── alwaysAllowRules, alwaysDenyRules, alwaysAskRules
│   └── additionalWorkingDirectories
├── tasks: { [taskId]: TaskState }
├── agentNameRegistry: Map<string, AgentId>
├── mcp: { clients, tools, commands, resources }
├── plugins: { enabled, disabled, commands, errors }
└── ... (conversation history, UI state, hooks, etc.)
```

### Store Pattern

```typescript
Store<T> {
  getState(): T
  setState((prev: T) => T): void
  subscribe(listener: () => void): () => void
}
```

Every `setState` call triggers `onChangeAppState()` side-effects (`src/state/onChangeAppState.ts`): persisting permission mode, saving model choice, clearing auth caches, re-applying environment variables.

### Session Start Hooks

`processSessionStartHooks('startup' | 'resume' | 'clear' | 'compact')` loads project-level and plugin hooks, collects initial messages, and sets up file watchers.

---

## Phase 4: REPL Launch

**Files:** `src/replLauncher.tsx` → `src/screens/REPL.tsx`

The React/Ink renderer mounts the REPL screen. User input routes to either:
- **Command System** (`/commit`, `/review`, etc.) — `src/commands.ts`
- **QueryEngine** — for natural language queries

---

## Phase 5: QueryEngine — The Core Loop

**File:** `src/QueryEngine.ts` (~46K lines)

One QueryEngine per conversation. Each `submitMessage()` call starts a new turn.

```
┌──────────────────────────────────────────────────┐
│              QueryEngine.submitMessage()          │
│                                                   │
│  1. Build messages (history + system + user)      │
│  2. Stream API call                               │
│  3. As tokens arrive → render in terminal         │
│  4. Tool call detected?                           │
│     ├─ Permission check (checkPermissions)        │
│     ├─ Execute tool (StreamingToolExecutor)       │
│     ├─ Feed result back as message                │
│     └─ Loop back to step 2                        │
│  5. No more tool calls → yield final response     │
│  6. Track tokens/cost                             │
└──────────────────────────────────────────────────┘
```

### Loop Guard

The loop runs `while (true)` with **14 distinct named exit paths**:

| Exit Reason | Trigger |
|---|---|
| `completed` | LLM produced final text response |
| `max_turns` | `maxTurns` config exceeded |
| `prompt_too_long` | Unrecoverable context overflow |
| `aborted_streaming` | User cancelled during streaming |
| `aborted_tools` | User cancelled during tool execution |
| `stop_hook_prevented` | Hook blocked continuation |
| `max_output_tokens_escalate` | Output token limit hit, escalating |
| `max_output_tokens_recovery` | Retry with synthetic continuation prompt |
| `blocking_limit` | Context at hard blocking limit |
| `model_error` | Unrecoverable API error |
| `hook_stopped` | Stop hook fired |
| `image_error` | Media size error |
| `budget_exhausted` | Token/USD budget exceeded |

### Query State

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState
  maxOutputTokensRecoveryCount: number  // up to 3 retries
  hasAttemptedReactiveCompact: boolean  // spiral guard
  turnCount: number
  transition: Continue | undefined
}
```

---

## Phase 6: Tool Execution

**Files:** `src/Tool.ts`, `src/tools/`, `src/services/tools/StreamingToolExecutor.ts`

### Tool Interface

Each tool is self-contained:

```typescript
Tool {
  name: string
  inputSchema: ZodSchema          // Zod validation
  checkPermissions(input, ctx)    // Permission gate
  execute(input, ctx)             // Implementation
  isConcurrencySafe(input)        // Can run in parallel?
  renderToolCall(input, ctx)      // Terminal UI
  renderToolResult(result, ctx)   // Terminal UI
}
```

### StreamingToolExecutor

Starts executing tools **as they stream in** (before the full LLM response arrives):

```
Concurrency rules:
  - No tools executing → start immediately
  - All executing are concurrency-safe AND new one is too → parallel
  - Otherwise → wait in queue
```

**Abort hierarchy:**
- Parent controller = kill the whole query
- Sibling controller = one tool failed, cancel parallel siblings
- Neither propagates upward unnecessarily

### Permission Flow

1. Tool invoked by QueryEngine
2. `checkPermissions(input, context)` called
3. Permission handler checks configured rules (wildcard patterns)
4. If not auto-approved → user prompted via terminal/IDE
5. Denial fed back to LLM as a message so it can adapt

---

## Phase 7: Context Management

**Files:** `src/services/compact/`

### 4-Layer Cascade

Applied proactively before each API call (most to least aggressive):

| Layer | Mechanism | When |
|---|---|---|
| **Snip** | Lightweight message trimming | Feature-gated |
| **Microcompact** | Targeted compression | Feature-gated |
| **Context collapse** | Structural reduction | Feature-gated |
| **Auto-compact** | Full LLM-powered summarization | Default |

### Auto-Compact Thresholds

```
Threshold = effectiveContextWindow - 13K tokens (AUTOCOMPACT_BUFFER_TOKENS)
effectiveContextWindow = contextWindow - min(maxOutputTokens, 20K)
```

**Circuit breaker:** `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3` — stops retrying after 3 failures. This exists because production data showed sessions with 3,272 consecutive failures wasting ~250K API calls/day.

### Reactive Compact

When the API returns `prompt_too_long`:
1. Try context-collapse drain
2. Try reactive compact
3. Guard via `hasAttemptedReactiveCompact` to prevent infinite loops

---

## Phase 8: Retry & Error Recovery

**File:** `src/services/api/withRetry.ts`

### Differentiated Retry Strategy

| Error Type | Strategy |
|---|---|
| 429 (rate limit) | Retry with backoff, up to 10 attempts |
| 529 (overload) | Max 3 retries, **only for foreground queries** |
| 401 (auth expired) | Refresh OAuth token, recreate client |
| 403 (token revoked) | Force token refresh |
| ECONNRESET/EPIPE | Disable keep-alive, reconnect |
| Bedrock/Vertex auth | Clear credentials cache, retry |

**Key insight:** Background queries (summaries, classifiers, suggestions) do NOT retry on 529 — each retry amplifies capacity cascades 3-10x.

### Model Fallback

On repeated failures, `FallbackTriggeredError` triggers a switch to a fallback model. Thinking blocks are stripped, partial messages discarded.

### Streaming Fallback

If streaming fails mid-response, `StreamingToolExecutor.discard()` abandons partial tool results with synthetic error messages, and the harness retries non-streaming.

---

## Phase 9: Sub-Agent Lifecycle

**Files:** `src/tools/AgentTool/`, `src/coordinator/`

The `AgentTool` spawns sub-agents, each with:
- Its own `QueryEngine` instance
- Its own conversation history
- A subset of tools
- Optional git worktree isolation

### Task Types

| Type | Location | Description |
|---|---|---|
| `LocalAgentTask` | `src/tasks/LocalAgentTask/` | Sub-agent running locally |
| `RemoteAgentTask` | `src/tasks/RemoteAgentTask/` | Agent on a remote machine |
| `InProcessTeammateTask` | `src/tasks/InProcessTeammateTask/` | Parallel teammate |
| `LocalShellTask` | `src/tasks/LocalShellTask/` | Background shell command |
| `DreamTask` | `src/tasks/DreamTask/` | Background ideation |

### Multi-Agent Coordination

- `TeamCreateTool` / `TeamDeleteTool` manage agent teams
- `SendMessageTool` enables inter-agent messaging
- Coordinator mode (`src/coordinator/`) orchestrates parallel work (feature-gated: `COORDINATOR_MODE`)

---

## Phase 10: Session End & Cleanup

### Session Persistence

- Transcripts saved to `~/.claude/sessions/` (SQLite)
- Resumable via `/resume` command
- `recordTranscript()` called after each turn

### Memory Extraction

- `src/services/extractMemories/` — auto-extracts facts from conversations
- Persisted to `CLAUDE.md` files (project, user, team scopes)

### Shutdown

- `executeSessionEndHooks()` runs during `gracefulShutdown()` (timeout: 1500ms)
- Cleanup: temporary files, database connections, external notifications

---

## Hook Lifecycle

**File:** `src/utils/hooks.ts` (~2000 lines)

Hooks execute at specific lifecycle points:

| Hook | When | Key Data |
|---|---|---|
| `Setup` | Environment preparation (once per lifetime) | — |
| `SessionStart` | REPL launches | source, sessionId, model |
| `PreToolUse` | Before each tool call | tool name, input |
| `PostToolUse` | After successful tool execution | tool name, output |
| `PostToolUseFailure` | After failed tool execution | tool name, error |
| `PreCompact` | Before message compaction | — |
| `PostCompact` | After compaction | — |
| `Stop` | User stops current work | — |
| `PermissionDenied` | Tool permission denied | tool name, input |
| `FileChanged` | File system changes | paths |
| `CwdChanged` | Working directory changes | old, new |
| `SessionEnd` | Session terminates | — |

---

## Visual Summary

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Bootstrap                         │
│  (prefetch MDM, keychain, GrowthBook in parallel)       │
└──────────────────────┬──────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│              init() — config, auth, telemetry            │
└──────────────────────┬──────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Session Start — AppState, hooks, file watchers          │
└──────────────────────┬──────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│                REPL (React/Ink)                          │
│  User input → /command OR query                          │
└──────────────────────┬──────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│              QueryEngine (tool-call loop)                 │
│                                                          │
│   ┌──────────┐    ┌──────────────┐    ┌──────────────┐  │
│   │ API Call  │───►│ Tool Request │───►│ Permission   │  │
│   │ (stream)  │    │  detected    │    │   Check      │  │
│   └──────────┘    └──────┬───────┘    └──────┬───────┘  │
│        ▲                 │                    │          │
│        │                 ▼                    ▼          │
│   ┌────┴─────┐    ┌──────────────┐    ┌──────────────┐  │
│   │ Context  │    │ Feed result  │◄───│ Execute Tool │  │
│   │ Mgmt     │    │ back to LLM  │    │ (parallel?)  │  │
│   │ (4-layer │    └──────────────┘    └──────────────┘  │
│   │ compact) │                                          │
│   └──────────┘                                          │
└─────────────────────────────────────────────────────────┘
```

---

## See Also

- [Architecture](architecture.md) — High-level system overview
- [Agent Harness Best Practices](02_agent-harness-best-practices.md) — Patterns and comparison with deepagentsjs
- [Tools Reference](tools.md) — Complete tool catalog
- [Subsystems Guide](subsystems.md) — Bridge, MCP, permissions, skills, plugins
