# Product Evaluation Framework

A personal checklist I use when designing, building, or reviewing any tool or system.

Used at **two moments**: before writing the first line of code (design judgment), and after shipping (retrospective scoring).

This file is loaded as a rule into my Claude Code environment — the AI reads it on every session so the framework stays active during development.

---

## The 15 dimensions (3 layers)

### Layer 1 — Existential value: Does it actually work today?

| Dimension | Question | Keywords |
|---|---|---|
| **Idempotency** | Does it produce the same output for the same input, every time? | Reliability, reproducibility |
| **Systemization** | Does it run without the creator? Is tribal knowledge eliminated? | Automation, non-personal |
| **Observability** | Can you check what happened after the fact? Logs, audit trail? | Logging, monitoring |
| **Root-cause thinking** | Does it solve the actual problem, or just mask symptoms? | Problem framing, first principles |
| **Graceful degradation** | When something breaks, does it fail quietly and safely — not explosively? | Fault tolerance, fail-safe |

**Rule:** If Layer 1 cannot be satisfied, don't build it.

---

### Layer 2 — Temporal value: Will it survive the future?

| Dimension | Question | Keywords |
|---|---|---|
| **Plasticity** | Are the logs and data being used to improve the system? | Feedback loop |
| **Autonomy** | Can the improvement process itself be automated? | Self-improvement, AI-driven |
| **Durability** | Will this problem still exist in 2 years? Is the design resilient to dependency changes? | Evergreen, longevity |
| **Disposability** | When it's no longer needed, can it be cleanly removed? Or is it a dependency trap? | Loose coupling, exit strategy |

**Rule:** A design without Layer 2 is a consumable — it works once, then rots.

---

### Layer 3 — Social value: Can others receive it?

| Dimension | Question | Keywords |
|---|---|---|
| **Replicability** | Can other teams or projects adopt it without starting from scratch? | Generalizability, templating |
| **Cost efficiency** | Are API costs, development effort, and maintenance costs justified? | ROI, sustainability |
| **Radical simplicity** | Can a user understand it without explanation? Without a manual? | UX, zero friction |
| **Ubiquity** | Can it be used anywhere — PC, mobile, Slack, etc.? | Accessibility, reach |
| **Self-evident value** | Does it communicate what it does in one glance — before anyone explains it? Things that need pitching don't spread. | First impression, clarity |
| **Incentive alignment** | Does using it correctly benefit the user, not just the admin? If it's convenient for managers but annoying for workers, it won't be used. | Behavior design, nudge |

**Rule:** Layer 3 weakness isn't a product problem — it's a communication and adoption problem. Scope down or fix the strategy.

---

## The final test (one line)

> **"You only know if it's real when the creator is gone."**

A tool that still runs, still gets used, and still makes sense to someone who never met you — that's the bar.

---

## How to use

### Before building (design judgment)

When evaluating a new product proposal:

1. Can Layer 1 be satisfied? If not → don't build.
2. Is Layer 2 visible in the design? If not → it's a one-time artifact, not a system.
3. Is Layer 3 weak? → Either narrow the scope, or defer adoption strategy to later.

### After shipping (retrospective)

Score each dimension: ◎ / ○ / △ / ×

- Many × in Layer 1 → reliability redesign first
- Many × in Layer 2 → add logging and feedback loops
- Many × in Layer 3 → revisit adoption and communication strategy

### When used with an AI coding assistant

When a design claims "scalable" or "self-improving," always surface this question:

> *"Describe one scenario where this is abandoned and unused one month after launch."*

That friction is the real requirements refinement.

---

## Background

Built from experience shipping 7+ internal automation tools over 6 months.

The framework emerged from a pattern: tools that looked done from the outside kept failing in ways that weren't caught until the original author was unavailable. Each failure mode mapped to one of these 15 dimensions.

Layer 1 failures are noisy and get fixed. Layer 2 and 3 failures are silent — they look fine until no one is using the tool anymore and nobody remembers why it was built.
