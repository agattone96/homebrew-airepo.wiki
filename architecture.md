# AI Integration

> [!IMPORTANT]
> airepo enables AI systems to understand repositories by generating **structured intelligence artifacts** designed for machine consumption.

![AI](https://img.shields.io/badge/AI-integration-blue)
![context](https://img.shields.io/badge/context-bundles-success)
![interface](https://img.shields.io/badge/interface-runtime-black)

---

# Purpose

AI systems struggle with repositories because they rely on raw source files and incomplete context.

airepo solves this problem by producing **structured summaries of repository state** that can be consumed by AI tools.

Instead of scanning thousands of files, an AI system can use a **pre-computed intelligence layer**.

---

# Integration Model

```mermaid
flowchart LR

Repo["Repository"]
Runtime["airepo Runtime"]
Artifacts["Repository Intelligence"]
AI["AI System"]

Repo --> Runtime
Runtime --> Artifacts
Artifacts --> AI
```

The runtime extracts repository intelligence and stores it in structured artifacts.

These artifacts act as the **AI interface layer**.

---

# AI Data Sources

The AI integration layer relies on several artifact types.

| Artifact | Purpose |
|---|---|
repo-state.json | repository metadata |
index-metadata.json | repository structure |
context-bundle.json | AI-readable repository summary |
ai-bootstrap-prompt.md | initial AI prompt template |

All artifacts are stored in:

```
.repo-intelligence/
```

---

# Context Bundle

The most important artifact for AI systems is the **context bundle**.

Location:

```
.repo-intelligence/context-bundle.json
```

This artifact summarizes the repository in a form that can be directly embedded into AI prompts.

Typical information includes:

- repository overview
- important directories
- architectural hints
- dependency signals
- key files

---

# AI Context Pipeline

```mermaid
flowchart TD

Inspect["inspect"]
Index["index"]
Context["context"]

Repo["Repository"]
Bundle["context-bundle.json"]
AI["AI Tool"]

Repo --> Inspect
Inspect --> Index
Index --> Context
Context --> Bundle
Bundle --> AI
```

Commands responsible for building AI context:

```bash
airepo inspect
airepo index
airepo context
```

---

# Prompt System

airepo supports a structured prompt system.

Prompt files may include:

```
.repo-intelligence/prompts/
```

Prompts can be used to:

- bootstrap AI understanding of a repository
- generate summaries
- drive development workflows

---

# AI Workflow Example

Example development workflow using AI.

```mermaid
sequenceDiagram

Developer->>airepo: inspect repository
airepo->>Artifacts: generate intelligence
Developer->>AI: send context bundle
AI->>Developer: provide analysis
Developer->>Repository: apply changes
```

This workflow allows AI systems to reason about a repository using structured metadata.

---

# Integration Use Cases

AI systems can leverage airepo artifacts for several tasks.

| Use Case | Description |
|---|---|
Repository summarization | describe architecture |
Dependency reasoning | understand module relationships |
Code navigation | locate relevant files |
Prompt optimization | generate accurate prompts |

---

# AI Prompt Example

Example prompt using airepo context.

```text
You are analyzing a software repository.

Repository context:
<insert context-bundle.json>

Use this information to answer questions about the repository architecture.
```

This approach improves AI accuracy by providing **structured repository context**.

---

# Multi-Repository AI Systems

airepo also enables AI workflows across multiple repositories.

```mermaid
flowchart LR

RepoA["Repository A"]
RepoB["Repository B"]
RepoC["Repository C"]

Runtime["airepo Runtime"]
AI["AI System"]

RepoA --> Runtime
RepoB --> Runtime
RepoC --> Runtime

Runtime --> AI
```

This allows AI tools to reason about **entire software ecosystems**.

---

# Integration Principles

airepo AI integration follows several design rules.

| Principle | Explanation |
|---|---|
Deterministic inputs | AI receives consistent metadata |
Structured context | artifacts are machine-readable |
Isolation | repository code remains unchanged |
Extensibility | new AI workflows can be added |

---

# Limitations

airepo intentionally avoids direct coupling with specific AI vendors.

This means:

- no dependency on a particular model
- no runtime AI execution
- no embedded inference

airepo focuses on **context preparation**, not AI inference.

---

# Future AI Capabilities

Potential areas for expansion.

| Area | Description |
|---|---|
architecture inference | automatic architecture summaries |
dependency graphs | structured module relationships |
prompt automation | automated prompt generation |
feedback loops | AI-informed repository updates |

---

# AI Integration Checklist

- [ ] repository inspected
- [ ] repository indexed
- [ ] context bundle generated
- [ ] prompt templates available

These steps ensure AI systems receive reliable repository context.

---

# Related Pages

| Topic | Link |
|---|---|
Overview | [[overview]] |
Architecture | [[architecture]] |
Artifacts | [[artifacts]] |
CLI Reference | [[cli-reference]] |

---

<details>
<summary><strong>Design Rationale</strong></summary>

Most AI tooling today relies on naive repository scanning.

This approach fails for large repositories due to context limitations.

airepo solves this by introducing a deterministic intelligence layer that can be consumed by AI systems without scanning the entire codebase.

</details>

---

> [!TIP]
> Review the **[[artifacts]]** page to understand how repository intelligence is generated.