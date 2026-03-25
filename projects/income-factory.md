# Income Factory

> A self-evolving holding company model for discovering, evaluating, and launching automated income streams.

---

## What It Is

Income Factory is an AI-driven research and launch platform modeled after a corporate holding company structure. The "HQ" orchestrates research, analysis, and review cycles. Approved income stream candidates are spun up as "subsidiaries" — isolated, self-contained automation projects with their own goals and feedback loops.

The system is not just automated — it's **self-evolving**. Each research cycle produces lessons that feed back into the next iteration, improving both the research methodology and the selection criteria over time.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    INCOME FACTORY HQ                    │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Research   │  │   Analysis   │  │    Review    │  │
│  │   Pipeline   │→ │   Pipeline   │→ │   Pipeline   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│         │                                    │          │
│         ▼                                    ▼          │
│  ┌──────────────┐                   ┌──────────────┐    │
│  │  Opportunity │                   │  Blueprint   │    │
│  │  Database    │                   │  Generator   │    │
│  └──────────────┘                   └──────────────┘    │
└─────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────┐
              │        SUBSIDIARY         │
              │  (Launched income stream) │
              └───────────────────────────┘
```

---

## Research Pipeline

Four specialized researcher types cover different opportunity classes:

| Researcher | Focus Area |
|-----------|-----------|
| **Market Researcher** | Identifies market gaps, demand signals, underserved niches |
| **Technical Researcher** | Evaluates feasibility, technology requirements, build complexity |
| **Financial Researcher** | Models revenue potential, cost structure, margin analysis |
| **Competitive Researcher** | Analyzes competition, differentiation opportunities, barriers |

Each researcher produces a structured report. Reports are merged into a unified opportunity profile before scoring.

---

## Analysis Pipeline — 11-Dimension Scoring

Every opportunity is scored across 11 dimensions, each weighted by strategic importance:

| Dimension | Weight | What It Measures |
|-----------|--------|-----------------|
| Revenue Potential | High | Realistic earning ceiling |
| Time to Revenue | High | How quickly can cash flow begin |
| Automation Potential | High | % of operations that can be automated |
| Capital Requirements | Medium | Upfront investment needed |
| Market Size | Medium | Total addressable market |
| Competition Level | Medium | Saturation and differentiation difficulty |
| Technical Complexity | Medium | Build difficulty, maintenance burden |
| Scalability | Medium | Growth ceiling without proportional cost increase |
| Risk Level | Medium | Failure modes and mitigation difficulty |
| Sustainability | Low | Long-term viability, dependency risks |
| Alignment | Low | Fit with existing skills and infrastructure |

A composite score gates progression to the review phase.

---

## Review Pipeline — Meta-Cognitive Layer

Before a blueprint is generated, a dedicated Review agent performs meta-cognitive analysis:

- **Assumption audit**: Which assumptions is the analysis taking for granted?
- **Black swan check**: What would invalidate this opportunity entirely?
- **Customer simulation**: Would a real customer actually pay for this?
- **Feasibility stress test**: What happens if key assumptions are 20% worse than modeled?

This layer was added after v2, when analysis scores were consistently optimistic and not matching real-world results.

---

## Skills — 8 Specialized Modules

| Skill | Purpose |
|-------|---------|
| `research-opportunity` | Orchestrates the 4-researcher pipeline for a given idea |
| `score-opportunity` | Applies 11-dimension scoring framework |
| `review-opportunity` | Meta-cognitive review and stress testing |
| `generate-blueprint` | Produces a full project blueprint for approved opportunities |
| `launch-subsidiary` | Scaffolds a new subsidiary project from a blueprint |
| `monitor-subsidiary` | Tracks subsidiary health and revenue metrics |
| `evolve-criteria` | Updates scoring weights based on subsidiary performance data |
| `lessons-learned` | Synthesizes insights from current iteration into lessons |

---

## Dashboard & Notifications

- **Web dashboard**: Real-time view of all opportunities in pipeline, subsidiary status, revenue tracking
- **Discord integration**: Notifications for research completion, scoring results, blueprint approvals, subsidiary alerts
- **Iteration reports**: End-of-cycle summary with lessons learned and criteria evolution

---

## Self-Evolution — 5 Iterations (v1–v5)

| Version | Key Change | Lesson That Drove It |
|---------|-----------|---------------------|
| v1 | Initial system: consulting/freelance focus | Human time is not scalable — contradicts automation-first |
| v2 | Added digital products (courses, templates) | Platform dependency risk underweighted |
| v3 | Added meta-cognitive review layer | Analysis was too optimistic without adversarial questioning |
| v4 | Added customer simulation to feasibility | "Would someone pay?" was not being modeled rigorously |
| v5 | Converged on platform-mediated products | Best balance of automation, scalability, and low capital |

Each iteration updated the scoring weights, the researcher prompts, and the review criteria — the system learned its own evaluation heuristics.

---

## Key Innovation

The most significant architectural insight: **feasibility scoring must include customer simulation**, not just technical feasibility. A system that can be built but won't be bought scores 0, not 10. This seems obvious in retrospect but wasn't modeled until v4, after two subsidiaries launched to minimal traction.
