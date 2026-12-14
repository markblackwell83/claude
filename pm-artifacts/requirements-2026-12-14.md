# Requirements Package — Third-Party Integrations & MSL Platform
**Date:** 2026-12-14  
**Feature Opportunity:** MSL Integration Hub — Unified Clinical + Commercial Intelligence  
**Author:** PM Assistant (Scheduled Task)  
**Status:** Draft for PM Review

---

## Feature Opportunity: MSL Integration Hub

### Derived from Market Analysis

The competitive analysis (see `market-analysis-2026-12-14.md`) identified that no current platform serves as the connective integration layer between:
- EHR/FHIR clinical data sources
- Payer formulary and market access intelligence
- Clinical trial activity feeds
- MSL interaction and insights capture

ADVANCE AI's role in building third-party integrations and MSL products directly maps to this unmet need. The MSL Integration Hub is a framework of pre-built connectors and a unified MSL workspace that surfaces clinical and commercial data in a single session, with compliant audit trails for every AI-generated action.

This opportunity is relevant to the job description because it requires:
- Owning third-party integration product strategy
- Partnering with compliance on FDA/EMA AI practice requirements
- Supporting sales conversations about integration capabilities
- Synthesizing clinical user needs with external system data

---

## User Stories

### Story 1: FHIR Data Connector for MSL Pre-Call Briefings
**As a** Medical Science Liaison preparing for an HCP visit,  
**I want** relevant patient population data from connected health system FHIR feeds to be automatically surfaced in my pre-call brief,  
**so that** I can have a data-informed, personalized scientific conversation without manually searching multiple data systems.

#### Acceptance Criteria

**Scenario: Pre-call brief with FHIR data available**
- **Given** an MSL has an upcoming scheduled visit to an HCP in a connected health system
- **When** the MSL opens the pre-call brief in the platform 24–48 hours before the visit
- **Then** the brief includes a summary of relevant patient population metrics (indication prevalence, treatment patterns) derived from FHIR data, with source attribution showing the connected health system name and data freshness date
- **And** every data point includes a traceable source link that opens the originating FHIR resource or document

**Scenario: FHIR data unavailable or not consented**
- **Given** the HCP's health system is not connected or data consent is not in place
- **When** the MSL opens the pre-call brief
- **Then** the brief renders without FHIR data and displays a clear status indicator: "No connected health system data available for this HCP's institution"
- **And** the brief still provides available KOL profile data, publication history, and formulary access context

---

### Story 2: Formulary and Market Access View within MSL Workflow
**As a** Medical Science Liaison discussing a product with a Key Opinion Leader,  
**I want** to see the current formulary status and payer access tier for my product in the same view as the KOL's research interests,  
**so that** I can address access barriers during the same conversation and reduce the number of follow-ups needed.

#### Acceptance Criteria

**Scenario: Formulary data loaded for HCP's coverage region**
- **Given** the MSL is viewing a KOL profile
- **When** the MSL selects the "Access & Coverage" tab within the KOL profile view
- **Then** the tab displays the product's formulary tier, prior authorization requirements, and step therapy restrictions for the payer plans most prevalent in the HCP's geographic region
- **And** the data is sourced from an integrated market access data provider (e.g., MMIT or equivalent) and the refresh date is displayed

**Scenario: Formulary data is stale or unavailable**
- **Given** the market access data has not been refreshed within the configured freshness window (default: 7 days)
- **When** the MSL views the Access & Coverage tab
- **Then** the platform displays a yellow freshness warning: "Formulary data last updated [date] — may not reflect recent payer changes"
- **And** the MSL can still export the tab as a PDF with the freshness disclaimer included

---

### Story 3: Third-Party Integration Health Dashboard for Admins
**As a** Medical Affairs Operations Manager responsible for platform integrations,  
**I want** a centralized dashboard showing the status, health, and data freshness of all connected third-party systems,  
**so that** I can proactively identify integration failures before they impact MSL field activities.

#### Acceptance Criteria

**Scenario: All integrations healthy**
- **Given** all configured third-party integrations are operational
- **When** the admin opens the Integration Health Dashboard
- **Then** each integration is listed with a green status indicator, the name of the connected system, the last successful sync timestamp, and the volume of records synced in the last 24 hours

**Scenario: One integration has failed or degraded**
- **Given** a configured integration has not successfully synced within the expected window (configurable per integration, default: 4 hours)
- **When** any admin-role user opens the Integration Health Dashboard
- **Then** the affected integration displays a red status indicator and a human-readable failure reason (e.g., "Authentication token expired — action required")
- **And** an in-platform notification is sent to users with the Integration Admin role
- **And** affected MSL pre-call briefs that relied on that data source display a prominent "Integration data unavailable" banner

---

### Story 4: Audit Trail for AI-Generated MSL Content
**As a** Medical Affairs Compliance Officer,  
**I want** every AI-generated recommendation, brief, or summary surfaced to MSLs to have a complete, exportable audit trail showing source documents, model version, generation timestamp, and any human edits,  
**so that** we can demonstrate compliance with FDA/EMA good AI practice principles during regulatory reviews.

