# Command Overview

> [!IMPORTANT]
> airepo exposes a structured CLI that manages repository intelligence, runtime artifacts, and AI context generation.

![interface](https://img.shields.io/badge/interface-terminal-black)
![commands](https://img.shields.io/badge/commands-cli-blue)
![status](https://img.shields.io/badge/runtime-active-success)

---

# CLI Philosophy

The airepo CLI follows three design principles:

- **predictable commands**
- **deterministic artifacts**
- **minimal configuration**

All operations act on a repository's intelligence layer located in:

```
.repo-intelligence/
```

---

# Command Categories

Commands are grouped by operational purpose.

| Category | Purpose |
|---|---|
Core Commands | initialize and analyze repository |
Repository Operations | synchronize or manage repositories |
Prompt + Registry | manage prompts and repository registration |
Diagnostics | runtime troubleshooting |

---

# Command Surface

| Command | Purpose |
|---|---|
bootstrap | initialize repository intelligence |
inspect | analyze repository structure |
index | build repository index |
context | generate AI context bundle |
status | show runtime status |
doctor | diagnose runtime issues |
sync | synchronize repository metadata |
inspect-all | analyze multiple repositories |
sync-all | synchronize multiple repositories |
clean | remove generated artifacts |
prompt | manage prompt registry |
register | register repository |
list | list registered repositories |
help | display CLI help |

---

# Command Workflow

Typical airepo usage follows this sequence.

```mermaid
flowchart LR

Bootstrap["bootstrap"]
Inspect["inspect"]
Index["index"]
Context["context"]
Status["status"]

Bootstrap --> Inspect
Inspect --> Index
Index --> Context
Context --> Status
```

---

# Core Commands

These commands establish repository intelligence.

| Command | Description |
|---|---|
`airepo bootstrap` | initialize repository intelligence |
`airepo inspect` | analyze repository structure |
`airepo index` | build repository index |
`airepo context` | generate AI context bundle |
`airepo status` | display runtime state |
`airepo doctor` | diagnose runtime issues |

Example workflow:

```bash title="core repository intelligence workflow"
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

---

# Repository Operations

Commands for multi-repository environments.

| Command | Description |
|---|---|
`airepo sync` | synchronize repository metadata |
`airepo inspect-all` | inspect multiple repositories |
`airepo sync-all` | synchronize all registered repositories |
`airepo clean` | remove generated artifacts |

---

# Prompt and Registry Commands

Commands for managing AI prompt infrastructure.

| Command | Description |
|---|---|
`airepo prompt` | manage prompt registry |
`airepo register` | register repository |
`airepo list` | list registered repositories |

---

# Diagnostic Commands

Commands used for troubleshooting.

| Command | Description |
|---|---|
`airepo doctor` | diagnose runtime issues |
`airepo help` | display CLI help |

Example:

```bash
airepo doctor
```

---

# Command Execution Pipeline

```mermaid
sequenceDiagram

User->>CLI: run command
CLI->>Dispatcher: parse command
Dispatcher->>Runtime: execute operation
Runtime->>Artifacts: update metadata
Artifacts-->>CLI: return result
CLI-->>User: display output
```

---

# Artifact Interaction

Most commands generate or update runtime artifacts.

| Command | Artifact |
|---|---|
bootstrap | repo-state.json |
inspect | repo-state.json |
index | index-metadata.json |
context | context-bundle.json |

Example artifact location:

```
.repo-intelligence/
```

---

# Command Checklist

A fully initialized repository should support:

- [ ] bootstrap completed
- [ ] inspection performed
- [ ] repository indexed
- [ ] context bundle generated
- [ ] runtime status verified

---

# Command Discovery

Use the help command to view available commands.

```bash
airepo help
```

Expected output:

```
bootstrap
inspect
index
context
status
doctor
sync
inspect-all
sync-all
clean
prompt
register
list
help
```

---

# CLI Architecture

```mermaid
graph TD

CLI["CLI Interface"]
Dispatcher["Command Dispatcher"]
Runtime["Runtime Core"]
Artifacts["Runtime Artifacts"]

CLI --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts
```

---

# Related Pages

| Topic | Link |
|---|---|
Quickstart | [[quickstart]] |
First Repository | [[first-repository]] |
Runtime Model | [[runtime-model]] |
Artifact Overview | [[artifact-overview]] |

---

<details>
<summary><strong>Command Design Philosophy</strong></summary>

airepo commands follow several rules:

- commands should be **predictable**
- commands should generate **deterministic artifacts**
- commands should avoid modifying repository source code

The CLI is designed to remain stable even as the runtime core evolves.

</details>

---

> [!TIP]
> Continue to **[[bootstrap]]** to learn how the repository intelligence system is initialized.