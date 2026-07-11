# Governance Rules

## Overview

Governance Rules ensure consistent application of EDSE across teams
and projects. These rules are mandatory, not optional.

---

## Rule 1: Each SPEC Type Has Clear Inputs and Outputs

No SPEC produces everything. Each type contributes to the knowledge
transformation. Mixing types (e.g., Architecture producing code)
breaks the model.

**Enforcement**: SPEC review must verify that inputs and outputs
match the SPEC type definition.

---

## Rule 2: Architecture Does Not Produce Code

Architecture produces Decisions. Implementation executes those
Decisions. This separation ensures that design reasoning is
documented before implementation begins.

**Enforcement**: Architecture SPECs must not contain code,
migrations, or implementation changes.

---

## Rule 3: Implementation May Modify Architecture

When Execution Findings contradict design, the Impact Analysis
Gate determines the response. This is expected, not exceptional.

**Enforcement**: Every Execution Finding must go through
Impact Analysis before implementation continues.

---

## Rule 4: Validation Does Not Re-answer Questions

Validation verifies that answers obtained during Implementation
are correct. It does not re-answer Design Questions.

**Enforcement**: Validation SPECs must reference the Design
Questions they are verifying, not propose new ones.

---

## Rule 5: Knowledge Baseline Is Frozen

The baseline is a snapshot, not an automatic update. It may
record "No changes from previous baseline." This preserves
the integrity of the knowledge chain.

**Enforcement**: Baseline changes require explicit version
increment and justification.

---

## Rule 6: Design Refinements Link to Evidence

Every refinement must reference the Finding that triggered it.
This ensures traceability from Evidence to Decision.

**Enforcement**: Design Refinements without Evidence references
are rejected during review.

---

## Rule 7: Architecture Decisions Include Reasoning

Every Decision must follow the structure:
Evidence → Alternatives → Decision → Consequences.

This makes architecture auditable and reproducible.

**Enforcement**: Decisions without reasoning chain are
considered incomplete.

---

## Rule 8: Execution Findings Go Through Impact Analysis

Not every finding triggers an architecture change. Minor findings
are local refinements. Major findings require ADR updates.

**Enforcement**: Impact Analysis must be documented for
every Execution Finding.

---

## Rule 9: Decisions Are First-Class Entities

Decisions are not document sections. They have their own
lifecycle and structure. They connect SPECs across the
knowledge transformation model.

**Enforcement**: Decisions must be uniquely identified and
traceable across SPECs.

---

## Rule 10: Knowledge Is the Primary Asset

Evidence exists to justify Knowledge. Decisions exist to act
on Knowledge. Software exists to serve users. Knowledge is
at the center of the model.

**Enforcement**: Every SPEC must explain how it contributes
to the Knowledge Baseline.
