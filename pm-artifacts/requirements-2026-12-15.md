# ADVANCE AI — Requirements Package
**Date:** 2026-12-15
**Based on:** [market-analysis-2026-12-15.md](market-analysis-2026-12-15.md)

---

## Feature Opportunity: Manager Coaching Priorities, Delivered in the CRM

### Why this opportunity
- CRM platforms (Veeva, Salesforce, IQVIA) now summarise calls, so call capture alone no longer differentiates.
- Specialists (STEM AI, KAI Conversations, PraxisPro) compete on coaching but mostly through their own apps and dashboards.
- First-line managers are the people who turn insight into behaviour change, yet they attend only a few calls per rep each quarter and rarely know what to coach next.
- ADVANCE AI already analyses real conversations and benchmarks them with the APEX Pharma Sentiment Score. Turning that into a short, explainable coaching list delivered inside Vault CRM, Salesforce and Teams plays to its strengths, protects it from CRM commoditisation and creates measurable outcomes for renewals.

This fits the core product remit in the job description: discovery with customers, translating unstructured conversation data into actionable insight, data flows and integrations with Engineering, and success metrics tied to customer value.

---

## User Stories

### Story 1: Weekly coaching priorities for each rep
**As a** first-line sales manager,
**I want** a short, prioritised list of coaching areas for each rep, based on their recent conversations,
**so that** I can focus my limited coaching time where it will make the most difference.

#### Acceptance criteria
- **Given** a rep has at least five analysed conversations in the last 30 days, **when** the manager opens that rep's coaching view, **then** they see no more than three coaching priorities ranked by expected impact.
- **Given** a coaching priority is shown, **when** the manager selects it, **then** they see the related APEX sub-score, the trend over the last 90 days and the team benchmark.
- **Given** a rep has fewer than five analysed conversations, **when** the manager opens the coaching view, **then** the system explains that there is not enough data yet instead of showing priorities.

---

### Story 2: Explainable examples from real conversations
**As a** first-line sales manager,
**I want** each coaching priority to link to two or three short example moments from the rep's own conversations,
**so that** my feedback is specific and the rep trusts where it came from.

#### Acceptance criteria
- **Given** a coaching priority is displayed, **when** the manager expands it, **then** they see up to three excerpts with a plain-language explanation of why each was flagged.
- **Given** an excerpt is shown, **when** it contains HCP-identifying information, **then** the HCP's name and identifiers are masked unless the user's role permits them.
- **Given** the manager disagrees with a flagged moment, **when** they mark it as "not relevant", **then** the feedback is stored and used in model evaluation, and the item is removed from that rep's priorities.

---

### Story 3: Coaching priorities inside Vault CRM and Salesforce
**As a** first-line sales manager,
**I want** to see coaching priorities in the CRM I already use,
**so that** I don't have to log into another tool before a one-to-one.

#### Acceptance criteria
- **Given** a client uses Vault CRM or Salesforce Life Sciences Cloud and has enabled the integration, **when** a manager opens a rep's record, **then** the current coaching priorities and APEX trend are visible in an embedded panel.
- **Given** new conversations are analysed, **when** processing completes, **then** the CRM panel updates within 24 hours.
- **Given** the CRM connection fails, **when** a sync is attempted, **then** the failure is logged, the client admin is notified and the last successful data remains visible with its date.

---

### Story 4: Rep view that supports rather than polices
**As a** specialty sales representative,
**I want** to see my own strengths and one or two areas to improve, with examples,
**so that** I can get better on my own terms and don't feel judged by a number.

#### Acceptance criteria
- **Given** a rep opens their own view, **when** priorities exist, **then** they see at least one strength alongside no more than two development areas.
- **Given** a rep views their data, **when** the page loads, **then** no ranking against named colleagues is shown.
- **Given** the client has configured works council or local rules, **when** a rep is in that market, **then** individual-level data is visible only to the roles those rules allow.

---

### Story 5: Medical and commercial separation
**As a** Head of Field Medical,
**I want** MSL conversations to be analysed with medical measures and kept completely separate from commercial coaching,
**so that** Medical Affairs remains independent and compliant.

#### Acceptance criteria
- **Given** a user is tagged as an MSL, **when** their conversations are analysed, **then** only medical engagement measures are applied and no commercial coaching priorities are generated.
- **Given** a commercial user, **when** they search or view any dashboard, **then** no MSL conversation data or derived insight is returned.
- **Given** an auditor requests access history, **when** they run an access report, **then** every view of MSL conversation data is listed with user, role, date and purpose.

---

## One-Page Product Spec: Coaching Priorities

### Problem statement
Pharma field managers are expected to improve the quality of their teams' HCP conversations, but they attend only a small sample of calls and get activity counts rather than quality insight. CRM-based AI now summarises calls, yet nothing tells a manager which rep needs help with what, backed by evidence they can share. Insight stuck in separate dashboards is rarely acted on, and reps resist feedback that feels like surveillance. This limits the behaviour change ADVANCE AI clients pay for and makes the value harder to prove at renewal.

### Proposed solution
A coaching priorities capability that converts ADVANCE AI's conversation analysis into:
- up to three ranked coaching priorities per rep, linked to APEX sub-scores and benchmarks
- short, explainable excerpts from the rep's own conversations, with privacy masking
- an embedded panel in Vault CRM and Salesforce Life Sciences Cloud, plus a Teams notification before scheduled one-to-ones
- a rep-facing view focused on strengths and development, with no named league tables
- configurable controls for works councils, data residency and strict medical and commercial separation

**Discovery first:** interview 8 to 10 first-line managers and 6 to 8 reps across at least two markets (including Germany), and test a clickable prototype with two existing clients before committing to the CRM build.

### Success metrics
| Metric | Target (first two quarters after launch) |
|---|---|
| Managers viewing coaching priorities at least weekly | 60% of enabled managers |
| Coaching priorities marked "not relevant" | under 15% |
| Improvement in APEX sub-score on coached areas | measurable uplift within 90 days for at least half of coached reps (baseline set in pilot) |
| Share of usage coming through CRM panels rather than the ADVANCE AI app | over 50% |
| Rep satisfaction with feedback fairness (survey) | at least 70% positive |

Targets are starting assumptions to validate during discovery and pilot.

### Out of scope
- Real-time coaching during a live HCP call
- Automated scoring used for performance reviews, pay or disciplinary decisions
- AI roleplay or simulated practice conversations
- New CRM connectors beyond Vault CRM and Salesforce Life Sciences Cloud in the first release
- Linking coaching to prescribing or sales outcomes (planned as a follow-on, outcome reporting)
