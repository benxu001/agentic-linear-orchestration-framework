# RETRIEVAL.md - {PROJECT_NAME} (load policy)

What to load and when. Keep context tight; avoid pulling large or stale
files into context without a task-specific reason.

## Ring 1 - project canon (load if present)

- `AGENTS.md` - cross-agent project rules for Claude Code, Codex, and
  other coding agents.
- `CLAUDE.md` - Claude Code wrapper that imports `AGENTS.md` and this file.
- `README.md` - fallback when no project canon files exist; don't auto-load
  alongside.
- `.claude/orchestration/policy.md` - durable orchestration policy: session
  start runbook, auto-merge gate, spawn recipe, tier model, hard rules.
  Load when this session is orchestrating subagents (picking the next
  batch, deciding whether to auto-merge a PR).

## Plan docs (Ring 2, load on demand)

If your project has numbered plan or design docs (`00_OVERVIEW.md`,
`01_DATA_MODEL.md`, etc.), open the specific doc whose topic matches the
task. Do not bulk-load them. See `memory/spec-docs-are-frozen.md` for
the durability caveat (these docs go stale; trust live code over the spec).

| Doing this | Read first |
|---|---|
| Building a screen, page, or component | Your features / UI spec doc, then the data model |
| Writing migrations, RLS, triggers, or DB-touching code | Your data model spec |
| Building or editing an API proxy route | Your API integrations spec |
| Creating / closing / sequencing tracker issues | Your epic / build-order spec |
| Picking the next thing to work on | Your build-order spec |

Replace the rows above with your project's actual spec docs as you write
them. Delete this table entirely if your project doesn't have numbered
plan docs - the memory triggers below cover everything load-on-demand.

## Ring 2 - memory file triggers

Project memory lives at your project's off-tree memory directory (Claude
Code keys it by main-project path; check `<claude-config-dir>/projects/
<project-slug>/memory/` for the exact location).

`MEMORY.md` in that directory is the one-line index of every memory file;
this table is the keyword router into it. Add a row here every time you
add a memory file.

| Topic / keywords | Read |
|---|---|
| Spec doc vs code conflict, "the doc says X but...", source of truth | `spec-docs-are-frozen.md` |
| Spawning a subagent, `subagent_type` not found error, custom `.claude/agents/*.md` not in Agent tool enum, how to orchestrate, worktree spawn | `subagent-spawn-pattern.md` |

(Add new rows as you accumulate project-specific gotchas. Each new memory
file gets a row here plus an entry in `MEMORY.md`.)

## Ring 2 - code locations to check on demand

Don't preemptively read; pull when the topic comes up. Examples to keep:

- `src/lib/<external-service>.ts` - external API clients.
- `src/app/api/` - API route proxies.
- `.env.example` - canonical list of required env vars.

(Replace with your project's actual layout.)

## Orchestration (subagent setup)

- `.claude/agents/linear-issue-implementer.md` - the general implementer
  subagent; reads a Linear issue, ships a PR, flips to In Review.
- `.claude/agents/pr-reviewer.md` - read-only PR reviewer; returns the
  3-bucket verdict.
- `.claude/orchestration/decisions.md` - append-only cross-subagent
  decision log; the orchestrator points subagents here when in-flight
  context matters.
- `.claude/orchestration/README.md` - explains what belongs in
  `decisions.md` vs. memory vs. canon.

These are not loaded automatically. The orchestrator reads them when
deciding how to compose subagent work. Subagents themselves get their
own definition loaded when spawned; they receive coordination context
only via the orchestrator's spawn prompt.

## Do NOT auto-load (project-specific)

- `.next/`, `node_modules/`, build artifacts - regenerate-able.
- Individual memory files - open via the Ring 2 triggers above, not as
  a bulk read.

Generics (`node_modules/`, `.git/`, etc.) are handled in any global agent
canon file you're using and don't need restating here.

## Budget reminder

- Ring 0: global agent canon (loaded by your global instruction file).
- Ring 1: 1-2 project canon files when they exist.
- Ring 2: open the specific file the topic points at, not the whole
  cluster. Two memories per topic is fine; five is bloat.
- Aim for <= 10 active docs in context at once.
