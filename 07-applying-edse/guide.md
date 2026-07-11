# Applying EDSE

## Overview

This guide explains how to apply EDSE to a software evolution project.
It is not a step-by-step tutorial. It is a framework for thinking
about software evolution as knowledge transformation.

---

## When to Use EDSE

EDSE is appropriate when:

- The product evolves continuously (not one-time builds)
- Knowledge accumulation matters (not just feature delivery)
- Decisions need to be auditable and justifiable
- The team wants to learn from implementation experience
- Regulatory or compliance requirements demand traceability

---

## Starting Point

### Option A: Start with Assessment

When the product state is unknown or poorly understood.

1. Conduct Assessment (SPEC type: Assessment)
2. Produce Findings and Knowledge
3. Design Architecture based on Knowledge (SPEC type: Architecture)
4. Implement Decisions (SPEC type: Implementation)
5. Validate results (SPEC type: Validation)
6. Update Knowledge Baseline (SPEC type: Knowledge Update)

### Option B: Start with Architecture

When Knowledge Baseline already exists from previous work.

1. Design Architecture based on existing Knowledge
2. Implement Decisions
3. Validate results
4. Update Knowledge Baseline

### Option C: Start with Implementation

When Architecture Decisions already exist.

1. Implement Decisions
2. Capture Execution Findings
3. Apply Impact Analysis
4. Validate results
5. Update Knowledge Baseline

---

## SPEC Lifecycle

Every initiative follows the same lifecycle:

```
Assessment (optional)
        ↓
Architecture
        ↓
Implementation
        ↓
Validation
        ↓
Knowledge Update
        ↓
Baseline Freeze
```

The baseline is a frozen snapshot, not an automatic update.

---

## Execution Research

During Implementation, each Work Package should include
Execution Research:

1. **Design Questions**: What must we decide during implementation?
2. **Hypotheses**: What do we believe before execution?
3. **Execution**: What was actually done?
4. **Observations**: What was observed?
5. **Findings**: What do observations mean?
6. **Design Refinements**: Did the design change? Why?
7. **Decisions**: What was decided?
8. **Evidence**: What evidence was produced?
9. **Conclusion**: What was learned?

This captures knowledge generated during implementation,
which is the unique contribution of EDSE.

---

## Impact Analysis

When an Execution Finding is discovered:

1. **Analyze Impact**: Does this affect the architecture?
2. **Minor Impact**: Document as Design Refinement, continue
3. **Major Impact**: Create/update ADR, adjust Architecture
4. **Update Knowledge**: Feed findings back into Knowledge Baseline

---

## Knowledge Baseline Management

The Knowledge Baseline is the cumulative memory of the project.

- **Version**: Increment when baseline changes
- **Freeze**: Explicitly freeze after each Knowledge Update
- **Compare**: Measure progress against previous baseline
- **Document**: Record what changed and why

---

## Common Patterns

### Pattern 1: Discovery During Implementation

```
Implementation reveals new information
        ↓
Execution Finding
        ↓
Impact Analysis (Major)
        ↓
Architecture Adjustment
        ↓
ADR Update
        ↓
Knowledge Update
```

### Pattern 2: Continuous Evolution

```
Baseline v1
        ↓
Architecture → Implementation → Validation
        ↓
Knowledge Update
        ↓
Baseline v2
        ↓
Architecture → Implementation → Validation
        ↓
Knowledge Update
        ↓
Baseline v3
```

### Pattern 3: Parallel Initiatives

```
Foundation (permanent)
        ↓
Governance Initiative 1
        ↓
Governance Initiative 2
        ↓
Business Initiative 1
        ↓
Knowledge Update
        ↓
Baseline Freeze
```

---

## Anti-patterns

### Anti-pattern 1: Skipping Assessment

Starting Architecture without Knowledge leads to
design decisions based on assumptions, not evidence.

### Anti-pattern 2: Mixing SPEC Types

Architecture producing code, or Implementation designing
architecture, breaks the knowledge transformation model.

### Anti-pattern 3: Ignoring Execution Findings

Not capturing knowledge generated during implementation
loses the unique value of EDSE.

### Anti-pattern 4: Auto-updating Baseline

Automatically updating the baseline without explicit
freeze breaks the knowledge chain.
