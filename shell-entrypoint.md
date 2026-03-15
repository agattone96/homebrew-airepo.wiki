# Shell Entrypoint

> [!IMPORTANT]
> The **Shell Entrypoint** is the public interface to airepo.  
> All CLI commands are executed through the `bin/airepo` script.

![interface](https://img.shields.io/badge/interface-cli-black)
![entrypoint](https://img.shields.io/badge/entrypoint-shell-blue)
![stability](https://img.shields.io/badge/interface-stable-success)

---

# Overview

The airepo CLI is exposed through a **single executable script**.

Location:

```
bin/airepo
```

This script serves as the **entrypoint to the runtime system**.

Responsibilities include:

- command parsing
- argument validation
- command dispatch
- runtime invocation

---

# CLI Execution Model

```mermaid
flowchart TD

User["User"]
Shell["Shell Entrypoint (bin/airepo)"]
Dispatcher["Command Dispatcher"]
Runtime["Runtime Core"]
Artifacts["Artifact System"]

User --> Shell
Shell --> Dispatcher
Dispatcher --> Runtime
Runtime --> Artifacts
```

The shell entrypoint **does not implement repository intelligence itself**.  
It delegates those operations to the runtime.

---

# Entrypoint Responsibilities

| Responsibility | Description |
|---|---|
Command Parsing | interpret CLI commands |
Argument Handling | validate command arguments |
Dispatching | route commands to runtime handlers |
Environment Setup | prepare runtime environment |

---

# Entrypoint Location

Typical repository layout:

```
repo/
├ bin/
│  └ airepo
├ runtime/
├ docs/
└ .repo-intelligence/
```

The CLI entrypoint must remain accessible through:

```bash
airepo
```

---

# Example CLI Usage

```bash title="typical command invocation"
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

---

# Command Dispatch

The entrypoint routes commands to the runtime.

```mermaid
flowchart TD

CLI["airepo command"]
Dispatcher["Command Dispatcher"]

Bootstrap["bootstrap handler"]
Inspect["inspect handler"]
Index["index handler"]
Context["context handler"]

CLI --> Dispatcher
Dispatcher --> Bootstrap
Dispatcher --> Inspect
Dispatcher --> Index
Dispatcher --> Context
```

---

# Command Execution Flow

```mermaid
sequenceDiagram

User->>Shell: run airepo command
Shell->>Dispatcher: parse command
Dispatcher->>Runtime: execute operation
Runtime->>Artifacts: update repository metadata
Artifacts-->>Shell: return result
Shell-->>User: display output
```

---

# Entrypoint Stability Contract

> [!NOTE]
> The CLI entrypoint should remain stable even as the runtime evolves.

The following must **not change without major version updates**:

| Contract | Description |
|---|---|
command names | CLI commands must remain consistent |
exit codes | scripts depend on predictable exit codes |
artifact locations | runtime artifacts must remain stable |
command behavior | commands should remain deterministic |

---

# CLI Argument Pattern

Commands follow a simple structure:

```
airepo <command> [options]
```

Examples:

```
airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

---

# Environment Preparation

The shell entrypoint may perform minimal setup before runtime execution:

| Task | Purpose |
|---|---|
PATH validation | ensure runtime is accessible |
environment variables | configure runtime behavior |
dependency checks | ensure required tools exist |

---

# Error Handling

If a command fails, the entrypoint returns a non-zero exit code.

Example:

```
exit 1
```

Common causes:

| Error | Cause |
|---|---|
command not found | invalid command |
repository not initialized | bootstrap missing |
runtime failure | artifact corruption |

---

# Example Entrypoint Structure

Simplified example:

```bash
#!/usr/bin/env bash

COMMAND="$1"

case "$COMMAND" in
  bootstrap)
    runtime_bootstrap
    ;;
  inspect)
    runtime_inspect
    ;;
  index)
    runtime_index
    ;;
  context)
    runtime_context
    ;;
  status)
    runtime_status
    ;;
  *)
    echo "Unknown command"
    exit 1
    ;;
esac
```

---

# Entrypoint Design Philosophy

The shell entrypoint should remain:

- minimal
- predictable
- stable

All complex logic should live in the runtime core.

---

# Operational Checklist

- [ ] CLI entrypoint executable
- [ ] command parsing functional
- [ ] dispatcher routes commands
- [ ] runtime invoked successfully

---

# Related Pages

| Topic | Link |
|---|---|
Architecture Overview | [[architecture-overview]] |
Runtime Model | [[runtime-model]] |
Command Overview | [[command-overview]] |
Artifact System | [[artifact-system]] |

---

<details>
<summary><strong>Future CLI Improvements</strong></summary>

Future enhancements may include:

- interactive command palette
- advanced argument parsing
- structured CLI output
- streaming command logs

</details>

---

> [!TIP]
> Continue to **[[python-runtime]]** to understand how the runtime core executes repository intelligence operations.