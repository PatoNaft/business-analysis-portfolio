# P02 — Requirements, User Stories and UAT Traceability

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Approved working baseline — subject to future review  
**Process:** P02 — Lead to Qualified Distributor  
**Date:** 12 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. This artefact demonstrates proposed Business Analysis deliverables; it is not evidence of a live Salesforce implementation.

## 1. Purpose

This document translates the approved P02 TO-BE process baseline into functional requirements, user stories, acceptance criteria and UAT scenarios. It provides traceability from the business process to proposed Salesforce capabilities and test evidence.

## 2. Scope and assumptions

- Salesforce Sales Cloud is the proposed CRM platform for Lead lifecycle, activities, commercial assessment workflow, approval routing and reporting.
- Jotform remains the distributor questionnaire platform. A reliable integration or controlled association mechanism is required.
- FreshPortal remains the authoritative ERP. P02 does not create customer master records or manage orders.
- The TSM and Sales Director jointly assess commercial suitability.
- The CEO makes the final decision on a Sales Director commercial rejection recommendation.
- The Sales Director, CEO and Finance Director jointly review reconsideration; the CEO has final authority.
- The nine assessment criteria must all pass for commercial qualification.
- Closed non-responsive Leads are retained; reactivation requires Sales Director approval and reuses the existing Lead.
- Reconsideration of a commercially rejected prospect is distinct from reactivation of a non-responsive Lead.
- Proposed custom objects, fields, flows, approval routing, integrations and reports require technical design against the selected Salesforce edition, licences and security model.

## 3. Requirement conventions

| Attribute | Meaning |
|---|---|
| Requirement ID | Unique identifier within this P02 TO-BE package |
| Priority | Must / Should |
| Source | Process rule or design decision supporting the requirement |
| Acceptance criteria | Observable outcome used for verification |
| UAT reference | Test scenario that provides evidence |

Priority is a proposed delivery priority, not a contractual commitment.

## 4. Functional requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| P02-TOBE-FR-001 | The system shall maintain a Lead record for each distributor prospect handed over from P01, including its current status, assigned TSM and key prospect details. | Must | P01/P02 boundary |
| P02-TOBE-FR-002 | The system shall record Lead assignment date and support monitoring of the one-week initial-contact expectation. | Must | P02 escalation rule |
| P02-TOBE-FR-003 | The system shall allow the TSM to record calls, emails, meetings, questionnaire requests and follow-up activities against the Lead. | Must | TSM engagement |
| P02-TOBE-FR-004 | The system shall record the Jotform submission reference, questionnaire issue date, response date and completion state against the correct Lead. | Must | Questionnaire process |
| P02-TOBE-FR-005 | The system shall associate an incoming Jotform response with the correct Lead using an agreed unique identifier and provide an exception route when matching fails. | Must | Integration control |
| P02-TOBE-FR-006 | The system shall allow the TSM to record questionnaire completeness and identify missing information. | Must | Completeness review |
| P02-TOBE-FR-007 | The system shall record requests for missing information, request dates, responses and related communication activities. | Must | Information follow-up |
| P02-TOBE-FR-008 | The solution shall preserve the original Jotform submission and its amendment history in Jotform, and retain a reference to the relevant submission in Salesforce. | Must | Jotform audit history |
| P02-TOBE-FR-009 | The system shall support a Commercial Assessment linked to the Lead, including assessment date, participating reviewers, overall result and decision history. | Must | Joint assessment |
| P02-TOBE-FR-010 | The system shall capture a Pass/Fail outcome for each of the nine approved commercial suitability criteria, with supporting evidence references and comments. | Must | Commercial assessment rules |
| P02-TOBE-FR-011 | The system shall prevent or block the Commercially Qualified outcome unless all nine assessment criteria are recorded as Pass. | Must | All-criteria-pass rule |
| P02-TOBE-FR-012 | The system shall support further evidence requests and reassessment of failed criteria by the TSM and Sales Director. | Must | Reassessment rule |
| P02-TOBE-FR-013 | The system shall retain previous assessment results when a reassessment is created or completed. | Must | Assessment audit history |
| P02-TOBE-FR-014 | The system shall record the Sales Director's rejection recommendation and route it to the CEO for a decision. | Must | Rejection authority |
| P02-TOBE-FR-015 | The system shall record the CEO's rejection decision, decision date and rationale. | Must | Rejection authority |
| P02-TOBE-FR-016 | The system shall not set a commercially rejected Lead to the final Rejected status until the CEO has approved the rejection recommendation. | Must | Rejection authority |
| P02-TOBE-FR-017 | The system shall record the date the prospect was first requested to provide required information and use it as the start date for the three-month non-response period. | Must | Three-month clock rule |
| P02-TOBE-FR-018 | The system shall provide visibility of the week-one, week-two, week-three, week-four and three-month escalation milestones. | Must | Escalation process |
| P02-TOBE-FR-019 | The system shall distinguish the recorded Lead Owner from the person holding operational follow-up responsibility during escalation. | Must | Ownership distinction |
| P02-TOBE-FR-020 | The system shall retain the TSM as recorded Lead Owner during the Sales Director's operational follow-up from week four and provide for the TSM to be copied on relevant correspondence. | Must | Week-four rule |
| P02-TOBE-FR-021 | The system shall record the Sales Director's final consultation with the TSM and the closure decision, date and reason for a non-responsive Lead. | Must | Three-month closure |
| P02-TOBE-FR-022 | The system shall retain closed non-responsive Leads and require Sales Director approval before reactivation of the existing Lead. | Must | Reactivation rule |
| P02-TOBE-FR-023 | The system shall support a reconsideration record or workflow linked to the original commercially rejected prospect. | Must | Reconsideration rule |
| P02-TOBE-FR-024 | The system shall record the reconsideration review by Sales Director, CEO and Finance Director and identify the CEO's final decision. | Must | Reconsideration authority |
| P02-TOBE-FR-025 | Where reconsideration is approved, the system shall create a new Commercial Assessment linked to the original Lead and resume at commercial assessment without repeating P01 capture. | Must | Reconsideration route |
| P02-TOBE-FR-026 | Where reconsideration is unsuccessful, the solution shall retain a separate rejected outcome linked to the original prospect. | Must | Reconsideration route |
| P02-TOBE-FR-027 | The system shall make a commercially qualified Lead and its assessment history available for handover to P03. | Must | P02/P03 boundary |
| P02-TOBE-FR-028 | The system shall provide reports for qualification pipeline, Lead ageing, outstanding information, escalation stage, assessment outcome, rejection, non-response closure and progression to P03. | Should | Management reporting |
| P02-TOBE-FR-029 | The system shall identify potential duplicate prospects or existing customer/contact records before a new prospect record is created or progressed. | Should | Data quality |
| P02-TOBE-FR-030 | The system shall record key changes to status, ownership, assessment outcomes, approvals and closure decisions in an auditable history. | Must | Governance and audit |

