# Memory Architecture for AI Agents

How to build layered memory systems so your AI agents don't start from zero every session.

## The Problem

AI agents are stateless by default. Every conversation starts fresh. This means:

- Repeating context every session
- Losing insights discovered during work
- No learning from past mistakes
- No continuity across tasks

Memory architecture solves this by giving agents persistent, searchable, layered storage.

## Three-Layer Memory Model

```
Layer 1: Ephemeral (Short-term)
  └── Session logs, daily notes
  └── Auto-generated, auto-expired (7-14 days)
  └── High volume, low curation

Layer 2: Durable (Long-term)
  └── Core knowledge, verified insights, stable patterns
  └── Manually curated or promoted from Layer 1
  └── Low volume, high value

Layer 3: Indexed (Searchable)
  └── Vector database over all content
  └── Semantic search across layers
  └── Enables "what do I know about X?" queries
```

### Layer 1: Ephemeral Memory

**What goes here:** Everything the agent produces or discovers during a session.

- Task progress and decisions
- Errors encountered and solutions found
- File changes and their rationale
- Observations and hypotheses

**Implementation:**
```
memory/daily/
  2026-03-01.md
  2026-03-02.md
  ...
```

**Rules:**
- Auto-append, never manually edit
- Expire after 7-14 days (or archive)
- Flush important items to Layer 2 before expiry

### Layer 2: Durable Memory

**What goes here:** Knowledge that's been verified across multiple sessions.

- Confirmed project patterns and conventions
- Architectural decisions and their rationale
- Recurring problem solutions
- User preferences and workflow

**Implementation:**
```
memory/
  MEMORY.md          # Core knowledge (loaded every session)
  topics/
    debugging.md     # Topic-specific deep notes
    architecture.md
    tools.md
```

**Rules:**
- Human-reviewed before adding
- Keep MEMORY.md under 200 lines (agent context limit)
- Link to topic files for detail
- Update or remove entries that become outdated

### Layer 3: Indexed Memory

**What goes here:** Everything, made searchable.

- All Layer 1 and Layer 2 content
- Project documentation
- Past conversation transcripts

**Implementation:**
- Local vector database (ChromaDB, LanceDB, or similar)
- Embedding model (local preferred for privacy — e.g., nomic-embed-text)
- Simple search API: `search("keyword or question") → relevant chunks`

**Rules:**
- Re-index when content changes
- Keep it local (no cloud dependency for memory)
- Use semantic search, not just keyword matching

## Memory Lifecycle

```
Experience (session work)
    │
    ▼
Layer 1: Auto-capture to daily log
    │
    ├── Expires after 7-14 days
    │
    └── If valuable ──▶ Promote to Layer 2
                            │
                            └── Verified, curated, persistent

All layers ──▶ Layer 3: Indexed for semantic search
```

### When to promote from Layer 1 to Layer 2

Promote when:
- A pattern has been confirmed across 3+ sessions
- A solution saved significant time and will recur
- A user explicitly says "remember this"
- An architectural decision was made

Don't promote:
- Session-specific context (current task state)
- Unverified hypotheses from a single observation
- Information already in project documentation

## Memory Flush Protocol

Agents should proactively save important context before it's lost. Triggers:

1. **Produced 3+ significant outputs** in a session
2. **Discovered 3+ key insights**
3. **Completed a major decision**
4. **Session is getting long** (context window pressure)
5. **Before any context compression** (if your platform supports hooks)

Flush format:
```markdown
### [timestamp] Session Summary
- **Task:** What was being worked on
- **Decisions:** What was decided and why
- **Insights:** What was learned
- **Modified:** Which files changed
- **Open items:** What's left to do
```

## Anti-Patterns

### Don't: Store everything in one file
A 5000-line MEMORY.md is useless — the agent will lose important items in the noise. Keep the core file short, use topic files for depth.

### Don't: Never clean up
Memory that's never pruned accumulates outdated and contradictory information. Review quarterly at minimum.

### Don't: Rely only on vector search
Semantic search is great for discovery, but core knowledge should be in a structured file that's loaded every session. Don't make the agent search for things it needs every time.

### Don't: Store secrets in memory
Memory files may be committed, shared, or indexed. Never store API keys, passwords, or personal information in memory systems.

## Minimal Setup (Get Started in 30 Minutes)

1. Create `MEMORY.md` in your project root
2. Add 5-10 lines of core project knowledge
3. Reference it in your CLAUDE.md: "Read MEMORY.md on startup"
4. At end of each significant session, append new insights
5. Review and prune weekly

That's it. Add Layer 3 (vector search) when you have enough content to need it.

---

*Part of [AI Agent Playbook](../README.md)*
