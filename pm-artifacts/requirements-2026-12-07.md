# Requirements Package — MSL Integration & Workflow Intelligence
**Date:** 2026-12-07  
**Author:** PM Assistant (Scheduled Task)  
**Linked Analysis:** `pm-artifacts/market-analysis-2026-12-07.md`

---

## Feature Opportunity: Governed MSL Insight Hub with Third-Party Integration Connectors

### Why This Now

Market analysis identifies a clear convergence opportunity: MSL adoption of AI is low (27% globally), the FDA/EMA published transatlantic GAIP governance principles in January 2026, and no competitor has built a platform that combines MSL-native workflow automation with governed multi-source data integration. The job description specifically calls out ownership of **third-party integrations** and **MSL products** — this feature opportunity sits directly at that intersection.

The opportunity is to build a governed, integration-first MSL Insight Hub: a layer that aggregates clinical, payer, patient-experience, and CRM data from third-party sources, runs it through compliance-aware AI, and surfaces pre-call briefs, insight capture prompts, and routing workflows for the MSL field team.

---

## User Stories

### Story 1 — Pre-Call Intelligence Brief

**As a** Medical Science Liaison preparing for a KOL meeting,  
**I want** an automatically generated pre-call brief that synthesizes the KOL's recent publications, conference presentations, and my team's prior interaction notes,  
**so that** I can walk into every meeting with current, relevant scientific context without spending 2–3 hours manually pulling data.

#### Acceptance Criteria

- **Given** an MSL selects an upcoming KOL meeting in the platform,  
  **When** they open the pre-call brief,  
  **Then** the brief includes: (a) the KOL's last 5 publications with key findings summarized in ≤3 sentences each, (b) prior MSL interaction notes tagged by medical theme, and (c) any open medical information requests from that KOL — all rendered within 30 seconds.

- **Given** the brief content is sourced from integrated third-party systems (e.g., Veeva Vault, PubMed, internal CRM),  
  **When** an MSL views a data point,  
  **Then** each item displays its source, date retrieved, and a confidence indicator — no claim is surfaced without an auditable citation.

- **Given** a KOL has no prior interaction history,  
  **When** the brief is generated,  
  **Then** the platform gracefully surfaces publicly available data only and flags the gap, rather than hallucinating or omitting the section silently.

---

### Story 2 — Post-Meeting Insight Capture and Routing

**As a** Medical Affairs Manager overseeing a field MSL team,  
**I want** structured insight capture prompts presented to MSLs immediately after a KOL meeting, with automatic routing to the right internal team (medical information, clinical development, pharmacovigilance),  
**so that** field insights are captured consistently, reach the right team within 24 hours, and are retained in an auditable log.

#### Acceptance Criteria

- **Given** an MSL marks a meeting as completed,  
  **When** the post-meeting capture flow opens,  
  **Then** the MSL is presented with 3–5 structured prompts (e.g., "Unmet need raised?", "Off-label inquiry noted?", "New publication mentioned?") and a free-text field, with the form completable in under 5 minutes.

- **Given** an insight is tagged as a pharmacovigilance signal or off-label inquiry,  
  **When** the MSL submits the capture form,  
  **Then** the platform automatically routes it to the designated compliance queue and notifies the responsible reviewer within 15 minutes, without requiring manual intervention from the MSL.

- **Given** an insight is captured,  
  **When** a Medical Affairs Manager reviews the team's weekly summary,  
  **Then** all captured insights are grouped by medical theme, filterable by product and territory, and each entry shows the original submitter, timestamp, and routing status.

---

### Story 3 — Third-Party System Integration Setup (Admin)

**As a** Platform Administrator at a pharma company onboarding the system,  
**I want** a self-service integration configuration panel where I can connect our existing Veeva Vault, Salesforce Health Cloud, and PubMed API without requiring vendor professional services,  
**so that** we can go live in days rather than weeks and control our own data flow without depending on the vendor's implementation team.

#### Acceptance Criteria

- **Given** an admin opens the Integrations panel,  
  **When** they select a supported connector (Veeva Vault, Salesforce, PubMed, or FHIR R4),  
  **Then** they are presented with a guided setup wizard that completes in ≤10 steps and includes a live connection test before saving.

- **Given** an integration is configured and active,  
  **When** a connected source experiences a sync error or API rate limit,  
  **Then** the admin receives an in-platform notification and email within 5 minutes, with enough detail (source, error code, timestamp) to self-diagnose without contacting support.

- **Given** an admin removes an integration,  
  **When** the removal is confirmed,  
  **Then** the platform retains all previously synced data in an archived state for 90 days per data retention policy, and the action is logged in the audit trail with the admin's identity and timestamp.

---

### Story 4 — Compliance Audit Trail Export

**As a** Compliance Officer at a pharmaceutical company subject to FDA/EMA medical affairs guidelines,  
**I want** an exportable audit log of all AI-generated content shown to MSLs, including source citations and any human edits made before distribution,  
**so that** we can demonstrate regulatory compliance during audits and maintain Good AI Practice documentation as required by 2026 GAIP principles.

