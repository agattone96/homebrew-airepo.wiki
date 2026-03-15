# What is airepo

> [!IMPORTANT]
> **airepo** is a terminal-native **AI repository control center** that transforms repositories into **structured AI-operable systems**.

![runtime](https://img.shields.io/badge/runtime-python-blue)
![interface](https://img.shields.io/badge/interface-terminal-black)
![architecture](https://img.shields.io/badge/architecture-layered-success)

---

# Overview

airepo introduces a **repository intelligence layer** that allows AI tools and automation systems to understand and operate on a codebase.

Traditional tools treat repositories as **files and commits**.

airepo treats repositories as **structured knowledge systems**.

---

# Core Concept

Repositories normally contain:

- source code
- configuration files
- commit history

airepo adds:

- repository intelligence
- deterministic metadata
- AI context bundles
- prompt registries
- repository indexes

These are stored in a dedicated runtime directory:

```bash
.repo-intelligence/
```

---

# Architecture Concept

```mermaid
flowchart TD

User --> CLI
CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts

Artifacts --> RepoState
Artifacts --> ContextBundle
Artifacts --> RepoIndex
Artifacts --> PromptRegistry
```

---

# Repository Intelligence

Repository intelligence represents **structured knowledge about the repository**.

Examples include:

| Intelligence Type | Example |
|---|---|
| Structure | file tree |
| Language detection | Python, Go, Rust |
| Dependency mapping | package managers |
| Development patterns | build scripts |
| Runtime metadata | repository state |

---

# Why airepo Exists

Modern AI tools struggle with repositories because:

- repositories are unstructured
- context windows are limited
- dependency relationships are unclear
- prompts are inconsistent

airepo solves this by creating a **deterministic intelligence layer**.

---

# What airepo Adds to a Repository

```mermaid
graph LR

Repo["Repository"]
Git["Git History"]
Code["Source Code"]

AI["AI Tooling"]
Context["Context Bundles"]
Index["Repository Index"]

Repo --> Git
Repo --> Code
Repo --> Context
Repo --> Index
Repo --> AI
```

---

# Runtime Directory

airepo stores runtime data in:

```
.repo-intelligence/
```

Example structure:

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

# Core Capabilities

| Capability | Description |
|---|---|
| Repository Inspection | Analyze repository structure |
| Artifact Generation | Create deterministic metadata |
| AI Context Bundles | Structured context for AI |
| Prompt Registry | Manage AI prompts |
| Multi-repo Coordination | Operate across repositories |

---

# What airepo is NOT

> [!NOTE]

airepo does **not** replace:

- Git
- package managers
- build tools

Instead it operates **alongside existing tooling**.

---

# Example Workflow

```bash title="Typical airepo session"
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

Steps performed:

- initialize repository intelligence
- analyze repository structure
- build repository index
- generate AI context
- verify runtime state

---

# System Layers

```mermaid
graph TD

CLI["CLI Interface"]
Dispatcher["Command Dispatcher"]
Runtime["Runtime Core"]
Artifacts["Artifact Layer"]

CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts
```

---

# Key Principles

- deterministic artifacts
- machine-readable metadata
- AI-friendly repository structure
- minimal disruption to existing workflows

---

# Operational Checklist

- [ ] repository initialized with `bootstrap`
- [ ] repository inspected
- [ ] repository indexed
- [ ] AI context bundle generated

---

# Related Pages

| Topic | Link |
|---|---|
Architecture Overview | [[architecture-overview]]
Quickstart | [[quickstart]]
Command Overview | [[command-overview]]
Runtime Model | [[runtime-model]]

---

<details>
<summary><strong>Design Philosophy</strong></summary>

airepo assumes the future of development involves:

- AI reasoning about codebases
- structured repository knowledge
- deterministic artifact generation
- prompt-driven workflows

Repositories must evolve from **file collections** into **intelligent systems**.

</details>

---

> [!TIP]
> Continue to [[architecture-overview]] to understand how the runtime system works internally.