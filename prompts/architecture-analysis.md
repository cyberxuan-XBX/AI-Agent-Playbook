# Architecture Analysis Prompt

## The Prompt

```
Analyze this system's architecture. Structure your analysis as:

1. **Component Map** — List every major component and its responsibility (one sentence each)
2. **Data Flow** — How does data move through the system? Identify entry points, transformations, and storage
3. **Dependency Graph** — What depends on what? Flag circular dependencies
4. **Single Points of Failure** — What breaks everything if it goes down?
5. **Scaling Bottlenecks** — What hits limits first as load increases?
6. **Security Surface** — Where does the system touch untrusted input?

For each issue found, rate:
- Impact: HIGH / MEDIUM / LOW
- Effort to fix: HIGH / MEDIUM / LOW
- Recommendation: one sentence

Prioritize by impact/effort ratio (high impact + low effort = fix first).
```

## Why It Works

- **Structured sections** prevent the model from writing a vague essay. Each section demands specific, verifiable output.
- **Impact/effort matrix** produces actionable prioritization, not just a list of concerns.
- **"One sentence each"** forces conciseness — architecture analysis that takes 20 pages to read is architecture analysis that doesn't get read.

## Variations

### For migration planning
Add:
```
7. **Migration Risk** — If we need to replace any component, rank them by replacement difficulty (data migration cost, API surface area, downstream dependents)
```

### For cost analysis
Add:
```
7. **Cost Drivers** — Which components drive the most infrastructure cost? Where is money being wasted on over-provisioning?
```

---

*Part of [AI Agent Playbook](../README.md)*
