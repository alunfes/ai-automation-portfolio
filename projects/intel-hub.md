# Intel Hub

> Personal intelligence collection and AI-powered analysis system — automated signal gathering with local AI processing.

---

## What It Is

Intel Hub is a self-hosted intelligence platform that continuously collects information from configured sources, scores it by importance, and delivers AI-generated analysis to a personal dashboard. It replaces manual information gathering with an automated pipeline that runs on a VPS and processes everything locally.

The key design goal: **zero ongoing cost after setup**, using only self-hosted components and local AI models.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        VPS (Remote)                         │
│                                                             │
│  ┌─────────────────────┐    ┌──────────────────────────┐    │
│  │   Collector Service  │    │      API Service         │    │
│  │                     │    │                          │    │
│  │  Plugin 1 ──┐       │    │  REST endpoints          │    │
│  │  Plugin 2 ──┼──→ DB │    │  Auth middleware          │    │
│  │  Plugin N ──┘       │    │  Rate limiting            │    │
│  └─────────────────────┘    └──────────────────────────┘    │
│                                          │                   │
│  ┌─────────────────────────────────────┐ │                   │
│  │         Dashboard Service           │ │                   │
│  │  (Web UI for browsing intel items)  │◄┘                   │
│  └─────────────────────────────────────┘                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ API pull (scheduled)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      LOCAL MACHINE                          │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  AI Analysis Pipeline                │   │
│  │                                                      │   │
│  │  Fetch new items → Score importance → Generate       │   │
│  │  analysis → Tag & categorize → Push summary          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Collector Service — Plugin System

The collector is plugin-based. Each plugin is a self-contained module that knows how to:
1. Fetch data from a specific source
2. Normalize it to a standard intel item schema
3. Deduplicate against previously collected items

**Standard intel item schema**:
```
{
  source:      string   (plugin identifier)
  title:       string
  content:     string
  url:         string   (optional)
  published:   datetime
  importance:  float    (0.0 – 1.0, set by AI scoring)
  tags:        string[]
  raw:         object   (source-specific metadata)
}
```

Plugins are loaded dynamically — adding a new data source requires only a new plugin file, no changes to the core collector.

---

## AI-Generated Source Suggestions

A unique feature: the system can suggest new data sources to add. When the AI analysis pipeline notices recurring topics or gaps in coverage ("I keep seeing references to X but have no primary source for it"), it surfaces a source suggestion to the dashboard. The user approves or dismisses the suggestion, and approved suggestions are scaffolded into new plugins automatically.

---

## Importance Scoring

Every collected item is scored for importance before storage. Scoring considers:
- **Recency**: More recent items score higher by default
- **Source authority**: Configured per-plugin based on the user's trust weighting
- **Topic relevance**: Cosine similarity against a user-defined topic interest profile
- **Novelty**: Lower score if similar content was seen recently (deduplication signal)
- **Engagement signals**: Interaction metrics from source APIs where available

Importance scores drive the dashboard sort order and determine which items get AI-generated summaries (high-importance items only, to manage compute).

---

## Blueprint → Development Pipeline Demonstration

Intel Hub was the clearest example of the **blueprint-before-code** methodology:

1. **Blueprint phase**: Full architecture documented — services, APIs, plugin interface, data schema, AI pipeline
2. **Review phase**: Blueprint reviewed for gaps; 4 design changes made before any code written
3. **Development phase**: Implementation followed blueprint closely; major deviations were flagged and documented
4. **E2E phase**: Full container topology tested before any manual testing

The result: first deployment was functional end-to-end with no architectural pivots required post-implementation.

---

## E2E Testing — 12/12 Pass

The E2E test suite runs against the full Docker Compose stack:

| Test | Validates |
|------|-----------|
| Plugin loads and collects data | Collector service + plugin interface |
| Deduplication works across runs | DB write idempotency |
| API authentication required | Auth middleware |
| Items appear in dashboard | API → Dashboard data flow |
| Importance scoring applied | AI scoring pipeline |
| Source suggestion generated | AI analysis → suggestion pipeline |
| Plugin added via suggestion | Scaffolding automation |
| Old items pruned correctly | Retention policy |
| API rate limiting enforced | Rate limiter middleware |
| Local AI pull succeeds | VPS API → local machine connectivity |
| Analysis summary generated | Local AI pipeline |
| Dashboard sort by importance | Frontend sort logic |

**3 bugs caught by E2E that unit tests missed**:
1. Deduplication failed when two plugins collected the same URL with different normalizations — not testable in unit tests without real DB
2. Rate limiter state was not shared across API service instances — only visible under multi-instance E2E scenario
3. Dashboard sort applied before importance scores were written — race condition only visible in full pipeline test

---

## Design Decisions

**Why VPS + local AI split?**
The VPS runs 24/7 collection without keeping a powerful local machine running. Local AI processing happens in scheduled batches — no cloud AI costs, no data leaving the local network for analysis.

**Why a plugin system instead of hard-coded sources?**
Data sources change. Platforms add auth requirements, change APIs, or shut down. A plugin boundary means any source can be swapped or added without touching core logic. The plugin interface also makes the AI-generated source suggestion feature possible — the system knows exactly what a new plugin needs to implement.

**Why importance scoring before storage?**
Storage is cheap; attention is not. Scoring at ingest time means the dashboard is always sorted by signal value, and the AI analysis pipeline only processes high-value items — keeping compute manageable without manual curation.
