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
