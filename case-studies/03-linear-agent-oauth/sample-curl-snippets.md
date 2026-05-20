# Sample curl / Python snippets

Three patterns the framework's implementer role actually calls. UUIDs
are redacted to `{...}` placeholders - substitute your workspace's
real IDs from the `workflowStates` GraphQL query (see [`setup.md`](setup.md)).

All snippets assume `LINEAR_AGENT_ACCESS_TOKEN` is in the environment.
On 401, refresh per the policy in `setup.md` and retry.

## Flip an issue status

```bash
curl -s -X POST https://api.linear.app/graphql \
  -H "Authorization: Bearer $LINEAR_AGENT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"mutation { issueUpdate(id: \"{ISSUE_PREFIX}-N\", input: { stateId: \"{IN_PROGRESS_STATE_UUID}\" }) { success issue { identifier state { name } } } }"}'
```

The implementer's step 5 (flip to In Progress) and step 10 (flip to
In Review) both follow this shape with different `stateId` values.

## Post a multiline comment

Inline JSON breaks on literal newlines (GraphQL syntax error:
"Unterminated string"). Use Python to escape safely:

```bash
python3 -c "
import json, urllib.request, os
body = '''line one
line two with backticks and an URL: https://example.com'''
query = 'mutation(\$body: String!) { commentCreate(input: { issueId: \"{ISSUE_PREFIX}-N\", body: \$body }) { success comment { id } } }'
payload = json.dumps({'query': query, 'variables': {'body': body}}).encode()
req = urllib.request.Request(
  'https://api.linear.app/graphql',
  data=payload,
  headers={'Authorization': 'Bearer ' + os.environ['LINEAR_AGENT_ACCESS_TOKEN'], 'Content-Type': 'application/json'}
)
print(urllib.request.urlopen(req).read().decode())
"
```

The framework's implementer uses this at step 10 to post the PR URL
as a comment on the linked issue. Don't try to use the inline-JSON
form for comments with newlines - it WILL fail at parse.

## Create a new issue (for out-of-scope follow-ups)

When an implementer discovers genuinely out-of-scope work, the
`AGENTS.md` "Out-of-scope work found mid-issue" pattern says: file a
new tracker issue, don't expand scope. The Python form:

```bash
python3 -c "
import json, urllib.request, os
description = '''**Why:** ...

## Acceptance criteria

* ...'''
query = '''mutation(\$input: IssueCreateInput!) {
  issueCreate(input: \$input) {
    success
    issue { identifier url }
  }
}'''
variables = {
  'input': {
    'teamId': '{TEAM_UUID}',
    'projectId': '{PROJECT_UUID}',
    'title': '<title>',
    'description': description,
    'labelIds': ['{EPIC_LABEL_UUID}'],
    'assigneeId': '{AGENT_USER_UUID or OPERATOR_USER_UUID}',
    'priority': 3,
  }
}
payload = json.dumps({'query': query, 'variables': variables}).encode()
req = urllib.request.Request(
  'https://api.linear.app/graphql',
  data=payload,
  headers={'Authorization': 'Bearer ' + os.environ['LINEAR_AGENT_ACCESS_TOKEN'], 'Content-Type': 'application/json'}
)
print(urllib.request.urlopen(req).read().decode())
"
```

Priority values: `0` None, `1` Urgent, `2` High, `3` Medium, `4` Low.

Look up an epic label ID by name:

```bash
curl -s -X POST https://api.linear.app/graphql \
  -H "Authorization: Bearer $LINEAR_AGENT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"query { issueLabels(filter: {name: {eq: \"epic:auth\"}}) { nodes { id name } } }"}'
```

Save the epic label IDs alongside your team/project/state IDs in
your project's `linear-agent-identity.md` memory file. They're stable
and worth caching.

## Assignment convention

When filing a follow-up, the assignee matters:

- Work the agent should pick up later: assign to the agent user.
- Work that needs operator judgment (design discussion, taste call,
  cross-cutting refactor): assign to the operator.

The framework's auto-merge gate uses the assignee as a hint - the
orchestrator's session-start runbook filters Backlog by agent-assigned
when picking the next batch.
