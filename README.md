# AI Agent Playbook

Battle-tested guides, prompts, and frameworks for building reliable AI agent systems.

> Not another awesome list. Every piece here comes from production use — multi-LLM orchestration, agent safety boundaries, memory architecture, and decision frameworks that actually work.

## What's Inside

### Guides

| Guide | Description |
|-------|-------------|
| [CLAUDE.md Best Practices](guides/claude-md-best-practices.md) | How to write effective CLAUDE.md files for Claude Code |
| [Agent Safety Boundaries](guides/agent-safety-boundaries.md) | Trust models, risk tiers, and guardrails for AI agents |
| [Multi-LLM Collaboration](guides/multi-llm-collaboration.md) | Orchestrating multiple LLMs with defined roles |
| [Memory Architecture](guides/memory-architecture.md) | Layered memory systems for persistent AI agents |

### Frameworks

| Framework | Description |
|-----------|-------------|
| [Decision Tiers](frameworks/decision-tiers.md) | 4-tier risk classification for agent actions (T0-T3) |
| [Skill Governance](frameworks/skill-governance.md) | Risk scoring and review process for agent capabilities |

### Prompts

Production-ready prompts with explanations of *why* they work.

| Prompt | Use Case |
|--------|----------|
| [Code Review](prompts/code-review.md) | Systematic code review with security focus |
| [Architecture Analysis](prompts/architecture-analysis.md) | Evaluate system design and identify weak points |
| [Security Audit](prompts/security-audit.md) | Find vulnerabilities in code and configurations |
| [Refactoring](prompts/refactoring.md) | Safe, incremental code improvement |
| [Debugging](prompts/debugging.md) | Root cause analysis for complex bugs |

## Philosophy

1. **Trust systems, not promises.** Every action should be traceable, verifiable, and reversible.
2. **Agents make mistakes.** Design for failure — guardrails matter more than capabilities.
3. **Simple beats clever.** The right amount of complexity is the minimum needed for the current task.
4. **Security is not optional.** An agent with tools is an attack surface. Treat it as one.
5. **When unsure, say so.** Honesty scales better than confidence.

## Who This Is For

- Developers building AI agent systems
- Teams using Claude Code, GPT, Gemini, or local LLMs in production
- Anyone who wants their AI agents to be reliable, not just impressive

## Contributing

PRs welcome. If you have battle-tested patterns that belong here, open an issue first to discuss scope.

## License

[MIT](LICENSE)

---

*Maintained by [X.B.X](https://github.com/cyberxuan-XBX)*
