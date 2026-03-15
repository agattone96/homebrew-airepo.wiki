> [!IMPORTANT]
> **airepo**  
> Terminal-native AI repository control center

---

# airepo

airepo adds a **structured intelligence layer** to a repository without modifying its source code.

It observes the repository, generates deterministic metadata about it, and produces artifacts that make the repository easier for **humans, automation, and AI systems** to reason about.

Instead of treating a repository as only a directory of files, airepo treats it as a **system that can be described, indexed, and analyzed**.

---

## What airepo does

airepo inspects a repository and produces **structured intelligence artifacts** that support:

- repository analysis  
- AI context preparation  
- repeatable development workflows  
- future multi-repository operations  

These artifacts allow tools and AI systems to work with a repository **without repeatedly re-interpreting the entire source tree**.

---

## Operating Model

airepo operates alongside the repository rather than modifying it.

```
Repository
   │
   ▼
airepo Runtime
   │
   ▼
.repo-intelligence/
   │
   ▼
AI / Automation Workflows
```

Key principle:

> The repository remains the **source of truth**.  
> The artifact layer becomes the **intelligence layer**.

---

## Why this exists

Modern repositories are difficult for AI systems to interpret reliably because:

- source trees can be large
- important files are unevenly distributed
- context windows are limited
- ad-hoc prompts lose structure quickly

airepo reduces that chaos by generating **deterministic repository intelligence artifacts** that tools and AI systems can reuse.

---

## Fastest Path

Initialize airepo in an existing repository:

```bash
airepo bootstrap
airepo inspect
airepo index
airepo context
```

This creates and populates:

```
.repo-intelligence/
├── repo-state.json
├── framework-version.json
├── context-bundle.json
└── index/
    └── index-metadata.json
```

These artifacts become the structured representation of the repository.

---

## Current Scope

airepo currently focuses on:

- repository inspection  
- index generation  
- AI context preparation  
- artifact-driven runtime state  

It is intentionally **not** trying to be:

- a Git replacement
- a package manager
- a build orchestrator
- a model host

A tool with boundaries has a better chance of staying useful.

---

## Reading Paths

Choose a path depending on what you want to do.

### I want to use airepo

→ **[Quickstart](quickstart)**

### I want to understand how it works

→ **[Architecture](architecture)**  
→ **[Artifacts](artifacts)**

### I want to build on it

→ **[Development](development)**  
→ **[Roadmap](roadmap)**

---

## Core Principle

airepo prepares **structured repository intelligence** that both humans and AI systems can reliably use.

It does not replace existing tools.

It makes them easier to reason about.

---
