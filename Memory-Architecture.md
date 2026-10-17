# Memory Architecture

code-conductor uses a two-tier memory system: shared project memory (committed to git) and local personal memory (never committed).

## Memory Files

```mermaid
flowchart LR
  dev["<b>Developer</b><br/><i>[Person]</i>"]
  team["<b>Team</b><br/><i>[Person]</i>"]

  subgraph machine["Your machine — never committed"]
    gp[("<b>~/.claude/memory/</b><br/>personal.md — cross-project preferences<br/>verbosity.md — MIN / INFO / VERBOSE")]
  end
  subgraph repo["Git repository — shared"]
    pm[("<b>&lt;project&gt;/.claude/memory/</b><br/>project.md — decisions, conventions,<br/>debt, workarounds")]
  end

  dev -- "Personal preferences" --> gp
  dev -- "/cc-checkpoint" --> pm
  team -- "git pull / review" --> pm

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef store fill:#438dd5,stroke:#2e6295,color:#fff
  class dev,team person
  class gp,pm store
  style machine fill:none,stroke:#8a8a8a,stroke-dasharray:5 5
  style repo fill:none,stroke:#1168bd,stroke-dasharray:5 5
```

## What goes where

| File | Scope | Content |
|------|-------|---------|
| `project.md` | Team (git) | Architecture decisions, conventions, technical debt, workarounds |
| `personal.md` (project) | Local | Developer preferences, personal shortcuts for this project |
| `personal.md` (global) | Local | Cross-project preferences |

## The Lookup Chain

The `memory-first` skill enforces this order before any file read:

```mermaid
flowchart LR
  q(["Question"]) --> m{"1 · project.md +<br/>personal.md"}
  m -- "answered" --> stop(["Stop"])
  m -- "not found" --> g{"2 · Grep / Glob"}
  g -- "answered" --> stop
  g -- "not found" --> r["3 · Targeted read<br/>offset + limit, max 150 lines"]
  r --> stop

  classDef step fill:#85bbf0,stroke:#5d82a8,color:#000
  class m,g,r step
```

This is the single biggest token saver: most questions about conventions, decisions, and architecture are answered by memory without reading any source file.

## `/cc-checkpoint`

Writes to both memory files. Run it:

- Before `/compact`
- After completing a feature
- After key architectural decisions

Every decision captured once is a conversation the team never has again.

## Local State Cache

On top of markdown memory, `/cc-implement` Step 6 records task state to SQLite:

| Property | Value |
|----------|-------|
| Location | `.conductor/cache.db` |
| Engine | `scripts/conductor-db.mjs` (wraps `node:sqlite`) |
| Requires | Node >= 22.5 (self-disables below) |
| Schema | v2 (ARCH-008): `task_state`, `sessions`, `snapshots`, `raw_history` |
| Gitignored | Yes (`.conductor/` is local-only) |

### Phase-Entry Resume

`/cc-spec`, `/cc-plan`, and `/cc-implement` open each phase by running `resume-read.mjs`:

1. Resolve current git commit hash
2. Look for a DB snapshot for that commit → use it if found
3. Fall back to `.claude/memory/session-snapshot.json`
4. Clean miss → start fresh
5. Corrupt handoff → halt with `SNAP_INVALID` (exit 4)

This means work survives branch switches, rollbacks, and multi-day gaps.

## Session State Files

| File | Purpose | Gitignored |
|------|---------|-----------|
| `session-snapshot.json` | SNAP JSON written by `/cc-compact` | No |
| `orchestrator-run.json` | Active orchestrate run state | Yes |
| `band-envelope.json` | Current role's SNAP envelope | Yes |
| `turn-count.txt` | Context turn counter | Yes |
| `context-threshold.txt` | Configurable turn threshold (default 25) | No |
| `bash-scan-allowlist.txt` | Guard 3 permanent exceptions | No |
