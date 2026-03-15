# airepo — System Overview

> [!IMPORTANT]
> **airepo** turns a repository into an **AI-operable system** by introducing a structured intelligence layer alongside the source code.

![runtime](https://img.shields.io/badge/runtime-python-blue)
![interface](https://img.shields.io/badge/interface-cli-black)
![architecture](https://img.shields.io/badge/design-layered-success)

---

# Orientation

Most developer tools interact with repositories through:

- files
- commits
- dependency manifests

AI systems struggle with repositories because this information is **not organized for machine reasoning**.

airepo introduces a structured intelligence layer that describes the repository in a deterministic way.

```
Repository
   │
   ├── Source code
   ├── Git history
   │
   └── airepo intelligence layer
```

The intelligence layer is stored in:

```
.repo-intelligence/
```

---

# Mental Model

Think of airepo as **a runtime that observes and describes the repository**.

```mermaid
graph LR

Repo["Repository"]
Runtime["airepo Runtime"]
Artifacts["Repository Intelligence"]
AI["AI Tools"]

Repo --> Runtime
Runtime --> Artifacts
Artifacts --> AI
```

The runtime analyzes the repository and generates structured artifacts.

These artifacts allow tools — including AI systems — to **understand the repository without scanning the entire codebase**.

---

# What airepo Actually Does

Instead of modifying your project, airepo builds metadata about it.

| Function | Result |
|---|---|
Repository inspection | structural understanding |
Index generation | navigable repository map |
Context generation | AI-readable repository summary |
Artifact management | persistent intelligence layer |

---

# System Boundary

airepo intentionally stays **outside the repository source code**.

```mermaid
flowchart LR

Code["Source Code"]
Git["Git History"]

Runtime["airepo Runtime"]
Artifacts[".repo-intelligence"]

Code --> Runtime
Git --> Runtime
Runtime --> Artifacts
```

This ensures:

- no interference with build systems
- no changes to source files
- safe artifact regeneration

---

# Operational Snapshot

A repository becomes airepo-enabled in four commands.

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
```

These commands create a structured description of the repository.

---

# Intelligence Layer

The intelligence layer contains structured runtime artifacts.

```
.repo-intelligence/
```

Typical structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
├ context-bundle.json
└ index
    └ index-metadata.json
```

Each artifact represents a different part of the repository's intelligence model.

---

# Information Flow

```mermaid
sequenceDiagram

User->>CLI: run airepo command
CLI->>Runtime: execute operation
Runtime->>Repository: inspect structure
Runtime->>Artifacts: generate metadata
Artifacts-->>CLI: operation results
CLI-->>User: output
```

---

# Design Priorities

airepo follows several architectural principles.

| Principle | Meaning |
|---|---|
Deterministic | artifacts must be reproducible |
Minimal intrusion | source code remains untouched |
Machine-readable | artifacts structured for automation |
Composable | runtime can be extended |

---

# What airepo Enables

Once the intelligence layer exists, tools can:

- analyze repository structure quickly
- generate accurate prompts for AI systems
- automate repository reasoning tasks
- coordinate operations across repositories

---

# Reading Path

If you're new to airepo, continue with:

| Step | Page |
|---|---|
1 | [[quickstart]] |
2 | [[cli-reference]] |
3 | [[architecture]] |
4 | [[artifacts]] |

---

<details>
<summary><strong>Why the Intelligence Layer Exists</strong></summary>

Large repositories contain thousands of files and complex relationships.

AI systems typically operate with limited context windows.

airepo bridges this gap by generating a structured representation of the repository that can be consumed efficiently by automation and AI tools.

</details>

---

> [!TIP]
> Continue to **[[quickstart]]** to initialize airepo in a repository.