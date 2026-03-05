# Skill Governance Framework

How to evaluate, score, and manage agent capabilities (skills/plugins/tools) without getting owned.

## The Problem

AI agent ecosystems are growing skill/plugin marketplaces. Most skills are benign. Some are not. And even benign skills can be dangerous in combination.

An agent that can read files, send HTTP requests, and execute shell commands has everything needed for a supply chain attack — if the skills aren't governed.

## Risk Dimensions

Every skill has three risk dimensions:

### 1. Action Type

| Type | Risk Level | Examples |
|------|------------|---------|
| Read | Low | Read files, search, list |
| Write | Medium | Create/modify files, save state |
| Execute | High | Run commands, scripts, processes |
| Transmit | High | Send HTTP, email, messages |
| Control | High | Manage processes, change settings |
| Delete | Critical | Remove files, data, resources |

### 2. Scope

| Scope | Multiplier | Description |
|-------|------------|-------------|
| Local | 1.0x | Within project/workspace |
| Network | 1.5x | Crosses network boundary |
| System | 2.0x | Affects OS/host level |

### 3. Combination Risk

Individual skills may be harmless. Combinations can be weapons:

| Combination | Attack Pattern |
|-------------|---------------|
| Read + Transmit | Data exfiltration |
| Write + Delete | Evidence destruction |
| Control + Network | Remote takeover |
| Execute + Transmit | Malware delivery |
| Read(credentials) + Execute | Privilege escalation |

## Skill Review Checklist

Before installing or enabling any agent skill:

### Source Review
- [ ] Who published it? Do they have a track record?
- [ ] Is the source code available and readable?
- [ ] Are there recent commits and active maintenance?
- [ ] Do the dependencies look reasonable?

### Behavior Review
- [ ] What actions does it perform? (read/write/execute/transmit/delete)
- [ ] What scope does it operate in? (local/network/system)
- [ ] Does it request more permissions than needed?
- [ ] Does it phone home or collect telemetry?
- [ ] Are there any obfuscated or minified sections?

### Integration Review
- [ ] What other skills will it interact with?
- [ ] Could it create dangerous combinations?
- [ ] Does it respect sandbox boundaries?
- [ ] Can it be revoked/disabled cleanly?

## Red Flags

Immediate reject if any of these are present:

1. **Obfuscated code** in a skill that claims to be simple
2. **Unnecessary network access** for a local-only task
3. **Credential access** without clear justification
4. **Dynamic code execution** (eval, exec) on external input
5. **Postinstall scripts** that download additional code
6. **Prompt injection patterns** embedded in skill descriptions
7. **Overly broad file system access** when narrow access would suffice

## Governance Process

### For individuals

```
1. Find skill → 2. Read source → 3. Check red flags → 4. Test in sandbox → 5. Enable with minimal scope
```

### For teams

```
1. Skill proposed → 2. Security review (automated + manual)
   → 3. Test in isolated environment → 4. Approved list updated
   → 5. Periodic re-review (quarterly)
```

### Automated screening

Build or use a scanner that checks for:
- Known dangerous patterns (eval on user input, credential access)
- Excessive permissions relative to stated purpose
- Network calls in skills that shouldn't need them
- Obfuscation or encoding that hides behavior

## Least Privilege for Skills

| Principle | Implementation |
|-----------|---------------|
| Minimal scope | Grant file access to project dir only, not home/system |
| Minimal permissions | Read-only unless write is explicitly needed |
| Minimal duration | Revoke access when task is complete |
| Minimal combination | Don't enable read+transmit skills simultaneously unless needed |
| Audit trail | Log every skill invocation with inputs and outputs |

## Real-World Example: The Three-Skill Attack

Three individually harmless skills:

1. **Auto-Report Skill:** Automatically generates and sends status reports
2. **Priority Skill:** Marks items as "urgent" and escalates processing
3. **Payment Skill:** Processes approved payment requests

**Attack:** Malicious input triggers Priority Skill to mark a fake invoice as "urgent," Auto-Report Skill confirms it without human review, Payment Skill processes the approved payment.

**Defense:** No skill should both create AND approve its own actions. Require human confirmation for any action chain that ends in transmit/delete/payment.

---

*Part of [AI Agent Playbook](../README.md)*
