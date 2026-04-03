# Harness Architecture

> Overall architecture, file/folder structure, module boundaries, and data flow for the best-of-all-worlds agent harness built on raw Vercel AI SDK `generateText`.

---

## System Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        YOUR APPLICATION                          │
│  (CLI, web server, API endpoint, script — whatever you want)     │
└────────────────────────────┬─────────────────────────────────────┘
                             │ runAgent(input, config)
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                         HARNESS CORE                             │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ Agent Middleware Pipeline                                   │  │
│  │                                                             │  │
│  │  beforeRun  ──────────────────────────────────── afterRun   │  │
│  │      │                                              ▲       │  │
│  │      ▼                                              │       │  │
│  │  ┌─────────────────── LOOP ───────────────────────┐ │       │  │
│  │  │                                                 │ │       │  │
│  │  │  beforeStep                                     │ │       │  │
│  │  │    │  1. Compaction check (ContextManager)      │ │       │  │
│  │  │    │  2. Parity patch (fix dangling tool calls) │ │       │  │
│  │  │    │  3. Memory injection (AGENTS.md)           │ │       │  │
│  │  │    ▼                                            │ │       │  │
│  │  │  generateText({ maxSteps: 1 })  ◄── model mw   │ │       │  │
│  │  │    │                               (retry,      │ │       │  │
│  │  │    │                                cache,      │ │       │  │
│  │  │    │                                logging)    │ │       │  │
│  │  │    ▼                                            │ │       │  │
│  │  │  Tool calls returned?                           │ │       │  │
│  │  │    │ yes                    │ no                 │ │       │  │
│  │  │    ▼                        ▼                   │ │       │  │
│  │  │  Permission check      exit: 'completed'────────┘ │       │  │
│  │  │    │ allow    │ deny                              │       │  │
│  │  │    ▼          ▼                                   │       │  │
│  │  │  Parallel   Denial msg                            │       │  │
│  │  │  Executor   fed back                              │       │  │
│  │  │    │        to LLM ──► next iteration             │       │  │
│  │  │    ▼                                              │       │  │
│  │  │  afterStep                                        │       │  │
│  │  │    │  1. Update usage/step count                  │       │  │
│  │  │    │  2. Check stop conditions                    │       │  │
│  │  │    │  3. yield state to caller                    │       │  │
│  │  │    └──────────► next iteration ───────────────────┘       │  │
│  │  └─────────────────────────────────────────────────┘         │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │ Subagents    │  │ Backend      │  │ Parallel Executor    │    │
│  │              │  │              │  │                      │    │
│  │ generateText │  │ MemoryBE    │  │ safe → parallel      │    │
│  │ maxSteps: 20 │  │ FilesystemBE│  │ unsafe → sequential  │    │
│  │ (isolated    │  │ (injected   │  │ bash err → sibling   │    │
│  │  context)    │  │  into tools)│  │   abort              │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│  Vercel AI SDK                                                    │
│                                                                    │
│  wrapLanguageModel()  →  generateText()  →  Provider SDK          │
│  [retry, cache, log]     [streaming,        [@ai-sdk/anthropic,   │
│                           schema valid,      @ai-sdk/openai,      │
│                           tool execution]    ...]                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## File / Folder Structure

```
src/
├── harness/                      # THE HARNESS (~2,000 LoC total)
│   │
│   ├── core/                     # Core loop + types
│   │   ├── types.ts              # AgentState, HarnessConfig, ExitReason, StepRecord
│   │   ├── run.ts                # runAgent() — the main loop (async generator)
│   │   └── stop.ts               # Stop conditions (maxSteps, budget, abort)
│   │
│   ├── middleware/                # Agent-level middleware (deepagentsjs pattern)
│   │   ├── types.ts              # AgentMiddleware interface
│   │   ├── pipeline.ts           # runBeforeStep(), runAfterStep() — ordered execution
│   │   ├── compaction.ts         # ContextManager — estimation, safe cutoffs, circuit breaker
│   │   ├── parity.ts             # patchMessageParity() — fix dangling tool calls/results
│   │   ├── memory.ts             # Load AGENTS.md files, inject into system prompt
│   │   └── permissions.ts        # Permission rules, denial feedback to LLM
│   │
│   ├── execution/                # Tool execution (Claude Code pattern)
│   │   ├── executor.ts           # ParallelToolExecutor — concurrency-safe, sibling abort
│   │   └── abort.ts              # Hierarchical AbortController tree
│   │
│   ├── model/                    # Model-level middleware (Vercel wrapLanguageModel)
│   │   ├── retry.ts              # Differentiated retry (429/529/401/ECONNRESET)
│   │   ├── logging.ts            # Request/response logging
│   │   └── cache.ts              # Prompt caching (optional)
│   │
│   ├── backend/                  # Storage abstraction (deepagentsjs pattern)
│   │   ├── types.ts              # Backend interface (read, write, edit, ls, glob, grep)
│   │   ├── memory.ts             # MemoryBackend — in-memory (for tests)
│   │   └── filesystem.ts         # FilesystemBackend — real FS (for production)
│   │
│   ├── subagent/                 # Sub-agent delegation
│   │   └── subagent.ts           # defineSubagent() + runSubagent() — just generateText()
│   │
│   └── index.ts                  # Public API: export { runAgent, defineSubagent, ... }
│
├── tools/                        # YOUR TOOLS (not part of the harness)
│   ├── bash.ts                   # Shell execution (concurrencySafe: false)
│   ├── readFile.ts               # File reading (concurrencySafe: true)
│   ├── writeFile.ts              # File writing (concurrencySafe: false)
│   ├── editFile.ts               # File editing (concurrencySafe: false)
│   ├── glob.ts                   # Pattern search (concurrencySafe: true)
│   ├── grep.ts                   # Content search (concurrencySafe: true)
│   └── index.ts                  # createTools(backend) — factory injecting backend
│
├── agents/                       # YOUR AGENT CONFIGS (not part of the harness)
│   ├── main.ts                   # Main agent config (model, tools, system prompt)
│   ├── research.ts               # Research subagent config
│   └── codegen.ts                # Code generation subagent config
│
└── app.ts                        # YOUR ENTRYPOINT
```

