# Claude Forge

> Unified design + development framework — instant scaffolding for production-ready AI automation projects.

---

## What It Is

Claude Forge is the meta-framework that powers all other projects in this portfolio. It provides a standardized, opinionated project structure, a library of reusable Claude skills, a set of automated hooks, and a one-command installer (`install.sh`) that scaffolds a complete production-ready project in minutes.

Every project in this portfolio was built using Claude Forge, which means they all share the same security posture, CI/CD structure, monitoring patterns, and development workflow.

---

## Evolution

```
claude-framework          (v1 — monolithic, hard to customize)
        │
        ▼
claude-blueprint          (v2a — design phase only)
claude-dev-template       (v2b — development phase only)
        │
        ▼
claude-forge              (v3 — unified, design + development + hooks)
```

**v1 (claude-framework)**: A single large framework that tried to cover everything. Difficult to use for projects that didn't need all of it. Skills were too tightly coupled.

**v2 (split)**: Separated design (blueprint) from development (dev-template). Worked well but created friction — two separate toolchains to maintain and keep in sync.

**v3 (claude-forge)**: Reunification with better separation of concerns. Skills are modular and composable. Hooks are declared, not embedded in skills. A single `install.sh` entry point that configures the project for either design-only, development-only, or full design+development mode.

---

## Skills Library

### Design Skills (5)

| Skill | Purpose |
|-------|---------|
| `architecture` | Generate architecture diagrams, component lists, and data flow documentation |
| `blueprint` | Produce a full project blueprint from a high-level description |
| `review-design` | Adversarial review of a blueprint — finds gaps, assumptions, risks |
| `api-contract` | Define API contracts between components before implementation |
| `data-model` | Design data schemas with normalization, indexing, and migration considerations |

### Development Skills (4)

| Skill | Purpose |
|-------|---------|
| `implement` | Generate implementation from a blueprint section |
| `test-plan` | Produce unit + integration + E2E test plan for a component |
| `security-review` | Scan generated code for OWASP top-10 and common misconfigurations |
| `lessons-learned` | Synthesize project learnings into structured lessons for future iterations |

### Agents (3)

| Agent | Purpose |
|-------|---------|
| `architect` | Long-running design session: iterates on architecture until reviewed and approved |
| `developer` | Long-running development session: implements blueprint section by section |
| `reviewer` | Cross-cutting review: examines full project for consistency and quality |

---

## Hooks — 6 Automated Gates

Hooks run automatically at defined points in the Claude interaction lifecycle. They enforce consistency and security without requiring manual steps.

| Hook | Trigger | Action |
|------|---------|--------|
| `pre-commit-secrets` | Before any git commit | Scans staged files for credential patterns; blocks commit if found |
| `pre-commit-format` | Before any git commit | Runs formatter; adds formatted files to staging |
| `post-generate-security` | After code generation | Automatically runs `security-review` skill on new code |
| `post-implement-test` | After implementation | Prompts to run test plan if tests not yet written |
| `pre-deploy-checklist` | Before deployment commands | Verifies environment variables set, secrets not in config, health checks defined |
| `post-deploy-notify` | After successful deployment | Sends Discord notification with deployment summary |

---

## install.sh — Project Scaffolding

A single script that sets up a complete project:

```bash
curl -fsSL https://raw.githubusercontent.com/.../install.sh | bash
```

Scaffolds:
- Standard directory structure (`src/`, `tests/`, `config/`, `docs/`)
- `.gitignore` with secrets and environment files excluded
- `config/*.example.json` placeholder files for all external service configs
- GitHub Actions CI/CD workflow
- Docker Compose template
- Claude skills and hooks configured for the project
- Initial `blueprint.md` template
- `lessons-learned.md` template
- `README.md` template

After `install.sh`, a developer can immediately start the design phase with `architect` agent without any manual setup.

---

## Philosophy

### Propose-First Interaction
All long-running agents propose their plan before executing. The developer reviews and approves (or modifies) before any code is written or files are changed. This prevents large divergences from intent and creates a natural checkpoint for course correction.

### Self-Evolution
Every project built with Claude Forge is expected to accumulate `lessons-learned.md` entries. The forge framework itself evolves based on these lessons — skills are updated, hooks are added, and the blueprint template is refined when recurring pain points are identified.

### Security-by-Default
Security is not a phase or a review step — it is enforced at every commit via hooks, at every code generation via the post-generate hook, and at every deployment via the pre-deploy checklist. New projects inherit all of this automatically.

### Separation of Design and Implementation
The framework enforces that a blueprint exists and has been reviewed before implementation begins. The `developer` agent will not start if no approved blueprint is present. This constraint produces better outcomes: implementation questions are answered at design time, not mid-code.

---

## Key Insight from Building This

The most valuable thing Claude Forge provides is not the skills or the hooks — it's the **enforced workflow**. Without a framework that requires a blueprint before code, the natural tendency is to start coding immediately and document later (or never). By making the design phase a prerequisite rather than optional, every project built with Claude Forge has documentation that reflects the actual system, because it was written first.
