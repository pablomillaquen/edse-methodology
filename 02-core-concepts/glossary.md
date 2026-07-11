# Core Concepts

## Glossary

EDSE defines five fundamental concepts. Understanding these concepts
is essential to applying the methodology correctly.

---

## Reality

**Definition**: The origin of all knowledge.

Reality includes:
- Source code and configuration
- Running system behavior
- Production data and metrics
- Documentation and regulations
- User behavior and operational patterns
- Domain constraints

Assessment observes Reality. It does not observe only code.

---

## Finding

**Definition**: A specific observation derived from evidence.

Findings are atomic. They describe what was seen, not what it means.

Findings can come from:
- Assessment (product findings)
- Implementation (execution findings)
- Validation (validated findings)

A Finding becomes Knowledge when it is synthesized with other Findings.

---

## Knowledge

**Definition**: A structured set of related Findings that explain
the behavior of the product.

Knowledge is broader than Findings. It synthesizes multiple Findings
into coherent understanding.

Knowledge is the primary asset of EDSE. Evidence exists to justify
Knowledge. Decisions exist to act on Knowledge.

---

## Evidence

**Definition**: Verified information that supports Findings.

Three levels:

| Level | Definition | Example |
|-------|------------|---------|
| Execution Evidence | Raw artifacts from implementation | Code, commits, migrations, logs |
| Validated Evidence | Execution Evidence reviewed and confirmed | Verified tests, audited changes |
| Knowledge | Conclusions derived from Validated Evidence | Design principles, architectural rules |

Evidence is the mechanism. Knowledge is the asset.

---

## Decision

**Definition**: The resolution of a Design Question after analyzing
Evidence, Alternatives, and Consequences.

A Decision is not a document section. It is a first-class methodological
entity with its own lifecycle.

Structure:

| Field | Description |
|-------|-------------|
| ID | Unique identifier |
| Design Question | What question does this answer? |
| Evidence Used | What findings support this? |
| Alternatives | What options were considered? |
| Decision | What was chosen? |
| Justification | Why this option? |
| Consequences | What are the implications? |
| ADR Link | Which ADR records this? |

---

## Relationships

```
Reality → Finding → Knowledge → Decision → Implementation → Evidence → Finding
```

This is a cycle, not a line. Each element transforms into the next,
and the cycle repeats continuously.

---

## Hierarchy

> **Evidence is the mechanism. Knowledge is the asset.
> Decisions are the driver. Software is the vehicle.**

- Evidence exists to justify Knowledge
- Knowledge exists to justify Decisions
- Decisions exist to guide Software evolution
- Software exists to serve users

Knowledge is at the center.
