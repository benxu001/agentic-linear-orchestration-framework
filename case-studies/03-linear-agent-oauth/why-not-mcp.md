# Why writes go via the agent token, not the MCP

## The attribution problem

The official Linear MCP at `mcp.linear.app/sse` authenticates as the
human operator. Writes through the MCP (`save_issue`, `save_comment`,
status changes, label edits, assignment) show up authored by you, the
operator. This collapses the attribution: now you can't tell whether
a status flip was the agent or you, whether a comment was machine-
generated or hand-written, whether a follow-up issue came from the
implementer or your own scoping work.

For a solo operator who doesn't care about attribution, this is fine.
For anyone who:

- Wants to grep their Linear activity for "what did the agent do this
  week,"
- Wants the project history to be honest about how the work happened,
- Wants to share the work publicly without obscuring the agent's role,
- Or might add a second operator / contributor later,

the attribution matters. The dedicated agent OAuth user fixes it.

## When the MCP IS the right surface (reads)

For reads, the MCP is great. Reads don't carry author attribution -
nobody cares "who read the issue." The MCP saves you from writing the
GraphQL queries by hand.

So:

- **Reads** (`get_issue`, `list_issues`, `list_projects`, etc.): MCP.
- **Writes** (status flips, comments, status changes, label edits,
  assignment): direct curl with `$LINEAR_AGENT_ACCESS_TOKEN`.

This is exactly what the framework's implementer role spec says.

## When this becomes obsolete

If/when Linear's MCP gains a static-bearer-token mode (you'd
authenticate the MCP with the agent's token instead of the operator's
OAuth), the attribution problem disappears and the MCP can be used
for both reads and writes. The framework's implementer would then
swap step 5 + 10 to use MCP `save_issue` / `save_comment` instead of
the curl pattern. The orchestrator would update the agent role spec
in the same PR.

Until then, the dual-path pattern (MCP for reads, curl for writes)
is the correct trade.

## What this case study taught about LLM-agent attribution generally

The dedicated agent user pattern generalizes beyond Linear. Any
external system that lets agents act on the operator's behalf
(GitHub, Slack, Jira, Notion, ...) faces the same attribution
question. The decision tree is the same:

1. Does the system support a dedicated bot/agent identity? Use it.
2. Does the system only support delegated OAuth? Accept the
   attribution collapse OR file a feature request asking for a static
   bearer-token mode.
3. Does the system support both, but only the delegated path through
   your chosen integration layer (MCP, official client, etc.)? Bypass
   the integration layer for writes; use it for reads.

The cost of running this pattern is roughly one OAuth dance per
service + a refresh-on-401 stub per service. The cost of NOT running
it is permanent attribution noise in your activity history.

For a portfolio project: showing this pattern in a public framework
is itself a signal. It demonstrates you noticed the attribution
problem, picked a solution proportionate to the cost, and wrote down
why - which is the exact pattern thoughtful infrastructure work looks
like.
