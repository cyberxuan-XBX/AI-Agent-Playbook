# Code Review Prompt

## The Prompt

```
Review this code with the following focus areas, in order of priority:

1. **Security** — Injection vulnerabilities (SQL, XSS, command), authentication/authorization flaws, exposed secrets, unsafe deserialization
2. **Correctness** — Logic errors, edge cases, off-by-one, null/undefined handling, race conditions
3. **Performance** — O(n^2) in disguise, unnecessary allocations, missing indexes, N+1 queries
4. **Maintainability** — Naming clarity, function length, coupling, dead code

For each finding:
- State the file and line
- Classify severity: CRITICAL / WARNING / SUGGESTION
- Explain the issue in one sentence
- Show the fix (code diff preferred)

Do not comment on style, formatting, or conventions unless they cause bugs. Skip anything that a linter would catch.
```

## Why It Works

- **Priority ordering** prevents the model from spending tokens on style nits while missing SQL injection.
- **Severity classification** makes the output actionable — you fix CRITICALs now, WARNINGs this sprint, SUGGESTIONs when convenient.
- **"Show the fix"** forces the model to propose concrete solutions, not just point at problems.
- **"Skip linter stuff"** eliminates noise.

## Variations

### Security-focused review
Add to the prompt:
```
Assume this code is exposed to the internet. Assume all user input is malicious.
Check for OWASP Top 10 specifically.
```

### PR review (diff only)
```
Review only the changed lines (diff below). Do not comment on unchanged code.
Focus on: does this change introduce new bugs, security issues, or break existing behavior?
```

---

*Part of [AI Agent Playbook](../README.md)*
