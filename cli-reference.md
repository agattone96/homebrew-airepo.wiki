# CLI Reference

> [!IMPORTANT]
> The airepo CLI is the **public control surface** for the repository intelligence runtime.

![interface](https://img.shields.io/badge/interface-cli-black)
![commands](https://img.shields.io/badge/commands-documented-blue)
![contract](https://img.shields.io/badge/interface-stable-success)

---

# Command Syntax

All commands follow the same structure.

```bash
airepo <command> [options]
```

Example:

```bash
airepo bootstrap
airepo inspect
airepo index
```

Commands operate on the **current repository directory**.

---

# Command Categories

The CLI is organized around operational roles.

| Category | Purpose |
|---|---|
Core Commands | initialize and analyze repository intelligence |
Repository Operations | coordinate multiple repositories |
Prompt / Registry | manage prompts and registered repositories |
Diagnostics | inspect runtime health |

---

# Command Surface

| Command | Description |
|---|---|
bootstrap | initialize repository intelligence |
inspect | analyze repository structure |
index | build repository index |
context | generate AI context bundle |
status | report runtime state |
doctor | diagnose runtime issues |
sync | synchronize repository metadata |
inspect-all | inspect multiple repositories |
sync-all | synchronize multiple repositories |
clean | remove generated artifacts |
prompt | manage prompt registry |
register | register repository |
list | list registered repositories |
help | display CLI help |

---

# Core Commands

These commands establish the repository intelligence layer.

| Command | Result |
|---|---|
`airepo bootstrap` | initialize runtime artifacts |
`airepo inspect` | analyze repository structure |
`airepo index` | generate repository index |
`airepo context` | build AI context bundle |
`airepo status` | display repository runtime state |
`airepo doctor` | diagnose runtime problems |

Example workflow:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

---

# Repository Operations

Commands used when operating across multiple repositories.

| Command | Purpose |
|---|---|
sync | synchronize repository intelligence |
inspect-all | analyze multiple repositories |
sync-all | synchronize intelligence across repositories |
clean | remove runtime artifacts |

---

# Prompt and Registry Commands

These commands manage AI prompts and repository registration.

| Command | Purpose |
|---|---|
prompt | manage prompt templates |
register | register repository with airepo |
list | list registered repositories |

---

# Diagnostic Commands

Used to inspect runtime health.

| Command | Purpose |
|---|---|
doctor | runtime diagnostics |
help | display command list |

Example:

```bash
airepo doctor
```

---

# Command Lifecycle

Typical repository lifecycle.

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

# Artifact Interaction

Most commands produce or update runtime artifacts.

| Command | Artifact |
|---|---|
bootstrap | repo-state.json |
inspect | repo-state.json |
index | index-metadata.json |
context | context-bundle.json |

Artifacts are stored in:

```
.repo-intelligence/
```

---

# Command Execution Flow

```mermaid
sequenceDiagram

User->>CLI: run command
CLI->>Runtime: dispatch command
Runtime->>Repository: inspect structure
Runtime->>Artifacts: update metadata
Artifacts-->>CLI: operation result
CLI-->>User: display output
```

---

# Exit Behavior

Commands return exit codes for automation compatibility.

| Code | Meaning |
|---|---|
0 | command completed successfully |
1 | command failure |
2 | invalid command or parameters |

---

# Discovering Commands

Display available commands.

```bash
airepo help
```

Example output:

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

# Command Safety

airepo commands follow strict operational rules.

| Rule | Explanation |
|---|---|
Non-destructive | source code is never modified |
Deterministic | commands generate predictable artifacts |
Inspectable | artifacts can be read manually |
Recoverable | artifacts can be regenerated |

---

# Operational Checklist

Before using advanced workflows ensure:

- [ ] repository initialized (`bootstrap`)
- [ ] repository inspected (`inspect`)
- [ ] repository indexed (`index`)
- [ ] context bundle generated (`context`)

---

# Related Pages

| Topic | Link |
|---|---|
Overview | [[overview]] |
Architecture | [[architecture]] |
Artifacts | [[artifacts]] |
Development | [[development]] |

---

<details>
<summary><strong>CLI Design Philosophy</strong></summary>

The CLI intentionally avoids complex flags or nested subcommands.

Instead, airepo favors **simple verbs that produce structured artifacts**.  
This design keeps the command surface predictable and easier to automate.

</details>

---

> [!TIP]
> Continue to **[[artifacts]]** to understand the data model produced by these commands.