## 5. Non-functional and integration requirements

| ID | Requirement | Priority | Verification approach |
|---|---|---|---|
| P02-TOBE-NFR-001 | Access to commercial assessments, supporting evidence and approval actions shall be role-based and restricted to authorised users. | Must | Security role and permission testing |
| P02-TOBE-NFR-002 | Integration processing shall prevent a single Jotform response from creating duplicate Lead associations when the same event is received more than once. | Must | Duplicate/replay test |
| P02-TOBE-NFR-003 | Failed or unmatched Jotform events shall be logged and made visible for authorised investigation and retry/reconciliation. | Must | Integration exception test |
| P02-TOBE-NFR-004 | The solution shall preserve source references and sufficient audit information to trace a Salesforce Lead to its Jotform submission. | Must | Record traceability test |
| P02-TOBE-NFR-005 | Personal and commercially sensitive information shall be limited to the minimum required and protected through agreed retention, access and sharing controls. | Must | Security and data-protection review |
| P02-TOBE-NFR-006 | Workflow automation shall provide meaningful error visibility and shall not silently discard failed tasks, approvals or integration events. | Must | Failure-path testing |
| P02-TOBE-NFR-007 | Reports and dashboards shall use consistent status definitions and agreed date calculations. | Should | Report reconciliation |
| P02-TOBE-NFR-008 | The implementation shall be compatible with the selected Salesforce edition, licences, API limits and supported integration approach. | Must | Technical design review |

## 6. User stories and acceptance criteria

### US-P02-01 — Manage assigned prospect
**As a TSM, I want to view and manage my assigned distributor Leads, so that I can contact prospects and progress qualification.**

Acceptance criteria:
- Assigned Leads show the correct TSM owner and assignment date.
- The TSM can record engagement activities.
- The one-week initial-contact expectation is visible.
- Changes to Lead status and key activities are traceable.

### US-P02-02 — Track questionnaire completion
**As a TSM, I want to see the questionnaire submission and completeness state, so that I can identify missing information before commercial assessment.**

Acceptance criteria:
- The Jotform submission reference is linked to the correct Lead.
- Submission and response dates are available.
- The TSM can record complete or incomplete status.
- Missing-information requests and responses are recorded.
- A matching failure is visible for investigation.

### US-P02-03 — Assess commercial suitability
**As a TSM and Sales Director, we want to assess all nine commercial criteria together, so that qualification decisions are consistent and evidenced.**

Acceptance criteria:
- The assessment contains all nine approved criteria.
- Each criterion supports Pass or Fail and evidence/comments.
- Both reviewers are identifiable.
- Commercially Qualified cannot be selected while any criterion is Fail or unassessed.
- The overall result and date are retained.