#### Acceptance Criteria

**Scenario: MSL views an AI-generated pre-call brief**
- **Given** an MSL opens a pre-call brief that was generated by the platform's AI
- **When** the MSL clicks the "Audit Trail" icon on any AI-generated section
- **Then** a panel opens showing: source documents cited, the AI model version used, the generation timestamp, and a diff view of any edits the MSL made to the AI-generated content before saving

**Scenario: Compliance officer exports audit trail**
- **Given** a Compliance role user is conducting a review for a specific product or time range
- **When** they use the Compliance Export tool filtered by product, date range, and user
- **Then** the platform generates a structured PDF/CSV export containing all AI-generated content instances, with source citations, model metadata, and edit history
- **And** the export completes in under 60 seconds for up to 1,000 records

---

### Story 5: Clinical Trial Activity Feed in MSL KOL Profiles
**As a** Medical Science Liaison managing relationships with academic KOLs,  
**I want** to see a real-time feed of ongoing and recently completed clinical trials that a KOL is or was involved with,  
**so that** I can initiate timely, relevant scientific conversations tied to their current research rather than relying on stale publication data alone.

#### Acceptance Criteria

**Scenario: KOL has active trial participation**
- **Given** a KOL profile is linked to a clinical trial intelligence data source (e.g., ClinicalTrials.gov or TrialHub integration)
- **When** the MSL views the KOL profile's "Research Activity" section
- **Then** the section displays a feed of trials sorted by recency, including trial name, NCT ID, phase, therapeutic area, the KOL's role (PI/Co-PI/Site Investigator), and status
- **And** each trial entry links to its original source record

**Scenario: No trial data available for KOL**
- **Given** the KOL has no linked trial records in the connected data source
- **When** the MSL views the Research Activity section
- **Then** the section displays: "No trial activity found in connected sources for this HCP. Last searched: [timestamp]."
- **And** the MSL can manually flag the profile for follow-up enrichment by a data operations team member

---

## One-Page Product Spec: MSL Integration Hub

### Problem Statement

MSLs operate across a fragmented data landscape. Scientific data lives in PubMed feeds or CRM notes. Formulary and payer access data lives in MMIT or equivalent tools. Clinical trial intelligence lives in separate databases. EHR patient population context is unavailable or requires IT-mediated extraction. MSLs spend significant time stitching together these data sources manually before and after HCP engagements — time that should be spent on scientific strategy. Meanwhile, medical affairs compliance teams face growing pressure from FDA/EMA AI practice guidance to demonstrate source traceability and audit-ability for any AI-surfaced content. Existing platforms solve fragments of this problem but none unify them, and none were designed with compliance traceability as a first-class concern.

### Proposed Solution

Build the **MSL Integration Hub**: a framework of pre-built connectors and a unified MSL workspace within ADVANCE AI's platform that:

1. **Ingests** data from EHR/FHIR endpoints, market access data providers (formulary/payer), clinical trial registries, and publication feeds
2. **Surfaces** synthesized, source-attributed insights in MSL pre-call briefs, KOL profiles, and post-call summaries
3. **Tracks** all AI-generated content with full audit trails (source, model version, edits) exportable for compliance review
4. **Monitors** integration health through an admin dashboard with alerting for data freshness failures

The hub is API-first and designed for third-party extensibility — pharma IT teams can connect additional internal data sources via standard connectors. The MSL experience is a single login, single session workspace.

### Success Metrics

| Metric | Target | Measurement Window |
|---|---|---|
| MSL pre-call brief prep time | Reduce by ≥ 40% vs. baseline | 90 days post-launch |
| Data source coverage | ≥ 3 integrated third-party sources at GA | Launch |
| Integration uptime SLA | ≥ 99.5% for each connector | Ongoing monthly |
| Compliance audit export requests fulfilled | 100% within 60 seconds for ≤ 1,000 records | Ongoing |
| MSL platform NPS | ≥ 45 (from baseline to be measured) | 6 months post-launch |
| Enterprise accounts won citing integration capability | ≥ 3 new logos in first 2 quarters | First 6 months post-GA |

### Out of Scope (Phase 1)

- Building a proprietary formulary/payer database (use third-party data licensing instead)
- EHR write-back capabilities (read-only FHIR access only in Phase 1)
- Consumer-facing or HCP-facing features (MSL and medical affairs ops users only)
- Integrations with more than 5 third-party systems at GA (prioritize FHIR, one formulary provider, ClinicalTrials.gov, one publication feed, existing CRM)
- Automated AI content publishing to any external channel without human review and approval
- Offline mode for MSLs without connectivity (post-Phase 1 consideration)

---

*This requirements package is derived from the competitive and market analysis in `market-analysis-2026-12-14.md`. All user stories are informed by identified market gaps and the product scope described in the ADVANCE AI PM job description.*