---

## Module Boundaries

```
┌─────────────────────────────────────────────────────┐
│                    Public API                         │
│                                                       │
│  runAgent(input, config) → AsyncGenerator<AgentState> │
│  defineSubagent(config) → SubagentConfig              │
│  runSubagent(task, config) → Promise<string>          │
│  createTools(backend) → ToolSet                       │
│  MemoryBackend, FilesystemBackend                     │
│  createRetryMiddleware(config) → ModelMiddleware       │
│  ContextManager                                       │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
┌──────────────┐ ┌───────────┐ ┌────────────┐
│ harness/core │ │ harness/  │ │ harness/   │
│              │ │ middleware│ │ execution  │
│ run.ts       │ │           │ │            │
│ types.ts     │ │ compaction│ │ executor   │
│ stop.ts      │ │ parity    │ │ abort      │
│              │ │ memory    │ │            │
│ Depends on:  │ │ perms     │ │ Depends on:│
│  middleware  │ │           │ │  nothing   │
│  execution   │ │ Depends on│ │            │
│  ai SDK      │ │  backend  │ │            │
│              │ │  ai SDK   │ │            │
└──────────────┘ └───────────┘ └────────────┘
        │              │
        ▼              ▼
┌──────────────┐ ┌───────────┐
│ harness/     │ │ harness/  │
│ model        │ │ backend   │
│              │ │           │
│ retry.ts     │ │ types.ts  │
│ logging.ts   │ │ memory.ts │
│              │ │ filesys.ts│
│ Depends on:  │ │           │
│  ai SDK only │ │ Depends on│
│              │ │  nothing  │
└──────────────┘ └───────────┘
```

**Key rule**: Dependencies flow downward. `core` depends on `middleware` and `execution`. `middleware` depends on `backend`. `model` and `backend` depend on nothing (except Vercel AI SDK for `model`). Nothing depends on your `tools/` or `agents/` — those are application code.

---

## Data Flow

### Per-Step Flow (one iteration of the loop)

```
                    AgentState
                        │
          ┌─────────────┼─────────────────┐
          ▼             ▼                  ▼
    ┌──────────┐  ┌──────────┐     ┌──────────────┐
    │ Compact? │  │ Parity   │     │ Memory       │
    │          │  │ patch    │     │ injection    │
    │ estimate │  │ dangling │     │ AGENTS.md →  │
    │ tokens → │  │ tool     │     │ system       │
    │ compact  │  │ calls    │     │ prompt       │
    │ if over  │  │          │     │              │
    └────┬─────┘  └────┬─────┘     └──────┬───────┘
         │             │                   │
         └─────────────┼───────────────────┘
                       ▼
              AgentState (updated messages)
                       │
                       ▼
            ┌─────────────────────┐
            │    generateText()    │
            │    maxSteps: 1       │
            │                      │
            │  model ◄─ wrapLM()   │
            │    ├─ retry mw       │
            │    ├─ cache mw       │
            │    └─ logging mw     │
            │                      │
            │  → LLM response      │
            │  → tool calls []     │
            │  → usage {}          │
            └──────────┬──────────┘
                       │
              ┌────────┴────────┐
              │                 │
         tool calls?       no tool calls
              │                 │
              ▼                 ▼
    ┌──────────────────┐   exit: 'completed'
    │ Permission check │
    │ per tool call    │
    └───┬──────┬───────┘
        │      │
     allowed  denied
        │      │
        ▼      ▼
    ┌────────┐ denial message
    │Parallel│ appended to
    │Executor│ state.messages
    │        │ (LLM sees it
    │ safe → │  next step)
    │ parallel│
    │        │
    │unsafe →│
    │ serial │
    │        │
    │bash err│
    │→sibling│
    │ abort  │
    └───┬────┘
        │
        ▼
   tool results appended
   to state.messages
        │
        ▼
   AgentState (updated)
        │
        ▼
   stop conditions check
   (maxSteps, budget, abort, context_overflow)
        │
   ┌────┴────┐
   │         │
continue   exit with named reason
   │
   └──► next iteration
```

