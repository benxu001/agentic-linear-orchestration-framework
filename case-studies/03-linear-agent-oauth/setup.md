# Setup: dedicated Linear agent OAuth user

This is the one-time setup. After this, the framework's implementer
role can flip statuses + post comments under the agent identity.

## Step 1: create the Linear OAuth application

In your Linear workspace settings, create a new OAuth application
intended for "agent" use:

- Application type: OAuth (not Personal API key)
- Required scopes: `read write app:assignable app:mentionable`
- Callback URL: any URL you control (a local `http://localhost:3000/...`
  is fine if you'll only do the auth flow from your dev machine)

Linear's docs cover the OAuth specifics; the rest of this case study
assumes you have the four standard OAuth artifacts:

- `client_id`
- `client_secret`
- `access_token`
- `refresh_token`

## Step 2: trigger the install with `actor=app`

The non-obvious flag is `actor=app` in the authorization URL. This
tells Linear to install the OAuth app as a distinct workspace member
with its own user identity, rather than as a delegate of the human
performing the OAuth dance. Writes through this token will then be
attributed to "Claude Code" (or whatever you name the app), not to
your personal user.

Sample authorization URL (substitute your values):

```
https://linear.app/oauth/authorize
  ?client_id={CLIENT_ID}
  &redirect_uri={CALLBACK_URL}
  &response_type=code
  &scope=read,write,app:assignable,app:mentionable
  &actor=app
```

After completing the consent flow, exchange the code for the initial
`access_token` + `refresh_token` per Linear's standard OAuth docs.

## Step 3: store the four credentials

Add to your project's `.env.local` (already gitignored, plus
`.env.example` with placeholders):

```
LINEAR_AGENT_CLIENT_ID={...}
LINEAR_AGENT_CLIENT_SECRET={...}
LINEAR_AGENT_ACCESS_TOKEN={...}
LINEAR_AGENT_REFRESH_TOKEN={...}
```

## Step 4: confirm the agent user exists

Hit the `viewer` endpoint with the new access token:

```bash
curl -s -X POST https://api.linear.app/graphql \
  -H "Authorization: Bearer $LINEAR_AGENT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"query { viewer { id name displayName } }"}'
```

You should see the agent user's name and a different `id` than your
own. That `id` is what you'll use as `assigneeId` when filing
follow-up issues - agent work gets assigned to the agent, operator
work gets assigned to you.

## Refresh policy: reactive

Linear's OAuth `access_token` rotates every ~24h (`expires_in:
86399`). No auto-refresh; expired tokens return 401 with no grace
period.

**On 401 from any Linear API call:**

1. Run the refresh curl:

   ```bash
   curl -X POST https://api.linear.app/oauth/token \
     -d "grant_type=refresh_token" \
     -d "refresh_token=$LINEAR_AGENT_REFRESH_TOKEN" \
     -d "client_id=$LINEAR_AGENT_CLIENT_ID" \
     -d "client_secret=$LINEAR_AGENT_CLIENT_SECRET"
   ```

2. Overwrite `LINEAR_AGENT_ACCESS_TOKEN` in `.env.local` with the new
   `access_token` from the response.
3. If the response also contains a new `refresh_token` (rotation),
   overwrite `LINEAR_AGENT_REFRESH_TOKEN` too.
4. Retry the original call.

**Why reactive over scheduled:** Personal-project scope; no
cron/launchd/CI to maintain; the refresh only fires on the rare day
you touch Linear after a 24h gap. The operator sees a slightly slower
call when it happens, nothing more.

The implementer role spec says: do the refresh + write-back + retry
inline before reporting any Linear API failure to the operator. Only
escalate if the refresh itself fails (refresh_token revoked).

## Team / project / state IDs (workspace-specific)

The framework's implementer step 5 + step 10 status flips reference
workflow state IDs. These are workspace-specific UUIDs; you'll need
to query them for your own workspace.

```bash
curl -s -X POST https://api.linear.app/graphql \
  -H "Authorization: Bearer $LINEAR_AGENT_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"query { workflowStates(filter: {team: {id: {eq: \"{TEAM_ID}\"}}}) { nodes { id name type } } }"}'
```

Save the IDs as a table in your project's `linear-agent-identity.md`
memory file - they're stable for the team's lifetime, no need to
re-query unless the team is recreated.

Typical state names you'll need: `Backlog`, `Todo`, `In Progress`,
`In Review`, `Done`, `Canceled`. The implementer flips to `In
Progress` at step 5 and `In Review` at step 10; `Done` is
operator-only (per AGENTS.md hard rules).

## Common write patterns

See [`sample-curl-snippets.md`](sample-curl-snippets.md) for the three
templates you'll actually use:

- Flip an issue status.
- Post a multiline comment.
- Create a new issue (for out-of-scope follow-ups).
