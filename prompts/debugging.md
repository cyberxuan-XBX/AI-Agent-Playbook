# Debugging Prompt

## The Prompt

```
Debug this issue using root cause analysis. Follow this process strictly:

1. **Reproduce** — Confirm the exact steps to trigger the bug. If you can't reproduce it, say so and list what you need.

2. **Observe** — What is the actual behavior? What is the expected behavior? What is the exact error message?

3. **Hypothesize** — List 3 most likely causes, ranked by probability. For each:
   - Why you think this could be the cause
   - How to verify or rule it out (one command or check)

4. **Test** — Verify the top hypothesis. Show the command and its output.
   - If confirmed → go to step 5
   - If ruled out → test next hypothesis
   - If all 3 ruled out → expand hypothesis list

5. **Fix** — Apply the minimal fix. Show the diff. Do not refactor surrounding code.

6. **Verify** — Run the reproduction steps again. Confirm the bug is fixed. Run existing tests to confirm no regression.

IMPORTANT: Do not guess. Do not apply fixes before confirming the root cause. "It might be X so I changed Y" is not debugging — it's hope.
```

## Why It Works

- **Structured process** prevents the model from jumping to "let me try changing this" without understanding the problem.
- **3 hypotheses** forces differential diagnosis instead of tunnel vision on the first guess.
- **"Do not guess"** is essential — models default to "let me try a fix" because it looks productive. Actual debugging requires understanding first.
- **Verify step** catches fixes that mask the symptom without addressing the cause.

## Variations

### Production incident
```
Add before step 1:
0. **Triage** — Is this affecting users right now? If yes, identify the quickest mitigation (even if it's a workaround) and apply it before root cause analysis. Document the mitigation clearly so it can be reverted after proper fix.
```

### Intermittent bug
```
Add to step 1:
- How often does it occur? (every time, 50%, rarely)
- Is it timing-dependent? (race condition, timeout, load)
- Is it environment-dependent? (works locally, fails in CI)
- Check for: race conditions, uninitialized state, order-dependent tests, timezone issues, floating point comparison
```

### Performance bug
```
Replace step 3 with:
3. **Profile** — Run a profiler (not your intuition). Show the top 5 hotspots. Do not guess where time is spent — measure it.
```

---

*Part of [AI Agent Playbook](../README.md)*
