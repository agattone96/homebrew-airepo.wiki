# Quickstart

> [!IMPORTANT]
> This guide gets airepo running on a repository in **under two minutes**.

![runtime](https://img.shields.io/badge/runtime-python-blue)
![interface](https://img.shields.io/badge/interface-cli-black)
![setup](https://img.shields.io/badge/setup-quick-success)

---

# Overview

The Quickstart workflow consists of **four core steps**:

1. initialize repository intelligence  
2. inspect repository structure  
3. build repository index  
4. generate AI context bundle  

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

# Step 1 — Navigate to a Repository

airepo operates inside an existing repository.

```bash
cd your-repository
```

Example:

```bash
cd ~/projects/my-app
```

---

# Step 2 — Initialize airepo

Initialize repository intelligence.

```bash title="initialize repository intelligence"
airepo bootstrap
```

This creates the runtime directory:

```bash
.repo-intelligence/
```

Example structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
└ ai-bootstrap-prompt.md
```

> [!NOTE]
> This directory contains **runtime intelligence artifacts**, not source code.

---

# Step 3 — Inspect the Repository

Analyze repository structure.

```bash title="analyze repository"
airepo inspect
```

This operation detects:

- file structure
- language signals
- dependency hints
- repository layout

```mermaid
flowchart TD

Inspect["inspect command"]
Repo["Repository"]
State["repo-state.json"]

Inspect --> Repo
Repo --> State
```

Artifact updated:

```
.repo-intelligence/repo-state.json
```

---

# Step 4 — Build Repository Index

Create a structured index of repository contents.

```bash
airepo index
```

Generated artifact:

```
.repo-intelligence/index/index-metadata.json
```

This index allows AI tools to **navigate the repository without scanning every file.**

---

# Step 5 — Generate AI Context

Create a context bundle describing the repository.

```bash
airepo context
```

Generated artifact:

```
.repo-intelligence/context-bundle.json
```

Context bundles allow AI tools to understand:

- repository structure
- project intent
- important files
- dependency relationships

---

# Step 6 — Verify Runtime Status

Confirm the repository intelligence layer is operational.

```bash
airepo status
```

Expected output:

```
Repository initialized ✔
Repository indexed ✔
Context bundle available ✔
```

---

# Full Example Session

```bash title="full quickstart workflow"
cd my-project

airepo bootstrap
airepo inspect
airepo index
airepo context
airepo status
```

---

# Runtime Workflow

```mermaid
sequenceDiagram

User->>CLI: airepo bootstrap
CLI->>Runtime: initialize intelligence
Runtime->>Artifacts: create repo-state.json

User->>CLI: airepo inspect
Runtime->>Artifacts: update repository metadata

User->>CLI: airepo index
Runtime->>Artifacts: build repository index

User->>CLI: airepo context
Runtime->>Artifacts: generate context bundle
```

---

# Quickstart Checklist

- [ ] repository initialized
- [ ] repository inspected
- [ ] repository indexed
- [ ] context bundle generated
- [ ] runtime status verified

---

# Troubleshooting

> [!WARNING]
> If commands fail, check the following.

| Issue | Solution |
|------|---------|
airepo command not found | ensure `bin/airepo` is executable |
repository not initialized | run `airepo bootstrap` |
missing artifacts | run `inspect`, `index`, `context` again |

---

# What Happens Next

Once Quickstart is complete, you can:

- inspect repository intelligence
- run AI-assisted workflows
- manage prompts
- operate across multiple repositories

---

# Related Pages

| Topic | Link |
|---|---|
What is airepo | [[what-is-airepo]] |
Architecture Overview | [[architecture-overview]] |
Command Overview | [[command-overview]] |
Runtime Model | [[runtime-model]] |

---

<details>
<summary><strong>Why Quickstart Matters</strong></summary>

Most AI tools struggle with repositories because they lack structured metadata.

airepo solves this by creating:

- repository intelligence
- deterministic artifacts
- structured context bundles

These allow AI systems to reason about repositories with far greater accuracy.

</details>

---

> [!TIP]
> Continue to **[[command-overview]]** to see the full command surface.