# First Repository

> [!IMPORTANT]
> This guide walks through initializing **airepo intelligence inside your first repository**.

![workflow](https://img.shields.io/badge/workflow-initialization-success)
![runtime](https://img.shields.io/badge/runtime-cli-blue)

---

# Overview

airepo operates **inside an existing repository**.  
Initialization creates a **structured intelligence layer** alongside your source code.

```mermaid
flowchart LR

Repo["Repository"]
Bootstrap["bootstrap"]
Inspect["inspect"]
Index["index"]
Context["context"]

Repo --> Bootstrap
Bootstrap --> Inspect
Inspect --> Index
Index --> Context
```

---

# Step 1 — Navigate to a Repository

Move into an existing repository.

```bash title="enter repository"
cd your-project
```

Example:

```bash
cd ~/projects/my-app
```

> [!NOTE]
> airepo does **not** require a special project structure.

---

# Step 2 — Initialize airepo

Initialize repository intelligence.

```bash title="initialize airepo"
airepo bootstrap
```

This creates the runtime directory:

```
.repo-intelligence/
```

Example structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
└ ai-bootstrap-prompt.md
```

```mermaid
flowchart TD

Bootstrap["bootstrap"]
Artifacts[".repo-intelligence"]

Bootstrap --> Artifacts
```

---

# Step 3 — Inspect the Repository

Analyze the repository structure.

```bash
airepo inspect
```

Inspection detects:

- file structure
- languages
- dependency signals
- repository layout

Generated artifact:

```
.repo-intelligence/repo-state.json
```

```mermaid
flowchart TD

Inspect["inspect"]
Repo["Repository Files"]
State["repo-state.json"]

Inspect --> Repo
Repo --> State
```

---

# Step 4 — Build Repository Index

Create a structured index describing repository contents.

```bash
airepo index
```

Generated artifact:

```
.repo-intelligence/index/index-metadata.json
```

Purpose of the index:

| Benefit | Explanation |
|---|---|
AI navigation | allows AI tools to locate relevant files |
dependency analysis | detects structural relationships |
repository summaries | enables context generation |

---

# Step 5 — Generate AI Context

Create a structured context bundle.

```bash
airepo context
```

Generated artifact:

```
.repo-intelligence/context-bundle.json
```

Context bundles summarize:

- repository structure
- project intent
- important files
- development patterns

```mermaid
flowchart TD

Context["context command"]
Index["repository index"]
Bundle["context-bundle.json"]

Context --> Index
Index --> Bundle
```

---

# Step 6 — Verify Repository State

Check runtime status.

```bash
airepo status
```

Expected output:

```
Repository initialized ✔
Repository indexed ✔
Context bundle generated ✔
```

---

# Result

Your repository now contains a **repository intelligence layer**.

```
repo/
├ src/
├ docs/
├ .repo-intelligence
│   ├ repo-state.json
│   ├ context-bundle.json
│   └ index
│       └ index-metadata.json
```

---

# Workflow Summary

```mermaid
sequenceDiagram

User->>CLI: airepo bootstrap
CLI->>Artifacts: initialize runtime

User->>CLI: airepo inspect
CLI->>Artifacts: analyze repository

User->>CLI: airepo index
CLI->>Artifacts: build repository index

User->>CLI: airepo context
CLI->>Artifacts: generate context bundle
```

---

# Operational Checklist

- [ ] repository initialized
- [ ] repository inspected
- [ ] repository indexed
- [ ] AI context bundle generated
- [ ] runtime status verified

---

# Common Mistakes

> [!WARNING]
> These are the most common problems when initializing a repository.

| Problem | Cause | Solution |
|---|---|---|
repository not initialized | bootstrap skipped | run `airepo bootstrap` |
missing index | index command skipped | run `airepo index` |
context generation fails | missing repository state | run `inspect` again |

---

<details>
<summary><strong>What Happens Internally</strong></summary>

During initialization airepo performs several operations:

1. creates runtime artifact directory  
2. records repository state  
3. scans repository structure  
4. builds file index  
5. generates context bundle  

These artifacts allow AI systems to understand the repository.

</details>

---

# Next Steps

Continue exploring airepo capabilities.

| Topic | Link |
|---|---|
Command Overview | [[command-overview]] |
Runtime Model | [[runtime-model]] |
Artifact Overview | [[artifact-overview]] |
Prompt System | [[prompt-system]] |

---

> [!TIP]
> Continue to **[[command-overview]]** to see the full airepo command surface.