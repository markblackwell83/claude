# ADVANCE AI — Requirements Package
**Date:** 2026-11-30  
**Feature Opportunity:** Governed MSL Pre-Call Intelligence with Vault CRM Integration  
**Prepared for:** Product Manager, Third-Party Integrations & MSL Products  
**Classification:** Internal PM Artifact

---

## Feature Opportunity: Governed MSL Pre-Call Intelligence Hub

### Identified from Market Analysis

The competitive landscape reveals a converging gap: MSLs lack a compliant, integrated pre-call preparation workflow that (1) pulls live stakeholder data from their CRM (Veeva Vault CRM or Salesforce), (2) synthesises literature and company-approved content into an AI-generated pre-call brief, and (3) logs post-call insights back into the same CRM in a structured, audit-ready format.

Sorcero's Fall 2026 release is the nearest competitor, but its governance tooling is nascent and it targets large pharma exclusively. ADVANCE AI's existing strategy-to-execution visibility focus makes it the natural home for this workflow. The Veeva Vault CRM migration window (2025–2030) creates urgency: winning the integration connector now establishes switching costs before the market consolidates.

**Target personas:**
- **Field MSL** — scientific relationship managers who need fast, accurate, compliant pre-call briefs
- **Medical Affairs Lead / MSL Manager** — requires oversight of field insights and compliance with MLR processes
- **IT / Systems Integration Owner** — responsible for CRM and data governance; gates all third-party integrations

---

## User Stories

### Story 1 — MSL Pre-Call Brief Generation
**As a** field MSL preparing for a KOL meeting,  
**I want** to generate a one-page, AI-drafted pre-call brief from approved company content and published literature,  
**so that** I spend less time manually compiling background and arrive at the meeting prepared with accurate, compliant scientific context.

#### Acceptance Criteria
```
Given I have an upcoming meeting logged in my CRM (Veeva Vault CRM or Salesforce)
When I open the ADVANCE AI Pre-Call Brief for that meeting
Then the system retrieves the KOL's profile (specialty, recent publications, interaction history) from the CRM
And generates a brief citing only company-approved content and literature sources
And each claim in the brief is source-linked with a DOI or document reference
And the brief is flagged as AI-generated and not for external use
And generation completes within 10 seconds

Given the KOL has had prior MSL interactions logged in the CRM
When the brief is generated
Then it includes a summary of previous interaction themes and any open follow-up items
```

---

### Story 2 — Post-Call Insight Capture and Structuring
**As a** field MSL who has just completed a KOL meeting,  
**I want** to capture my meeting notes via voice or text on my mobile device and have them auto-structured into standard insight categories,  
**so that** post-call data entry takes under two minutes and my insights are immediately available to the medical strategy team.

#### Acceptance Criteria
```
Given I am logged into the ADVANCE AI mobile app (iOS and Android) after a completed meeting
When I record a voice memo or type free-text notes
Then the system transcribes and structures the input into standard fields: Scientific Exchange Summary, KOL Sentiment, Unmet Medical Need Flagged, Follow-Up Action Items
And the structured record is synced to the linked CRM within 30 seconds
And a confidence indicator is shown for any AI-inferred categorisation
And I can edit any AI-structured field before sync

Given the note contains a potential adverse event (AE) signal
When the AI detects AE-related keywords
Then a mandatory review prompt is shown before the note can be saved
And the system logs a timestamp of when the AE prompt was acknowledged
```

---

### Story 3 — Medical Affairs Manager Insight Dashboard
**As a** Medical Affairs Lead overseeing an MSL team,  
**I want** to view an aggregated dashboard of field insights captured by my team over a rolling 30-day period, filtered by therapeutic area and KOL,  
**so that** I can identify emerging scientific themes and unmet needs to feed into our medical strategy without reading individual call notes.

#### Acceptance Criteria
```
Given I have Manager-level access in ADVANCE AI
When I open the Team Insights Dashboard
Then I see a list of AI-identified themes ranked by frequency across all team-submitted notes
And I can filter by: date range, therapeutic area, KOL, and MSL team member
And each theme links to the supporting source call notes
And the dashboard data refreshes with any new synced notes within 5 minutes

Given I export the insights summary report
When I download it as PDF or CSV
Then all AI-generated summaries are labelled as AI-summarised with the generation date
And the export includes the source note reference IDs for audit trail purposes
```

---

### Story 4 — Veeva Vault CRM / Salesforce Integration Setup
**As an** IT Systems Integration Owner at a pharma company deploying ADVANCE AI,  
**I want** to configure a bidirectional data sync between ADVANCE AI and our Veeva Vault CRM or Salesforce Life Sciences Cloud,  
**so that** our MSLs work in one workflow without manually re-entering data between systems, and our IT team maintains data governance control.

