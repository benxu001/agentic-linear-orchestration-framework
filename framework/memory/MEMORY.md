# {PROJECT_NAME} - project memory index

One line per memory file. Each entry: `- [Title](filename.md) - one-line hook
that explains when this memory becomes relevant`.

Memory files seeded with the framework:

- [Subagent spawn pattern](subagent-spawn-pattern.md) - Claude Code's Agent
  tool `subagent_type` enum is built-ins only; project `.claude/agents/*.md`
  are not auto-discovered; spawn `claude` + `model: "sonnet"` and point the
  prompt at the role file.
- [Numbered spec docs are frozen](spec-docs-are-frozen.md) - original plan
  docs are not live truth; trust live state (code, migrations, env, tracker)
  when they conflict; don't "fix" code to match a stale spec.

Add new memories as you find stack-specific gotchas, project conventions,
or cross-session facts that don't belong in canon. Each new file should:

- Live in this directory with a slug-named filename.
- Have YAML frontmatter (`name`, `description`, `metadata: {type:
  user|feedback|project|reference}`).
- Lead with the fact or rule, followed by `**Why:**` and `**How to apply:**`
  lines for feedback / project entries.
- Get a one-line entry here and a routing-keyword row in `RETRIEVAL.md`.

Example entries you might add (delete this block once you have real ones):

- `[Stack-specific gotcha](your-gotcha.md) - SDK or library behavior that
  passed tsc + review but bit at runtime.`
- `[External API auth pattern](your-api.md) - how to refresh / rotate / use
  the credential for service X.`
