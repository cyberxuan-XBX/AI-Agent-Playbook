# Decision Tiers Framework

A 4-tier risk classification system for AI agent actions. Match the level of caution to the level of consequence.

## The Problem

Without risk classification, agents treat all actions equally — a file read and a database drop get the same level of care. This is how accidents happen.

## The Four Tiers

| Tier | Reversibility | Agent Behavior | Examples |
|------|---------------|----------------|----------|
| **T0** | Seconds to undo | Execute autonomously | Read files, search, list directories, run tests, check status |
| **T1** | Hours to undo | Execute, then report what was done | Write files, install packages, create branches, deploy to staging |
| **T2** | Days/weeks to undo | Present plan first, wait for approval | Architecture changes, external communications, data deletion, config changes |
| **T3** | Irreversible | Full review with all stakeholders | Public commitments, financial transactions, security disclosures, production data changes |

## Escalation Rules

### Default rules

1. **Unsure which tier?** Go one level up.
2. **Affects other people?** At least T2.
3. **Affects external systems?** At least T2.
4. **Involves money, credentials, or legal implications?** T3.
5. **First time doing this action?** Go one level up.

### Automatic T3 triggers

These patterns should always require full review:

- **Read + Transmit:** Data exfiltration risk (reading files then sending externally)
- **Write + Delete:** Evidence destruction risk
- **Control + Network:** Remote control risk
- **Sequential Deletes:** Destructive behavior pattern

## Implementation

### For Claude Code / CLI agents

In your CLAUDE.md:

```markdown
## Action Tiers

### T0 (just do it)
- Read any project file
- Run tests
- Search/grep codebase
- Check git status

### T1 (do it, tell me after)
- Edit project files
- Install dev dependencies
- Create git branches
- Run build scripts

### T2 (tell me first, wait for OK)
- Delete files or directories
- Modify CI/CD configuration
- Change database schemas
- Send messages to external services

### T3 (full discussion before acting)
- Push to main/production
- Modify authentication/security settings
- Actions involving money or billing
- Public-facing content changes
```

### For multi-agent systems

```
Agent receives task
    │
    ├── Classify action tier
    │
    ├── T0 → Execute → Log
    ├── T1 → Execute → Report → Log
    ├── T2 → Plan → Report → Wait for approval → Execute → Log
    └── T3 → Plan → Cross-verify with second agent → Report → Wait for approval → Execute → Log
```

## Risk Scoring Formula

For more granular classification:

```
Risk = Base Score x Scope Multiplier x Reversibility Factor

Base Scores:
  read = 1, write = 2, execute = 3, control = 4, transmit = 4, delete = 5

Scope Multiplier:
  local = 1.0, network = 1.5, system-wide = 2.0

Reversibility Factor:
  easily reversible = 0.5, partially reversible = 1.0, irreversible = 2.0
```

**Example:** Deleting a local file
- Base: delete = 5
- Scope: local = 1.0
- Reversibility: partially (can restore from git) = 1.0
- Risk = 5 x 1.0 x 1.0 = 5 → T1

**Example:** Sending an email
- Base: transmit = 4
- Scope: network = 1.5
- Reversibility: irreversible = 2.0
- Risk = 4 x 1.5 x 2.0 = 12 → T3

### Score-to-tier mapping

| Score | Tier |
|-------|------|
| 0-3 | T0 |
| 4-6 | T1 |
| 7-11 | T2 |
| 12+ | T3 |

## Combination Risk

Individual actions may be safe, but combinations can be dangerous:

| Action A | Action B | Combined Risk |
|----------|----------|---------------|
| Read config files | Send HTTP request | Data exfiltration |
| Write log file | Delete original | Evidence tampering |
| Read credentials | Execute shell | Privilege escalation |

**Rule:** When actions span multiple types (read + transmit, write + delete), multiply the risk score by 1.5x.

## Practical Tips

1. **Start strict, loosen over time.** It's easier to grant more autonomy than to recover from mistakes.
2. **Log everything.** Even T0 actions should be logged. You'll need the audit trail.
3. **Review tier assignments monthly.** As you trust the agent more, some T2 actions can become T1.
4. **Different tiers for different environments.** T1 in development might be T3 in production.

---

*Part of [AI Agent Playbook](../README.md)*
