<div align="center">

# Systems that turn intent into verified work

**AI agent infrastructure · product engineering · applied research · creative systems**

I build software that makes autonomous execution more useful, observable, and accountable — then put it to work on real products.

[Portfolio](https://www.jaysystems.dev) · [Explore projects](https://www.jaysystems.dev/work/)

</div>

---

## Current focus

My work has shifted from evaluating individual AI agents to engineering **systems that coordinate agents, verify their output, manage constrained resources, and deliver usable products.**

```mermaid
flowchart LR
    A[Intent] --> B[Structured mission]
    B --> C[Admission & dispatch]
    C --> D[Bounded execution]
    D --> E[Independent verification]
    E --> F{Evidence}
    F -->|Pass| G[Deliver]
    F -->|Fail| H[Revise or escalate]
    H --> B
```

The objective is to reduce human coordination overhead without surrendering control over cost, state, quality, or authority.

## Agent infrastructure

### LOTR — Local Operational Task Runner

**Local-first orchestration and workflow control plane**

A Windows-first orchestration system for scheduling project missions, governing execution, coordinating worker handoffs, and verifying artifacts against a durable, append-only ledger.

- Deterministic scheduling, mission succession, and crash recovery
- Process-contained execution, revision-pinned verification, and SHA-256 evidence binding
- Palantír command center for resource telemetry, queue state, and blocked-reason visibility
- Cross-agent handoffs, structured mission intake, and resource-aware admission
- Fail-closed provider safeguards governing quota, spending, and local GPU constraints

The current control plane supports bounded local verification. Frontier-provider dispatch remains gated pending reliable runtime and billing attestations.

**Python · SQLite · Windows · orchestration · verification · resource governance**

*Infrastructure in active development.*

### [Prompt Magic](https://promptmagic.jaysystems.dev)

**Prompt and specification engineering**

A structured lexicon, prompt composer, and review toolkit that turns ambiguous instructions into explicit objectives, constraints, acceptance criteria, and verification requirements. It includes an offline CLI and reusable, domain-specific operation vocabulary.

Rather than treating prompting as a collection of magic phrases, I approach it as a specification and interface-design problem.

---

## Products & applied engineering

| Project | What it does | Explore |
| --- | --- | --- |
| **BibleMap** | Immersive Scripture, history, geography, and art exploration; source-backed encounters, interactive maps, and cinematic storytelling. | [Web](https://biblemap.jaysystems.dev) · [Source](https://github.com/jayjz/biblemap) |
| **ShopClose** | HVAC closeout review workbench that surfaces possible invoice omissions with traceable note evidence and human review. | [Demo](https://shopclose.jaysystems.dev) · [Source](https://github.com/jayjz/shopclose) |
| **ThermalLedger / HVAC OpsForge** | Read-only operations co-pilot for scheduling, inventory, receivables, and risk triage, with explicit data provenance. | [Demo](https://hvacforge.streamlit.app/) · [Source](https://github.com/jayjz/hvac-ops-agent) |
| **Truck Ready HVAC** | Pre-departure parts readiness and offline checklist exports for technicians; a focused field workflow rather than a sprawling platform. | [Source](https://github.com/jayjz/truck-ready-hvac) |

These projects span deployed web experiences, bounded demonstrations, and active development. A functioning demo is not proof of production readiness, operational savings, or adoption.

## Creative engineering

### WIZARD Studios

**Computational cinema, visual storytelling, and repeatable media production**

I explore the intersection of mathematics, physics, philosophy, faith, and animation through original films and visual experiments.

- **Everything Is Fine** — an original rubber-hose animated satire of automation, bureaucracy, and modern life.
- **Mathematical cinema** — visual explorations of geometry, chaos, resonance, and other scientific ideas.
- **Production infrastructure** — reusable character assets, authored animation, deterministic compositing, frame-locked Foley, and automated media verification.

[Watch on YouTube](https://www.youtube.com/@frankensteinaibuildz)

## Research foundation

Earlier research continues to inform the infrastructure and products I build today.

| System | Research focus |
| --- | --- |
| [CipherLoop](https://github.com/jayjz/CipherLoop) / [TraceForge](https://github.com/jayjz/TraceForge) | Evidence-producing tool agents and independent evaluation. |
| [TEMPER](https://github.com/jayjz/TEMPER) | Specialist models, selective prediction, calibrated abstention, and the cost per verified correct decision. |
| [SHAD0W](https://github.com/jayjz/SHAD0W) | Causal quantitative research, chronological simulation, risk boundaries, and execution integrity. |
| [AetherForge](https://github.com/jayjz/aetherforge) | Admission control, backpressure, and resource governance for local inference. |
| [Crossinghouse](https://github.com/jayjz/crossinghouse) | Bounded model execution, deterministic checks, and selective escalation. |
| [Machine-Native Systems](https://github.com/jayjz/machine-native-systems) | Research into systems designed around machine-readable contracts, evidence, and verification. |

## Engineering principles

- **Separate proposal from authority.**
- **Make failure, uncertainty, and resource constraints observable.**
- **Preserve enough evidence for independent verification.**
- **Treat time, identity, and state as part of correctness.**
- **Do not confuse implementation, testing, deployment, and validated outcomes.**
- **Keep the claim no larger than the proof.**

My background in field operations informs the way I build: unreliable connectivity, incomplete information, operational handoffs, and resource constraints are normal conditions, not edge cases.

## Working stack

**Python · TypeScript · React · Next.js · FastAPI · Pydantic · SQLite · PostgreSQL · Streamlit · Expo · Docker · GitHub Actions · Ollama · Blender · FFmpeg**

---

<div align="center">

[**jaysystems.dev**](https://www.jaysystems.dev)

</div>
