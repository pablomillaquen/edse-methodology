# Case Studies

## Overview

This section contains real-world applications of EDSE.
Each case study demonstrates how the methodology was applied
and what was learned.

---

## SIGES — Medical Equipment Management System

### Context

SIGES is a web and mobile application for managing medical equipment
in hospitals and clinics. It handles maintenance, service requests,
inventory, and regulatory compliance.

**Stack**: Laravel 11 (API), Angular 20 (Web), Ionic 8 (Mobile)
**Scale**: 50 Controllers, 48 Models, 102 Migrations
**Compliance**: Ley 21.719 (Data Protection), Healthcare Accreditation

### Application

EDSE was applied to SIGES through 30+ SPECs across Stage 3 and Stage 4.

### Key Findings

#### SPEC-030: Capability-Based Governance Assessment

**Type**: Assessment
**Findings**: 21
**Knowledge**: 22 capabilities assessed, 17% complete, 36% partial, 47% missing

This Assessment established the Knowledge Baseline for all subsequent work.

#### SPEC-031: Architecture Hardening Design

**Type**: Architecture
**Decisions**: 5 (Policy classes, Interceptors, Relations, Schema)
**Design Refinements**: 3 (Printer domain entity, PrintJob FK)

This Architecture consumed SPEC-030 Knowledge to produce Decisions.

### Methodological Discoveries

#### Execution Research Gap

During SPEC-035 (Technical Debt Implementation), a gap was discovered:

- Evidence existed (commits, migrations, tests)
- But evidence did not automatically transform into knowledge
- The process lacked research discipline during implementation

**Response**: Created Execution Research Model to capture knowledge
generated during implementation.

**EDSE Principle Applied**: Evidence-driven improvement of the process itself.

#### Chronological Integrity

An Architecture SPEC referenced evidence from a future Implementation SPEC.

**Response**: Removed the reference. Architecture SPECs cannot depend
on future evidence. The correct flow is:
Architecture → Implementation → Execution Findings → Architecture Adjustment

**EDSE Principle Applied**: Knowledge flows forward, not backward.

### Results

| Metric | Before EDSE | After EDSE |
|--------|-------------|------------|
| Policy Classes | 1 | 10 designed |
| Interceptors | 0 | 4 designed |
| Broken Relations | 3 | Resolved |
| Knowledge Baseline | None | Frozen |
| Decision Traceability | None | Full chain |

### Lessons Learned

1. **Assessment is essential**: Starting without Knowledge leads to
   design decisions based on assumptions.

2. **Execution Research captures unique knowledge**: Implementation
   generates discoveries that would be lost without explicit capture.

3. **Impact Analysis prevents ADR spam**: Not every finding needs
   an architecture change.

4. **Knowledge Baseline is cumulative**: Each iteration builds on
   previous knowledge, not starts from scratch.

5. **EDSE applies to itself**: The methodology was improved using
   its own principles (evidence → knowledge → decision → improvement).

---

## Future Case Studies

This section will be updated as EDSE is applied to new projects.
Each case study will demonstrate different aspects of the methodology.
