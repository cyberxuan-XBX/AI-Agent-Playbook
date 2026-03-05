# Refactoring Prompt

## The Prompt

```
Refactor this code with the following constraints:

1. **No behavior change** — all existing tests must still pass. If there are no tests, write them first.
2. **One change at a time** — each refactoring step should be a single, reviewable commit.
3. **Prefer extraction over abstraction** — extract functions/methods before creating classes or patterns.
4. **Keep the diff small** — if the refactoring touches more than 3 files, break it into phases.

Process:
1. First, list what you plan to change and why (do not write code yet)
2. Wait for approval
3. Make the change
4. Show that tests pass
5. Repeat for next change

Focus on:
- Functions longer than 30 lines → extract
- Duplicated logic (3+ occurrences) → extract to shared function
- Deep nesting (3+ levels) → early returns or extraction
- Unclear names → rename to describe behavior, not implementation
```

## Why It Works

- **"No behavior change"** is the #1 constraint — refactoring that changes behavior is just rewriting with extra steps.
- **"One change at a time"** prevents the model from doing a massive rewrite that's impossible to review.
- **"List first, code second"** gives you a veto before any code is written.
- **Concrete thresholds** (30 lines, 3 occurrences, 3 levels) remove ambiguity.

## Variations

### Performance refactoring
```
Same constraints as above, plus:
- Profile first: show me where time is spent before changing anything
- Benchmark the hot path before and after
- Only optimize what the profiler identifies — no speculative optimization
```

### Legacy code refactoring
```
Same constraints as above, plus:
- Before any change, write characterization tests that capture current behavior (even if buggy)
- Do not fix bugs during refactoring — document them as TODO with a clear description
- Preserve all public interfaces — internal changes only
```

---

*Part of [AI Agent Playbook](../README.md)*
