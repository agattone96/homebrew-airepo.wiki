# AI Integration

> [!IMPORTANT]
> airepo does not perform model inference. It prepares **structured repository intelligence** so AI systems can reason about a codebase with better accuracy and less wasted context.

![role](https://img.shields.io/badge/role-context%20layer-blue)
![format](https://img.shields.io/badge/output-structured%20artifacts-success)
![scope](https://img.shields.io/badge/scope-model--agnostic-black)

---

## Integration Contract

airepo sits **between the repository and the AI system**.

It converts repository state into artifacts that are:

- machine-readable
- deterministic
- reusable across workflows
- safer than raw full-repo dumping

```mermaid
flowchart LR

Repo["Repository"]
airepo["airepo Runtime"]
Artifacts["Structured Intelligence"]
AI["AI System"]

Repo --> airepo
airepo --> Artifacts
Artifacts --> AI
```

---

## What AI Actually Receives

AI systems do **not** need the entire repository by default.

Instead, airepo prepares a reduced, structured view of the project.

| Input to AI | Purpose |
|---|---|
`repo-state.json` | operational repository state |
`index-metadata.json` | repository structure and inventory |
`context-bundle.json` | synthesized repository summary |
`ai-bootstrap-prompt.md` | initial framing for AI workflows |

These artifacts live in:

```text
.repo-intelligence/
```

---

## Primary Objective

The AI integration layer exists to solve four practical problems:

- repositories are too large to pass raw
- context windows are limited
- file importance is uneven
- prompts become unreliable when built ad hoc

airepo addresses this by making repository context **explicit instead of inferred**.

---

## Pipeline View

```mermaid
flowchart TD

Inspect["inspect"]
Index["index"]
Context["context"]

State["repo-state.json"]
IndexMeta["index-metadata.json"]
Bundle["context-bundle.json"]

Inspect --> State
Inspect --> Index
Index --> IndexMeta
IndexMeta --> Context
State --> Context
Context --> Bundle
```

---

## AI-Facing Artifacts

### `repo-state.json`

Operational metadata about the repository.

Typical uses:

- verify initialization state
- confirm inspection state
- support workflow routing

---

### `index-metadata.json`

Structured representation of repository contents.

Typical uses:

- locate important files
- identify high-level structure
- support file selection for prompt assembly

---

### `context-bundle.json`

The main AI-facing artifact.

Typical uses:

- prompt grounding
- project summarization
- architectural orientation
- development assistance

> [!NOTE]
> If only one artifact is consumed by an external AI workflow, it will usually be `context-bundle.json`.

---

## Prompt Layer

airepo supports prompt-oriented workflows without tying the system to a specific model vendor.

Prompt assets may include:

```text
.repo-intelligence/prompts/
.repo-intelligence/ai-bootstrap-prompt.md
```

This allows teams to keep:

- reusable repository prompts
- task-specific prompt templates
- initialization prompts for AI sessions

---

## Operating Modes

AI integration can support several modes of use.

| Mode | Description |
|---|---|
Bootstrap Mode | give an AI system initial repository understanding |
Navigation Mode | help an AI locate relevant files |
Analysis Mode | support codebase explanation or review |
Workflow Mode | drive repeatable AI-assisted tasks |

---

## Example Interaction Pattern

```mermaid
sequenceDiagram

participant Dev as Developer
participant AR as airepo
participant CTX as Context Bundle
participant AI as AI System

Dev->>AR: inspect / index / context
AR->>CTX: generate structured context
Dev->>AI: provide context artifact
AI-->>Dev: answer using prepared repository intelligence
```

---

## Why This Improves AI Performance

Without airepo, an AI workflow often relies on:

- random file selection
- partial repository snapshots
- inconsistent prompts
- missing architectural context

With airepo, the workflow begins with prepared intelligence.

| Without airepo | With airepo |
|---|---|
raw file dumping | structured context |
guesswork about project structure | explicit repository summary |
inconsistent prompts | reusable prompt framing |
high token waste | targeted context delivery |

---

## Model-Agnostic Design

> [!TIP]
> airepo is intentionally **model-agnostic**.

It does not assume:

- OpenAI-specific workflows
- Anthropic-specific workflows
- Gemini-specific workflows
- local model-specific workflows

Instead it produces context artifacts that can be consumed by any of them.

This keeps the system durable as tooling changes, which it will, because software ecosystems are professionally incapable of sitting still.

---

## Example Prompt Assembly Pattern

A downstream AI workflow may assemble a prompt like this:

```text
System:
You are assisting with a software repository.

Repository Context:
<contents of context-bundle.json>

Relevant Structure:
<selected excerpts from index-metadata.json>

Task:
Explain the architecture of the authentication flow.
```

The point is not the exact wording.  
The point is that airepo provides the **inputs** for a better prompt.

---

## Multi-Repository Scenarios

airepo can also support AI workflows that span multiple repositories.

```mermaid
flowchart LR

RepoA["Repository A"]
RepoB["Repository B"]
RepoC["Repository C"]

Runtime["airepo"]
Combined["Combined Intelligence Layer"]
AI["AI System"]

RepoA --> Runtime
RepoB --> Runtime
RepoC --> Runtime
Runtime --> Combined
Combined --> AI
```

Potential uses:

- shared platform analysis
- service boundary reasoning
- ecosystem-level documentation
- coordinated prompt generation

---

## Current Scope

The AI integration layer is responsible for:

- preparing context
- structuring repository intelligence
- supporting prompt workflows

It is **not** responsible for:

- calling model APIs
- running inference
- making edits automatically
- replacing human review

---

## Design Rules

- context should be structured, not improvised
- artifacts should be inspectable
- prompts should be reusable
- AI inputs should be deterministic where possible

---

## Readiness Checklist

Use this checklist before relying on airepo in AI workflows.

- [ ] repository initialized
- [ ] repository inspected
- [ ] repository index generated
- [ ] context bundle generated
- [ ] prompt assets available if needed

---

## Related Pages

| Continue With | Why |
|---|---|
[[artifacts]] | understand the underlying data model |
[[cli-reference]] | see the commands that generate AI inputs |
[[development]] | extend AI-facing workflows safely |
[[roadmap]] | see future AI integration direction |

---

<details>
<summary><strong>Implementation Note</strong></summary>

The AI integration layer should remain thin.

airepo becomes more useful when it stays focused on **context preparation and repository intelligence**, rather than absorbing every possible AI execution concern into the runtime. Once a tool starts trying to be prompt engine, orchestration layer, model router, agent framework, and product philosophy at the same time, it usually becomes a landfill with badges.

</details>

---

> [!TIP]
> Read **[[artifacts]]** next if you want the concrete structure behind the AI-facing outputs.