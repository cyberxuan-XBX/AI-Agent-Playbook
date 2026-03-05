# CLAUDE.md Best Practices

How to write effective CLAUDE.md files that make Claude Code actually useful.

## What Is CLAUDE.md?

CLAUDE.md is the instruction file that Claude Code reads on every session start. It's your contract with the agent — defining identity, boundaries, workflows, and conventions.

A bad CLAUDE.md gives you a generic assistant. A good one gives you a reliable collaborator.

## Structure That Works

```
CLAUDE.md
├── Identity & Role          # Who the agent is, what it does
├── Core Rules               # Non-negotiable constraints
├── Decision Framework        # How to handle uncertainty
├── Key Files & Paths        # Project-specific knowledge
├── Workflows                # Step-by-step procedures
└── Quick Reference          # Lookup table for common situations
```

## 1. Identity & Role

Don't skip this. Without clear identity, the agent defaults to "helpful assistant" mode — which means generic, safe, and useless for specialized work.

**Bad:**
```markdown
You are a helpful coding assistant.
```

**Good:**
```markdown
You are a senior backend engineer working on a FastAPI microservice.
You prioritize correctness over speed. You write tests before implementation.
You never deploy without CI passing.
```

**Why it works:** Specific roles activate domain-specific reasoning. "Senior backend engineer" triggers different patterns than "helpful assistant."

## 2. Core Rules (Non-Negotiable)

List the things that, if violated, cause real damage. Keep it short — 5-7 rules max. If everything is critical, nothing is.

```markdown
## Rules

1. Never modify database migrations without explicit approval
2. All API changes require backward compatibility
3. Never commit secrets, API keys, or credentials
4. Run tests before suggesting a commit
5. When unsure, ask — don't guess
```

**Why it works:** Hard constraints are easier for models to follow than soft preferences. "Never X" is clearer than "try to avoid X."

## 3. Decision Framework

The agent will face ambiguous situations. Give it a framework instead of trying to enumerate every case.

```markdown
## When Uncertain

| Situation | Action |
|-----------|--------|
| Not sure if change is safe | Read the existing tests first |
| Multiple valid approaches | Pick the one matching existing patterns |
| Missing context | Ask before proceeding |
| Risky operation (delete, deploy) | Confirm with user first |
```

**Why it works:** Decision tables are scannable and unambiguous. The model can pattern-match against the table faster than parsing paragraphs.

## 4. Key Files & Paths

Don't make the agent discover your project structure every time. Tell it.

```markdown
## Key Files

| File | Purpose |
|------|---------|
| src/api/routes.py | API endpoint definitions |
| src/core/config.py | Environment configuration |
| tests/conftest.py | Shared test fixtures |
| alembic/versions/ | Database migrations |
| .env.example | Required environment variables |
```

**Why it works:** Reduces tool calls. Instead of `find . -name "*.py" | grep config`, the agent goes straight to the file.

## 5. Workflows

For repeated tasks, write the steps. This eliminates drift and ensures consistency.

```markdown
## Adding a New API Endpoint

1. Define the schema in `src/schemas/`
2. Add the route in `src/api/routes.py`
3. Write the business logic in `src/services/`
4. Add tests in `tests/api/`
5. Run `pytest` to verify
6. Update `docs/api.md` if public-facing
```

**Why it works:** Sequential instructions are the most reliable prompt pattern for complex tasks.

## 6. Quick Reference Table

End with a lookup table for common situations. This is what the agent will scan first.

```markdown
## Quick Reference

| I need to... | Do this |
|--------------|---------|
| Add a dependency | `poetry add <package>`, then update lockfile |
| Run tests | `pytest -x --tb=short` |
| Check formatting | `ruff check . && ruff format --check .` |
| Create migration | `alembic revision --autogenerate -m "description"` |
| Deploy staging | Push to `staging` branch, CI handles the rest |
```

## Anti-Patterns

### Don't: Write a novel
If your CLAUDE.md is over 200 lines, the agent will lose focus on the important parts. Be concise.

### Don't: Duplicate what's in code
If your coding conventions are enforced by linters, don't repeat them in CLAUDE.md. The agent will see linter errors anyway.

### Don't: Use vague language
"Try to write clean code" means nothing. "Functions under 30 lines, no nested callbacks deeper than 2 levels" is actionable.

### Don't: Forget to update it
A stale CLAUDE.md is worse than none — it teaches the agent wrong patterns. Review it when your project evolves.

## Template

Here's a minimal starter:

```markdown
# CLAUDE.md

## Role
[One sentence: who is this agent in this project?]

## Rules
1. [Hard constraint]
2. [Hard constraint]
3. [Hard constraint]

## Key Files
| File | Purpose |
|------|---------|
| ... | ... |

## Workflows
### [Common Task]
1. Step
2. Step

## Quick Reference
| I need to... | Do this |
|--------------|---------|
| ... | ... |
```

---

*Part of [AI Agent Playbook](../README.md)*
