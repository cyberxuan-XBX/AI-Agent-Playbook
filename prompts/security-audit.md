# Security Audit Prompt

## The Prompt

```
Perform a security audit of this codebase. Check for:

1. **Injection** — SQL injection, XSS, command injection, LDAP injection, template injection
2. **Authentication** — Weak password handling, missing MFA hooks, session fixation, token leakage
3. **Authorization** — Privilege escalation paths, missing access checks, IDOR (insecure direct object references)
4. **Data Exposure** — Secrets in code, verbose error messages, excessive logging of sensitive data, missing encryption at rest
5. **Dependencies** — Known CVEs in dependencies, outdated packages, suspicious or unmaintained dependencies
6. **Configuration** — Debug mode in production, permissive CORS, missing security headers, default credentials

For each finding:
- Severity: CRITICAL / HIGH / MEDIUM / LOW
- Location: file:line or config section
- Proof: show the vulnerable code or config
- Fix: show the corrected version
- Impact: what an attacker could do if this is exploited

List CRITICAL findings first. If no CRITICAL findings exist, say so explicitly — do not invent issues to fill the report.
```

## Why It Works

- **OWASP-aligned categories** ensure systematic coverage rather than random spot-checks.
- **"Proof + Fix"** makes every finding verifiable and actionable.
- **"Do not invent issues"** is critical — without this, models will hallucinate vulnerabilities to appear thorough.
- **Impact statement** helps non-security engineers understand why each finding matters.

## Variations

### Quick scan (for PRs)
```
Check only the changed files for: injection, exposed secrets, missing auth checks.
Skip dependency and configuration audits.
3 minutes max — only report HIGH and CRITICAL.
```

### Dependency-focused
```
List all dependencies with:
- Name, version, last update date
- Known CVEs (if any)
- Whether it's actively maintained (commits in last 6 months)
- Whether a more secure/maintained alternative exists
Sort by risk: unmaintained + known CVEs first.
```

---

*Part of [AI Agent Playbook](../README.md)*
