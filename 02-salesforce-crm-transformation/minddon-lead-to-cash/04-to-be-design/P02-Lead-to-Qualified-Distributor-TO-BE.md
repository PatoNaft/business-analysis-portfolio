# P02 — Lead to Qualified Distributor (TO-BE)

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Approved working baseline — subject to future review  
**Process owner:** Sales Director  
**Business owner:** Pete Sinclair  
**Prepared by:** Project Business Analyst  
**Date:** 12 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. All business context and process details are illustrative and must not be represented as a live client implementation.

## 1. Purpose

Define the proposed Salesforce-supported process for managing a distributor prospect from P01 handover through initial engagement, questionnaire completion, commercial suitability assessment and the decision to progress to P03, reject, close for non-response or reconsider a previously rejected prospect.

## 2. Design principles and system boundaries

- Salesforce Sales Cloud is the proposed CRM layer for Lead lifecycle, ownership, activities, assessment workflow, approvals and reporting.
- Jotform remains the questionnaire platform for this baseline. A Jotform submission reference is linked to the Salesforce Lead; integration method and data scope require technical design.
- Salesforce does not replace the business decision-makers. TSM and Sales Director jointly assess commercial suitability; the CEO retains final authority for rejection and reconsideration decisions.
- FreshPortal remains the authoritative ERP for customer master and downstream order, production and finance processes. P02 does not create or maintain ERP customer records.
- SharePoint remains the current repository for formal KYC/KYB supporting documents in P03.
- Proposed Salesforce statuses, custom objects, flows and approval routing are design recommendations and must be confirmed against the selected Salesforce edition, licences, security model and implementation configuration.

## 3. Process boundary

**Trigger:** A verified Lead is assigned to a TSM through P01.

**Successful end:** All commercial suitability criteria pass and the Lead is handed to P03 for KYC/KYB and customer approval.

**Alternative end states:** CEO-approved commercial rejection; closure for non-response after the three-month process; or reconsideration of a previously rejected prospect.

## 4. Proposed process

1. TSM receives the assigned Lead and makes initial contact within one week.
2. TSM arranges a meeting and requests distributor information.
3. TSM emails the Jotform questionnaire link to the prospect.
4. The prospect completes the questionnaire. The response is associated with the correct Salesforce Lead using a unique Jotform submission reference.
5. TSM reviews the response for completeness. Missing information is requested by email and tracked as Salesforce activity. The original Jotform submission and amendment history are retained.
6. Once complete, TSM and Sales Director jointly assess the prospect using the standard Commercial Suitability Assessment.
7. Each of the nine criteria is recorded Pass or Fail with supporting evidence and reviewer information. All criteria must pass for commercial qualification.
8. If additional evidence may resolve a failed criterion, the TSM obtains it and the TSM and Sales Director jointly review a reassessment. Previous assessment outcomes remain available.
9. If the prospect is commercially unsuitable, the Sales Director submits a rejection recommendation for CEO decision. A CEO-approved rejection closes the Lead as rejected and retains the record.
10. If all criteria pass, the Lead is marked Commercially Qualified and handed to P03. Lead conversion timing is not assumed; it must align with the approved P03 customer onboarding design.

## 4A. Weekly lead monitoring and follow-up

Weekly lead monitoring begins after the P01 handover and is part of P02. The TSM remains the recorded Lead Owner. TSMs provide weekly individual lead updates and overall feedback; the Sales Director reviews progress, prepares the weekly leads report, monitors follow-up timelines and manages the agreed escalation stages below. The future Salesforce design should support structured lead statuses alongside narrative notes, activity history, ageing and reporting by TSM.

## 5. Escalation and non-response

The staged escalation remains:

| Period | Record owner | Operational responsibility |
|---|---|---|
| Week 1 | TSM | Initial contact and engagement |
| Week 2 | TSM | Sales Director coaches TSM; TSM remains responsible |
| Week 3 | TSM | TSM and Sales Director conduct joint engagement |
| Week 4 to month 3 | TSM | Sales Director leads operational follow-up; TSM remains recorded owner and is copied on correspondence |
| Three-month decision | TSM retained in history | Sales Director consults TSM and decides whether to close |

The three-month period starts on the date the prospect is first requested to provide required information. Calendar-day versus working-day calculation remains an open configuration/operating detail. The system should record the first-request date and make the deadline visible; it must not silently assume a day-count convention.

Closed non-responsive Leads are retained. Sales Director approval is required for reactivation, and the existing Lead record is reused.

## 6. Reconsideration of a commercially rejected prospect

Reconsideration is distinct from reactivation of a non-responsive Lead.

- Sales Director, CEO and Finance Director jointly review the reconsideration.
- CEO has final authority.
- If approved, a new Commercial Assessment is created and linked to the original Lead; the process resumes at commercial assessment and does not repeat P01 marketing capture.
- If unsuccessful, a separate rejected record is retained and linked to the original.

## 7. Proposed Salesforce data model

| Object / component | Purpose |
|---|---|
| Lead | Primary prospect record, current status, source, owner and lifecycle |
| Campaign / Campaign Member | Preserve marketing initiative and source association where relevant |
| Task / Activity | Initial contact, meeting, questionnaire request, missing-information follow-up and escalation activities |
| Custom Commercial Assessment | Assessment header, reviewers, overall result, date and decision history |
| Assessment Criterion (child record or equivalent structured fields) | Nine criterion-level Pass/Fail outcomes, evidence references and comments |
| Approval workflow | Route commercial rejection and reconsideration decisions to the correct authority |
| Files / controlled links | Link supporting evidence according to information security and retention design |
| Reports and dashboards | Qualification pipeline, ageing, missing information, escalations, outcomes and workload |

