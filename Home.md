# airepo

> [!IMPORTANT]
> **airepo** is a terminal-native **AI repository control center** that adds a structured intelligence layer to a repository without modifying its source code.

![interface](https://img.shields.io/badge/interface-terminal-black)
![runtime](https://img.shields.io/badge/runtime-python-blue)
![focus](https://img.shields.io/badge/focus-repository%20intelligence-success)

---

## What airepo does

airepo observes a repository, generates structured metadata about it, and makes that metadata usable for:

- repository analysis
- AI context preparation
- repeatable development workflows
- future multi-repository operations

Instead of treating a repository as only a folder of files, airepo treats it as a system that can be **described, indexed, and reasoned about**.

---

## Operating Model

```mermaid
flowchart LR

Repo["Repository"]
Runtime["airepo Runtime"]
Artifacts[".repo-intelligence/"]
AI["AI / Automation Workflows"]

Repo --> Runtime
Runtime --> Artifacts
Artifacts --> AI
```

The repository remains the source of truth.  
The artifact layer becomes the intelligence layer.

---

## Why it exists

Modern repositories are difficult for AI systems to interpret reliably because:

- raw source trees are large
- important files are unevenly distributed
- context windows are limited
- ad hoc prompts lose structure quickly

airepo reduces that chaos by generating **deterministic repository intelligence artifacts**.

---

## Fastest Path

If you want results immediately, run:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
```

This creates and populates:

```text
.repo-intelligence/
```

Typical output:

```text
.repo-intelligence/
├── repo-state.json
├── framework-version.json
├── context-bundle.json
└── index/
    └── index-metadata.json
```

---

## What this wiki covers

This wiki is intentionally compact.

| Page | Purpose |
|---|---|
[[quickstart]] | get airepo running in a real repository |
[[cli-reference]] | command surface and usage contracts |
[[architecture]] | system structure, boundaries, and flow |
[[artifacts]] | persistent data model and generated files |
[[ai-integration]] | how repository intelligence supports AI workflows |
[[development]] | contributor workflow and implementation guidance |
[[roadmap]] | project direction and planned capabilities |

---

## Reading Paths

### I just want to use it
1. [[quickstart]]
2. [[cli-reference]]

### I want to understand how it works
1. [[architecture]]
2. [[artifacts]]
3. [[ai-integration]]

### I want to build on it
1. [[development]]
2. [[roadmap]]

---

## Core Principle

> [!NOTE]
> airepo does **not** replace Git, your build system, or your package manager.

Its role is narrower and more useful:

> **prepare structured repository intelligence that humans, automation, and AI systems can actually use.**

---

## System Snapshot

```mermaid
sequenceDiagram

participant U as User
participant C as CLI
participant R as Runtime
participant P as Repository
participant A as Artifacts

U->>C: run airepo command
C->>R: dispatch operation
R->>P: inspect repository
R->>A: write intelligence artifacts
A-->>C: structured results
C-->>U: output / status
```

---

## Current Scope

airepo currently centers on:

- repository inspection
- index generation
- AI context preparation
- artifact-driven runtime state

It is intentionally **not** trying to be:

- a Git replacement
- a package manager
- a build orchestrator
- a model host

A tool with boundaries has a fighting chance of staying useful.

---

## Quick Start Checklist

- [ ] run `airepo bootstrap`
- [ ] run `airepo inspect`
- [ ] run `airepo index`
- [ ] run `airepo context`
- [ ] verify `.repo-intelligence/` exists

---

<details>
<summary><strong>Design Philosophy</strong></summary>

airepo is designed around a simple idea:

**make repository understanding explicit.**

Instead of forcing every workflow to rediscover structure from scratch, airepo creates reusable artifacts that describe repository state in a machine-readable form. This improves consistency, reduces wasted context, and makes higher-level automation possible without turning the runtime into a bloated mess.

</details>

---

## Start Here

> [!TIP]
> Begin with **[[quickstart]]** to initialize airepo in a repository and generate the first intelligence artifacts.