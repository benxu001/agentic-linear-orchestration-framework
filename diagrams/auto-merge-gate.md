# Auto-merge gate: decision flow

The orchestrator's binary classifier for "merge automatically vs. ask
the operator." Lives in
[`framework/.claude/orchestration/policy.md`](../framework/.claude/orchestration/policy.md)
section 3.

```mermaid
flowchart TD
    Start([Reviewer verdict returned]) --> Tier{Issue tier?}

    Tier -->|High - single file<br/>lib/route| Verdict
    Tier -->|Medium - multi-file<br/>API surface| Verdict
    Tier -->|Low - page route<br/>UX choice| Operator
    Tier -->|Polish - responsive,<br/>loading, empty states| Operator
    Tier -->|Blocked - external<br/>dependency| Wait

    Verdict{Reviewer verdict?}
    Verdict -->|ready-to-merge| MustFix
    Verdict -->|needs-revision| MechCheck
    Verdict -->|blocked| Operator

    MustFix{Must-fix items?}
    MustFix -->|0| GitStatus
    MustFix -->|1+| Operator

    MechCheck{1-2 mechanical items<br/>+ implementer cleaned up?}
    MechCheck -->|yes| InSession[orchestrator in-session fix<br/>/tmp worktree pattern]
    MechCheck -->|no| Respawn[re-spawn implementer<br/>with tightened brief]

    GitStatus{git status in<br/>main checkout clean?}
    GitStatus -->|yes| Auth
    GitStatus -->|no| Leak[reviewer leak detected -<br/>discard via git checkout HEAD --]

    Auth{First push/merge<br/>of session?}
    Auth -->|yes| AskOp[ask operator once<br/>for explicit authorization]
    Auth -->|no, same session| Merge
    AskOp -->|approved| Merge

    Leak --> Auth

    Merge[gh pr merge N --squash<br/>git pull --ff-only origin main]
    InSession --> Merge

    Merge --> Log[update model-escalation-log<br/>with outcome + merge sha]

    Operator[wait for operator review]
    Wait[skip - wait for blocker]
    Respawn -.->|new spawn| Start

    classDef autoStyle fill:#c6f6d5,stroke:#15803d
    classDef operatorStyle fill:#fed7d7,stroke:#c53030
    classDef intermediateStyle fill:#fef3c7,stroke:#b45309
    classDef logStyle fill:#e6fffa,stroke:#319795

    class Merge,Log autoStyle
    class Operator,Wait,AskOp operatorStyle
    class InSession,Leak,Respawn intermediateStyle
```

## How to read this

- **Auto-merge path (green)**: High/Medium tier + 0 must-fix +
  clean working tree -> ask once per session -> squash-merge. This is
  the path most issues take in steady state.
- **Operator-required (red)**: anywhere the tree branches into "wait
  for operator." Page routes, polish, anything with must-fix items,
  anything blocked.
- **Intermediate (yellow)**: in-session fix when feasible, leak
  discard when the reviewer mutated main, re-spawn when the must-fix
  items aren't mechanical.

The classifier-block-once-per-session friction is intentional. Per
[`framework/memory/subagent-spawn-pattern.md`](../framework/memory/subagent-spawn-pattern.md),
adding `gh pr merge` to the Bash allowlist as a workaround erodes a
useful "is this PR really ready?" pause. The 2-3 explicit-auth turns
per session is the right cost.

## The tier model (from policy.md section 5)

| Tier | Auto-merge OK? | Pattern |
|---|---|---|
| High | Yes | Single-file lib client, single API route, env-var guards, simple DX hardening |
| Medium | Yes if reviewer clean | Multi-route API surface, multi-component refactors, DX roll-ups touching 3+ files |
| Low | No - operator review required | Page routes - any UI page is a UX choice |
| Polish | No - operator only | Responsive passes, loading / empty / error states, SEO / metadata |
| Blocked | N/A | External integrations awaiting API keys, OAuth provider setups, DNS, deploy |

Apply this to live tracker data, not to a hardcoded list. The
orchestrator's session-start runbook (section 1 of policy.md)
re-classifies on every batch.
