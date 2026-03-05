# Multi-LLM Collaboration

How to orchestrate multiple LLMs with defined roles instead of relying on a single model for everything.

## Why Multiple LLMs?

Single-model setups have a fundamental weakness: **no second opinion.** One model's biases, hallucinations, and blind spots go unchecked.

Multi-LLM collaboration fixes this by assigning different roles to different models, creating natural checks and balances.

## The Four-Role Model

Every decision benefits from four perspectives:

| Role | Responsibility | Characteristics |
|------|---------------|-----------------|
| **Visionary** | Direction, strategy, big picture | Expansive thinking, challenges assumptions |
| **Critic** | Audit, verify, find flaws | Skeptical, detail-oriented, asks "what could go wrong?" |
| **Builder** | Structure, implementation, engineering | Practical, systematic, focuses on "how" |
| **Decider** | Final call, trade-off resolution | Human (always). Weighs inputs, makes the call |

### Why the Decider must be human

AI models optimize for plausibility, not truth. They can propose, argue, and analyze — but the final decision on anything consequential must be human. This isn't a limitation; it's a feature.

## Practical Setup

### Option A: Different models, different roles

```
Visionary  = Gemini (broad training, creative associations)
Critic     = Claude (strong reasoning, safety-aware)
Builder    = GPT / Claude (code generation, structured output)
Decider    = You
```

### Option B: Same model, different system prompts

```
Visionary  = Claude with "challenge all assumptions" prompt
Critic     = Claude with "find every flaw" prompt
Builder    = Claude with "implement minimally" prompt
Decider    = You
```

Option A is stronger because different training data creates genuine diversity of perspective. Option B is cheaper and simpler.

### Option C: Large model + small model consensus

```
Proposer   = Large model (70B+) generates plan
Reviewers  = 3x small models (8B) independently evaluate
Consensus  = If 2/3 reviewers agree → proceed; otherwise → escalate
```

This is cost-effective: small models are nearly free to run locally, and their consensus catches issues that a single large model misses.

## Workflow: Cross-Model Verification

For important decisions (architecture, external communications, security):

```
1. Model A generates proposal
2. Model B challenges / finds flaws
3. Model C checks structural integrity
4. Model A integrates feedback
5. Human reviews and decides
```

### Example: Architecture Decision

```
Step 1 (Visionary/Gemini):
  "We should use event sourcing for the order system because..."

Step 2 (Critic/Claude):
  "Event sourcing adds complexity. Have you considered:
   - Schema evolution challenges?
   - Query performance for read-heavy workloads?
   - Team familiarity with the pattern?"

Step 3 (Builder/GPT):
  "If we go with event sourcing, the implementation would need:
   - Event store (Postgres + outbox pattern)
   - Projection rebuilder
   - ~3 weeks of work"

Step 4 (Integration):
  "Given the trade-offs, here are two options for the Decider..."

Step 5 (Human):
  "We'll use simple CRUD for now. Event sourcing when order volume hits 10K/day."
```

## Anti-Patterns

### Don't: Use multiple models for simple tasks
If the task is straightforward (fix a typo, run tests), one model is enough. Multi-LLM adds latency and cost. Reserve it for decisions with real consequences.

### Don't: Let models vote on facts
Models don't know facts — they predict likely text. "3 out of 4 models say X" doesn't make X true. Use models for reasoning and analysis, verify facts against real sources.

### Don't: Skip the human
"The models all agree, so it must be right" is exactly when you need a human most. Consensus among models can mean they share the same training bias.

### Don't: Create circular dependencies
Model A reviews Model B's output, then Model B reviews Model A's review, then... Stop. One round of cross-checking is usually enough. Two rounds max for critical decisions.

## Cost Management

| Approach | Cost | When to use |
|----------|------|-------------|
| Single large model | $$ | Daily tasks, simple decisions |
| Large + small consensus | $ | Batch reviews, automated checks |
| Multi-large cross-check | $$$$ | Architecture decisions, security reviews |
| Full 4-role workflow | $$$$$ | Irreversible decisions only |

**Rule of thumb:** Match the cost of verification to the cost of getting it wrong.

## Getting Started

1. Start with a single model for everything
2. When you notice recurring blind spots, add a second model as Critic
3. When decisions get complex, add the Visionary role
4. Keep the human as Decider — always

---

*Part of [AI Agent Playbook](../README.md)*
