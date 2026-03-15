# airepo

**airepo** is a terminal-native AI repository control center.

It manages repository intelligence, AI prompts, and structured repository metadata directly from the CLI while preserving a deterministic artifact system.

airepo does not replace Git.  
It introduces an **AI-operable intelligence layer** alongside the repository.

---

# Core Capabilities

| Capability | Description |
|---|---|
| Repository Intelligence | Maintains structured metadata describing repository structure and behavior |
| AI Context Generation | Builds context bundles usable by LLM tools |
| Multi-Repository Control | Manage multiple repositories from one CLI |
| Prompt Registry | Store and manage versioned prompts |
| Artifact Tracking | Deterministic runtime artifacts stored in `.repo-intelligence` |
| Repository Analysis | Inspect repository structure, dependencies, and activity |

---

# Example Session

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

This sequence initializes repository intelligence, analyzes the codebase, builds a structured index, generates an AI-ready context bundle, and verifies runtime state.

---

# Architecture Snapshot

```
User
 │
 ▼
CLI (bin/airepo)
 │
 ▼
Command Dispatcher
 │
 ▼
Python Runtime Core
 │
 ▼
.repo-intelligence
 │
 ├ repo-state.json
 ├ context-bundle.json
 ├ index-metadata.json
 ├ framework-version.json
 └ ai-bootstrap-prompt.md
```

---

# Runtime Artifact System

airepo stores all structured runtime data inside a dedicated intelligence directory.

```
.repo-intelligence/
```

Core artifacts include:

| Artifact | Purpose |
|---|---|
| `repo-state.json` | Repository runtime state |
| `framework-version.json` | Runtime version metadata |
| `context-bundle.json` | AI context bundle |
| `index/index-metadata.json` | Repository index metadata |
| `ai-bootstrap-prompt.md` | Initial AI repository prompt |

Artifacts are machine-readable and deterministic.

---

# Command Surface

| Command | Purpose |
|---|---|
| bootstrap | Initialize airepo intelligence |
| sync | Sync repository metadata |
| inspect | Analyze repository |
| inspect-all | Analyze multiple repositories |
| doctor | Diagnose runtime issues |
| prompt | Manage prompt registry |
| register | Register repository |
| list | List registered repositories |
| clean | Remove generated artifacts |
| sync-all | Sync all repositories |
| index | Build repository index |
| context | Generate AI context bundle |
| status | Show runtime state |
| help | Display CLI help |

---

# How airepo Works

airepo operates as a layered system.

```
CLI Interface
↓
Command Dispatcher
↓
Runtime Core
↓
Artifact Layer
```

### CLI Interface

Public entry point for users.

Location:

```
bin/airepo
```

Responsibilities:

- command dispatch
- argument parsing
- interface stability

---

### Runtime Core

The runtime core performs structured repository operations.

Responsibilities include:

- repository inspection
- indexing
- context bundle generation
- artifact lifecycle management

---

### Artifact Layer

All runtime data is stored in:

```
.repo-intelligence/
```

Artifacts represent the structured knowledge airepo maintains about a repository.

---

# Quickstart

### Initialize Repository Intelligence

```
airepo bootstrap
```

Creates the `.repo-intelligence` runtime directory and core artifacts.

---

### Inspect Repository

```
airepo inspect
```

Analyzes repository structure.

---

### Build Repository Index

```
airepo index
```

Creates a structured index describing repository files and metadata.

---

### Generate AI Context

```
airepo context
```

Builds a context bundle usable by AI tools.

---

### Check Runtime Status

```
airepo status
```

Displays current repository intelligence status.

---

# Documentation Structure

| Section | Description |
|---|---|
| Overview | System philosophy and architecture |
| Getting Started | Installation and first-run workflow |
| CLI Reference | Detailed command documentation |
| Runtime Architecture | Internal system design |
| Artifacts | Runtime artifact specifications |
| AI Integration | Prompt system and AI workflows |
| Development | Contributing and extending airepo |
| Roadmap | Milestones and future capabilities |

---

# Project Goal

airepo aims to transform repositories from passive code containers into **structured AI-operable environments** capable of supporting automated reasoning, prompt-driven workflows, and large-scale repository intelligence.