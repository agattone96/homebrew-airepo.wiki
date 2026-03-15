# Quickstart

> [!IMPORTANT]
> This guide walks through the **fastest way to initialize airepo and generate repository intelligence**.

![time](https://img.shields.io/badge/setup-under%203%20minutes-success)
![mode](https://img.shields.io/badge/interface-terminal-black)
![output](https://img.shields.io/badge/result-repository%20intelligence-blue)

---

# Goal

After completing this quickstart you will have:

- initialized airepo in a repository
- generated repository intelligence artifacts
- produced an AI-ready context bundle

---

# Step 1 — Navigate to a Repository

airepo operates on the **current directory**.

```bash
cd your-project
```

Example:

```bash
cd ~/projects/my-app
```

Confirm you are inside a repository.

```bash
ls
```

You should see something like:

```
src/
package.json
README.md
```

---

# Step 2 — Initialize airepo

Initialize the intelligence layer.

```bash
airepo bootstrap
```

Result:

```
.repo-intelligence/
```

Directory created.

---

# Step 3 — Inspect the Repository

Analyze repository structure.

```bash
airepo inspect
```

This command detects:

- project structure
- language signals
- directory layout

Generated artifact:

```
.repo-intelligence/repo-state.json
```

---

# Step 4 — Build the Repository Index

Create a structured map of the repository.

```bash
airepo index
```

Generated artifact:

```
.repo-intelligence/index/index-metadata.json
```

---

# Step 5 — Generate AI Context

Create the repository intelligence summary.

```bash
airepo context
```

Generated artifact:

```
.repo-intelligence/context-bundle.json
```

---

# Quickstart Workflow

```mermaid
flowchart LR

Bootstrap["bootstrap"]
Inspect["inspect"]
Index["index"]
Context["context"]

Bootstrap --> Inspect
Inspect --> Index
Index --> Context
```

---

# Verify Installation

Check that the intelligence layer exists.

```bash
ls .repo-intelligence
```

Expected output:

```
repo-state.json
framework-version.json
context-bundle.json
index/
```

---

# Example Repository State

Typical directory layout after initialization:

```
project/
├ src/
├ README.md
├ package.json
│
└ .repo-intelligence/
    ├ repo-state.json
    ├ framework-version.json
    ├ context-bundle.json
    └ index/
        └ index-metadata.json
```

---

# What Just Happened

```mermaid
sequenceDiagram

participant User
participant CLI
participant Runtime
participant Repo
participant Artifacts

User->>CLI: bootstrap
CLI->>Runtime: initialize
Runtime->>Artifacts: create intelligence layer

User->>CLI: inspect
Runtime->>Repo: analyze structure
Runtime->>Artifacts: write repo-state.json

User->>CLI: index
Runtime->>Artifacts: build repository index

User->>CLI: context
Runtime->>Artifacts: generate context bundle
```

---

# When to Run Commands

| Command | When to Use |
|---|---|
bootstrap | first time enabling airepo |
inspect | repository structure changed |
index | new files or modules added |
context | regenerate AI context |

---

# Common Workflow

Most users run these commands periodically.

```bash
airepo inspect
airepo index
airepo context
```

---

# Troubleshooting

### Command not found

Verify the CLI entrypoint exists.

```bash
./bin/airepo help
```

### Missing artifacts

Re-run initialization.

```bash
airepo bootstrap
```

### Invalid runtime state

Run diagnostics.

```bash
airepo doctor
```

---

# What to Do Next

Continue exploring airepo.

| Page | Purpose |
|---|---|
[[cli-reference]] | full command documentation |
[[architecture]] | system architecture |
[[artifacts]] | repository intelligence data model |
[[ai-integration]] | AI workflows |

---

<details>
<summary><strong>Why the Quickstart Uses Multiple Commands</strong></summary>

airepo intentionally separates repository analysis into stages.

This allows developers to:

- run lightweight operations when needed
- regenerate specific artifacts
- debug runtime behavior more easily

</details>

---

> [!TIP]
> Once the context bundle exists, the repository is ready for **AI-assisted workflows**.