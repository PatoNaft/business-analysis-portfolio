# MindDon — Draft Business Rules and Requirements Register

**Project reference:** MINDDON-CRM-001  
**Version:** 0.2  
**Status:** Draft — pending validation  
**Date:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. The register is illustrative and not an approved client specification.

## 1. Purpose and usage

This register consolidates candidate business rules and requirements identified during P01 — Marketing to Lead and P02 — Lead to Qualified Distributor discovery. P02 rules have been consolidated to keep the portfolio proportionate: detailed discussion points are captured in a small number of end-to-end rules rather than one rule per minor step.

- **Confirmed discovery fact:** explicitly stated during the simulated stakeholder discovery.
- **Candidate rule/requirement:** a proposed formal statement derived from discovery, awaiting business validation.
- **TO-BE requirement:** a proposed future system capability, not an existing process fact.

IDs are retained from the working process documents. The complete project register should be reconciled for duplicates, gaps and cross-process references before baselining.

## 2. Candidate business rules

| ID | Process | Candidate business rule | Validation status |
|---|---|---|---|
| MND-BR-076 | P01 | Exhibition contacts are screened to establish whether the individual is the appropriate distributor contact or a relevant decision-maker before being treated as a confirmed contact for Sales handover. | Pending |
| MND-BR-077 | P01 | Once the appropriate contact is confirmed, Marketing captures and updates both distributor organisation details and individual contact details in Excel. | Pending |
| MND-BR-078 | P01 | Marketing sends the screened prospect list and follow-up plan to the Sales Director. | Pending |
| MND-BR-079 | P01 | The Sales Director allocates each distributor prospect to a TSM based on territory or prospect size. | Pending |
| MND-BR-080 | P01 | The assigned TSM is expected to make initial contact within one week. | Pending |
| MND-BR-081 | P01 | Each prospective distributor organisation is assigned to one TSM. | Pending |
| MND-BR-082 | P01 | Only the Sales Director may decide and approve reassignment of a distributor to another TSM. | Pending |
| MND-BR-083 | P01 | The Sales Director communicates new distributor assignments to the responsible TSM by email. | Pending |
| MND-BR-084 | P01 | The assignment email includes the distributor company and associated contact details. | Pending |
| MND-BR-085 | P01 | A leads report is shared weekly and the Sales Director reviews follow-up timelines. | Pending |
| MND-BR-086 | P01 | The Sales Director prepares the weekly leads report using TSM feedback, including individual lead updates and overall numbers/commentary. | Pending |
| MND-BR-087 | P02 | During week two, the Sales Director coaches and advises the TSM where a distributor lead is not progressing. | Pending |
| MND-BR-088 | P02 | The TSM retains record ownership and responsibility for direct engagement during week-two coaching. | Pending |
| MND-BR-089 | P02 | Where there is no progress by week three, the Sales Director and TSM undertake a joint engagement with the prospective distributor. | Pending |
| MND-BR-090 | P02 | The TSM remains the record owner during week-three joint engagement. | Pending |
| MND-BR-091 | P02 | From week four, the Sales Director assumes operational responsibility for follow-up until the three-month decision point; the TSM remains the recorded owner. | Pending |
| MND-BR-092 | P02 | Where required information is not received within three months, the lead may be closed but must remain in the database for possible reactivation. | Pending |
| MND-BR-093 | P02 | During the Sales Director's operational management from week four, the TSM remains the record owner and is copied on all related correspondence. | Pending |
| MND-BR-094 | P02 | The Sales Director consults the TSM one final time before deciding to close a lead at the three-month point. | Pending |
| MND-BR-095 | P02 | A previously closed distributor lead may only be reactivated with Sales Director approval; the existing record should be reused. | Pending |
| MND-BR-096 | P02 | A completed Jotform distributor questionnaire is routed directly to the responsible TSM. | Pending |
| MND-BR-097 | P02 | The TSM reviews the submitted questionnaire for completeness before the commercial suitability assessment. | Pending |
| MND-BR-098 | P02 | Where questionnaire information is missing, the TSM requests it by email and updates the original Jotform submission; Jotform retains the amendment history. | Pending |
| MND-BR-099 | P02 | The three-month period for providing required distributor information starts on the date MindDon first requests that information. | Pending |
| MND-BR-100 | P02 | Jotform retains the original questionnaire answers and a full amendment history identifying what changed, when and by whom. | Pending |
| MND-BR-101 | P02 | The TSM and Sales Director jointly assess commercial suitability using a standardised form. Each criterion is Pass/Fail, and all criteria must pass for an overall suitable outcome. | Pending |
| MND-BR-102 | P02 | A failed criterion may be reassessed when further evidence or clarification is received; the TSM and Sales Director jointly review the reassessment and the original result remains in the history. | Pending |
| MND-BR-103 | P02 | Where a prospect is commercially unsuitable, the Sales Director recommends rejection and the CEO has final approval. Once approved, the prospect is closed as rejected and the record is retained. | Pending |
| MND-BR-104 | P02 | A previously rejected prospect may be reconsidered through a new commercial assessment. The Sales Director, CEO and Finance Director jointly review the reconsideration, with the CEO having final authority. An approved reconsideration proceeds from commercial assessment to KYC/KYB; an unsuccessful reconsideration is recorded as a separate rejected record linked to the original. | Pending |
| MND-BR-099 | P02 | The three-month period for providing required distributor information starts on the date MindDon first requests that information. | Pending |
| MND-BR-100 | P02 | The TSM updates the original Jotform submission with missing information received from the distributor; Jotform retains the original answers and a full amendment history identifying what changed, when and by whom. | Pending |
| MND-BR-101 | P02 | The TSM and Sales Director jointly assess commercial suitability using a standardised form covering the agreed commercial criteria. Each criterion is Pass/Fail, and all criteria must pass for an overall suitable outcome. | Pending |
| MND-BR-102 | P02 | A failed criterion may be reassessed when further evidence or clarification is received; the TSM and Sales Director jointly review the reassessment and the original result remains in the history. | Pending |
| MND-BR-103 | P02 | Where a prospect is commercially unsuitable, the Sales Director recommends rejection and the CEO has final approval. Once approved, the prospect is closed as rejected and the record is retained. | Pending |
| MND-BR-104 | P02 | A previously rejected prospect may be reconsidered through a new commercial assessment. The Sales Director, CEO and Finance Director jointly review the reconsideration, with the CEO having final authority. An approved reconsideration proceeds from commercial assessment to KYC/KYB; an unsuccessful reconsideration is recorded as a separate rejected record linked to the original. | Pending |