### US-P02-04 — Reassess after further evidence
**As a TSM and Sales Director, we want to reassess a failed criterion when new evidence is received, so that the decision reflects the updated information without losing the original result.**

Acceptance criteria:
- Additional evidence can be referenced.
- The TSM and Sales Director are recorded as reviewers.
- The new result is recorded separately or as a versioned assessment.
- The original result remains accessible.

### US-P02-05 — Approve commercial rejection
**As the CEO, I want to review the Sales Director's rejection recommendation, so that the final rejection decision remains with the authorised decision-maker.**

Acceptance criteria:
- The CEO receives an approval request containing the assessment summary and recommendation.
- The CEO can approve or not approve the rejection recommendation.
- Decision, date and rationale are retained.
- The Lead is only set to final Rejected after approval.
- A non-approved recommendation is placed in an exception/pending-decision state; no automatic rejection occurs.

### US-P02-06 — Manage escalation and non-response
**As the Sales Director, I want to monitor escalation milestones and outstanding information, so that I can take operational responsibility at the agreed stage and make the three-month closure decision.**

Acceptance criteria:
- The first request-for-information date is recorded.
- Escalation milestones are visible.
- TSM remains the recorded Lead Owner during Sales Director operational follow-up.
- Sales Director consultation with TSM is recorded at the three-month decision point.
- Closure reason and decision are retained.
- Closed records remain available for approved reactivation.

### US-P02-07 — Reactivate non-responsive Lead
**As the Sales Director, I want to approve reactivation of a closed non-responsive Lead, so that the existing prospect history is reused without creating a duplicate.**

Acceptance criteria:
- Reactivation requires Sales Director approval.
- The existing Lead record is reused.
- Reactivation date, approver and reason are recorded.
- Existing history remains available.

### US-P02-08 — Reconsider commercially rejected prospect
**As the Sales Director, CEO and Finance Director, we want to review a previously rejected prospect, so that a new decision can be made using current commercial evidence.**

Acceptance criteria:
- The reconsideration review records all three participants.
- CEO final decision is clearly identified.
- Approval creates a new assessment linked to the original Lead.
- The original marketing capture is not repeated.
- An unsuccessful reconsideration is retained as a separate rejected outcome linked to the original.

### US-P02-09 — Monitor qualification performance
**As the Sales Director, I want a qualification dashboard, so that I can monitor pipeline progress, ageing, outstanding information, escalations and outcomes.**

Acceptance criteria:
- Report totals reconcile to the underlying Lead records for the selected filters.
- Users can filter by TSM, status, age and outcome.
- The dashboard distinguishes commercially qualified, rejected and non-responsive closed Leads.
- The report definitions and date calculations are documented.

## 7. UAT scenarios

