# Overall System Architecture

> How all projects in the portfolio connect and interact.

---

## High-Level Topology

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLAUDE FORGE                                │
│                    (Framework / Foundation)                         │
│                                                                     │
│  Skills ──→ Design + Development + Review                           │
│  Hooks  ──→ Security + Quality + Notification                       │
│  install.sh ──→ Project scaffolding                                 │
└──────────────────────┬──────────────────────────────────────────────┘
                       │ generates / scaffolds
          ┌────────────┼────────────┬────────────────┐
          ▼            ▼            ▼                ▼
  ┌──────────────┐ ┌──────────┐ ┌──────────┐  ┌──────────────┐
  │Income Factory│ │  Hype    │ │  Intel   │  │Future Project│
  │              │ │ Trading  │ │   Hub    │  │              │
  │  Research    │ │  System  │ │          │  │ (blueprint   │
  │  Analysis    │ │  4 repos │ │Collector │  │  pending)    │
  │  Review      │ │          │ │API       │  └──────────────┘
  │  Blueprint   │ │Data      │ │Dashboard │
  │  Subsidiary  │ │Backtest  │ │AI Pipe   │
  └──────────────┘ │Trading   │ └──────────┘
                   │Deploy    │
                   └──────────┘
```

---

## Shared Infrastructure Components

All projects are built on the same infrastructure foundation, established by Claude Forge:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SHARED INFRASTRUCTURE                            │
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │  Security Hooks │  │   CI/CD (GHA)   │  │    Discord      │    │
│  │                 │  │                 │  │  Notifications  │    │
│  │ pre-commit scan │  │ lint → test →   │  │                 │    │
│  │ secret blocking │  │ build → deploy  │  │ deploy alerts   │    │
│  │ format enforce  │  │ E2E gate        │  │ error alerts    │    │
│  └─────────────────┘  └─────────────────┘  │ health reports  │    │
│                                             └─────────────────┘    │
│  ┌─────────────────┐  ┌─────────────────┐                          │
│  │     Docker      │  │  Self-Evolution │                          │
│  │                 │  │                 │                          │
│  │ Compose stacks  │  │ lessons-learned │                          │
│  │ Self-healing    │  │ per project     │                          │
│  │ Health checks   │  │ feeds into      │                          │
│  │ Restart policy  │  │ claude-forge    │                          │
│  └─────────────────┘  └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Data Flows Between Projects

### Intel Hub → Income Factory

Intel Hub's collected signals can feed Income Factory's research pipeline. When Intel Hub surfaces a market trend or opportunity signal at high importance, it can be injected as a seed idea into the Income Factory research pipeline, bypassing the initial ideation phase.

```
Intel Hub (high-importance item)
    └──→ Income Factory research queue
              └──→ Standard 4-researcher pipeline
```

### Claude Forge → All Projects (Ongoing)

Claude Forge is not just a bootstrapping tool — it evolves continuously. When a project's `lessons-learned.md` identifies a systemic issue (e.g., "E2E tests always need a container health check wait"), that lesson is promoted to the forge framework, updating the scaffolding template for all future projects.

```
Project lessons-learned.md
    └──→ Claude Forge skill/hook update
              └──→ Next project inherits the fix automatically
```

---

## Security Boundary Model

```
┌──────────────────────────────────────────────────────────────────┐
│  PUBLIC (GitHub)                                                  │
│                                                                   │
│  Source code, documentation, config templates (*.example.*)      │
│  No secrets, no URLs, no API keys, no webhook tokens             │
└──────────────────────────────────────────────────────────────────┘
                              │
                              │ .gitignore boundary
                              │
┌──────────────────────────────────────────────────────────────────┐
│  PRIVATE (Local / Server)                                         │
│                                                                   │
│  .env files           ──→ Runtime secrets                         │
│  config/*.json        ──→ Live service configurations             │
│  TimescaleDB data     ──→ Market data and intel items             │
│  Strategy parameters  ──→ Live trading configuration             │
└──────────────────────────────────────────────────────────────────┘
```

The gitignore boundary is enforced by `pre-commit-secrets` hook on every project. Commits that contain patterns matching credentials, webhook URLs, API keys, or private config files are blocked before they reach the remote.

---

## Deployment Architecture

```
                    ┌─────────────────────┐
                    │       GitHub        │
                    │   (source of truth) │
                    └──────────┬──────────┘
                               │ push
                               ▼
                    ┌─────────────────────┐
                    │    GitHub Actions   │
                    │    CI/CD Pipeline   │
                    │                     │
                    │  lint → test → E2E  │
                    │  build Docker image │
                    │  push to registry   │
                    └──────────┬──────────┘
                               │ deploy trigger
                               ▼
             ┌─────────────────────────────────┐
             │              VPS                │
             │                                 │
             │  Docker Compose                 │
             │  ├── Service A (latest image)   │
             │  ├── Service B (latest image)   │
             │  └── TimescaleDB               │
             └─────────────────────────────────┘
```

---

## Evolution Roadmap

The portfolio's architecture suggests natural next directions:

1. **Cross-project orchestration layer**: A meta-orchestrator that routes signals between projects (Intel Hub → Income Factory, performance data → strategy evolution)
2. **Unified monitoring dashboard**: Single view across all project health metrics and alerts
3. **Automated portfolio review**: A periodic agent that reviews all projects' lessons-learned files and identifies cross-project patterns

These are not yet built — they represent the natural next iteration given the current architecture.
