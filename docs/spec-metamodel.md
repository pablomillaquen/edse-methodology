# SPEC Metamodel

## Overview

The SPEC Metamodel defines what each SPEC type consumes and produces.
It establishes traceability between SPEC types and ensures consistent
application of the methodology.

---

## SPEC Types

### Assessment

**Purpose**: Discover the current state of the product.

**Consumes**: Reality

**Produces**:
- Findings (what was discovered)
- Knowledge (broad understanding of the product)

**Key Sections**:
- Research Questions (what are we trying to discover?)
- Observations (what did we see?)
- Findings (what do observations mean?)
- Knowledge (what did we learn?)

**Example**: SIGES SPEC-030 (Capability-Based Governance Assessment)

---

### Architecture

**Purpose**: Consume Knowledge to produce Decisions.

**Consumes**: Knowledge (from Assessment or previous SPECs)

**Produces**:
- Design Decisions (with reasoning chain)
- Design Refinements (with evidence links)

**Key Sections**:
- Design Questions (what must we decide?)
- Architectural Principles (what rules govern decisions?)
- Architecture Decisions (Evidence → Alternatives → Decision → Consequences)
- Design Refinements (Original → Refinement → Evidence → Rationale)
- Knowledge Baseline Connection (what findings does this consume?)

**Rule**: Architecture SPECs do not produce code. They produce Decisions
that Implementation SPECs will execute.

**Example**: SIGES SPEC-031 (Architecture Hardening Design)

---

### Implementation

**Purpose**: Execute Decisions to produce software and knowledge.

**Consumes**: Design Decisions (from Architecture SPECs)

**Produces**:
- Software (code, migrations, configurations)
- Execution Findings (discoveries during implementation)
- Execution Evidence (commits, tests, logs)

**Key Sections**:
- Work Packages (engineering experiments)
- Execution Questions (what happened when we tried?)
- Expected Outcomes (derived from Decisions)
- Execution (what was done)
- Observations (objective descriptions)
- Evidence (code, tests, logs)
- Findings (interpretation with Evidence, Interpretation, Confidence)
- Expected Outcomes Verification (Confirmed/Refuted/Partial per Outcome)
- Impact Analysis (Minor vs Major assessment)
- Design Refinements (if design changed)
- Decisions (if new decisions needed)
- Conclusion (what was learned)

**Rule**: Each Work Package is an engineering experiment.
Expected Outcomes derive from Decisions. Findings must verify
Expected Outcomes explicitly. This completes the scientific
experiment cycle.

**Example**: SIGES SPEC-032 (Architecture Hardening Implementation)

---

### Validation

**Purpose**: Establish which claims are supported by existing evidence.

**Consumes**: Evidence (from Implementation SPECs)

**Produces**:
- Validated Claims (assertions confirmed by evidence)
- Validated Findings (confirmed knowledge)

**Key Sections**:
- Claims to Validate (assertions about the system)
- Validation Protocols (laboratory protocols for evidence collection)
- Evidence Sufficiency (is evidence sufficient to support the Claim?)
- Validated Findings (confirmed knowledge, not new discoveries)

**Rule**: Validation does not create new evidence. It establishes which
claims are supported by existing evidence. Evidence doesn't change —
what changes is our degree of confidence in the assertions built on
that evidence.

**Example**: SIGES SPEC-033 (Architecture Hardening Validation)

---

### Knowledge Update

**Purpose**: Compare current state against baseline and update knowledge.

**Consumes**: Validated Evidence (from Validation SPECs)

**Produces**:
- Updated Knowledge Baseline
- Progress measurement
- New findings (if any)

**Key Sections**:
- Capability Re-evaluation
- Progress Measurement
- New Findings
- Updated Baseline

**Rule**: The baseline is a frozen snapshot, not an automatic update.
It may record "No changes from previous baseline."

**Example**: SIGES SPEC-064 (Knowledge Baseline Reassessment)

---

## Traceability

| From | To | Via |
|------|-----|-----|
| Assessment Finding | Architecture Decision | Design Question |
| Architecture Decision | Implementation Work Package | Work Package Scope |
| Execution Finding (Minor) | Design Refinement | Impact Analysis |
| Execution Finding (Major) | Architecture Adjustment | ADR Update |
| Validation Finding | Knowledge Update | Baseline Comparison |
| Knowledge Update | Next Assessment | Baseline Freeze |