The Commercial Assessment and criterion records are proposed custom Salesforce data structures, not standard Salesforce objects. The implementation partner should assess whether a parent assessment with child criterion records or a simpler controlled structure is appropriate.

## 8. Proposed Lead lifecycle statuses

| Proposed status | Meaning |
|---|---|
| Assigned | P01 handover received; TSM assigned |
| Contacting | Initial engagement underway |
| Questionnaire Sent | Jotform link issued |
| Awaiting Information | Prospect response or missing information outstanding |
| Information Review | TSM checking completeness |
| Commercial Assessment | Joint suitability assessment underway |
| Further Evidence Required | Additional evidence or clarification requested |
| Commercially Qualified | All criteria passed; ready for P03 |
| Rejected | CEO-approved commercial rejection |
| Closed – Non-responsive | Closed following the three-month process |
| Reconsideration | Previously rejected prospect under formal reconsideration |

These are proposed configured values. The selected Salesforce edition and Lead Status configuration must be checked before implementation.

## 9. Proposed automation and functional capabilities

| ID | Capability | Expected behavior |
|---|---|---|
| P02-F01 | Initial-contact task | Create or prompt a task for the one-week initial-contact expectation after assignment. |
| P02-F02 | Questionnaire tracking | Record Jotform submission reference, issue date, response date and completion state on the Lead. |
| P02-F03 | Jotform integration | Associate a completed response with the correct Lead using a reliable unique identifier and exception handling. |
| P02-F04 | Completeness tracking | Record completeness outcome, missing information and follow-up activity. |
| P02-F05 | Commercial assessment | Capture all nine Pass/Fail criteria, evidence, reviewers and overall outcome. |
| P02-F06 | Reassessment history | Preserve prior assessment outcomes and record subsequent evidence-based reassessments. |
| P02-F07 | Rejection approval | Route Sales Director recommendation to CEO and retain decision, date and rationale. |
| P02-F08 | Escalation visibility | Track week-two coaching, week-three joint engagement and week-four operational follow-up. |
| P02-F09 | Three-month deadline | Record first information-request date and show the calculated decision milestone after the day-count convention is agreed. |
| P02-F10 | Non-response closure | Support Sales Director closure decision after final TSM consultation; retain record and closure reason. |
| P02-F11 | Reactivation | Require Sales Director approval and reuse the existing non-responsive Lead. |
| P02-F12 | Reconsideration | Record joint review by Sales Director, CEO and Finance Director, with CEO final decision and linked assessment history. |
| P02-F13 | Reporting | Report pipeline stage, ageing, outstanding information, escalations, assessment outcomes and conversion to P03. |

## 10. Business rules

- Initial TSM contact is expected within one week of assignment.
- Questionnaire completeness is checked before commercial assessment.
- TSM and Sales Director jointly assess commercial suitability.
- All nine commercial criteria must pass for a commercially suitable outcome.
- Failed criteria may be reassessed following additional evidence; original results are retained.
- Sales Director recommends commercial rejection; CEO has final approval.
- The three-month non-response clock begins on the first request for required information.
- Sales Director assumes operational follow-up from week four while the TSM remains the recorded Lead Owner and is copied on correspondence.
- Closed non-responsive Leads are retained; Sales Director approval is required for reactivation.
- Reconsideration of a commercially rejected prospect is a separate process and requires a new assessment, jointly reviewed by Sales Director, CEO and Finance Director, with CEO final authority.

## 11. Acceptance criteria

1. An assigned TSM can manage the prospect through initial contact and questionnaire completion.
2. Jotform responses can be matched to the correct Salesforce Lead without creating duplicate prospects.
3. Missing information requests and responses are traceable.
4. The nine commercial criteria can each be recorded as Pass or Fail with evidence.
5. The system prevents a Commercially Qualified outcome unless all criteria pass.
6. Reassessment preserves original outcomes and identifies subsequent reviewers and evidence.
7. Commercial rejection is not final until the CEO decision is recorded.
8. Escalation milestones and the distinction between record ownership and operational responsibility are visible.
9. The three-month clock uses the recorded first-request date and the agreed calendar/working-day convention.
10. Closed non-responsive Leads remain available for approved reactivation.
11. Reconsideration is distinct from non-response reactivation and links to the original prospect.
12. Commercially qualified prospects can be handed over to P03 with the assessment history available.

## 12. Open implementation and validation items

The following remain visible for future review and must be resolved before implementation/UAT sign-off:

- Mandatory Jotform questionnaire fields and evidence.
- Sufficient progress criteria for stopping escalation.
- Formal request mechanism for reactivation of non-responsive Leads.
- Calendar-day versus working-day calculation for the three-month period.
- Whether Jotform sends a completion confirmation to the distributor.
- Outcome and next action when CEO does not approve a Sales Director rejection recommendation.
- Jotform integration pattern, data mapping, retry handling, duplicate handling and reconciliation.
- Data minimisation, permissions, audit retention and storage of sensitive commercial information.
- Exact Salesforce edition, licences and customisation limits.

## 13. Design status

**Approved working baseline — 12 December 2026, subject to future review.** Approval applies to the current process design direction and assumptions for portfolio development. It does not mean the design is implementation-ready, technically validated, legally approved or deployed.

## 14. Portfolio note

MindDon is a fictional simulated case study. This artefact demonstrates proposed Business Analysis design and Salesforce solution thinking; it is not evidence of a live customer implementation.
