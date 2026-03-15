# Artifact System

> [!IMPORTANT]
> The **Artifact System** is the persistent intelligence layer used by airepo.  
> All runtime state, repository metadata, and AI context are stored as structured artifacts.

![runtime](https://img.shields.io/badge/runtime-artifacts-blue)
![format](https://img.shields.io/badge/format-json-success)
![location](https://img.shields.io/badge/location-.repo--intelligence-black)

---

# Overview

airepo does not store intelligence in memory alone.

Instead it persists deterministic metadata in a dedicated runtime directory:

```
.repo-intelligence/
```

This directory contains **machine-readable artifacts** that describe repository state.

---

# Artifact Directory Structure

Example runtime structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
├ context-bundle.json
├ ai-bootstrap-prompt.md
└ index
    └ index-metadata.json
```

---

# Artifact Architecture

```mermaid
flowchart TD

CLI["CLI Commands"]
Runtime["Runtime Core"]
Artifacts["Artifact Storage"]

RepoState["repo-state.json"]
RepoIndex["index-metadata.json"]
ContextBundle["context-bundle.json"]
Framework["framework-version.json"]

CLI --> Runtime
Runtime --> Artifacts

Artifacts --> RepoState
Artifacts --> RepoIndex
Artifacts --> ContextBundle
Artifacts --> Framework
```

---

# Artifact Design Principles

| Principle | Meaning |
|---|---|
Deterministic | identical repository states produce identical artifacts |
Stable Schema | artifact structure should not change frequently |
Machine Readable | artifacts must be structured data |
Portable | artifacts can be inspected outside airepo |

---

# Core Artifacts

## repo-state.json

Tracks the operational state of the repository.

Location:

```
.repo-intelligence/repo-state.json
```

Typical fields:

| Field | Description |
|---|---|
repository_root | absolute path to repository |
initialized | whether airepo is initialized |
last_inspected | timestamp of last inspection |
index_status | repository index state |

---

## framework-version.json

Tracks runtime version compatibility.

Location:

```
.repo-intelligence/framework-version.json
```

Purpose:

- runtime upgrade compatibility
- artifact schema tracking

---

## context-bundle.json

Stores AI-readable repository summaries.

Location:

```
.repo-intelligence/context-bundle.json
```

Used for:

- AI code assistants
- prompt-driven workflows
- repository summarization

---

## index/index-metadata.json

Stores structured repository index.

Location:

```
.repo-intelligence/index/index-metadata.json
```

Index contents include:

- file tree
- file types
- repository statistics
- language signals

---

# Artifact Lifecycle

Artifacts evolve as commands are executed.

```mermaid
flowchart LR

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

# Artifact Generation

Commands generate or update artifacts.

| Command | Artifact |
|---|---|
bootstrap | repo-state.json |
inspect | repo-state.json |
index | index-metadata.json |
context | context-bundle.json |

Example workflow:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
```

---

# Artifact Data Flow

```mermaid
sequenceDiagram

User->>CLI: run command
CLI->>Runtime: process operation
Runtime->>Artifacts: update metadata
Artifacts-->>Runtime: confirm write
Runtime-->>CLI: operation result
CLI-->>User: display output
```

---

# Artifact Schema Philosophy

Artifacts must remain stable so that:

- automation tools can rely on them
- AI models can parse them consistently
- external tools can inspect repository intelligence

> [!NOTE]
> Artifacts are **not intended to be edited manually**.

---

# Artifact Versioning

Runtime versions may introduce new artifact fields.

The following artifact tracks compatibility:

```
framework-version.json
```

Example fields:

| Field | Purpose |
|---|---|
runtime_version | airepo runtime version |
schema_version | artifact schema version |

---

# Artifact Validation

Commands that verify artifact integrity:

```bash
airepo status
airepo doctor
```

These commands check:

- artifact presence
- artifact schema validity
- runtime compatibility

---

# Artifact Safety

airepo guarantees:

- artifacts do not modify repository source files
- artifacts remain isolated in `.repo-intelligence`
- artifacts can be safely deleted and regenerated

---

# Artifact Reset

To regenerate artifacts:

```bash
airepo clean
airepo inspect
airepo index
airepo context
```

---

# Artifact Inspection

Artifacts are readable outside airepo.

Example:

```bash
cat .repo-intelligence/repo-state.json
```

Example output:

```json
{
  "repository_root": "/projects/my-app",
  "initialized": true,
  "last_inspected": "2026-03-15",
  "index_status": "complete"
}
```

---

# Operational Checklist

- [ ] repository initialized
- [ ] repo-state artifact present
- [ ] repository index generated
- [ ] context bundle available

---

# Related Pages

| Topic | Link |
|---|---|
Architecture Overview | [[architecture-overview]] |
Runtime Model | [[runtime-model]] |
Command Overview | [[command-overview]] |
Artifact Overview | [[artifact-overview]] |

---

<details>
<summary><strong>Future Artifact Types</strong></summary>

Planned artifacts include:

- repository dependency graph
- code ownership map
- architecture summaries
- prompt execution logs
- workflow automation metadata

</details>

---

> [!TIP]
> Continue to **[[artifact-overview]]** to see the individual artifact specifications.