## 3. Candidate requirements

| ID | Process | Candidate requirement | Type | Priority |
|---|---|---|---|---|
| MND-REQ-059 | P01 | Maintain distributor organisation records and associated individual contact records as distinct, related entities. | Data | High |
| MND-REQ-060 | P01 | Capture progress updates against each distributor lead. | Functional | High |
| MND-REQ-061 | P01 | Capture lead status, follow-up activity and TSM feedback using agreed structured fields while retaining narrative notes. | Functional / Reporting | High |
| MND-REQ-062 | P01 | Provide aggregate lead pipeline figures across TSMs. | Reporting | High |
| MND-REQ-063 | P01 | Support management commentary and reporting on overall lead progress. | Reporting | Medium |
| MND-REQ-064 | P01 | Enable the Sales Director to monitor overdue follow-ups and lead progress by TSM. | Reporting | High |
| MND-REQ-065 | P01 | Record one accountable TSM owner for each distributor organisation and maintain an auditable ownership history. | Functional / Audit | High |
| MND-REQ-066 | P02 | Record distributor assignment date and support monitoring of the one-week initial follow-up expectation. | Functional / Reporting | High |
| MND-REQ-067 | P02 | Record coaching, joint engagement and management intervention activities against the distributor lead. | Functional / Audit | High |
| MND-REQ-068 | P02 | Distinguish the recorded TSM owner from the person with operational responsibility during escalation. | Data / Functional | High |
| MND-REQ-069 | P02 | Retain TSM visibility of correspondence during the Sales Director's operational management of the lead. | Functional | High |
| MND-REQ-070 | P02 | Record questionnaire issue date, submission date, completion status and responsible TSM. | Functional / Integration | High |
| MND-REQ-071 | P02 | Support a completeness review and record outstanding information requests and responses. | Functional | High |
| MND-REQ-072 | P02 | Preserve the original questionnaire submission and identify subsequent amendments, including who made them and when. | Data / Audit | High |
| MND-REQ-073 | P02 | Record the joint commercial suitability assessment and its outcome. | Functional | High |
| MND-REQ-074 | P02 | Track the three-month information deadline, closure consultation, closure decision, date and reason. | Functional / Audit | High |
| MND-REQ-075 | P02 | Require Sales Director approval for reactivation of a lead closed for non-response and preserve the existing lead's history. | Workflow / Audit | High |
| MND-REQ-076 | P02 | Support a standardised commercial suitability assessment with the agreed criteria and Pass/Fail outcomes. | Functional | High |
| MND-REQ-077 | P02 | Retain supporting evidence and comments for each commercial suitability criterion. | Data / Audit | High |
| MND-REQ-078 | P02 | Support reassessment of failed criteria following additional evidence and retain the assessment history. | Workflow / Audit | Medium |
| MND-REQ-079 | P02 | Record the Sales Director's rejection recommendation, CEO decision and reason, and retain rejected prospect records. | Workflow / Audit | High |
| MND-REQ-080 | P02 | Record reconsideration reviews by the Sales Director, CEO and Finance Director, identify the CEO's final decision, and link any separate rejected reconsideration record to the original prospect. | Workflow / Audit | Medium |
| MND-REQ-076 | P02 | Support a standardised commercial suitability assessment with the agreed criteria and Pass/Fail outcomes. | Functional | High |
| MND-REQ-077 | P02 | Retain supporting evidence and comments for each commercial suitability criterion. | Data / Audit | High |
| MND-REQ-078 | P02 | Support reassessment of failed criteria following additional evidence and retain the assessment history. | Workflow / Audit | Medium |
| MND-REQ-079 | P02 | Record the Sales Director's rejection recommendation, CEO decision and reason, and retain rejected prospect records. | Workflow / Audit | High |
| MND-REQ-080 | P02 | Record reconsideration reviews by the Sales Director, CEO and Finance Director, identify the CEO's final decision, and link any separate rejected reconsideration record to the original prospect. | Workflow / Audit | Medium |

