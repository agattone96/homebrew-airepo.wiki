# Installation

> [!IMPORTANT]
> This page explains how to install **airepo** and verify that the CLI runtime is operational.

![runtime](https://img.shields.io/badge/runtime-python-blue)
![interface](https://img.shields.io/badge/interface-cli-black)
![status](https://img.shields.io/badge/install-supported-success)

---

# Installation Overview

airepo consists of two components:

1. **CLI entrypoint**
2. **runtime core**

```mermaid
flowchart LR

Install["Install airepo"]
CLI["CLI (bin/airepo)"]
Runtime["Python Runtime"]
Repo["Repository"]

Install --> CLI
CLI --> Runtime
Runtime --> Repo
```

---

# Requirements

Before installing airepo ensure the system meets the following requirements.

| Requirement | Version |
|---|---|
Python | 3.10+ |
Git | 2.x+ |
Shell | bash / zsh / compatible |
OS | macOS, Linux |

Optional but recommended:

| Tool | Purpose |
|---|---|
pip | dependency management |
virtualenv | runtime isolation |

---

# Step 1 — Clone the Repository

```bash title="clone airepo repository"
git clone https://github.com/<org>/airepo.git
```

Navigate into the project:

```bash
cd airepo
```

---

# Step 2 — Make the CLI Executable

The CLI entrypoint is located at:

```
bin/airepo
```

Make it executable:

```bash title="enable CLI execution"
chmod +x bin/airepo
```

---

# Step 3 — Add airepo to PATH

Add the CLI to your system PATH.

Temporary session example:

```bash
export PATH="$PWD/bin:$PATH"
```

Permanent option (recommended):

```bash
echo 'export PATH="$HOME/airepo/bin:$PATH"' >> ~/.zshrc
```

Reload shell:

```bash
source ~/.zshrc
```

---

# Step 4 — Verify Installation

Run the help command.

```bash title="verify CLI installation"
airepo help
```

Expected result:

```
airepo — AI repository control center

Available commands:
bootstrap
inspect
index
context
status
doctor
...
```

---

# Installation Verification

Run the following quick test inside any repository:

```bash title="verify runtime functionality"
airepo bootstrap
airepo status
```

Expected output:

```
Repository initialized ✔
Runtime artifacts present ✔
```

---

# Runtime Directory

After installation and initialization, airepo will create:

```
.repo-intelligence/
```

Example structure:

```bash
.repo-intelligence
├ repo-state.json
├ framework-version.json
├ context-bundle.json
└ index
```

---

# Optional: Python Environment Setup

Using a virtual environment is recommended for development.

```bash title="create virtual environment"
python -m venv .venv
```

Activate environment:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Installation Workflow

```mermaid
sequenceDiagram

User->>Git: clone repository
User->>Shell: make CLI executable
Shell->>PATH: add airepo
User->>CLI: run airepo help
CLI-->>User: display command list
```

---

# Installation Checklist

- [ ] repository cloned
- [ ] CLI executable
- [ ] CLI added to PATH
- [ ] help command works
- [ ] runtime verified

---

# Common Problems

> [!WARNING]
> If installation fails, check the following.

| Problem | Cause | Solution |
|---|---|---|
command not found | PATH not configured | add `bin/airepo` to PATH |
permission denied | CLI not executable | run `chmod +x` |
python runtime errors | missing dependencies | install requirements |

---

<details>
<summary><strong>Advanced Setup</strong></summary>

Advanced users may choose to install airepo globally:

```
/usr/local/bin/airepo
```

Or use a package manager wrapper.

Future releases may include:

- pip installation
- brew installation
- standalone binary builds

</details>

---

# Next Steps

After installation continue with:

| Topic | Link |
|---|---|
Quickstart | [[quickstart]] |
First Repository | [[first-repository]] |
Command Overview | [[command-overview]] |

---

> [!TIP]
> Continue to **[[first-repository]]** to initialize airepo inside a real project.