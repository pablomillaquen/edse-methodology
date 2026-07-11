# SPEC-XXX — [Title]

**Layer**: [Foundation | Governance | Business | Knowledge]
**Type**: Validation
**Created**: [DATE]
**Status**: Draft
**Depends on**: [Implementation SPEC that produced Software]

---

## Context

[What Software is being validated? What Claims are being audited?]

**Key principle**: Validation does not create new evidence. It establishes
which claims are supported by existing evidence.

---

## Claims to Validate

*Rule: Claims are assertions about the system that must be supported by
Evidence. Each Claim is independent and testable.*

| ID | Claim | Source | Status |
|----|-------|--------|--------|
| C-XXX.1 | [Assertion about the system] | [DEC-XXX.Y] | [To be validated] |

---

## Validation Protocols

*Rule: Each Validation Protocol is a laboratory protocol that validates
one or more Claims. It is not a checklist of Acceptance Criteria —
it is a sequence of Evidence Collection and Assessment steps.*

### VP-XXX.1: [Validation Protocol Title]

**Claims**: C-XXX.1

**Validation Protocol**:
1. [Step 1: Inspect/Run/Review/Verify]
2. [Step 2: Inspect/Run/Review/Verify]
3. [Step 3: Inspect/Run/Review/Verify]

**Evidence Sources**:
- [What evidence types are used?]

---

## Validation Methodology

### Evidence Sufficiency

*Rule: The central question in Validation is not "Is this correct?" but
"Is this evidence sufficient to support the Claim?"*

| Assessment | Description |
|------------|-------------|
| **Validated** | Evidence is sufficient to support the Claim |
| **Partially Validated** | Evidence partially supports the Claim, but gaps remain |
| **Refuted** | Evidence contradicts the Claim |
| **Insufficient** | No Evidence available to assess the Claim |

### Evidence Sufficiency Assessment

| Claim | Evidence Collected | Sufficient? | Assessment |
|-------|-------------------|-------------|------------|
| C-XXX.1 | [To be filled] | [Yes/No] | [To be validated] |

---

## Expected Outcomes

| ID | Derived From | Expected Outcome |
|----|--------------|------------------|
| EO-XXX.1 | C-XXX.1 | [What the Claim expects to be true] |

---

## Execution Questions

*Rule: These questions arise during validation, not during design.
They ask "What happened?" not "What should we do?"*

| ID | Question |
|----|----------|
| EQ-XXX.1 | Is evidence sufficient to affirm [Claim]? |

---

## Validation Execution

**Activities**:
[To be filled during validation]

**Commands Executed**:
[To be filled during validation]

**Tests Executed**:
[To be filled during validation]

**Commits**:
[To be filled during validation]

---

## Observations

| ID | Observation |
|----|-------------|
| OBS-XXX.1 | [To be filled — objective description only] |

---

## Evidence

| ID | Type | Description | Location |
|----|------|-------------|----------|
| EV-XXX.1 | [test/audit] | [What was produced] | [Where] |

---

## Validated Findings

*Rule: Validated Findings are not discoveries. They are confirmed knowledge.
Each Validated Finding states what the evidence allows us to affirm.*

| ID | Validated Finding | Evidence | Confidence |
|----|-------------------|----------|------------|
| VF-XXX.1 | [What the evidence allows us to affirm] | EV-XXX.1 | [High/Medium/Low] |

---

## Expected Outcomes Verification

| Expected Outcome | Status | Evidence |
| ---------------- | ------ | -------- |
| EO-XXX.1 | [Confirmed / Refuted / Partial] | [Which Evidence supports this] |

---

## Decision

| ID | Type | Decision | Justification |
|----|------|----------|---------------|
| [DEC-XXX.Y] | [Local/Architectural] | [What was decided] | [Why] |

---

## Conclusion

[What was validated? How does this affect the Knowledge Baseline?]

---

## Knowledge Baseline Connection

[Which Claims from which SPECs were validated?]

---

## Validation Connection

This SPEC produces **Validated Claims** that [next SPEC] will use to update
the Knowledge Baseline.

---

## EDSE Cycle Position

```
Implementation
    ↓
Evidence
    ↓
Validation          ← THIS SPEC
    ↓
Validated Claims    ← OUTPUT
    ↓
Knowledge Update
    ↓
Knowledge Baseline
```

**Key principle**: Evidence doesn't change. What changes is our degree
of confidence in the assertions built on that evidence.