| Test ID | Scenario | Preconditions / test data | Expected result | Requirement coverage |
|---|---|---|---|---|
| P02-UAT-001 | Assigned Lead appears for TSM | Verified Lead assigned to TSM | Correct owner and assignment date visible; initial-contact task/target available | FR-001, 002 |
| P02-UAT-002 | Record prospect engagement | Assigned Lead; sample call and meeting | Activities are linked to the Lead with date, type and owner | FR-003 |
| P02-UAT-003 | Match Jotform response | Lead with known unique integration reference; completed form | Response linked to the correct Lead; reference and dates stored | FR-004, 005 |
| P02-UAT-004 | Handle unmatched Jotform response | Response with unknown or invalid Lead reference | No incorrect Lead association; exception logged for investigation | FR-005, NFR-003 |
| P02-UAT-005 | Record incomplete questionnaire | Jotform response missing required information | TSM can mark incomplete and record missing items and request activity | FR-006, 007 |
| P02-UAT-006 | Preserve questionnaire history | Existing Jotform response amended by TSM | Original answer and amendment history remain available in Jotform; Salesforce retains reference | FR-008, NFR-004 |
| P02-UAT-007 | Complete all-pass assessment | All nine criteria marked Pass with evidence | Assessment records both reviewers and allows Commercially Qualified outcome | FR-009, 010, 011 |
| P02-UAT-008 | Prevent qualification with failed criterion | At least one criterion marked Fail | System prevents Commercially Qualified outcome | FR-011 |
| P02-UAT-009 | Reassess failed criterion | Prior assessment has Fail; new evidence supplied | New assessment outcome recorded; original result remains visible | FR-012, 013 |
| P02-UAT-010 | Submit rejection recommendation | Commercial assessment is unsuitable | Sales Director can submit recommendation to CEO; Lead not yet finally rejected | FR-014, 016 |
| P02-UAT-011 | CEO approves rejection | Rejection approval pending | CEO decision/date/reason recorded; Lead becomes Rejected and remains retained | FR-015, 016 |
| P02-UAT-012 | CEO does not approve rejection | Rejection approval pending | Lead is not marked Rejected; exception/pending decision remains visible for resolution | FR-015, 016 |
| P02-UAT-013 | Start non-response clock | First required-information request recorded | Start date is stored and used as the clock reference | FR-017 |
| P02-UAT-014 | View escalation stage | Test Lead with dates spanning agreed milestones | Correct milestone and operational responsibility are displayed | FR-018, 019, 020 |
| P02-UAT-015 | Close non-responsive Lead | Three-month milestone reached; final TSM consultation recorded | Sales Director decision, date and reason recorded; Lead retained | FR-021 |
| P02-UAT-016 | Reactivate non-responsive Lead | Closed non-responsive Lead; Sales Director approval supplied | Existing Lead reactivated; approval and reason recorded; no duplicate created | FR-022 |
| P02-UAT-017 | Reconsider rejected prospect successfully | Rejected prospect; joint review approves reconsideration; all criteria pass | New assessment linked to original; successful route available to P03 | FR-023, 024, 025, 027 |
| P02-UAT-018 | Reconsider rejected prospect unsuccessfully | Rejected prospect; reconsideration not successful | Separate rejected outcome linked to original; original history preserved | FR-023, 024, 026 |
| P02-UAT-019 | Validate P02 reporting | Seeded Leads across stages, owners and outcomes | Dashboard totals and filters reconcile with source records | FR-028 |
| P02-UAT-020 | Check duplicate prospect | Similar company/contact already exists | Potential duplicate identified for review; no unintended duplicate created | FR-029, NFR-002 |
| P02-UAT-021 | Validate audit and permissions | Users with TSM, Sales Director, CEO and restricted roles | Only authorised users can view or perform protected actions; key changes traceable | FR-030, NFR-001, 005 |
| P02-UAT-022 | Simulate integration failure and retry | Jotform event fails once, then is replayed | Failure is visible; retry/replay does not create duplicate association | NFR-002, 003, 006 |

## 8. Traceability matrix

| Process / business rule | Requirement(s) | UAT scenario(s) |
|---|---|---|
| P02 assigned Lead and initial engagement | FR-001 to FR-003 | UAT-001, 002 |
| Questionnaire receipt and completeness | FR-004 to FR-008 | UAT-003 to UAT-006 |
| Joint nine-criterion assessment | FR-009 to FR-011 | UAT-007, 008 |
| Evidence-based reassessment | FR-012, FR-013 | UAT-009 |
| CEO rejection decision | FR-014 to FR-016 | UAT-010 to UAT-012 |
| Escalation and three-month closure | FR-017 to FR-021 | UAT-013 to UAT-015 |
| Non-response reactivation | FR-022 | UAT-016 |
| Reconsideration | FR-023 to FR-026 | UAT-017, 018 |
| P03 handover and reporting | FR-027, FR-028 | UAT-017, 019 |
| Duplicate and audit controls | FR-029, FR-030; NFR-001 to NFR-008 | UAT-004, 020 to 022 |

## 9. Test execution and sign-off approach

For each UAT scenario, the test record should capture:
- Test ID and execution date.
- Tester and business role.
- Environment and build/version.
- Actual result and evidence reference.
- Pass / Fail / Blocked outcome.
- Defect reference, severity and retest result where applicable.
- Business acceptance decision.

**Suggested sign-off roles:** TSM representative, Sales Director (process owner), Business Owner and relevant technical/integration representative. The CEO should approve decisions reserved to the CEO; the CEO is not expected to execute routine UAT.

## 10. Dependencies and items for technical validation

The business process baseline is approved for portfolio development, subject to future review. The following are implementation dependencies, not reasons to leave the business design undefined:

1. Confirm Salesforce edition, licences, API limits and available automation features.
2. Confirm Jotform integration method, unique identifiers, field mapping, webhook/API behavior, retries and reconciliation.
3. Confirm the exact nine criterion labels and evidence expectations against the controlled Commercial Suitability Assessment Form.
4. Confirm the calendar-day or working-day convention for the three-month period before configuring deadline calculations.
5. Define the operational handling and escalation owner when the CEO does not approve a rejection recommendation.
6. Confirm security roles, sharing, retention and treatment of sensitive commercial information.
7. Confirm test strategy because no FreshPortal/Jotform sandbox availability has been established for this case study.

## 11. Baseline and change control

**Status:** Approved working baseline — subject to future review.

The process decisions and proposed requirements are accepted for the current portfolio design baseline. Future changes should be recorded with the requirement or process ID, change rationale, impact assessment, decision owner and version history. Technical feasibility, licensing, integration, security and legal validation remain prerequisites before implementation approval.

