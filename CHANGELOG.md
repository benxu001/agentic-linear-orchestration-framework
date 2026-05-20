# Changelog

## 0.1.0 - 2026-05-20

Initial public extraction.

- `framework/` template: project canon (`AGENTS.md`, `CLAUDE.md`,
  `RETRIEVAL.md`), orchestration policy + spawn recipe + auto-merge gate,
  implementer + reviewer subagent specs, hook-based worktree cleanup,
  memory index pattern, two seed memory files.
- `case-studies/`: anonymized artifacts from the originating project
  showing real failure forensics, model-escalation tracking, the
  orchestrator-in-session-fix pattern, the dedicated Linear agent OAuth
  pattern, and runtime gotchas discovered post-merge.
- Top-level docs: `README.md`, `ARCHITECTURE.md`, `LIMITATIONS.md`.
- `diagrams/`: three Mermaid diagrams (architecture, workflow,
  auto-merge gate) that render inline on GitHub.
