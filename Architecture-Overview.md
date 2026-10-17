# Architecture Overview

code-conductor is a set of Markdown prompts, Node.js scripts and hooks that sit on top of Claude Code. It operates at three layers, and higher layers build on lower ones.

The diagrams on this page follow the [C4 model](https://c4model.com): each level zooms into one box of the level above.

| Level | Question it answers |
|-------|---------------------|
| 1 · System Context | Who uses code-conductor, and what does it talk to? |
| 2 · Containers | What is installed where, and how do the parts talk? |
| 3 · Components | How does the guard hook decide allow / ask / deny? |
| Dynamic views | What happens, step by step, in a manual and in an orchestrated run? |

**Legend:** dark blue = person · blue = code-conductor · light blue = container · pale blue = component · grey = external system · cylinder = stored state.

## Level 1 — System Context

```mermaid
flowchart TB
  dev["<b>Developer</b><br/><i>[Person]</i><br/>Types /cc-* commands and<br/>approves every spec and plan"]
  team["<b>Team</b><br/><i>[Person]</i><br/>Shares conventions and<br/>decisions through git"]
  cc["<b>code-conductor</b><br/><i>[Software System]</i><br/>Spec-first workflow, guards,<br/>role agents and shared memory"]
  claude["<b>Claude Code CLI</b><br/><i>[External System]</i><br/>Runs the model, its tools<br/>and the configured hooks"]
  git["<b>Git repository</b><br/><i>[External System]</i><br/>Source code plus the<br/>committed .claude/ config"]

  dev -- "Prompts and approvals" --> claude
  claude -- "Loads commands, skills, agents;<br/>calls hooks on every tool use" --> cc
  cc -- "Reads and writes specs, plans,<br/>project.md and CLAUDE.md" --> git
  team -- "Pulls and reviews<br/>shared memory and config" --> git

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef external fill:#8a8a8a,stroke:#6b6b6b,color:#fff
  class dev,team person
  class cc system
  class claude,git external
```

code-conductor never calls the model itself. Claude Code loads its files as prompts and runs its hooks, so every rule is either an instruction the model reads or a check the hook enforces.

## Level 2 — Containers

```mermaid
flowchart TB
  dev["<b>Developer</b><br/><i>[Person]</i>"]
  claude["<b>Claude Code CLI</b><br/><i>[External System]</i>"]

  subgraph globalb["~/.claude/ — installed once per machine"]
    core["<b>Global core</b><br/><i>[Markdown]</i><br/>/cc-checkpoint, /cc-stack,<br/>/cc-lang, /cc-compact + 5 skills"]
    pmem[("<b>Personal memory</b><br/><i>[Markdown, local only]</i><br/>personal.md, verbosity.md")]
  end

  subgraph projb["&lt;project&gt;/.claude/ — committed, shared with the team"]
    cmds["<b>Slash commands</b><br/><i>[Markdown prompts]</i><br/>/cc-spec, /cc-plan,<br/>/cc-implement, /cc-orchestrate…"]
    agents["<b>Role agents</b><br/><i>[Markdown agent definitions]</i><br/>spec, plan, code, audit,<br/>qa, define-review"]
    hooks["<b>Hooks</b><br/><i>[Node.js + bash / PowerShell]</i><br/>pre-tool-use.mjs (Guards 1–7),<br/>context-guard, verbosity-remind"]
    scripts["<b>Scripts</b><br/><i>[Node.js]</i><br/>orchestrate, snap-build, snap-validate,<br/>detect-stack, conductor-db"]
    mem[("<b>Project memory</b><br/><i>[Markdown + JSON]</i><br/>project.md, orchestrator-run.json,<br/>band-envelope.json")]
  end

  local[("<b>Local state</b> .conductor/<br/><i>[SQLite + files, gitignored]</i><br/>cache.db, hand-backs,<br/>review rounds, tickets")]

  dev -- "Prompts and approvals" --> claude
  claude -- "Applies skills and<br/>personal preferences" --> core
  core --> pmem
  claude -- "Expands /cc-* prompt" --> cmds
  claude -- "Dispatches sub-agent" --> agents
  claude -- "PreToolUse, UserPromptSubmit,<br/>PostCompact [JSON on stdin]" --> hooks
  cmds -- "Runs via Bash [node]" --> scripts
  cmds -- "Reads conventions,<br/>records decisions" --> mem
  scripts -- "Writes run file<br/>and band envelope" --> mem
  scripts -- "Caches task state,<br/>stores hand-backs" --> local
  hooks -- "Reads envelope<br/>and run file" --> mem

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef external fill:#8a8a8a,stroke:#6b6b6b,color:#fff
  classDef container fill:#438dd5,stroke:#2e6295,color:#fff
  class dev person
  class claude external
  class core,pmem,cmds,agents,hooks,scripts,mem,local container
  style globalb fill:none,stroke:#1168bd,stroke-dasharray:5 5
  style projb fill:none,stroke:#1168bd,stroke-dasharray:5 5
```

| Container | Lives in | Shared? |
|-----------|----------|---------|
| Global core, personal memory | `~/.claude/` | No — one per machine |
| Commands, agents, hooks, scripts, project memory | `<project>/.claude/` | Yes — committed to git |
| Local state | `<project>/.conductor/` | No — gitignored; `cache.db` needs Node ≥ 22.5 |

## Level 3 — Components: the guard hook

`pre-tool-use.mjs` is one zero-dependency Node.js file. Claude Code sends it every `Read`, `Write`, `Edit`, `Bash`, `Agent` and `SendMessage` call. A dispatch table picks the guards for that tool, runs them in order, and **the first guard that returns a decision wins**. A tool with no guards registered is allowed.

```mermaid
flowchart LR
  claude["<b>Claude Code CLI</b><br/><i>[External System]</i>"]

  subgraph hookb["pre-tool-use.mjs — [Container: Node.js, zero dependencies]"]
    dispatch["<b>Dispatch table</b><br/><i>[Component]</i><br/>Routes on tool_name"]
    rd["<b>Read</b><br/>G4 node_modules/ block<br/>→ G1 large file without limit"]
    wr["<b>Write / Edit</b><br/>G5 band scope<br/>→ G6 orchestrator run<br/>→ G2 file already exists (Write only)"]
    sh["<b>Bash</b><br/>G7 role shell<br/>→ G3 mass-dump scanner"]
    ag["<b>Agent / SendMessage</b><br/>G6 no nested dispatch"]
    verdict["<b>Decision</b><br/><i>[Component]</i><br/>First guard to answer wins:<br/>allow / ask / deny"]
  end

  env[("band-envelope.json<br/><i>role, scope, read/write</i>")]
  run[("orchestrator-run.json<br/><i>live run, test command</i>")]
  allow[("bash-scan-allowlist.txt")]

  claude -- "Tool call [JSON on stdin]" --> dispatch
  dispatch --> rd & wr & sh & ag
  rd & wr & sh & ag --> verdict
  verdict -- "[JSON on stdout]" --> claude
  wr -- "G5 reads" --> env
  wr -- "G6 reads" --> run
  ag -- "G6 reads" --> run
  sh -- "G7 reads" --> run
  sh -- "G3 reads" --> allow

  classDef external fill:#8a8a8a,stroke:#6b6b6b,color:#fff
  classDef component fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef store fill:#438dd5,stroke:#2e6295,color:#fff
  class claude external
  class dispatch,rd,wr,sh,ag,verdict component
  class env,run,allow store
  style hookb fill:none,stroke:#438dd5,stroke-dasharray:5 5
```

See [Guards Reference](Guards-Reference) for every guard's message and exit behavior.

## Dynamic view — spec-first workflow

The manual flow. You approve each gate; the hook checks every tool call along the way.

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant CC as Claude Code
  participant Hook as pre-tool-use.mjs
  participant Mem as Project memory
  participant Plan as Spec / plan files
  participant Code as Source code
  participant Cache as .conductor/cache.db

  Dev->>CC: /cc-resume
  CC->>Mem: Load project.md, personal.md, stack, latest spec and plan
  Dev->>CC: /cc-spec + problem description
  CC->>Plan: Write spec
  CC-->>Dev: Spec ready for review
  Dev->>CC: Approve
  Dev->>CC: /cc-plan
  CC->>Plan: Write plan
  CC-->>Dev: Plan ready for review
  Dev->>CC: Approve
  Dev->>CC: /cc-implement
  loop Each plan task
    CC->>Code: Grep, then targeted read
    CC->>Plan: Flip [ ] to [>]
    CC->>Code: Edit the code
    CC->>CC: Step 4.5 — OWASP security scan
    CC->>Plan: Flip [>] to [X]
    CC->>Cache: Step 6 — record task state
  end
  Note over CC,Hook: Every Read, Write, Edit and Bash above first passes through Guards 1–7
```

## Dynamic view — orchestrated run

For well-defined backlog items, `/cc-orchestrate` drives the same flow through role agents. Roles talk to the orchestrator only through validated [SNAP](SNAP-Protocol) hand-backs.

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant Orch as Orchestrator
  participant Scr as orchestrate.mjs /<br/>snap-validate.mjs
  participant Def as spec / plan agents
  participant Rev as define-review
  participant Bld as code agent
  participant Ver as audit / qa agents

  Dev->>Orch: /cc-orchestrate FEAT-123
  Orch->>Scr: Start — resolve test command, write run file

  rect rgba(17,104,189,0.08)
    Note over Orch,Rev: Define band
    Orch->>Def: Dispatch spec role
    Def-->>Orch: SNAP_HANDBACK boundary_routed
    Orch->>Rev: Review against checklist (max 3 passes)
    Rev-->>Orch: Open rows, sent back to the role
    Orch->>Dev: Approve spec?
    Dev->>Orch: Approved
    Note over Orch,Rev: Same loop for the plan
  end

  rect rgba(17,104,189,0.08)
    Note over Orch,Bld: Build band
    loop Each plan task, one at a time
      Orch->>Bld: Dispatch with band envelope (task scope)
      Note right of Bld: G5 limits writes to the scope<br/>G7 allows only the test command
      Bld-->>Orch: SNAP_HANDBACK build_executed
      Orch->>Scr: Validate hand-back
    end
  end

  rect rgba(17,104,189,0.08)
    Note over Orch,Ver: Verify band
    Orch->>Ver: audit — static review against spec and plan
    Orch->>Ver: qa — re-run the test command (no writes)
    Ver-->>Orch: SNAP_HANDBACK verify_pass
  end

  Orch-->>Dev: Report — hand-backs and approval records
  Note over Dev: Release stays human
```

## Layer 1: Global Core (`~/.claude/`)

Installed once, applies to every project on your machine.

- **Spec-first workflow** — `/cc-checkpoint`, `/cc-stack`, `/cc-lang`, `/cc-compact`
- **Token-efficiency rules** — memory-first lookup chain, bounded reads
- **Safety checks** — file existence verification, no hardcoded secrets
- **Simplicity rules** — code-simplifier skill always active
- **Memory conventions** — `personal.md` for cross-project preferences

## Layer 2: Project Template (`.claude/`)

Lives in your repository, shared via git with the team.

- **Slash commands** — `/cc-spec`, `/cc-plan`, `/cc-implement`, `/cc-orchestrate`, etc.
- **Guards** — `pre-tool-use.mjs`, a single zero-dependency hook with 7 guards
- **Role agents** — `spec`, `plan`, `code`, `audit`, `qa`, `define-review`
- **Shared memory** — `project.md` for team decisions and conventions
- **Stack detection** — `detect-stack.mjs` auto-fills build/test/lint commands

## Layer 3: Dynamic Stack Discovery & Skills

`/cc-stack` detects your stack and writes commands into `CLAUDE.md`. Skills enforce cross-cutting behavior:

- `code-simplifier` — max 30-line functions, guard clauses, descriptive names
- `critical-review` — 4-phase adversarial protocol during implementation
- `verbosity` — MIN/INFO/VERBOSE, re-injected every turn
- `memory-first` — lookup chain: memory → grep → targeted read
- `agent-delegation` — sub-agents return 200-word summaries, not raw data

## File Layout

```
<project>/
├── .claude/
│   ├── agents/          # Role agent definitions (spec, plan, code, audit, qa)
│   ├── commands/        # /cc-* slash commands
│   ├── hooks/           # pre-tool-use.mjs (Guards 1–7), context-guard, verbosity
│   ├── memory/          # project.md, session state, turn counter
│   ├── scripts/         # detect-stack.mjs, orchestrate.mjs, snap-validate.mjs
│   ├── settings.json    # Hook matcher configuration
│   └── review-loop.settings.json  # Auto-mode exception for review loop
├── .conductor/          # Local-only (gitignored)
│   ├── cache.db         # SQLite task state cache (Node >= 22.5)
│   └── ticket/          # Ticket snapshots for bound issues
└── CLAUDE.md            # Managed block from /cc-stack + your own content
```