## 4. Candidate data entities and attributes

| Entity / record | Candidate data |
|---|---|
| Distributor organisation | Company name, country, website, business address, source, assigned TSM, ownership history |
| Individual contact | Name, job title, email, telephone, associated distributor organisation, contact role |
| Lead / prospect | Lead source, campaign/event, assignment date, owner, progress notes, follow-up dates, operational manager, current status |
| Marketing activity | Activity/event, dates, spend (where captured), potential clients met, follow-up plan |
| Questionnaire | Jotform reference, issue date, submission date, response status, completeness outcome, responsible TSM |
| Missing-information request | Request date, requested information, response date, communication reference, TSM amendment details |
| Commercial suitability assessment | Review date, reviewers, criteria, outcome, rationale, clarification actions |
| Escalation activity | Week/trigger, coaching or joint engagement, participants, date, outcome |
| Closure decision | Three-month reference date, final TSM consultation, Sales Director decision, date, reason |
| Reactivation request | Requester, date, reason, Sales Director approval outcome and date |

These are candidate data elements. They do not establish that all fields should be stored in Salesforce; data minimisation, access control and system-of-record decisions are required.

## 5. Traceability and next steps

1. Validate each business rule with the relevant process owner.
2. Confirm the calendar-day or working-day convention for the three-month clock.
3. Validate the Jotform amendment audit history and agreed questionnaire fields.
4. Validate the commercial suitability form and decision rules with the Sales Director and Business Owner.
5. Convert approved requirements into user stories and testable acceptance criteria.
6. Map each approved requirement to TO-BE process steps, Salesforce configuration, integration requirements and UAT scenarios.
7. Reconcile this working register with the master requirements and business rules registers for P03–P05.
