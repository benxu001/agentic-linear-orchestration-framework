# AGENTS.md - {PROJECT_NAME}

Cross-agent project rules for Claude Code, Codex, and other coding agents.
Project-specific memory and retrieval triggers live in `RETRIEVAL.md`; read it
before substantive project work.

## Shared Project Memory

Project memories live in your off-tree memory directory (Claude Code keys
this by main-project path). Use `RETRIEVAL.md` to choose the relevant
memory files for this project.

## Default Workflow

Before editing:
- Read the tracker issue, linked spec, and relevant existing files.
- Identify the acceptance criteria and non-goals.
- Check current implementation patterns before adding new ones.
- Inspect current git status so unrelated work is not disturbed.

While editing:
- Implement only the stated acceptance criteria.
- Do not change unrelated files.
- Do not refactor opportunistically.
- Preserve existing behavior unless the issue explicitly changes it.
- Follow existing code style, architecture, naming, and UI conventions.
- Add or update tests when the change affects logic, data flow, permissions,
  integrations, or user-visible behavior.

Before opening a PR:
- Run the relevant checks for the files touched.
- Review the diff for unrelated changes.
- Confirm the PR description follows your repo's PR template.

## PR Standard

Every PR should explain:
- What changed
- Why
- Tracker issue
- Acceptance criteria checked
- Screenshots, Loom, or preview URL when relevant
- Risk
- How to test
- What was intentionally not done
- Agent involvement
- Follow-up issues created

## PR Review Standard

Review against the linked tracker issue only. Look for acceptance criteria
gaps, bugs, broken data flow, unnecessary scope expansion, security issues,
bad abstractions, missing loading/error states, and code that will be hard
for future agents to modify.

Do not suggest unrelated improvements unless they are severe.

Return review feedback in three groups:
1. Must fix before merge
2. Should fix soon
3. Safe to merge

Use the narrowest useful verification command for the task. If a broad
check is already known to have unrelated failures, say that plainly in the
PR and include the more targeted checks that passed.

## Stack notes for agents

Replace this section with version-specific gotchas for your stack. The
originating project used Next.js 16 + React 19 + Tailwind v4 + Supabase, so
its agents needed to know about async `cookies()`/`headers()`/`params`,
Tailwind v4's CSS-first `@theme` config, and the App-Router-only layout.
The kinds of things that belong here:

- API surface changes between major versions of your framework.
- Conventions that differ from older documentation / pretraining defaults.
- "When in doubt, read `node_modules/<framework>/dist/docs/` for the exact
  installed version" pointers.

## Database migrations

If your project uses a managed database (Supabase, PlanetScale, Neon, etc.),
agents writing migrations should:

- Ship the migration FILE in the PR (commit it normally).
- NOT apply the migration to the live project. Only the operator applies
  migrations.
- Add an entry to a `PENDING_MIGRATIONS.md` (or equivalent) so the operator
  knows what needs applying after merge, and what behavior is broken until
  they do.

Before writing code that depends on a recent schema change, check the
pending-migrations list - if the relevant migration is still pending, the
live DB doesn't have it yet and your code will fail at runtime even though
tsc passes.

## Tracker Workflow (Linear)

Linear is the source of truth for what work exists and its status. Update
issue status as you work; do not batch.

### Status transitions
- `Backlog` -> `Todo`: when the issue is unblocked and next up
- `Todo` -> `In Progress`: when you start working on it
- `In Progress` -> `In Review`: when the PR is open and ready for review
- `In Review` -> `Done`: only the operator moves this; agents do not
  self-close

If an issue is blocked by one assigned to the human operator, leave it in
`Backlog`/`Todo` and add a comment naming the blocker. The Linear assignee
is the source of truth for who owns the work.

### Branch naming

Use Linear's auto-generated branch name from the issue panel (the
`gitBranchName` field). One branch per issue, one PR per branch.

### Commit messages

Start each commit subject with the tracker ID:

`{ISSUE_PREFIX}-12: scaffold project with App Router`

Linear auto-links any commit, branch, or PR title containing a
`{ISSUE_PREFIX}-NNN` identifier to the issue.

### PR title and body

- PR title: `{ISSUE_PREFIX}-12: <issue title>` or similar
- PR body: include `Closes {ISSUE_PREFIX}-12` so the issue auto-closes on
  merge
- Otherwise follow the PR Standard above

### Out-of-scope work found mid-issue

If you discover real out-of-scope work while implementing an issue, create
a new tracker issue with the right assignee (agent or human operator) and
the right `epic:*` label instead of expanding scope. Reference the
spawning issue in the new one's description.

## Hard rules

- Never `git push --force` without an explicit ask.
- Never push to `main` directly. Always go through a PR.
- Never use `--no-verify` to skip hooks. Investigate the failure.
- Never `git add -A` or `git add .`. Stage by file.
- Never apply DB migrations to the live project without explicit "apply now"
  instruction.
- Never close a tracker issue yourself - merge does it via the `Closes
  {ISSUE_PREFIX}-N` line; if a merge doesn't auto-close, leave it for the
  operator.
- Never spawn subagents from a subagent. If composition is needed, return
  early.
- Plain ASCII punctuation in canon + memory files. No em dashes.
