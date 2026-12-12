# MindDon — Open Questions and Validation Log

**Project reference:** MINDDON-CRM-001  
**Version:** 0.2  
**Status:** Draft — open items (P02 discovery decisions updated)  
**Date:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. This log records discovery gaps and validation actions for the simulated project.

## 1. Purpose

This log separates confirmed discovery facts from details that remain unconfirmed. Open questions must be resolved before the relevant process, requirements or solution design is baselined.

## 2. P01 — Marketing to Lead

| ID | Open question | Why it matters | Suggested owner |
|---|---|---|---|
| P01-OQ-001 | What criteria does Marketing use to identify the appropriate distributor contact or decision-maker? | Defines the informal screening control and future data fields. | Marketing Director |
| P01-OQ-002 | What happens when the person first encountered is not the correct contact? | Clarifies whether Marketing seeks a referral, records an unconfirmed contact or excludes it. | Marketing Director |
| P01-OQ-003 | Which company and individual fields are mandatory in Excel? | Supports data profiling and target data model. | Marketing |
| P01-OQ-004 | Does the one-week initial follow-up period mean calendar days or working days? | Required for consistent deadline measurement. | Sales Director |
| P01-OQ-005 | What formula and attribution basis are used in the marketing ROI report? | Avoids designing inaccurate campaign ROI reporting. | Marketing Director |
| P01-OQ-006 | Does Marketing receive feedback on lead qualification, conversion and resulting orders? | Determines how marketing contribution is measured. | Marketing Director / Sales Director |
| P01-OQ-007 | Where and how is distributor ownership reassignment recorded? | Establishes the current audit and ownership history. | Sales Director |


## 3. P02 — Lead to Qualified Distributor

**Resolved through discovery (11 December 2026):**
- The three-month information period starts on the date MindDon first requests the required distributor information.
- The TSM edits the original Jotform submission; Jotform retains the original answers and a full amendment history showing what changed, when and by whom.
- Commercial suitability is assessed jointly by the TSM and Sales Director using a standardised form. Criteria are Pass/Fail and all criteria must pass for an overall suitable result.
- Criteria cover financial strength, expected order volumes, market coverage/distribution capability, product varieties/requirements, storage capacity, years in business, potential revenue, credit rating or credit history, and business references.
- A failed criterion may be reassessed after additional evidence or clarification; the TSM and Sales Director jointly approve the reassessment, retaining the original outcome.
- For a commercially unsuitable prospect, the Sales Director recommends rejection and the CEO has final approval. An approved rejection is closed and retained.
- A previously rejected prospect can be reconsidered through a new assessment. The Sales Director, CEO and Finance Director jointly review it; the CEO has final say. If approved, the prospect resumes at commercial assessment and then proceeds to KYC/KYB. If declined, a separate rejected record is created and linked to the original.

| ID | Open question | Why it matters | Suggested owner |
|---|---|---|---|
| P02-OQ-004 | What exact fields and evidence are mandatory in the distributor questionnaire? | Supports completeness rules and requirements. | Sales Director |
| P02-OQ-007 | What constitutes sufficient progress to stop the week-two/week-three escalation? | Defines escalation exit criteria. | Sales Director |
| P02-OQ-008 | What is the formal method for the TSM to request reactivation of a lead closed for non-response? | Supports auditable reactivation workflow. | Sales Director |
| P02-OQ-009 | Does the three-month closure period use calendar days or working days? | Supports accurate calculation of the non-response closure deadline. | Sales Director |
| P02-OQ-010 | Does Jotform send any confirmation or notification to the distributor as well as the TSM? | Clarifies current communications and evidence of submission. | TSM / Jotform administrator |
| P02-OQ-011 | What happens if the CEO does not approve the Sales Director's recommendation to reject a commercially unsuitable prospect? | Defines the decision outcome and next action so the process can be completed consistently. | CEO / Sales Director |
| P02-OQ-012 | What exact fields, narrative commentary and reporting period are included in the weekly leads report? | Defines the current P02 monitoring/reporting baseline and future CRM reporting requirements. | Sales Director |

## 4. Confirmed facts to preserve

- Marketing uses several channels, including trade fairs, referrals, digital marketing, direct prospecting and agents/intermediaries.
- At exhibitions, Marketing screens whether the individual is the appropriate distributor contact or decision-maker before treating the person as a confirmed contact for handover.
- Marketing captures both company and individual contact details in Excel once the appropriate contact is confirmed.
- Marketing sends the screened prospect list and follow-up plan to the Sales Director.
- The Sales Director allocates each distributor organisation to one TSM and communicates the assignment by email.
- The Sales Director decides and approves distributor ownership reassignment.
- The TSM receives the company and contact details by email.
- A weekly leads report is prepared and shared by the Sales Director using TSM feedback. It includes individual lead updates and overall numbers/commentary.
- TSMs currently describe progress in their own words, including what the prospective client has said; no standardised lead status set is used.
- The TSM is expected to make initial contact within one week.
- Week two: Sales Director coaches the TSM; TSM remains responsible.
- Week three: Sales Director and TSM undertake joint engagement if there is no progress; TSM remains record owner.
- From week four: Sales Director takes operational charge until the three-month decision point; TSM remains record owner and is copied on all correspondence.
- At the three-month point, Sales Director consults the TSM one final time and decides whether to close the lead if required information has not been provided.
- Closed leads remain in the database; Sales Director approval is required for reactivation.
- TSM sends the distributor an online Jotform questionnaire link by email.
- Completed Jotform response is sent directly to the TSM.
- TSM reviews the questionnaire for completeness.
- If information is missing, the TSM requests it by email and edits the original Jotform submission. Jotform retains the original answers and full amendment history.
- TSM and Sales Director jointly assess commercial suitability using a standardised Pass/Fail form; all criteria must pass.
- The agreed criteria include financial, commercial, operational, credit-history and reference checks.
- Failed criteria may be reassessed following additional evidence, with joint TSM/Sales Director approval and history retained.
- The Sales Director recommends rejection of commercially unsuitable prospects; the CEO has final approval. CEO-approved rejected records are retained.
- Reconsideration of a previously rejected prospect requires a new assessment jointly reviewed by the Sales Director, CEO and Finance Director, with the CEO having final say.

## 5. Design decisions not yet made

The following must not be treated as approved solution decisions:
- Salesforce Lead versus Account conversion timing and detailed mapping.
- Standardised future lead statuses.
- Jotform integration approach and data scope.
- Whether questionnaire response data is stored in Salesforce, Jotform or a controlled document repository.
- Audit design for TSM amendments to questionnaire information.
- Automated escalation and notification rules.
- Exact calendar-day or working-day calculations.
- Detailed handling of reactivation for leads closed due to non-response, separately from reconsideration of a commercially rejected prospect.
- Campaign attribution and marketing ROI calculation.

## 6. Validation approach

For each question:
1. Confirm the process owner and relevant stakeholder.
2. Capture the answer and any supporting evidence.
3. Update the relevant process document and register.
4. Record the date and decision-maker.
5. Reassess affected requirements and process maps.
6. Mark the item closed only when the answer is sufficiently evidenced and accepted.