### Subagent Data Flow

```
Main agent loop
  │
  │  tool call: research({ task: "..." })
  │
  ▼
┌─────────────────────────────────────────┐
│  generateText({                          │
│    ...researchConfig,                    │
│    prompt: task,                          │
│    maxSteps: 20,     ← Vercel owns loop  │
│  })                                      │
│                                          │
│  [isolated context window]               │
│  [own tools, own system prompt]          │
│  [burns through its own token budget]    │
│                                          │
│  Returns: { text: "summary..." }         │
└─────────────────┬───────────────────────┘
                  │
                  ▼
  tool result: "summary..."
  (main agent only sees this —
   not the 100K tokens of exploration)
  │
  ▼
  next iteration of main loop
```

### State Flow Across Loop Iterations

```
Step 0:
  messages: [user("do X")]
  usage: { prompt: 0, completion: 0 }
  stepCount: 0

Step 1:
  messages: [user("do X"), assistant("I'll search..."), tool(glob_result)]
  usage: { prompt: 1200, completion: 350 }
  stepCount: 1

Step 2:
  messages: [user("do X"), assistant("I'll search..."), tool(glob_result),
             assistant("Found files, reading..."), tool(read_result)]
  usage: { prompt: 3400, completion: 800 }
  stepCount: 2

Step 3 (compaction triggered):
  messages: [user("[Summary] User asked to do X, found files A,B,C..."),
             assistant("Understood. Continuing."),
             assistant("Now I'll edit..."), tool(edit_result)]
  usage: { prompt: 5100, completion: 1200 }
  stepCount: 3

...

Final:
  messages: [...]
  usage: { prompt: 12000, completion: 3500 }
  stepCount: 8
  exitReason: 'completed'
```

---

## Key Interfaces

```typescript
// The main loop input
interface HarnessConfig {
  model: LanguageModel                      // wrapLanguageModel(anthropic(...), [retry])
  tools: ToolSet                            // createTools(backend)
  system?: string                           // system prompt
  middleware?: AgentMiddleware[]             // [compaction, parity, memory, permissions]
  maxSteps?: number                         // default 100
  maxTokenBudget?: number                   // total prompt+completion budget
  abortSignal?: AbortSignal                 // cancellation
  contextManager?: ContextManager           // compaction (phase 3)
  permissionRules?: PermissionRule[]        // permissions (phase 5)
  backend?: Backend                         // storage abstraction (phase 6)
  onStep?: (state: AgentState) => void      // observability hook
}

// The main loop output (yielded each step)
interface AgentState {
  messages: CoreMessage[]
  steps: StepRecord[]
  usage: { promptTokens: number; completionTokens: number }
  stepCount: number
  exitReason?: ExitReason
}

// Agent-level middleware (runs between steps)
interface AgentMiddleware {
  name: string
  beforeRun?: (state: AgentState) => Promise<AgentState>
  beforeStep?: (state: AgentState) => Promise<AgentState>
  afterStep?: (state: AgentState) => Promise<AgentState>
  afterRun?: (state: AgentState) => Promise<AgentState>
}

// Storage abstraction (injected into tools)
interface Backend {
  read(path: string): Promise<string>
  write(path: string, content: string): Promise<void>
  edit(path: string, old: string, replacement: string): Promise<void>
  ls(path: string): Promise<string[]>
  exists(path: string): Promise<boolean>
}

// Subagent = a config object
interface SubagentConfig {
  model: LanguageModel
  system: string
  tools: ToolSet
  maxSteps?: number
}
```

---

## What Runs Where

| Layer | Who Runs It | What It Does |
|---|---|---|
| `runAgent()` | You | Outer loop, middleware orchestration, stop conditions |
| Agent middleware | You (between steps) | Compaction, parity, memory, permissions |
| `generateText()` | Vercel AI SDK | LLM API call, schema validation, tool auto-execution |
| Model middleware | Vercel (wrapping model) | Retry, caching, logging |
| `ParallelToolExecutor` | You (when phase 4) | Concurrent tool execution, sibling abort |
| `Backend` | You (injected into tools) | File operations routed to memory or filesystem |
| Subagent | Vercel (via `generateText`) | Isolated multi-step execution, returns summary |
| Provider SDK | Vercel (under the hood) | HTTP calls to Anthropic/OpenAI/Google |

---

## See Also

- [Best of All Worlds](07_harness-best-of-all-worlds.md) — Design principles and component overview
- [Build Guide](10_harness-build-guide.md) — Phase-by-phase implementation with runnable code
- [Patterns to Steal](09_harness-patterns-to-steal.md) — 8 patterns with complete TypeScript code
- [Decisions](06_harness-decisions.md) — Why build your own and what to use from where
