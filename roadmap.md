# Roadmap

> [!IMPORTANT]
> The airepo roadmap describes the planned evolution of the system from a CLI-based repository intelligence tool into a full AI-aware repository runtime.

![stage](https://img.shields.io/badge/project-stage%20evolving-blue)
![focus](https://img.shields.io/badge/focus-runtime%20intelligence-success)
![scope](https://img.shields.io/badge/scope-cli%20platform-black)

---

# Strategic Direction

airepo is being developed with a clear long-term objective:

> **Transform repositories into structured, AI-operable environments.**

The roadmap focuses on three expanding capabilities:

1. **Repository intelligence**
2. **AI-assisted development**
3. **multi-repository orchestration**

```mermaid
flowchart LR

Stage1["Repository Intelligence"]
Stage2["AI Development Layer"]
Stage3["Distributed Repo Intelligence"]

Stage1 --> Stage2
Stage2 --> Stage3
```

---

# Development Phases

The system is evolving through several major phases.

| Phase | Focus | Status |
|---|---|---|
CLI Foundation | command interface and artifact layer | in progress |
Runtime Intelligence | repository analysis and indexing | active |
AI Integration | prompt and context workflows | early |
Interactive Runtime | terminal UI and workflow automation | planned |
Distributed Intelligence | multi-repository coordination | future |

---

# Phase 1 — CLI Foundation

Goal: establish a stable command interface and artifact contract.

Core work:

- CLI command surface
- repository initialization
- artifact storage
- deterministic metadata generation

Key deliverables:

- `bootstrap`
- `inspect`
- `index`
- `context`
- `status`
- artifact system

```mermaid
flowchart TD

CLI["CLI Interface"]
Runtime["Runtime Core"]
Artifacts["Artifact System"]

CLI --> Runtime
Runtime --> Artifacts
```

---

# Phase 2 — Repository Intelligence

Goal: enable reliable understanding of repository structure.

Focus areas:

- repository inspection
- index generation
- artifact schema stability
- context bundle generation

Outputs:

```
repo-state.json
context-bundle.json
index-metadata.json
```

---

# Phase 3 — AI Development Layer

Goal: make repository intelligence usable by AI systems.

Planned features:

- prompt registry
- structured AI context generation
- automated prompt workflows
- repository summarization

```mermaid
flowchart LR

Runtime["airepo Runtime"]
Context["Context Bundles"]
Prompts["Prompt System"]
AI["AI Tools"]

Runtime --> Context
Context --> AI
Prompts --> AI
```

---

# Phase 4 — Interactive Runtime

Goal: improve developer interaction with repository intelligence.

Planned capabilities:

- terminal UI (TUI)
- repository exploration
- command palette
- runtime status dashboard
- artifact inspection

---

# Phase 5 — Multi-Repository Operations

Goal: support large environments with multiple repositories.

Capabilities:

- repository registry
- cross-repository inspection
- multi-repository indexing
- coordinated context generation

```mermaid
flowchart LR

Repo1["Repository A"]
Repo2["Repository B"]
Repo3["Repository C"]

Runtime["airepo Runtime"]

Repo1 --> Runtime
Repo2 --> Runtime
Repo3 --> Runtime
```

---

# Future Directions

The following areas are under exploration.

| Area | Description |
|---|---|
architecture inference | automatically infer project architecture |
dependency graphs | structured dependency intelligence |
plugin ecosystem | runtime extensions |
automation workflows | scripted repository reasoning |
AI feedback loops | AI-assisted code understanding |

---

# Non-Goals

The project intentionally avoids several areas.

| Not a Goal | Reason |
|---|---|
replacing Git | version control remains external |
build system management | handled by project tooling |
package management | outside airepo scope |

airepo focuses specifically on **repository intelligence and automation**.

---

# Milestone Tracking

Planned milestone progression.

- [x] CLI command surface
- [x] repository initialization
- [x] artifact system
- [ ] repository index maturity
- [ ] AI prompt workflows
- [ ] interactive runtime
- [ ] plugin architecture

---

# Project Trajectory

```mermaid
timeline
title airepo evolution

2025 : CLI prototype
2026 : runtime intelligence
2026 : AI integration
2027 : interactive runtime
Future : distributed repository intelligence
```

---

# Contribution Opportunities

Areas where contributors can accelerate development:

- artifact schema design
- runtime inspection logic
- repository indexing improvements
- prompt workflow tooling
- CLI usability improvements

---

# Related Pages

| Topic | Link |
|---|---|
Overview | [[overview]] |
Architecture | [[architecture]] |
CLI Reference | [[cli-reference]] |
Development | [[development]] |

---

> [!TIP]
> Contributors should read **[[development]]** to understand how to extend airepo.