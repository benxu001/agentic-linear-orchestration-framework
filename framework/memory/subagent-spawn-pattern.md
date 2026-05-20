---
name: subagent-spawn-pattern
description: "Claude Code's Agent tool subagent_type enum recognizes built-ins only (claude, general-purpose, Explore, Plan, etc.); project-level .claude/agents/*.md definitions are NOT auto-discovered. Spawn subagent_type 'claude' with a model override and point the agent at its role file in the prompt."
metadata:
  node_type: memory
  type: project
---

When the orchestrator tries to spawn a project subagent the obvious way:

```
Agent({ subagent_type: "linear-issue-implementer", ... })
```

the tool errors with:

```
Agent type 'linear-issue-implementer' not found. Available agents:
claude, claude-code-guide, Explore, general-purpose, Plan, statusline-setup
```

**Why:** In current Claude Code builds, the Agent tool's `subagent_type`
enum is constructed from system + plugin agents only. Files in the project's
`.claude/agents/` are NOT registered in that enum. May change in a future
CLI release; the workaround below is forward-compatible.

**How to apply:** spawn the catch-all `claude` agent, override the model
to match the role file's frontmatter, and point the agent at its own
role file in the prompt. The agent reads the role file as its system
prompt.

### Implementer spawn (worktree-isolated)

