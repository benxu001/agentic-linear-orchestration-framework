# The /tmp worktree fix recipe

Generic shell flow. Substitute `<N>` (PR number), `<pr-branch>`
(branch name from the PR), `<PROJECT_ROOT>` (path to your main
checkout), and `{ISSUE_PREFIX}` (your tracker's prefix).

```bash
# 1. Create a worktree on the PR branch
git fetch origin <pr-branch>
git worktree add /tmp/<project>-pr<N>-fix <pr-branch>

# 2. Symlink node_modules (worktrees lack node_modules; the symlink
#    lets npm run lint / tsc work without a full reinstall)
ln -s <PROJECT_ROOT>/node_modules /tmp/<project>-pr<N>-fix/node_modules

# 3. Apply the fixes (Edit / Read / Write inside the worktree)

# 4. Verify
cd /tmp/<project>-pr<N>-fix && npm run lint && npx tsc --noEmit

# 5. Commit (note the trailer: orchestrator session, not implementer)
git add <specific files>                              # stage by file, not -A
git commit -m "{ISSUE_PREFIX}-N: <summary>

<body explaining each fix>

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"

# 6. Push to the PR branch and squash-merge
git push origin <pr-branch>
cd <PROJECT_ROOT>
gh pr merge <N> --squash --delete-branch
git pull --ff-only origin main

# 7. Cleanup
git worktree remove --force /tmp/<project>-pr<N>-fix
git branch -D <pr-branch>
```

## Why the node_modules symlink

Worktrees are full git checkouts but don't share `node_modules` with
the main checkout. A fresh `npm install` in a /tmp worktree on a
medium-sized Node project is 30-90 seconds and can collide with other
installs running concurrently.

The symlink trick avoids both problems: `node_modules` resolution in
the worktree follows the symlink to the main checkout's version, lint
and tsc see exactly the same dependency graph the implementer was
working against, and you don't pay any install cost.

Caveat: don't do this if the PR is changing `package.json` or
`package-lock.json` - in that case the implementer's intended
dependency state isn't the same as the main checkout's, and the
symlink would mask it. For dependency changes, do the full install in
the worktree or apply the fix differently.

## Why `--delete-branch` may print a non-fatal error

`gh pr merge <N> --squash --delete-branch` deletes the remote branch
on success. It also tries to delete the local branch, which fails if
the worktree is still holding the branch:

```
error: branch 'benxu01/<branch>' could not be deleted: branch is used
by worktree at '/private/tmp/...-pr<N>-fix'
```

That error is non-fatal: the squash-merge itself succeeded on GitHub,
and the remote branch was deleted. Step 7's `git worktree remove
--force` frees the local branch, which then makes `git branch -D
<pr-branch>` succeed.

You can skip the local `git branch -D` if you don't mind the stale
local tracking ref - `git fetch --prune` will clean it up eventually.

## Why squash-merge specifically

The implementer's commit and the orchestrator's commit are separate
in PR history. Squash-merge collapses them into one commit on `main`,
which is cleaner for git archaeology - one PR, one commit. Both
attributions show up in the merge commit's body (via the
`Co-Authored-By` trailers), so neither contributor is erased.

## Hazards to avoid

- **Don't push --force.** If the PR branch has moved (someone else
  pushed in the meantime), reconcile with a rebase, not a force push.
- **Don't amend the implementer's commit.** Make a new commit so the
  attribution stays clean.
- **Don't symlink node_modules into a path that's also a worktree of a
  different branch.** Fine for a single fix worktree at `/tmp`, not
  fine for nested worktrees on different branches that share the same
  symlink target.
- **Don't add `gh pr merge` or `git push` to your `.claude/settings.local.json`
  permission allowlist** as a shortcut around the classifier-block
  friction. The 2-3 explicit operator approvals per session are useful
  "is this PR really ready?" checkpoints; bypassing them erodes the
  layered defense.
