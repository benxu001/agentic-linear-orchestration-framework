# Case studies

These case studies are anonymized extracts from
[DropLog](https://github.com/benxu001/droplog) - a personal EDM-set-logging
app built with Claude Code as a daily collaborator between 2026-05-18 and
2026-05-20. DropLog is the framework's test bed: every hard rule in
`framework/` exists because something went wrong in DropLog first, every
auto-merge condition has been pulled in real merges there, and the
model-escalation log was originally a real log of real runs.

DropLog is named explicitly here, once. Throughout the rest of the case
studies, real tracker issue IDs (`DROPLOG-N`) have been replaced with
generic placeholders (`OPS-N`), real commit SHAs are kept (they're public
on GitHub anyway), and any workspace-specific UUIDs / OAuth tokens / env
var values are redacted to `{...}`.

## What's in here

| Case study | What it shows |
|---|---|
| [01-model-escalation-tracking/](01-model-escalation-tracking/) | How to track per-run subagent outcomes so model defaults are evidence-driven, not vibes. Schema, sample anonymized entries, what the data taught us. |
| [02-orchestrator-in-session-fix/](02-orchestrator-in-session-fix/) | The decision rubric for "re-spawn the implementer vs. fix it yourself in a /tmp worktree." Precedent from four real incidents. |
| [03-linear-agent-oauth/](03-linear-agent-oauth/) | Why writes to Linear go via a dedicated agent OAuth user (not the MCP), how the refresh-on-401 policy works, and the curl/Python templates. |
| [04-stack-gotchas/](04-stack-gotchas/) | Runtime failure modes that passed `tsc` + code review but bit at runtime. These are stack-specific (Supabase, Next.js 16) but illustrative of the "memory as gotcha library" pattern even if your stack differs. |

## How to read these

The case studies are paired with the framework files - each one shows
*why* a rule in `framework/.claude/agents/*.md` or `framework/.claude/orchestration/policy.md`
is shaped the way it is. If a rule in the framework feels arbitrary, the
case study has the original incident that motivated it.

The point of the case studies isn't to suggest you'd hit these exact
gotchas. It's to show the framework was forged against real friction, not
designed in the abstract.
