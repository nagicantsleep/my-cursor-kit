Cursor Kit for Cursor
======================

Comprehensive, modular tooling for supercharging Cursor with specialist agents, reusable skills, opinionated workflows, and project-validation scripts – all wired to live inside your project's `.cursor` folder.

### Overview

- **20 specialist agents** in `agents/` (e.g. `frontend-specialist`, `backend-specialist`, `orchestrator`).
- **36 reusable skills** in `skills/` (architecture, testing, security, frontend, backend, etc.).
- **11 slash-command workflows** in `workflows/` (e.g. `/plan`, `/debug`, `/deploy`, `/ui-ux-pro-max`).
- **Global rules** in `rules/` (coding standards, semantic commits, stack-specific conventions).
- **Project scripts** in `scripts/` (validation, preview automation, session management).

For a detailed breakdown of agents, skills, and workflows, see `ARCHITECTURE.md`.

### Directory structure

```plaintext
.cursor/
├── ARCHITECTURE.md       # High‑level system overview
├── agents/               # 20 specialist agents (role descriptions & behavior)
├── skills/               # 30+ skills, each with its own SKILL.md (+ optional assets/scripts)
├── workflows/            # Slash‑command workflows (e.g. /plan, /debug, /deploy)
├── rules/                # Project / workspace rules (semantic commits, stack rules, etc.)
└── scripts/              # Python utilities for validation & automation
```

### Workflows (slash commands)

Workflows are invoked directly from Cursor's chat using slash commands:

Default workflows:
- `/brainstorm` – discovery and ideation.
- `/create` – scaffold or extend features.
- `/debug` – structured debugging flow.
- `/deploy` – deployment-oriented checks and advice.
- `/enhance` – refactors and quality improvements.
- `/orchestrate` – multi-agent collaboration.
- `/plan` – task and milestone planning.
- `/preview` – help running and inspecting local previews.
- `/status` – project status and health.
- `/test` – testing strategies and coverage support.
- `/ui-ux-pro-max` – advanced UI/UX and visual design support.

OpenSpec workflows:
- `/openspec-proposal` – draft a change proposal using OpenSpec.
- `/openspec-apply` – apply a change proposal using OpenSpec.
- `/openspec-archive` – archive a change proposal using OpenSpec.

See the files in `workflows/` for the exact behavior of each command.

### Scripts

All scripts live in `.cursor/scripts/` and are meant to be run from your project root:

```bash
# Quick validation during development
python .cursor/scripts/checklist.py .

# Full verification before deployment
python .cursor/scripts/verify_all.py . --url http://localhost:3000
```

Available scripts:

- **`checklist.py`**: fast, priority-based validation (security, lint, types, tests, UX, SEO).
- **`verify_all.py`**: full, slower suite (everything in `checklist.py` plus Lighthouse, E2E, bundle, mobile, i18n, etc.).
- **`auto_preview.py`**: manages a local dev server for previews.
- **`session_manager.py`**: helper for tracking and managing Cursor sessions.

`auto_preview.py` has a simple CLI:

```bash
python .cursor/scripts/auto_preview.py start 3000
python .cursor/scripts/auto_preview.py status
python .cursor/scripts/auto_preview.py stop
```

It will:

- Detect a suitable `npm` script (`dev` or `start`) from your `package.json`.
- Launch it with a configurable `PORT` (default `3000`).
- Store PID/logs under `.cursor/preview.*` so you can check or stop the server later.

### Rules & conventions

The `rules/` directory contains workspace-wide guidance consumed by agents:

- **`commit-rule.mdc`**: semantic commit conventions for this repository.

You can open these files in Cursor to see the exact standards that will be enforced or suggested during development.

### Using this kit in your project

1. **Place this repository as `.cursor/`** in your project root (as in this setup).
2. **Restart Cursor** so it picks up the agents, skills, rules, and workflows.
3. **Use slash commands** (e.g. `/plan`, `/debug`, `/deploy`) and agent hand-offs as you work.
4. **Run scripts** from your terminal to validate and preview your application as needed.

For deeper internals and statistics (agent/skill counts, coverage, and master scripts), refer to `ARCHITECTURE.md`.

