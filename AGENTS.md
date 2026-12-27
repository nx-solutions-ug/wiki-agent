# Repository Guidelines

## Project Overview

Wiki Agent is a standalone Ollama-only documentation agent. It inspects a repository's source code and generates a wiki under `.wiki/` in the project root. It uses the native `ollama` SDK (no LangChain), supports local Ollama or Ollama Cloud, and ships both an interactive TUI (Ink/React) and a headless `--print` mode for CI. Two commands: `--init` creates docs from scratch (and writes a GitHub Actions workflow), `--update` refreshes existing docs.

The agent runs a manual tool-calling loop against the Ollama chat API — there is no agent framework dependency. It reads `AGENTS.md` or `CLAUDE.md` from the project root and follows the conventions documented there (this file is that contract for this repo).

## Architecture & Data Flow

```
cli.tsx (entry, bin: ./dist/cli.js)
  ├── parseArgs → --init | --update, --print, --model, --help
  ├── resolveConfig (config.ts) → merges env vars > global > project > defaults
  ├── --print? → runHeadless → runAgent (stream:false, events→stdout)
  └── else    → inkRender(<App>) → CredentialsSetup | RunView
                                          └── runAgent (stream:true, events→UI)
```

**Agent loop** (`src/agent.ts`, `runAgent`):

1. Builds system prompt (`prompt.ts:createSystemPrompt`) — embeds repo instructions from `AGENTS.md`/`CLAUDE.md`.
2. Builds user message (`prompt.ts:createUserMessage`) — `init` or `update`, with a `git log --oneline -30` summary.
3. Sends messages to Ollama `client.chat()` with tool definitions (`tools.ts:createTools`).
4. Receives assistant content + tool calls. Normalizes tool-call args (handles both JSON strings and parsed objects — models vary).
5. Executes each tool via `tools.ts:executeTool`, appends results as `role: "tool"` messages with `tool_name` (Ollama uses `tool_name`, not `tool_call_id`).
6. Tracks `write_file`/`edit_file` calls into `changedFiles[]` for the update report.
7. Loops until no tool calls are returned or `maxIterations` (env `WIKI_RECURSION_LIMIT`, default `200`) is hit.
8. After loop: `synchronizeWikiIndexes` (`index-middleware.ts`) regenerates every `index.md` (with `last_updated` and `updated_by` frontmatter), writes `.last-update-report.md` and `.last-update-title.txt`.
9. On `init`: also writes `.github/workflows/update-wiki.yml` via `createWorkflowFile`.

**Index middleware** (`src/index-middleware.ts`): recursively walks `.wiki/`, parses YAML frontmatter from each `.md` (title/description), and renders one `index.md` per directory listing files and subdirectories. Excludes `index.md` and `_plan.md` from collection.

## Key Directories

```
src/
  cli.tsx                # CLI entry point — arg parsing, TUI vs headless dispatch
  agent.ts               # Manual tool-calling loop, workflow/report generation
  tools.ts               # File/discovery tools exposed to the model + path safety
  config.ts              # Global/project config resolution, Ollama client factory
  prompt.ts              # System prompt + user message construction
  index-middleware.ts    # index.md synchronization per wiki directory
  tui/
    App.tsx              # Root component — header, routes setup↔run
    CredentialsSetup.tsx # Wizard: mode (local/cloud) → API key → model
    RunView.tsx          # Agent event rendering, starts runAgent in useEffect
test/
  tools.test.ts          # Tool execution, path safety, self-invocation guard
  config.test.ts         # Config load/save, resolveConfig precedence
  prompt.test.ts         # System prompt content assertions
  index-middleware.test.ts # index.md generation from frontmatter
.github/workflows/        # Empty here — workflow is written into target repos by --init
```

## Development Commands

```bash
# Install deps
bun install

# Build (prebuild runs clean → rm -rf dist)
npm run build            # tsc -p tsconfig.json → dist/

# Test
npm test                 # vitest run
bun run test             # equivalent

# Pack a local tarball (for global install / testing)
bun pm pack              # produces wiki-agent-<version>.tgz

# Install globally from local tarball
cd ~/.bun/install/global && bun add /path/to/wiki-agent/wiki-agent-0.1.0.tgz

# Run locally against a target project
cd your-project && node /path/to/wiki-agent/dist/cli.js --init
# Or once installed globally:
wiki --init
wiki --update --print --model llama3.2
```

