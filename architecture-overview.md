# Architecture Overview

> [!IMPORTANT]
> airepo is designed as a **layered runtime system** that separates the user interface, command routing, repository intelligence logic, and persistent artifacts.

![architecture](https://img.shields.io/badge/architecture-layered-success)
![runtime](https://img.shields.io/badge/runtime-python-blue)
![interface](https://img.shields.io/badge/interface-cli-black)

---

# System Architecture

airepo operates through a deterministic runtime pipeline:

```mermaid
flowchart TD

User["User"]
CLI["CLI Interface (bin/airepo)"]
Dispatcher["Command Dispatcher"]
Runtime["Runtime Core"]
Artifacts["Artifact System (.repo-intelligence)"]

User --> CLI
CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts
```

Each layer has a clearly defined responsibility.

---

# Layer Responsibilities

| Layer | Responsibility |
|---|---|
CLI Interface | Public command interface |
Command Dispatcher | Routes commands to runtime handlers |
Runtime Core | Executes repository intelligence operations |
Artifact System | Stores persistent structured metadata |

---

# CLI Interface

The CLI acts as the **stable public interface** for airepo.

Location:

```bash
bin/airepo
```

Responsibilities:

- command parsing
- command routing
- argument validation
- interface stability

Example commands:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

> [!NOTE]
> The CLI layer should remain stable even if internal runtime implementations change.

---

# Command Dispatcher

The dispatcher maps commands to runtime operations.

```mermaid
flowchart TD

Command["CLI Command"]
Dispatcher["Command Dispatcher"]

Bootstrap["bootstrap handler"]
Inspect["inspect handler"]
Index["index handler"]
Context["context handler"]

Command --> Dispatcher
Dispatcher --> Bootstrap
Dispatcher --> Inspect
Dispatcher --> Index
Dispatcher --> Context
```

Dispatcher responsibilities:

- map commands to handlers
- validate parameters
- invoke runtime functions

---

# Runtime Core

The runtime core performs the **actual intelligence operations**.

Responsibilities include:

- repository inspection
- artifact generation
- index construction
- context bundle creation
- registry management

```mermaid
flowchart TD

Runtime["Runtime Core"]

Inspect["Repository Inspection"]
Index["Repository Indexing"]
Context["Context Bundle Generation"]
Artifacts["Artifact Management"]

Runtime --> Inspect
Runtime --> Index
Runtime --> Context
Runtime --> Artifacts
```

---

# Artifact System

airepo persists structured runtime data inside:

```bash
.repo-intelligence/
```

Example directory structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
├ context-bundle.json
├ ai-bootstrap-prompt.md
└ index
    └ index-metadata.json
```

Artifacts must be:

- deterministic
- machine-readable
- version-stable

---

# Artifact Lifecycle

```mermaid
flowchart TD

Bootstrap["bootstrap"]
Inspect["inspect"]
Index["index"]
Context["context"]

RepoState["repo-state.json"]
RepoIndex["index-metadata.json"]
ContextBundle["context-bundle.json"]

Bootstrap --> RepoState
Inspect --> RepoState
Index --> RepoIndex
Context --> ContextBundle
```

---

# Data Flow

```mermaid
sequenceDiagram

User->>CLI: Run command
CLI->>Dispatcher: Parse command
Dispatcher->>Runtime: Execute operation
Runtime->>Artifacts: Update metadata
Artifacts-->>CLI: Return status
CLI-->>User: Output result
```

---

# Runtime Guarantees

airepo enforces the following guarantees:

| Guarantee | Meaning |
|---|---|
Deterministic artifacts | identical inputs produce identical artifacts |
Stable schema | artifact structure must remain consistent |
Machine readability | artifacts must be JSON or structured text |
Minimal repository impact | runtime data stored outside source code |

---

# Repository Integration

airepo integrates with repositories without modifying source code.

```mermaid
graph LR

Repo["Repository"]
Git["Git"]
Code["Source Code"]

Runtime["airepo Runtime"]
Artifacts["Runtime Artifacts"]

Repo --> Git
Repo --> Code
Repo --> Runtime
Runtime --> Artifacts
```

---

# Design Principles

- layered architecture
- deterministic metadata
- stable CLI interface
- extensible runtime core
- AI-oriented repository modeling

---

# Architectural Goals

- enable AI reasoning about repositories
- provide deterministic repository intelligence
- support multi-repository orchestration
- enable prompt-driven development workflows

---

# Operational Checklist

Before running advanced commands:

- [ ] repository initialized with `bootstrap`
- [ ] repository inspected
- [ ] repository index generated
- [ ] context bundle created

---

# Related Pages

| Topic | Link |
|---|---|
What is airepo | [[what-is-airepo]] |
Quickstart | [[quickstart]] |
Command Overview | [[command-overview]] |
Runtime Model | [[runtime-model]] |

---

<details>
<summary><strong>Future Architecture Extensions</strong></summary>

Planned architectural expansions include:

- interactive TUI runtime
- plugin system
- background job orchestration
- distributed repository intelligence
- AI workflow automation

</details>

---

> [!TIP]
> Continue to **[[quickstart]]** to see how airepo is used in practice.
```