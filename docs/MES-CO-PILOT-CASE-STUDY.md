# MES Co-Pilot — Deterministic Chart Context & On-Demand AI

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="../assets/portfolio/mes-co-pilot/hero.png" alt="MES Co-Pilot conceptual architecture summary showing two separate paths: deterministic chart-event state direct to UI with no LLM on ingest, and user-triggered on-demand AI explanations via evidence packet and intent router with no order execution" width="920" />
</p>
<!-- markdownlint-enable MD033 -->

**Turning chart observations into structured state and bounded AI explanations—without letting an LLM own facts or execute orders.**

| | |
| --- | --- |
| **Type** | Independently initiated decision-support / education project (not employment) |
| **Ownership** | Initiated and directed AI-assisted implementation, architecture, integration, and validation (not sole manual coding) |
| **Milestone & status** | Historical **May 2026** milestone; **maintain-only since July 2026** (no current live-service verification) |
| **Scope distinction** | Original **MES Co-Pilot**—distinct from the later [Autonomous Trading Systems Lab](https://github.com/heyitschien/autonomous-lab-case-study) |
| **Public boundary** | Conceptual diagrams and sanitized historical receipts only; private repo, URLs, credentials, strategy details, levels, raw payloads, and archived screenshots/b-roll are omitted |

**[Open the visual web edition →](https://heyitschien.github.io/heyitschien/case-studies/mes-co-pilot/)** · **[Compare with Autonomous Trading Systems Lab →](https://github.com/heyitschien/autonomous-lab-case-study)** · **[← Back to profile README](../README.md#start-here)**

---

## 30–60 second scan

- **Problem:** While learning trading, I discovered TradingView Pine Script and asked how chart observations could become structured context an AI assistant can explain—reducing repeated manual orientation every time I returned to a chart.
- **Core design rule:** **No LLM on ingest; facts are owned by deterministic code; no order execution.** State flows directly from webhooks and PostgreSQL into the UI; an LLM is invoked only on demand when the user asks for an explanation or chat.
- **What shipped in May 2026:** Pine Script v6 confirmed-bar alerts → TradingView HTTPS JSON → Node.js/Express Railway webhook → Neon PostgreSQL → deterministic state aggregation with per-stream freshness and market clock → REST → locally built/load-unpacked React/TypeScript/Vite Chrome MV3 extension (not Chrome Web Store distribution) and companion React dashboard.
- **Hard problems tackled:** Reconciling two legitimate symbol formats via canonical alias normalization at ingest and read (shipped May 15; legacy rows intentionally not backfilled), tracking independent per-stream freshness with saved-vs-fresh and market-closed UX, and deterministic intent routing (`greeting`, `glossary`, `market recap`, `refusal`).
- **Honest historical evidence (May 2026):** `31/31` routing-only checks without LLM (May 26); `23/23` recorded production contract cases (May 24); recorded production health, state, and chat checks (May 23); `25/48` full chat behavior baseline under stale weekend conditions (May 23); May 24 lock checklist still had a thread defect and hardening items pending.
- **Why it transfers:** Directly mirrors **CRM identity reconciliation**, **business data freshness**, **user enablement**, and **layered AI evaluation** in customer-facing implementation roles.

---

## Origin and the real workflow problem

While learning trading, I discovered TradingView Pine Script and ran into a practical orientation problem: looking at raw chart alerts and multiple indicators repeatedly required piecing together what changed, what was still current, and what was stale—especially across sessions and market closures.

The real question was not “can a chatbot guess what the market will do?” It was:

> **How can chart observations become structured, verifiable context that an AI assistant can explain on demand—without letting the model invent state or cross into execution?**

I independently initiated and directed the system using AI-assisted implementation and validation. This was decision-support and education software—not employment, not a commercial product, and not sole manual coding.

MES Co-Pilot is also **distinct from the later [Autonomous Trading Systems Lab](https://github.com/heyitschien/autonomous-lab-case-study)**, which is a separate public-safe systems research case study focused on fail-closed validation and human decision gates.

---

## Two-path architecture

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="../assets/portfolio/mes-co-pilot/architecture.png" alt="Conceptual two-path architecture diagram: Path 1 moves TradingView Pine v6 confirmed-bar JSON alerts through an Express Railway webhook, Neon PostgreSQL, deterministic state aggregation with per-stream freshness and market clock, and REST directly to the local load-unpacked Chrome MV3 extension and companion React dashboard with no LLM on ingest; Path 2 passes a structured evidence packet through a deterministic intent router to an on-demand LLM only when the user requests explanation or chat" width="920" />
</p>
<!-- markdownlint-enable MD033 -->

```text
Path 1 — Deterministic state direct to UI (no LLM on ingest)
  Pine Script v6 confirmed-bar events
  → TradingView HTTPS JSON alerts
  → Node.js / Express webhook on Railway (validate + canonical alias normalize)
  → Neon PostgreSQL
  → Deterministic state aggregation + per-stream freshness + market clock
  → REST API
  → React / TypeScript / Vite Chrome MV3 extension (locally built / load-unpacked)
    + companion React dashboard

Path 2 — On-demand explanation & chat (user-requested only)
  Structured evidence packet (from deterministic state)
  + deterministic intent routing (greeting | glossary | market recap | refusal)
  → On-demand LLM (only when user requests explanation/chat)
  → Extension chat & orientation response
```

### Why separating the two paths mattered

1. **Facts stay deterministic:** Ingest validation, symbol identity, event persistence, stream age, and market-clock state live in deterministic backend code—never in an LLM prompt.
2. **UI remains usable without AI:** The locally built/load-unpacked Chrome MV3 extension and companion React dashboard read structured state directly over REST even if the user never opens chat.
3. **AI stays bounded and on demand:** When the user asks for an explanation, the backend packages deterministic state into a separate evidence packet, classifies intent first (`greeting`, `glossary`, `market recap`, or `refusal`), and invokes the LLM only when needed.
4. **Hard scope boundary:** No order execution, no broker integration, no direct-exchange connection, and no Chrome Web Store distribution.

---

## Key implementation realities solved

### 1. Canonical symbol identity reconciliation (May 15, 2026)

Two legitimate symbol formats arrived from valid upstream sources, splitting persistence and preventing state merges across streams.

- **Fix shipped May 15, 2026:** Added canonical alias normalization at both ingest and read time so incoming events and read-side queries reconcile onto a single canonical identity.
- **Explicit data-hygiene boundary:** Legacy database rows written prior to May 15 were **not backfilled**—kept explicit rather than hidden.

### 2. Per-stream freshness and market-closed UX

Multiple evidence streams age independently. Treating an entire dashboard as “live” whenever one event arrives creates misleading UX—especially after hours or over weekends.

- Computed freshness **per stream** alongside an explicit **market clock**.
- Surfaced clear **saved vs. fresh** indicators and **market-closed** UX states so users could tell historical saved context apart from active session updates.

### 3. Bounded intent routing before LLM calls

Instead of sending every user prompt directly to an open-ended model call, an intent routing layer separated:

- **Greeting** (lightweight orientation)
- **Glossary** (educational terminology explanations)
- **Market recap** (grounded in the structured evidence packet and freshness state)
- **Refusal** (out-of-scope or unsupported requests, such as execution or ungrounded predictions)

### 4. CI and deployment definition

- Backend built and deployed on Railway with Neon PostgreSQL persistence.
- CI defined with **GitHub Actions**, **Docker**, **module/routing preflight checks**, and a **health probe**.
- Recorded production **health, state, and chat checks** on **May 23, 2026** (private screenshots and b-roll from that period were archived privately and are not supplied here).

---

## Recorded historical validation and open boundaries

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="../assets/portfolio/mes-co-pilot/evidence-panel.png" alt="Quality and trust evidence panel summarizing historical May 2026 validation receipts: 31/31 deterministic routing-only checks without LLM on May 26, 23/23 recorded production contract cases on May 24, 25/48 full chat behavior baseline under stale weekend conditions on May 23, and pending thread defect and hardening items on the May 24 lock checklist, alongside explicit non-claims" width="920" />
</p>
<!-- markdownlint-enable MD033 -->

Every validation receipt below is **historical (May 2026)** and scoped strictly to what it actually tested:

| Date (2026) | Check / Artifact | Recorded Result | Scope & Honest Context |
| --- | --- | --- | --- |
| **May 26** | Routing-only suite | **31 / 31** | Deterministic intent routing (`greeting`, `glossary`, `market recap`, `refusal`); **no LLM invoked** |
| **May 24** | Production contract cases | **23 / 23** | Recorded contract verification against production API/state expectations |
| **May 23** | Production health, state, and chat checks | **Recorded** | Historical checks against deployed backend; private screenshots/b-roll archived off-repo and not supplied |
| **May 23** | Full chat behavior baseline | **25 / 48** | End-to-end LLM chat baseline recorded under **stale weekend** market-closed conditions |
| **May 24** | Lock checklist | **Pending items** | Thread defect and hardening work remained **pending** at lock |
| **July 2026+** | Lifecycle posture | **Maintain-only** | Historical milestone; **no current live-service verification** |

Reporting `31/31` routing checks alongside `25/48` stale-weekend chat behavior and unresolved May 24 lock-checklist items is deliberate: deterministic contract passes never substitute for end-to-end LLM reliability or current uptime proof.

---

## Transferable hiring signals

Although the origin was personal trading education, the engineering and implementation patterns transfer directly to customer-facing AI implementation and technical solutions work:

| Transferable Area | How MES Co-Pilot Demonstrates It |
| --- | --- |
| **CRM identity reconciliation** | Reconciling two valid external identifier formats via canonical alias normalization at ingest and read, while honestly documenting unbackfilled legacy records. |
| **Business data freshness** | Modeling independent per-stream aging, explicit saved-vs-fresh indicators, and operating-hours / market-clock states so stale data is never misread as live. |
| **User enablement** | Reducing repeated manual orientation by turning raw webhook events into structured summaries, glossary support, and clear refusal boundaries. |
| **AI evaluation discipline** | Separating deterministic routing checks (`31/31`, no LLM), production contracts (`23/23`), and full LLM chat baselines (`25/48` on stale weekend) instead of blending them into a single inflated claim. |

---

## Boundaries — what this is not claiming

- **Not sole manual coding or employment:** Independently initiated and directed AI-assisted implementation and validation.
- **Not currently verified live:** Historical May 2026 receipts only; maintain-only since July 2026; no current service availability or uptime claim.
- **Not full reliability:** The May 23 full chat baseline was `25/48` (stale weekend), and the May 24 lock checklist still had a thread defect and hardening items pending.
- **Not trading performance or execution:** Decision-support and education only—no order execution, profitability, strategy performance, or direct-exchange claims.
- **Not commercial or Chrome Web Store distribution:** No customers or revenue claimed; Chrome MV3 extension was locally built / load-unpacked.
- **Not Autonomous Trading Systems Lab:** Separate earlier system; see [Autonomous Trading Systems Lab](https://github.com/heyitschien/autonomous-lab-case-study) for that distinct study.
- **No faux screenshots or private data:** Diagrams are explicitly conceptual; private repo links, URLs, credentials, strategy parameters, market levels, raw payloads, and archived screenshots/b-roll are excluded.

---

## AI and tool attribution

AI-assisted tools accelerated implementation, refactoring, test scaffolding, and documentation. I remained accountable for the product framing, deterministic-vs-LLM architecture boundary, canonical alias reconciliation decision, freshness/market-clock UX rules, validation interpretation, privacy boundary, and honest scope reporting.

Deeper attribution pattern: [Model and tool attribution](MODEL-AND-TOOL-ATTRIBUTION.md).

---

## Related public links

- **[Visual web edition (GitHub Pages) →](https://heyitschien.github.io/heyitschien/case-studies/mes-co-pilot/)**
- **[Profile README — Start here →](../README.md#start-here)**
- **[Capability evidence map →](CAPABILITY-EVIDENCE-MAP.md)**
- **[Visual case-study standard →](VISUAL-CASE-STUDY-STANDARD.md)**
- **[Related public study: Autonomous Trading Systems Lab →](https://github.com/heyitschien/autonomous-lab-case-study)**