#### Acceptance Criteria

- **Given** a compliance officer requests an audit log export,  
  **When** they set a date range and content type filter and click Export,  
  **Then** they receive a downloadable report (CSV and PDF) within 2 minutes containing: AI-generated content ID, MSL user, timestamp, sources cited, model version used, and any human edits flagged as modifications.

- **Given** an AI-generated brief or insight summary is modified by an MSL or reviewer before distribution,  
  **When** the modification is saved,  
  **Then** the original AI output and the modified version are both retained, with the diff and editor identity stored in the audit log.

- **Given** the audit log is queried via API by an integrated compliance system,  
  **When** a valid API token is used with appropriate role permissions,  
  **Then** the endpoint returns a paginated JSON response conforming to the platform's published audit log schema within 500ms for requests covering ≤30 days of data.

---

### Story 5 — Territory-Level Insight Aggregation for Medical Strategy

**As a** Medical Affairs Director planning quarterly medical strategy,  
**I want** a territory-level dashboard showing aggregated, anonymized MSL field insights grouped by therapeutic area, KOL sentiment trend, and unmet need frequency,  
**so that** I can identify emerging scientific gaps and prioritize resources for clinical development and medical communication teams.

#### Acceptance Criteria

- **Given** at least 10 insight captures exist for a territory in the selected period,  
  **When** a Medical Affairs Director opens the Territory Insights dashboard,  
  **Then** they see: top 5 medical themes by frequency, sentiment trend (positive/neutral/negative) for each therapeutic area, and a list of flagged unmet needs, all derived from structured MSL input — not AI inference alone.

- **Given** a Medical Affairs Director clicks into a medical theme cluster,  
  **When** the drill-down view opens,  
  **Then** individual insight entries are shown in anonymized form (no KOL name visible at this level) with the option to expand to full detail for users with appropriate permissions.

- **Given** the dashboard is configured with a comparison period,  
  **When** data is loaded,  
  **Then** the platform renders a period-over-period trend for each theme, with percentage change, so the director can track whether a signal is growing or stabilizing.

---

## One-Page Product Spec: MSL Insight Hub with Integration Layer

### Problem Statement

MSLs are the highest-value field touchpoint in medical affairs, yet they operate with fragmented tools: clinical literature from one source, CRM notes from another, payer data from a third — none of it synthesized. Only 27% currently use AI for KOL meeting prep (PMC 2026 survey). Post-meeting insight capture is inconsistent, manually routed, and rarely reaches the right internal team on time. The January 2026 FDA/EMA GAIP alignment means every AI-generated output in medical affairs now needs an audit trail — which existing tools lack. The result: low-quality field intelligence reaching medical strategy teams too late to act on.

### Proposed Solution

Build an **MSL Insight Hub** as a core module of the ADVANCE AI platform, with:

1. **Pre-call AI Briefs** — generated from integrated third-party sources (Veeva, PubMed, CRM, FHIR-compatible EHR), grounded in citations, viewable with source transparency.
2. **Post-meeting Insight Capture** — structured prompts with automatic rule-based routing to medical information, PV, and clinical development queues.
3. **Integration Configuration Panel** — self-service connectors for top 5 pharma data systems, guided setup wizards, real-time sync monitoring.
4. **Compliance Audit Layer** — full audit trail of AI outputs, human edits, source citations, and routing events, exportable for regulatory review.
5. **Territory Insight Aggregation** — Medical Affairs Director dashboard for territory-level strategic intelligence derived from structured field captures.

### Success Metrics

| Metric | Baseline (est.) | 90-Day Target | 12-Month Target |
|---|---|---|---|
| MSL pre-call brief adoption | 0% | 40% of active MSL users | 70% of active MSL users |
| Post-meeting capture completion rate | <30% (industry avg.) | 60% | 80% |
| Mean time to route compliance-flagged insight | >24 hours (manual) | <1 hour | <15 minutes |
| Integration self-service setup time | N/A | <1 day for top connectors | <4 hours avg. |
| Audit log export availability | Not available | Available in all paid tiers | 100% audit coverage, API-accessible |
| Medical Affairs Director dashboard weekly active usage | 0 | 1 session/week per director | 3+ sessions/week per director |

### Out of Scope (v1)

- AI generation of full medical information responses (this is flagged content only; a human responds)
- Automated KOL segmentation or targeting recommendations
- Real-time co-pilot during live meetings (voice/video integration)
- Self-service connector authoring by customers (only supported connectors in v1)
- Payer access or reimbursement analytics (covered by separate module)
- Mobile-native application (web-responsive only in v1; native mobile is v2)

---

*This requirements package is derived from: market-analysis-2026-12-07.md. All user stories target personas identified in the ADVANCE AI job description: MSL users, Medical Affairs Managers, Medical Affairs Directors, Platform Administrators, and Compliance Officers.*
