# Architecture

> [!IMPORTANT]
> airepo is architected as a **layered repository intelligence system** with a stable CLI boundary, a runtime execution core, and a deterministic artifact layer.

![architecture](https://img.shields.io/badge/architecture-layered-success)
![runtime](https://img.shields.io/badge/runtime-python-blue)
![boundary](https://img.shields.io/badge/interface-stable-black)

---

## At a Glance

```mermaid
flowchart TB

User["User"]
CLI["CLI Interface"]
Runtime["Runtime Core"]
Artifacts["Artifact Layer"]
Repository["Repository"]

User --> CLI
CLI --> Runtime
Runtime --> Repository
Runtime --> Artifacts
```

airepo is designed around a simple rule:

> **Commands are public. Runtime logic is internal. Artifacts are the system of record.**

---

## System Layers

| Layer | Role | Primary Concern |
|---|---|---|
CLI Interface | public entrypoint | command stability |
Runtime Core | execution engine | repository intelligence operations |
Artifact Layer | persistent state | deterministic metadata |
Repository Surface | analysis target | source structure and project signals |

---

## Layered Model

```mermaid
flowchart LR

subgraph Interface
CLI["CLI Interface<br/>bin/airepo"]
end

subgraph Execution
Dispatcher["Command Routing"]
Runtime["Runtime Operations"]
end

subgraph Persistence
Artifacts[".repo-intelligence/"]
end

subgraph Target
Repo["Repository"]
end

CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Repo
Runtime --> Artifacts
```

---

## Architectural Intent

airepo is designed to solve a narrow but important problem:

- repositories are large
- repository structure is not AI-friendly
- raw source trees are expensive to reason over
- AI tools need structured context, not blind file dumping

The architecture therefore prioritizes:

- deterministic outputs
- separation of concerns
- minimal repository intrusion
- runtime extensibility

---

## Boundary Map

### Public Boundary

The public boundary is the CLI.

```bash
airepo <command>
```

This boundary must remain stable enough for:

- users
- scripts
- automation workflows
- future TUI or orchestration layers

### Internal Boundary

The runtime core may evolve as long as it preserves:

- command behavior
- artifact contracts
- expected outputs
- compatibility expectations

### Persistence Boundary

Persistent state is isolated to:

```text
.repo-intelligence/
```

This ensures repository intelligence stays outside application source code.

---

## Request Flow

```mermaid
sequenceDiagram

participant U as User
participant C as CLI
participant R as Runtime
participant P as Repository
participant A as Artifacts

U->>C: execute command
C->>R: dispatch operation
R->>P: inspect repository state
R->>A: write or update artifacts
A-->>R: confirm persistence
R-->>C: return result
C-->>U: display output
```

---

## Responsibilities by Layer

### 1. CLI Interface

**Purpose:** provide the stable operating surface.

Handles:

- command parsing
- argument interpretation
- user-facing invocation
- exit behavior

Does **not** own:

- indexing logic
- context generation logic
- artifact schema design

---

### 2. Runtime Core

**Purpose:** perform repository intelligence operations.

Handles:

- repository inspection
- artifact lifecycle management
- context generation
- indexing
- validation
- registry operations

Does **not** own:

- public UX guarantees beyond runtime outputs
- source code mutation
- version control responsibilities

---

### 3. Artifact Layer

**Purpose:** store structured intelligence about the repository.

Handles:

- persistent runtime state
- machine-readable metadata
- AI-consumable summaries
- version-compatible schema storage

Core expectation:

> artifacts must be safe to regenerate and easy to inspect.

---

### 4. Repository Surface

**Purpose:** provide raw material for analysis.

Signals include:

- file tree
- language hints
- dependency manifests
- project layout
- build/config conventions

The repository is **observed**, not rewritten.

---

## Architectural Contracts

| Contract | Description |
|---|---|
CLI Contract | command names and invocation patterns remain predictable |
Artifact Contract | core artifact locations and meanings remain stable |
Isolation Contract | runtime does not mutate application source files |
Determinism Contract | repeated operations on unchanged state should produce coherent outputs |

---

## Core Runtime Path

```mermaid
flowchart TD

Bootstrap["bootstrap"]
Inspect["inspect"]
Index["index"]
Context["context"]
Status["status"]

RepoState["repo-state.json"]
RepoIndex["index/index-metadata.json"]
ContextBundle["context-bundle.json"]

Bootstrap --> RepoState
Inspect --> RepoState
Index --> RepoIndex
Context --> ContextBundle
Status --> RepoState
Status --> RepoIndex
Status --> ContextBundle
```

---

## Information Model

airepo does not treat the repository as just “files on disk.”

It models the repository as a set of machine-usable signals:

| Signal Type | Example |
|---|---|
Structural | directories, modules, file organization |
Behavioral | command workflows, runtime state |
Semantic | context summaries, prompt inputs |
Operational | initialization state, index status |

This is why the architecture centers on **artifacts**, not one-off command output.

---

## Failure Containment

The architecture isolates failures by layer.

```mermaid
flowchart LR

CLIError["CLI Error"]
RuntimeError["Runtime Error"]
ArtifactError["Artifact Error"]
RepoError["Repository State Error"]

CLIError --> UserImpact["User-facing command failure"]
RuntimeError --> UserImpact
ArtifactError --> UserImpact
RepoError --> UserImpact
```

Typical containment strategy:

- invalid command → fail at CLI layer
- invalid repository state → fail in runtime validation
- missing artifacts → regenerate or report clearly
- corrupted artifact schema → diagnose via validation commands

---

## Extension Seams

The architecture intentionally leaves room for expansion.

### Likely extension points

- plugin hooks
- richer indexing engines
- background task orchestration
- TUI-backed runtime services
- multi-repository intelligence graphs

```mermaid
mindmap
  root((airepo))
    CLI
    Runtime
      Inspection
      Indexing
      Context Generation
      Validation
    Artifacts
      Repo State
      Context Bundle
      Index Metadata
    Extensions
      Plugins
      TUI
      Background Jobs
      Multi-Repo Graphs
```

---

## What This Architecture Avoids

> [!NOTE]
> The architecture is intentionally narrow.

airepo is **not** intended to become:

- a replacement for Git
- a build system
- a package manager
- a direct AI inference host

Its job is to create a **repository intelligence layer** that other systems can use.

---

## Decision Record

The current architecture reflects several deliberate decisions.

| Decision | Reason |
|---|---|
Keep CLI separate from runtime | preserves stable external interface |
Store metadata in artifacts | makes intelligence inspectable and reusable |
Use deterministic file outputs | supports automation and debugging |
Avoid source mutation | reduces operational risk |

---

## Architecture Review Checklist

- [ ] CLI remains stable
- [ ] runtime logic remains isolated
- [ ] artifact locations remain predictable
- [ ] repository source code stays untouched
- [ ] outputs remain machine-readable

---

## Reading Paths

### New users
- [[overview]]
- [[quickstart]]
- [[cli-reference]]

### Contributors
- [[development]]
- [[artifacts]]
- [[roadmap]]

### Runtime work
- [[cli-reference]]
- [[artifacts]]
- [[ai-integration]]

---

<details>
<summary><strong>Architectural Reading Note</strong></summary>

This page defines the **system structure**.

It does not attempt to document every command, artifact field, or workflow in detail. Those belong in their own reference pages. The goal here is to explain how the major parts of airepo fit together so future implementation work stays coherent instead of degenerating into command-by-command folklore, which is how tools become cursed.

</details>

---

> [!TIP]
> Continue to **[[artifacts]]** for the persistent data model, or **[[development]]** for contributor workflow and implementation guidance.