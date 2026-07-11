# Artifact Model

## Overview

The Artifact Model defines the artifacts produced by EDSE, who produces
them, and who consumes them. Artifacts are the tangible outputs of the
knowledge transformation process.

---

## Artifact Matrix

| Artifact | Producer | Consumer | Description |
|----------|----------|----------|-------------|
| Finding | Assessment | Architecture | Specific observation from evidence |
| Knowledge | Assessment | Architecture | Structured understanding of product |
| Design Question | Architecture | Architecture | Question requiring decision |
| Decision | Architecture | Implementation | Resolution with reasoning chain |
| Design Refinement | Architecture | Implementation | Modification triggered by evidence |
| Work Package | Implementation | Implementation | Unit of implementation with research |
| Execution Finding | Implementation | Validation / Architecture | Discovery during implementation |
| Execution Evidence | Implementation | Validation | Raw artifacts (code, tests, logs) |
| Validated Evidence | Validation | Knowledge Update | Confirmed findings |
| Knowledge Baseline | Knowledge Update | Assessment | Frozen snapshot of knowledge |

---

## Artifact Definitions

### Finding

A specific observation derived from evidence. Findings are atomic:
they describe what was seen, not what it means.

**Structure**:
- ID
- Observation (what was seen)
- Source (where it came from)
- Evidence (what supports it)

---

### Knowledge

A structured set of related Findings that explain the behavior
of the product. Knowledge is the primary asset of EDSE.

**Structure**:
- Related Findings
- Synthesis (how they relate)
- Implications (what they mean)

---

### Design Question

A question that must be answered before implementation.
Design Questions consume Knowledge and produce Decisions.

**Structure**:
- Question
- Knowledge Source
- Priority

---

### Decision

The resolution of a Design Question after analyzing Evidence,
Alternatives, and Consequences. A Decision is a first-class
methodological entity.

**Structure**:
- ID
- Design Question
- Evidence Used
- Alternatives Considered
- Decision
- Justification
- Consequences
- ADR Link

---

### Design Refinement

A modification to the original design triggered by new Evidence.
Design Refinements link Findings to Decisions.

**Structure**:
- ID
- Original Design
- Refined Design
- Evidence
- Rationale

---

### Work Package

A unit of implementation with research. Work Packages include
Execution Research to capture knowledge generated during implementation.

**Structure**:
- Research Objective
- Design Questions
- Hypotheses
- Execution
- Observations
- Findings
- Design Refinements
- Decisions
- Evidence
- Conclusion

---

### Execution Finding

A discovery made during implementation. Execution Findings may
trigger Architecture Adjustments through the Impact Analysis Gate.

**Structure**:
- ID
- Observation
- Finding
- Impact Analysis (Minor/Major)
- Action taken

---

### Execution Evidence

Raw artifacts produced during implementation. Includes code,
commits, migrations, tests, and logs.

**Structure**:
- Type (code, commit, migration, test, log)
- Description
- Location

---

### Validated Evidence

Execution Evidence that has been reviewed and confirmed during
Validation. Validated Evidence supports Knowledge.

**Structure**:
- Original Evidence
- Validation Result
- Confirmed (yes/no)
- Notes

---

### Knowledge Baseline

A frozen snapshot of accumulated knowledge at a specific point
in time. The baseline preserves the knowledge chain across iterations.

**Structure**:
- Version
- Date
- Capabilities assessed
- Findings recorded
- Decisions documented
- Comparison with previous baseline
