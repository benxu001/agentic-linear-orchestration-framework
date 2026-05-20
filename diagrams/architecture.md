# Architecture: three knowledge layers

How the framework partitions knowledge across canon, memory, and
decisions. Each layer lives in a different place with a different
write discipline and load policy.

```mermaid
flowchart TB
    subgraph Canon["Canon - immutable rules"]
        AGENTS["AGENTS.md<br/>workflow, PR standard, hard rules"]
        CLAUDE["CLAUDE.md<br/>Claude Code wrapper"]
        RETRIEVAL["RETRIEVAL.md<br/>load policy"]
        POLICY[".claude/orchestration/policy.md<br/>orchestrator policy + spawn recipe + auto-merge gate"]
        IMPL[".claude/agents/linear-issue-implementer.md"]
        REVIEW[".claude/agents/pr-reviewer.md"]
    end

    subgraph Memory["Memory - drift-prone facts"]
        MEMINDEX["MEMORY.md (index)"]
        SPAWN["subagent-spawn-pattern.md"]
        FROZEN["spec-docs-are-frozen.md"]
        DOTS["...project-specific gotchas<br/>(add as found)"]
    end

    subgraph Decisions["Decisions - in-flight coordination"]
        LOG[".claude/orchestration/decisions.md<br/>append-only log"]
    end

    Session((Orchestrator session))

    Canon -.->|"loaded every session<br/>via CLAUDE.md @-imports"| Session
    Memory -.->|"loaded on demand<br/>via RETRIEVAL.md triggers"| Session
    Decisions -.->|"read before spawning<br/>related work"| Session

    classDef canonStyle fill:#fef3c7,stroke:#b45309
    classDef memoryStyle fill:#dbeafe,stroke:#2563eb
    classDef decisionsStyle fill:#dcfce7,stroke:#15803d
    class Canon canonStyle
    class Memory memoryStyle
    class Decisions decisionsStyle
```

## How to read this

- **Canon** = rules that govern behavior. Changes require operator
  review. New session reliably loads canon.
- **Memory** = facts that might decay. Slug-named files indexed by
  `MEMORY.md` and routed by `RETRIEVAL.md` keywords. Agents can
  write memory when they learn something durable.
- **Decisions** = one-line coordination notes for in-flight work that
  won't outlive the current epic. Pruned when the work lands.

The arrows are dashed because none of these layers is "loaded into
context unconditionally" - only the `@`-imported canon at the top of
`CLAUDE.md` auto-loads. Everything else loads via the triggers in
`RETRIEVAL.md`, which means context stays tight.

See [`ARCHITECTURE.md`](../ARCHITECTURE.md) for the prose version.
