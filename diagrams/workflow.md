# Workflow: orchestrator -> implementer -> reviewer -> merge

The end-to-end cycle the orchestrator drives for each batch of issues.
2-4 implementers run in parallel (file-disjoint); a reviewer spawns
once per PR as the implementer returns.

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant Orch as Orchestrator
    participant Tracker as Linear
    participant Impl as Implementer<br/>(worktree subagent)
    participant Rev as Reviewer<br/>(subagent)
    participant GH as GitHub

    Op->>Orch: "work the backlog"
    Orch->>Tracker: list_issues(state=Backlog)
    Tracker-->>Orch: candidate issues
    Note over Orch: Classify by tier model<br/>Pick 2-4 file-disjoint<br/>(see auto-merge-gate.md)

    par For each issue in the batch (parallel)
        Orch->>Impl: spawn(issue, subagent_type="claude",<br/>model=sonnet, isolation=worktree)
        Impl->>Impl: Pre-flight: verify cwd is worktree,<br/>load .env.local from main checkout
        Impl->>Tracker: flip to In Progress (curl + agent token)
        Note over Impl: Read issue, branch, implement,<br/>verify (lint + tsc + dev server),<br/>commit (stage by file)
        Impl->>GH: git push -u origin <branch>
        Impl->>GH: gh pr create
        Impl->>Tracker: flip to In Review + comment with PR URL
        Impl-->>Orch: verdict block<br/>(ready-for-review | needs-followup | aborted)
    end

    Orch->>Rev: spawn(PR, role=reviewer, no worktree)
    Rev->>GH: gh pr view + gh pr diff
    Rev->>Tracker: get_issue (read-only via MCP)
    Note over Rev: Check each AC against diff,<br/>apply PR Review Standard
    Rev-->>Orch: 3-bucket verdict<br/>(ready-to-merge | needs-revision | blocked)

    alt auto-merge gate satisfied
        Orch->>GH: gh pr merge <N> --squash
        Note over Orch: First push/merge per session<br/>is classifier-blocked<br/>(see subagent-spawn-pattern)
        Op->>Orch: explicit authorization
        Orch->>GH: gh pr merge succeeds
    else 1-2 mechanical must-fix items
        Note over Orch: in-session fix:<br/>/tmp worktree + symlink node_modules<br/>(see case-studies/02)
        Orch->>GH: push fix + squash-merge
    else operator review required
        Orch->>Op: surface verdict for review
    end

    Orch->>Orch: update model-escalation-log<br/>with outcome + merge sha
    Orch->>Op: report PR URLs + summary
```

## How to read this

- **Pre-flight (Impl steps 2-3)**: the worktree cwd sentinel and
  `.env.local` load. Both came from real session-4 incidents - see
  [`framework/memory/subagent-spawn-pattern.md`](../framework/memory/subagent-spawn-pattern.md)
  for the forensics.
- **Curl, not MCP, for Linear writes**: the implementer's Tracker
  interactions go via `LINEAR_AGENT_ACCESS_TOKEN` curl, not the
  Linear MCP. See
  [`case-studies/03-linear-agent-oauth/why-not-mcp.md`](../case-studies/03-linear-agent-oauth/why-not-mcp.md)
  for why.
- **First push/merge classifier block**: Claude Code's auto-mode
  classifier blocks the first `gh pr merge` and `git push origin
  <branch>` per session. The operator authorizes once; subsequent
  PRs in the same session need their own ask (per-PR scope).
- **The "1-2 mechanical must-fix items" branch**: the
  orchestrator-in-session-fix pattern. Faster than re-spawning the
  implementer for trivial mechanical fixes. See
  [`case-studies/02-orchestrator-in-session-fix/`](../case-studies/02-orchestrator-in-session-fix/).