## Code Conventions & Common Patterns

**TypeScript**: strict mode, ES2022 target, `nodenext` module resolution. `noUnusedLocals`/`noUnusedParameters` are deliberately `false` (don't rely on them as lint). `rootDir: src`, `outDir: dist`. JSX is `react-jsx` (for the `.tsx` TUI).

**Naming**: files kebab-case (`index-middleware.ts`); functions camelCase (`runAgent`, `resolveConfig`); types/interfaces PascalCase (`AgentEvent`, `ResolvedConfig`); constants UPPER_SNAKE (`DEFAULT_MODEL`, `MAX_TOOL_RESULT_LENGTH`).

**Imports**: ES modules with `.js` extensions on relative imports (required by `nodenext`):

```typescript
import { runAgent } from './agent.js';
import { saveGlobalConfig, type GlobalConfig } from '../config.js';
```

Node built-ins use the `node:` prefix (`node:fs/promises`, `node:path`, `node:child_process`).

**Async**: all I/O is `async/await`. No raw `.then()` chains. Tool handlers return `Promise<string>`.

**Error handling**: tool execution catches errors and returns them as string `Error: <message>` results to the model — tools never throw to the agent loop. The agent loop catches `client.chat` failures and emits an `error`/`done` event. Path-safety violations throw inside handlers but are caught by `executeTool`'s try/catch and returned as error strings. Example pattern (`tools.ts:executeTool`):

```typescript
try {
  return await tool.handler(args, projectRoot);
} catch (error) {
  const message = error instanceof Error ? error.message : String(error);
  return `Error: ${message}`;
}
```

**Path safety** (two-tier, in `tools.ts`):

- `resolveWikiPath` — for writes. Resolves relative to project root and enforces the result stays under `.wiki/`. Throws on escape (`../`, absolute paths outside).
- `resolveProjectPath` — for reads. Enforces the result stays within the project root. Used by `read_file`, `ls`, `grep`, `glob`.

**Self-invocation guard**: the `execute` tool blocks commands matching `/\b(wiki\b|wiki-agent|dist\/cli\.js)/i` to prevent the agent recursively spawning itself.

**Result truncation**: all tool results are truncated to `MAX_TOOL_RESULT_LENGTH = 10_000` chars (`truncateResult`); file reads also cap at `MAX_READ_LENGTH = 50_000`.

**Config resolution precedence** (`config.ts:resolveConfig`), highest first:

1. Env vars: `WIKI_PROVIDER_MODE` (or legacy `WIKI_OLLAMA_MODE`), `WIKI_PROVIDER_API_KEY` (or legacy `WIKI_OLLAMA_API_KEY`), `WIKI_PROVIDER_BASE_URL` (or legacy `WIKI_OLLAMA_BASE_URL`), `WIKI_MODEL`, `WIKI_EMBEDDING_PROVIDER`, `WIKI_EMBEDDING_MODEL`, `WIKI_EMBEDDING_HOST`
2. CLI `--model` flag
3. Project config `.wiki/config.json` (`modelOverride`)
4. Global config `~/.wiki/config.json`
5. Built-in defaults (`mode: "local"`, `model: "glm-5.3-flash"`, local `http://localhost:11434`, cloud `https://ollama.com`, openai `https://api.openai.com/v1`)

Note: `resolveConfig` reads env vars and global config in the same pass — env wins over global for each field independently.

**Event model** (`agent.ts:AgentEvent`): a discriminated union the agent emits via the `onEvent` callback:

```typescript
type AgentEvent =
  | { type: 'assistant'; content: string }
  | { type: 'tool'; name: string; result: string }
  | { type: 'error'; message: string }
  | { type: 'done'; summary: string };
```

Headless mode (`cli.tsx:runHeadless`) prints these to stdout/stderr; the TUI (`RunView.tsx`) converts them to `DisplayEvent` and renders.

**TUI pattern** (Ink/React): components use `React.createElement` (not JSX) throughout. The agent run is kicked off inside `RunView`'s `useEffect` with `stream: true`; events accumulate in a `useRef` + `useState` pair. `App` watches for `q`/Ctrl-C via `useInput` and calls `useApp().exit()`.

## Important Files

| File                           | Role                                                                                                                                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/cli.tsx`                  | CLI entry (`bin: ./dist/cli.js`). `parseArgs`, `runHeadless`, `main`. Top-level error boundary.                                                                                         |
| `src/agent.ts`                 | `runAgent(client, RunOptions)` — the core loop. `AgentEvent`, `RunOptions`, `createWorkflowFile`, `generateUpdateReport`.                                                               |
| `src/tools.ts`                 | `createTools(projectRoot): Tool[]` — all 7 model tools. `executeTool(name, args, projectRoot)` — dispatcher. `Tool` interface (`{ definition, handler }`).                              |
| `src/config.ts`                | `resolveConfig`, `createOllamaClient`, `loadGlobalConfig`/`saveGlobalConfig`, `loadProjectConfig`/`saveProjectConfig`. `GlobalConfig`, `ProjectConfig`, `ResolvedConfig`, `OllamaMode`. |
| `src/prompt.ts`                | `createSystemPrompt(projectRoot)` — reads `AGENTS.md`/`CLAUDE.md` (first match wins), embeds them. `createUserMessage`, `getHelpText`, `WikiCommand` type.                              |
| `src/index-middleware.ts`      | `synchronizeWikiIndexes(wikiRoot)` — regenerates per-directory `index.md` from frontmatter.                                                                                             |
| `src/tui/App.tsx`              | Root Ink component; routes to `CredentialsSetup` when cloud mode lacks an API key.                                                                                                      |
| `src/tui/RunView.tsx`          | Starts `runAgent` in `useEffect`, renders event stream.                                                                                                                                 |
| `src/tui/CredentialsSetup.tsx` | Multi-step wizard (`mode-select → api-key → model → saving`).                                                                                                                           |
| `package.json`                 | `bin`, scripts, deps, `engines.node >=22`.                                                                                                                                              |
| `tsconfig.json`                | strict, ES2022, nodenext, jsx `react-jsx`.                                                                                                                                              |

## Known Source Inconsistencies

None currently known.

## Runtime/Tooling Preferences

- **Runtime**: Node.js **>=22** is the execution runtime (CI runs `node dist/cli.js`). Bun is the package manager and packer (`bun.lock`, `bun pm pack`). Both are first-class: Node runs the compiled CLI; Bun manages deps and packs the tarball.
- **Package manager**: Bun (`bun install`, `bun.lock`). Do not introduce a `package-lock.json` or `yarn.lock`.
- **Build**: `tsc -p tsconfig.json` only — no bundler, no swc. Output is plain CommonJS-compatible ESM in `dist/`.
- **Test runner**: Vitest 4 (`vitest run`). No coverage config; use `--coverage` ad hoc if needed.
- **Renovate**: `config:recommended`, no custom rules.

## Testing & QA

**Framework**: Vitest 4. Tests in `test/` import source directly from `../src/<file>.ts` (not the built `dist/`).

**Structure**: `describe`/`test` blocks, descriptive names reflecting behavior (`write_file rejects paths outside .wiki/`). Assertions use `expect().toBe()`, `.toContain()`, `.toBeTruthy()`.

**Fixtures**: every test file uses a `tempDir()` helper (`mkdtemp` under `os.tmpdir()`) with `beforeEach`/`afterEach` cleanup:

```typescript
function tempDir(): Promise<string> {
  return mkdtemp(path.join(os.tmpdir(), 'wiki-tools-test-'));
}
beforeEach(async () => {
  projectRoot = await tempDir();
});
afterEach(async () => {
  await rm(projectRoot, { recursive: true, force: true });
});
```

`config.test.ts` additionally stubs `process.env.HOME` to isolate the global config file (`~/.wiki/config.json`), restoring it in `afterEach`.

**What's tested**: tools (path safety, read/write/edit, self-invocation guard), config (load/save/resolve precedence), prompt (content assertions for role, frontmatter, loop-prevention section), index-middleware (frontmatter→index rendering). No integration tests touch the Ollama SDK — it is not mocked in the suite; tests cover the deterministic filesystem/config/prompt logic.

**Running**:

```bash
npm test                 # full suite
npx vitest run test/tools.test.ts   # single file
```

**Adding tests for a new feature**: follow the `tempDir` + `beforeEach`/`afterEach` pattern. Import the function directly from `src/`. Keep tests deterministic and filesystem-isolated — no network calls, no real Ollama client.

## Structural code search (ast-grep)

Use `ast-grep` — not `grep`/`rg` — for anything **structural**: finding call
sites, function/class/JSX shapes, or code matching a pattern rather than a
string. Use it for **every multi-file rewrite**. Text search also hits
comments, strings and unrelated identifiers; ast-grep matches AST nodes.

Fall back to `rg` only for literal text, non-code files (Markdown, JSON, lock
files), or languages ast-grep cannot parse.

```bash
# Search — single-node patterns. Always single-quote: "$A" is shell-expanded.
ast-grep run -p 'console.log($ARG)' -l ts src/
ast-grep run -p 'useEffect($CB, $DEPS)' -l tsx --json src/ | jq -r '.[].file'

# Search — relational / composite queries
ast-grep scan --inline-rules 'id: await-in-loop
language: TypeScript
rule:
  kind: for_in_statement
  has:
    pattern: await $E
    stopBy: end' src/

# Rewrite — prints a diff by default; -i reviews each edit, -U applies all
ast-grep run -p 'var $N = $V' -r 'let $N = $V' -l ts -i src/
```

Non-obvious rules, in the order they bite:

- Invoke it as `ast-grep`, never the `sg` alias — `sg` collides with
  shadow-utils' setgid tool on Linux.
- **Single-quote patterns.** `"$PROP && $PROP()"` reaches ast-grep as `" && ()"`
  after shell expansion.
- In relational rules (`has`, `inside`, `precedes`, `follows`) set
  `stopBy: end`, or the search stops at the first non-matching node.
- **Write inline rules in block YAML, not flow maps.** `has: { pattern: f() { $$$B }, stopBy: end }`
  fails to parse — the pattern's `}` closes the flow mapping. Indented keys
  always work.
- **Zero matches ≠ code absent.** Patterns match whole AST nodes, so
  `-p 'log($MSG)'` does _not_ match `console.log("hello")`. Before concluding
  something isn't there, inspect the parse: `--debug-query=pattern` shows how
  ast-grep read your pattern, `--debug-query=ast` shows the named nodes.
- `--inline-rules` works in any directory; bare `ast-grep scan` (project rule
  dirs) requires an `sgconfig.yml` at the repo root.
- Not on `PATH` — CI runners included: `bun add -g @ast-grep/cli`.

Full reference: <https://ast-grep.github.io/llms-full.txt>

When a query needs a real YAML rule rather than a one-line pattern, invoke the
`ast-grep:ast-grep` skill (rule syntax, relational/composite rules, debugging
checklist); `ast-grep:outline` gives a file's structure. Both ship with the
`ast-grep` plugin; when it isn't installed (CI runners), fall back to the
reference linked above rather than reconstructing rule syntax from memory.

## Claude Code CI automation

The `.github/workflows/claude-*.yml` workflows run Claude Code through
`anthropics/claude-code-action@v1` and invoke the project commands in
`.claude/commands/` as slash commands, e.g. `/review-pr 42`. `$ARGUMENTS` is
expanded by Claude Code itself.

Tool permissions for those runs are declared centrally per job via
`claude_args: --allowedTools ...` in the workflow — deliberately not in command
frontmatter, so there is one place to look.

Triage never starts a fix. `claude-fix-issue` starts when a repository owner
(admin or maintain rights) sets the `accepted` label or starts it by hand; its
`approval` job checks that account through the API and saves the issue text as
approved, and the fix works on that copy only. Triage has no shell and no
GitHub login: Claude returns a classification, and the job's steps apply it.

`gh label create` exits 422 when the label already exists. Always pass
`--force`: it upserts the label, updating colour and description in place,
and unlike `|| true` it still surfaces a real failure such as a bad token,
a rate limit, or the wrong repository.