#### Acceptance Criteria
```
Given I am an Admin in both ADVANCE AI and our CRM
When I open the Integrations configuration panel in ADVANCE AI
Then I see pre-built connectors for Veeva Vault CRM and Salesforce Life Sciences Cloud
And each connector has a step-by-step OAuth2 / API key setup wizard requiring no custom code
And the setup wizard completes in under 30 minutes

Given the integration is active
When an MSL logs a post-call note in ADVANCE AI
Then the structured fields are written to the linked CRM object (Call Report / Activity Log) within 60 seconds
And ADVANCE AI never stores raw KOL PII longer than necessary — a configurable data-retention policy (default: 90 days) is enforced
And the Admin receives an email alert if the sync fails for more than 15 minutes

Given our CRM is Veeva Vault CRM
When we configure the connector
Then the mapping supports both Vault CRM and legacy Veeva Salesforce-based objects during the dual-system migration period (through 2030)
```

---

### Story 5 — MSL Compliance and Audit Log Access
**As a** Medical Affairs Compliance Officer,  
**I want** to access a full audit log of AI-generated content viewed and used by MSLs,  
**so that** I can demonstrate to regulators that our MSL field tools operate within MLR-approved content boundaries and that adverse event signals were properly handled.

#### Acceptance Criteria
```
Given I have Compliance Officer access in ADVANCE AI
When I query the Audit Log for a date range and MSL user
Then I see a timestamped record of: pre-call briefs generated, source documents retrieved, KOL interactions linked, post-call notes submitted, and AE prompts acknowledged
And log records are immutable and cannot be edited or deleted by any user role
And logs are exportable in CSV format with ISO-8601 timestamps

Given an MSL viewed a pre-call brief
When I inspect the log entry
Then I can see the exact version of each source document cited in that brief
And whether the brief was forwarded or shared outside ADVANCE AI
```

---

## One-Page Product Spec: Governed MSL Pre-Call Intelligence Hub

### Problem Statement
MSLs spend 25–40% of their preparation time manually compiling KOL background from multiple systems (CRM, literature databases, internal content repositories). Existing tools either lack CRM integration, produce unverifiable AI-generated content that cannot be used in a regulated environment, or require complex configuration that IT teams reject. Post-call insight capture is a secondary pain: 60–70% of MSL field data never reaches medical strategy in structured form because logging is too slow and inconsistent.

### Proposed Solution
Build a governed, MSL-centric intelligence layer within ADVANCE AI that:
1. **Pre-call:** Generates a one-page, source-cited brief by retrieving KOL context from the connected CRM and querying only MLR-approved content and published literature (RAG architecture, no hallucinated claims).
2. **Post-call:** Provides mobile-first voice/text note capture that auto-structures insights into standard fields and syncs to the CRM within 30 seconds.
3. **Management layer:** Surfaces an aggregated team insights dashboard for Medical Affairs Leads.
4. **Compliance layer:** Maintains an immutable audit log of all AI-generated content and AE signal handling.

Integration priority: Veeva Vault CRM first (target Q1 2027), Salesforce Life Sciences Cloud second (target Q2 2027).

### Success Metrics
| Metric | Target | Measurement Window |
|---|---|---|
| MSL pre-call brief generation time | ≤10 seconds | P95 at launch |
| Post-call note logging time (user-reported) | ≤2 minutes | 90-day NPS survey |
| CRM sync success rate | ≥99.5% | Rolling 30-day |
| MSL adoption rate among live accounts | ≥60% MAU within 6 months | 6-month cohort |
| Audit log completeness (zero gaps) | 100% | Compliance review at 90 days |
| AE signal detection accuracy (precision) | ≥90% | QA review against MLR team labels |

### Out of Scope (v1)
- Generating content for external HCP sharing (MLR pre-approval workflows are out of scope; briefs are internal-use only)
- EHR / FHIR integration (Phase 2)
- Multi-language pre-call briefs (English only at launch)
- Integration with MMIT payer-access data
- Autonomous agentic outreach to KOLs
- Support for non-pharma MSL use cases (medtech, devices)

### Dependencies and Risks
| Risk | Likelihood | Mitigation |
|---|---|---|
| Veeva Vault CRM API scope limits post-call write-back | Medium | Engage Veeva partner programme; design fallback to manual export |
| MLR approval workflow for approved content library varies by customer | High | Provide configurable content-source whitelist per tenant; do not hard-code content rules |
| Adverse event detection false positives create MSL friction | Medium | Tune detection threshold in beta with 2–3 pilot accounts; allow Admin to adjust keyword sensitivity |
| Veeva/Salesforce dual-system migration complexity | Medium | Build connector layer with schema abstraction; version CRM mappings independently |
