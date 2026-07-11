# EDSE — Evidence-Driven Software Evolution

**Knowledge Evolution Model for Evidence-Driven Software Development**

EDSE is a methodology that models how knowledge transforms during software evolution. It describes what developers do, but more importantly, how knowledge evolves through the development process.

---

## Core Idea

> **Evidence is the mechanism. Knowledge is the asset. Decisions are the driver. Software is the vehicle.**

---

## Two Simultaneous Cycles

EDSE operates through two coupled cycles:

**Engineering Cycle** — produces software:
```
Expectation → Implementation → Software → Validation
```

**Epistemological Cycle** — produces knowledge:
```
Expectation → Observation → Evidence → Knowledge
```

Every implementation activity produces both software and knowledge.
Knowledge feeds back into new decisions, creating continuous learning.

---

## Repository Structure

```
edse-methodology/
├── docs/                    # Methodology documentation
│   ├── philosophy.md        # Why EDSE exists
│   ├── glossary.md          # Core concepts
│   ├── knowledge-evolution-model.md
│   ├── spec-metamodel.md
│   ├── artifact-model.md
│   ├── governance-rules.md
│   └── applying-edse.md
├── templates/               # Reusable templates
│   ├── assessment-spec.md
│   ├── architecture-spec.md
│   ├── implementation-spec.md
│   ├── validation-spec.md
│   ├── knowledge-update-spec.md
│   ├── adr.md
│   └── evidence.md
├── examples/                # Real-world applications
│   └── siges/
│       └── case-study.md
├── CHANGELOG.md
├── LICENSE (MIT)
└── README.md
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [Philosophy](docs/philosophy.md) | Why EDSE exists |
| [Glossary](docs/glossary.md) | Core concepts (6 terms) |
| [Knowledge Evolution Model](docs/knowledge-evolution-model.md) | How knowledge transforms |
| [SPEC Metamodel](docs/spec-metamodel.md) | What each SPEC type produces |
| [Artifact Model](docs/artifact-model.md) | Artifact definitions and flow |
| [Governance Rules](docs/governance-rules.md) | Rules that govern the methodology |
| [Applying EDSE](docs/applying-edse.md) | How to use EDSE in a project |

---

## Templates

| Template | For SPEC Type |
|----------|---------------|
| [Assessment](templates/assessment-spec.md) | Discovery and knowledge generation |
| [Architecture](templates/architecture-spec.md) | Design decisions |
| [Implementation](templates/implementation-spec.md) | Execution with research |
| [Validation](templates/validation-spec.md) | Evidence verification |
| [Knowledge Update](templates/knowledge-update-spec.md) | Baseline refresh |
| [ADR](templates/adr.md) | Architecture Decision Record |
| [Evidence](templates/evidence.md) | Evidence collection |

---

## Version

**Current**: v1.1.0

See [CHANGELOG.md](CHANGELOG.md) for details.

---

## License

MIT