```ts
Agent({
  subagent_type: "claude",
  model: "sonnet",            // matches linear-issue-implementer.md frontmatter
  isolation: "worktree",       // implementer mutates files; needs its own checkout
  run_in_background: true,     // implementer runs are 5-15 min
  description: "{ISSUE_ID} <short>",
  prompt: `
    You are a subagent running with isolation: worktree in the {PROJECT_NAME}
    project. Your role definition lives at
    \`.claude/agents/linear-issue-implementer.md\` in this checkout -
    read that file FIRST. Treat it as your system prompt.

    Also load on startup (may not auto-load in worktree spawns):
    - AGENTS.md
    - RETRIEVAL.md
    - <absolute path to your off-tree memory directory>/MEMORY.md
    - <absolute path>/linear-agent-identity.md
      (needed for the step 5 + 10 Linear status flips via curl)

    Then implement {ISSUE_ID} per the workflow.

    <issue summary: title, AC, spec doc pointer>
    <orchestration context: parallel runs, env vars available, special notes>

    Return your standard verdict block from step 11.
  `,
})
```

### Reviewer spawn (no worktree)

```ts
Agent({
  subagent_type: "claude",
  model: "sonnet",
  description: "Review PR #N",
  prompt: `
    Your role definition lives at \`.claude/agents/pr-reviewer.md\` -
    read it first. Then review PR #<N>. Return the 3-bucket verdict.
  `,
})
```

Reviewer is read-only (operates via `gh pr diff` / `gh pr view`); no
worktree needed by default. Re-spawn with `isolation: "worktree"` only
if you need it to checkout the branch to re-run lint/tsc.

## Why explicit memory paths

Subagents spawned with `isolation: "worktree"` have their CWD inside
the worktree directory, not the main checkout. Git-tracked files
(`AGENTS.md`, `RETRIEVAL.md`, `.claude/agents/*`) are present in the
worktree (worktrees are full checkouts). Off-tree memory lives at a
project-specific path that Claude Code keys by main-project path -
whether Claude Code auto-loads it for a worktree-CWD'd subagent
depends on its internal keying, and worktree paths differ from the
main project path. Pass the absolute paths in the spawn prompt to
remove the uncertainty.

## Worktree cleanup after a completed implementer

The Agent runtime locks the worktree while the subagent is running.
After the agent returns, the worktree path stays on disk and the lock
stays in place. The orchestrator's cleanup sequence is:

```bash
git worktree unlock <path>
git worktree remove <path>
```

`git worktree remove` without `unlock` first fails with a "locked"
error. `git worktree remove --force` also works but is broader than
needed - prefer the explicit unlock for clarity. Worktree paths come
back in the agent's task-notification under `<worktree><worktreePath>`.

The branch on the worktree stays after removal (both locally and on
origin if the implementer pushed). Removing the worktree does not
affect the PR.

## pr-reviewer working-tree leak risk

A reviewer subagent spawned without `isolation: "worktree"` (correct per
the role file) can still leak the PR branch's file content into the main
checkout's working tree if it runs `gh pr checkout <N>` or
`git show <branch>:<file> > <file>`. The role file's hard rule "do NOT
checkout the PR branch in the main checkout" exists for this reason.

The leak typically gets caught when `git pull` after merge fails with
"your local changes would be overwritten." In the observed case the
leaked content was identical to the merged content, so the resolution
was a `git checkout HEAD --` discard followed by the pull, but the
failure mode is real: if the operator had uncommitted work in the main
checkout, the reviewer agent could have corrupted it.

**Hardening options for future spawns:**

1. **Trust the spec but verify.** After every reviewer run, `git
   status` in the main checkout; any modified file in the touched
   area is a leak and must be discarded before the next operation.
2. **Spawn reviewers with `isolation: "worktree"`.** Doubles cost but
   physically prevents leaks. The reviewer role file says worktree is
   not needed by default; this would override that default for
   safety. Worth doing if leaks recur.
3. **Tighten the prompt.** Add an explicit "if you `gh pr checkout`,
   you must `git checkout HEAD -- .` before returning" instruction.
   Brittle - relies on the agent reading + obeying.

Default for now: option 1 (post-run `git status` check), escalate to
option 2 if it happens again.

## linear-issue-implementer working-tree leak

A separately-observed failure mode: implementer subagents in a
parallel batch can leak content into the orchestrator's main checkout
even when spawned correctly with `isolation: "worktree"`.

The vector is path resolution: absolute paths from CLAUDE.md / AGENTS.md
that point at `/Users/.../project/...` bypass the worktree's cwd and write
into the main checkout. The implementer's `git commit` in the same shell
then commits on the main checkout's branch, not the worktree's branch.
The implementer also commits in its worktree through cwd-based
operations, so the PR ends up correct but the main checkout gets
corrupted state in parallel.

**Hardening on the role file** (apply to your
`.claude/agents/linear-issue-implementer.md`):

1. Pre-flight step A: `cd "$(git rev-parse --show-toplevel)"`
   then check `git rev-parse --git-dir` contains `/worktrees/`.
2. Abort with `Verdict: aborted` if the check fails - cwd is the
   orchestrator's main checkout, not a worktree, and proceeding will
   corrupt state.

**Recovery if it happens anyway:**

```bash
# In the orchestrator's main checkout
git status                       # see what leaked
git reset --hard origin/main     # drop orphan commit if any (verify diff is empty first)
git clean -fd <paths>            # or rm untracked files individually
```

Only do `reset --hard` after verifying the orphan commit's diff vs the
PR branch is empty - if the content differs you'd be losing work.

## gh pr merge + git push blocked by auto-mode classifier

The orchestrator's `git push origin <pr-branch>` and `gh pr merge <N>
--squash --delete-branch` may be classifier-blocked the first time per
session, even when the operation is permitted by the auto-merge gate in
`policy.md` section 3.

The classifier reasoning is the global instruction "Never `git push`
without an explicit ask from the operator." The project-canon policy file
authorizes the auto-merge gate as an exception, but the classifier may
evaluate the global rule first and not see the project-level override as
pre-authorization.

**Behavior the orchestrator should adopt:**

1. **First push/merge of a session:** surface the state (which PR, which
   reviewer verdict, which gate checks passed) and ask the operator to
   authorize explicitly. Don't retry on the bare classifier denial - it
   will keep denying until the operator authorizes.
2. **Same session, subsequent push/merge:** authorization stays scoped
   to the specific PR the operator named. A new PR needs a new ask, even
   within the same session.
3. **Don't add `gh pr merge` / `git push` to the Bash permission
   allowlist.** The classifier checkpoint is a useful "is this PR really
   ready?" pause - removing it would erode that protection. The 2-3
   explicit-auth turns per session is the right friction.

**Not classifier-blocked** (these continue to work without an ask): `gh
pr view`, `gh pr diff`, `gh pr checks`, `git fetch`, `git worktree *`,
the Linear `LINEAR_AGENT_ACCESS_TOKEN` curl calls.

## gh pr create blocked by auto-mode classifier

An implementer's `gh pr create` may also be classifier-blocked. The branch
push (`git push -u origin`) goes through fine; the classifier specifically
rejects the PR-create HTTPS request as not explicitly user-authorized.

The implementer's role file step 9 handles this: if `gh pr create` fails
with a classifier-block, the implementer should:

1. NOT retry the call.
2. NOT post anything to the tracker claiming success or failure.
3. NOT fabricate a PR URL.
4. Return `Verdict: needs-followup` with the pushed branch name and a
   complete draft PR body the orchestrator can paste.

The Linear status flip via `LINEAR_AGENT_ACCESS_TOKEN` curl is
NOT classifier-blocked (it's an authenticated HTTPS call to a known
host via shell, not the `gh` CLI), so step 10 (flip to In Review) can
still happen before the verdict return.

## Don't tail the output file

Background spawns return an `output_file` path containing the full
sub-agent JSONL transcript. **Never** Read or tail it - it will overflow
the orchestrator's context. The completion notification contains the
agent's return message; that's enough.

## When this becomes obsolete

Test once per CLI upgrade by trying the simple form first:

```
Agent({ subagent_type: "linear-issue-implementer", ... })
```

If it works without erroring, project-agent discovery has landed and
this memory can be deleted. Until then, the inlined-prompt pattern is
the working approach.

## Related

- `.claude/agents/linear-issue-implementer.md` - role file the
  implementer prompt points at.
- `.claude/agents/pr-reviewer.md` - role file the reviewer prompt
  points at.
- `.claude/orchestration/README.md` - worktree cleanup after
  implementer runs.
- The case study at `case-studies/03-linear-agent-oauth/` covers the
  agent OAuth token + curl patterns the implementer needs for Linear
  status flips.
