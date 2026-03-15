# airepo

> [!IMPORTANT]
> **airepo** is a terminal-native **AI repository control center** that adds a structured intelligence layer to any codebase.

![CLI](https://img.shields.io/badge/interface-terminal-black)
![runtime](https://img.shields.io/badge/runtime-python-blue)
![status](https://img.shields.io/badge/status-active-success)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Overview

airepo manages **repository intelligence**, **AI prompts**, and **structured repository metadata** directly from the command line.

Traditional tools manage code.  
airepo manages **knowledge about the codebase**.

This enables:

- AI-aware repositories
- prompt-driven development
- structured repository analysis
- multi-repository orchestration
- deterministic runtime artifacts

---

## Core Capabilities

| Capability | Description |
|---|---|
| Repository Intelligence | Structured metadata describing repository structure and behavior |
| AI Context Generation | Builds context bundles usable by LLM tools |
| Prompt Registry | Versioned prompt management |
| Artifact Tracking | Deterministic runtime artifacts |
| Repository Inspection | Structural analysis of repositories |
| Multi-Repository Control | Operate across multiple repositories |

---

## Quick Example

```bash title="Example CLI workflow"
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

This sequence:

1. initializes repository intelligence
2. analyzes repository structure
3. builds a repository index
4. generates an AI context bundle
5. verifies runtime state

---

## Architecture

```mermaid
flowchart TD

User --> CLI
CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts

Artifacts --> RepoState
Artifacts --> ContextBundle
Artifacts --> IndexMetadata
Artifacts --> FrameworkVersion
```

---

## Runtime Artifact System

All runtime data is stored in:

```
.repo-intelligence/
```

### Core Artifacts

| Artifact | Purpose |
|---|---|
| `repo-state.json` | Repository runtime state |
| `framework-version.json` | Runtime version metadata |
| `context-bundle.json` | AI context bundle |
| `index/index-metadata.json` | Repository index metadata |
| `ai-bootstrap-prompt.md` | Bootstrap prompt for AI tooling |

---

## Command Surface

| Command | Purpose |
|---|---|
| `bootstrap` | Initialize repository intelligence |
| `sync` | Sync repository metadata |
| `inspect` | Analyze repository |
| `inspect-all` | Analyze multiple repositories |
| `doctor` | Diagnose runtime issues |
| `prompt` | Manage prompt registry |
| `register` | Register repository |
| `list` | List registered repositories |
| `clean` | Remove generated artifacts |
| `sync-all` | Sync all repositories |
| `index` | Build repository index |
| `context` | Generate AI context bundle |
| `status` | Display runtime state |
| `help` | Display CLI help |

---

## Getting Started

### Initialize Repository Intelligence

```bash
airepo bootstrap
```

Creates:

```
.repo-intelligence/
```

---

### Inspect Repository

```bash
airepo inspect
```

Analyzes repository structure and metadata.

---

### Build Repository Index

```bash
airepo index
```

Creates a searchable repository index.

---

### Generate AI Context

```bash
airepo context
```

Builds a structured context bundle for AI tooling.

---

## System Layers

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

## Documentation

| Section | Description |
|---|---|
| [[Overview]] | System philosophy and architecture |
| [[Getting Started]] | Installation and first run |
| [[CLI Reference]] | Command documentation |
| [[Runtime Architecture]] | Internal system design |
| [[Artifacts]] | Runtime artifact specifications |
| [[AI Integration]] | Prompt system and AI workflows |
| [[Development]] | Extending airepo |
| [[Roadmap]] | Planned capabilities |

---

<details>
<summary>Design Goals</summary>

### airepo aims to make repositories:

- AI-operable  
- deterministic  
- self-describing  
- automation-friendly  

Repositories should function as **intelligent systems**, not static code folders.

</details>

---

## Project Vision

airepo transforms repositories into **structured AI-operable environments** capable of supporting:

- AI-assisted development
- prompt-driven workflows
- repository reasoning
- automated context generation

The result is a development environment where **AI tools can understand the repository instead of guessing about it.**