# AI Automation Portfolio

> Automated systems built with Claude — from trading infrastructure to self-evolving income engines.

This portfolio showcases a collection of production-ready AI automation projects, each demonstrating different aspects of autonomous system design: self-evolution, security-by-default, container-native architecture, and Claude-driven orchestration.

---

## Projects

| Project | Description | Status |
|---------|-------------|--------|
| [Income Factory](projects/income-factory.md) | Holding company model for discovering, evaluating, and launching automated income streams | Production |
| [Hype Trading System](projects/hype-trading-system.md) | Full trading infrastructure for Hyperliquid perpetual futures (4 repos) | Production |
| [Intel Hub](projects/intel-hub.md) | Personal intelligence collection and AI-powered analysis system | Production |
| [Claude Forge](projects/claude-forge.md) | Unified design + development framework powering all other projects | Framework |

---

## Technology Stack

### AI & Orchestration
- **Claude** (Anthropic) — primary reasoning, code generation, system design
- Claude Skills — reusable prompt modules for domain-specific tasks
- Claude Hooks — automated pre/post-action security and quality gates
- Multi-agent orchestration with propose-first interaction model

### Infrastructure
- **Docker / Docker Compose** — container-native deployment
- **TimescaleDB** — time-series data storage for trading systems
- **VPS (Linux)** — self-hosted backend services
- **GitHub Actions** — CI/CD pipelines

### Data & Trading
- **ccxt** — unified exchange connectivity
- **Hyperliquid** — perpetual futures exchange
- **Binance** — fallback data source

### Monitoring & Notifications
- **Discord** — real-time notifications and alerts
- **Custom dashboards** — web-based monitoring UIs

### Development Framework
- **claude-forge** — install.sh scaffolding, standardized project structure
- **Unified BaseStrategy** — shared abstractions across trading strategies
- **Blueprint → Dev pipeline** — design-before-code methodology

---

## Architecture Philosophy

### 1. Automation-First
Every repetitive task is a candidate for automation. Human attention is reserved for decisions that genuinely require judgment — system design, strategy selection, exception handling.

### 2. Self-Evolving Systems
Projects accumulate `lessons-learned.md` files that feed back into the next iteration. The Income Factory ran 5 full iterations (v1–v5), with each version learning from the previous one's failures.

### 3. Security-by-Default
- Secrets never committed to git (enforced via hooks)
- `.env` files gitignored at framework level
- Pre-commit hooks scan for credential patterns
- Example config files use placeholder values only

### 4. Blueprint Before Code
All projects start with a structured design phase (claude-blueprint) before any implementation begins. This catches architectural mistakes early and produces documentation as a byproduct.

### 5. Container-Native
All services run in Docker containers. This enables:
- Reproducible environments
- E2E testing against real container topology
- Hot deployment without downtime
- Self-healing via restart policies

---

## Key Achievements

- **25 issues** found and fixed in the Hype Trading system via systematic review (5 CRITICAL, 10 HIGH, 10 MEDIUM)
- **12/12 E2E tests** passing for Intel Hub, catching 3 bugs that unit tests missed
- **5 iterations** of Income Factory evolution, converging on platform-mediated digital products as the optimal model
- **Sub-30-second** hot strategy deployment in the trading system without restart
- **Unified framework** (claude-forge) that scaffolds a production-ready project in minutes

---

## How All Projects Connect

See [architecture/overall-system.md](architecture/overall-system.md) for the full picture.

```
claude-forge (framework)
    ├── scaffolds → income-factory
    ├── scaffolds → hype-trading system
    ├── scaffolds → intel-hub
    └── scaffolds → future projects

All projects share:
    ├── Security hooks (pre-commit secret scanning)
    ├── CI/CD pipeline (GitHub Actions)
    ├── Discord notifications
    ├── Dashboard monitoring
    └── Self-evolution (lessons-learned.md)
```

---

## Lessons Learned

See [lessons-learned.md](lessons-learned.md) for sanitized key insights from building these systems.

---

## License

[MIT](LICENSE)
