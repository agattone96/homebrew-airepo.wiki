# Development

> [!IMPORTANT]
> This page describes how to **contribute to airepo**, understand the codebase, and safely extend the runtime.

![dev](https://img.shields.io/badge/development-active-blue)
![runtime](https://img.shields.io/badge/runtime-python-success)
![interface](https://img.shields.io/badge/interface-cli-black)

---

# Development Philosophy

airepo is designed with several engineering priorities.

| Priority | Description |
|---|---|
Deterministic behavior | identical repository state produces identical artifacts |
Stable interfaces | CLI command surface should remain predictable |
Runtime isolation | logic lives in the runtime, not the shell entrypoint |
Extensibility | system should support future runtime modules |

The development process aims to preserve these guarantees.

---

# Project Structure

Typical repository layout:

```text
repo/
├ bin/
│   └ airepo
│
├ runtime/
│
├ docs/
│
└ .repo-intelligence/
```

| Directory | Purpose |
|---|---|
`bin/` | CLI entrypoint |
`runtime/` | runtime implementation |
`docs/` | documentation and wiki |
`.repo-intelligence/` | generated runtime artifacts |

---

# Development Workflow

Contributors typically follow this workflow.

```mermaid
flowchart LR

Clone["Clone Repository"]
Setup["Setup Environment"]
Modify["Modify Runtime"]
Test["Run Tests"]
Submit["Submit Changes"]

Clone --> Setup
Setup --> Modify
Modify --> Test
Test --> Submit
```

---

# Setting Up the Development Environment

Clone the repository.

```bash
git clone https://github.com/<org>/airepo.git
```

Move into the project directory.

```bash
cd airepo
```

Ensure the CLI entrypoint is executable.

```bash
chmod +x bin/airepo
```

Verify CLI availability.

```bash
./bin/airepo help
```

---

# Python Environment

The runtime is implemented in Python.

Create a virtual environment.

```bash
python -m venv .venv
```

Activate the environment.

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# Development Cycle

Typical development iteration:

```mermaid
sequenceDiagram

Developer->>Runtime: implement change
Runtime->>CLI: expose command behavior
CLI->>Artifacts: update repository intelligence
Developer->>Tests: verify behavior
Tests-->>Developer: confirm result
```

---

# Adding a New Command

Commands follow a consistent pattern.

1. add command handler in runtime
2. register command in CLI dispatcher
3. update documentation
4. validate artifact behavior

Example CLI invocation:

```bash
airepo <command>
```

Example command flow:

```mermaid
flowchart TD

CLI["CLI Command"]
Dispatcher["Command Dispatcher"]
Handler["Runtime Handler"]
Artifacts["Artifact Update"]

CLI --> Dispatcher
Dispatcher --> Handler
Handler --> Artifacts
```

---

# Runtime Development Guidelines

Runtime code should follow these principles.

| Rule | Explanation |
|---|---|
Avoid global state | runtime behavior should be deterministic |
Prefer structured outputs | artifacts should be machine-readable |
Isolate filesystem writes | only artifact system writes files |
Avoid modifying repository code | runtime should remain non-invasive |

---

# Artifact Safety

Runtime artifacts must always be written to:

```
.repo-intelligence/
```

Artifacts must never be written to:

- source directories
- configuration directories
- build directories

---

# Testing Strategy

The project uses several testing approaches.

| Test Type | Purpose |
|---|---|
CLI tests | verify command behavior |
Artifact tests | validate artifact schema |
Runtime tests | ensure runtime operations succeed |

Example CLI test:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
```

Expected result:

```
.repo-intelligence/
```

should contain valid artifacts.

---

# Debugging

Common debugging steps.

Check CLI availability.

```bash
airepo help
```

Inspect artifact directory.

```bash
ls .repo-intelligence
```

View repository state.

```bash
cat .repo-intelligence/repo-state.json
```

---

# Code Review Expectations

Pull requests should:

- explain the problem being solved
- describe runtime behavior changes
- document artifact schema changes
- update related documentation

---

# Future Development Areas

Areas where contributions are particularly valuable.

| Area | Description |
|---|---|
repository analysis | deeper structural inspection |
artifact schema | richer metadata models |
AI context generation | improved context summarization |
runtime extensibility | plugin architecture |
CLI usability | improved command UX |

---

# Contributor Checklist

Before submitting changes ensure:

- [ ] CLI commands work correctly
- [ ] runtime artifacts remain valid
- [ ] documentation updated
- [ ] tests executed

---

# Related Pages

| Topic | Link |
|---|---|
Overview | [[overview]] |
Architecture | [[architecture]] |
CLI Reference | [[cli-reference]] |
Roadmap | [[roadmap]] |

---

<details>
<summary><strong>Contributor Philosophy</strong></summary>

airepo aims to remain simple and deterministic.

Contributions should favor clarity and reliability over complexity.

If a feature cannot be explained simply in the documentation, it is probably too complex for the current system.

</details>

---

> [!TIP]
> After understanding development practices, review the **[[roadmap]]** to see where contributions are most valuable.