# airepo

**airepo** is a terminal-native AI repository control center.

It manages repository intelligence, AI prompts, and repository metadata directly from the CLI while preserving a deterministic artifact system.

---

## Core Capabilities

| Capability | Description |
|---|---|
| Repository Intelligence | Maintains structured metadata about a repository |
| AI Context Generation | Creates context bundles for AI tooling |
| Multi-Repository Control | Operate across many repositories from one CLI |
| Prompt Registry | Manage versioned AI prompts |
| Artifact Tracking | Structured runtime artifacts in `.repo-intelligence` |

---

## Example Session

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
````

Within seconds the repository gains a structured intelligence layer.

---

## Runtime Architecture

```
User
 │
 ▼
CLI (bin/airepo)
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
 └ ai-bootstrap-prompt.md
```

---

## Documentation

| Section              | Description                     |
| -------------------- | ------------------------------- |
| Overview             | What airepo is and how it works |
| Getting Started      | Installation and first run      |
| CLI Reference        | Command documentation           |
| Runtime Architecture | Internal system design          |
| Artifacts            | Runtime data contracts          |
| AI Integration       | Prompt and context systems      |
| Development          | Contributing and extending      |

````
---

# `00-overview/architecture-overview.md`

```markdown
# Architecture Overview

airepo consists of three primary layers.

## 1. CLI Interface

The CLI provides the public interface.

Location:

bin/airepo

Responsibilities:

- command dispatch
- argument parsing
- compatibility surface

The CLI must remain stable.

---

## 2. Runtime Core

The runtime core performs structured operations.

Responsibilities:

- JSON artifact management
- repository analysis
- indexing
- context generation

The runtime is implemented in Python.

---

## 3. Artifact System

Runtime data is stored in:

.repo-intelligence/

Core artifacts include:

repo-state.json  
framework-version.json  
context-bundle.json  
index/index-metadata.json
```

---

# `01-getting-started/quickstart.md`

```markdown
# Quickstart

## Initialize airepo

Inside a repository run:

```

airepo bootstrap

```

This creates:

```

.repo-intelligence/

```

---

## Inspect Repository

```

airepo inspect

```

This analyzes the repository structure.

---

## Build Index

```

airepo index

```

Creates a searchable repository index.

---

## Generate AI Context

```

airepo context

```

Produces a context bundle usable by AI tooling.

---

## Check Runtime Status

```

airepo status

```
```

---

# `02-cli-reference/command-overview.md`

```markdown
# Command Overview

airepo exposes the following commands.

| Command | Description |
|---|---|
| bootstrap | Initialize repo intelligence |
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
```

---

# `02-cli-reference/bootstrap.md`

```markdown
# airepo bootstrap

## Purpose

Initialize airepo intelligence for a repository.

Creates the `.repo-intelligence` runtime directory and required artifacts.

---

## Syntax

```

airepo bootstrap

```

---

## Behavior

The command performs the following operations:

1. Creates `.repo-intelligence/`
2. Generates runtime artifacts
3. Initializes repository state tracking

---

## Artifacts Created

```

.repo-intelligence/

```

repo-state.json  
framework-version.json  
ai-bootstrap-prompt.md

---

## Exit Codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Repository not initialized |
| 2 | Permission error |
```

---

# `03-runtime-architecture/runtime-model.md`

```markdown
# Runtime Model

airepo operates as a layered system.

```

CLI
↓
Command Dispatcher
↓
Runtime Core
↓
Artifact Layer

```

---

## Command Flow

1. CLI command invoked
2. CLI dispatches command handler
3. Runtime performs structured operations
4. Artifacts are updated

---

## Artifact Guarantees

Artifacts must be:

- deterministic
- machine readable
- stable across versions
```

---

# `04-artifacts/artifact-overview.md`

```markdown
# Artifact System

All runtime data is stored in:

```

.repo-intelligence/

```

Artifacts represent the structured state of the repository.

---

## Core Artifacts

| Artifact | Purpose |
|---|---|
| repo-state.json | repository runtime state |
| framework-version.json | runtime version |
| context-bundle.json | AI context bundle |
| index/index-metadata.json | repository index metadata |
```

---

# `05-ai-integration/prompt-system.md`

```markdown
# Prompt System

airepo includes a structured prompt registry.

Prompts are used to:

- bootstrap AI workflows
- generate repository analysis
- assist development tasks

---

## Prompt Sources

Prompts may originate from:

- repository configuration
- runtime defaults
- external prompt libraries

---

## Prompt Storage

```

.repo-intelligence/prompts/

```
```

---

# `08-development/repo-layout.md`

```markdown
# Repository Layout

Typical airepo project layout:

```

repo/
├ bin/
│  └ airepo
│
├ runtime/
│
├ docs/
│
└ .repo-intelligence/

```

---

## Runtime Artifacts

Runtime artifacts must never be committed to source control unless explicitly intended.
```

---

# `09-roadmap/milestones.md`

```markdown
# Milestones

## M1 — CLI Foundation

- stable CLI surface
- artifact creation
- repository bootstrap

---

## M2 — Python Runtime

- JSON artifact management
- repository indexing
- context generation

---

## M3 — Interactive TUI

- command palette
- repo browser
- live logs
- status widgets
```

---

## One thing worth saying plainly

The mistake most tools make is **one giant README** that nobody reads.

A proper system has:

```
Overview
Getting Started
Command Reference
Architecture
Artifacts
AI System
Development
Roadmap
```

Clear hierarchy beats clever writing every time.

---
