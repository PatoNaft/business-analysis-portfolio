# P02 — Lead to Qualified Distributor (AS-IS)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Draft — pending business validation  
**Process owner:** Sales Director  
**Business owner:** Pete Sinclair  
**Prepared by:** Project Business Analyst  
**Date:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. All business context and process details are illustrative and must not be represented as a live client implementation.

## 1. Purpose

Document how MindDon currently follows up a distributor prospect assigned by the Sales Director, manages stalled leads, issues and reviews the distributor questionnaire, assesses commercial suitability and decides whether to close or retain a lead for further engagement.

## 2. Process boundary

**Trigger:** A screened prospective distributor organisation and its contact details are assigned to a TSM by the Sales Director.

**End states:**
- The prospect is commercially suitable and proceeds to P03 — Qualified Distributor to Approved Customer for formal KYC/KYB.
- The prospect is closed after failing to provide required information within the three-month period.
- The prospect is found not commercially suitable and is handled through the relevant sales decision. The precise disqualification authority and record treatment require validation.

**Included:** Initial contact, meeting arrangement, escalation, Jotform questionnaire, completeness review, missing-information follow-up, commercial suitability review, three-month closure and reactivation.

**Excluded:** Formal KYC/KYB and legal/compliance approval (P03), customer creation in FreshPortal, opportunity creation, pricing and quotation.

## 3. Participants and responsibilities

| Participant | Current responsibility |
|---|---|
| Territory Sales Manager (TSM) | Recorded owner of the distributor lead; makes initial contact; arranges meetings; sends Jotform questionnaire; checks completeness; requests missing information; updates questionnaire information; provides feedback. |
| Sales Director | Coaches TSM in week two; participates in joint engagement in week three; takes operational charge from week four; reviews commercial suitability with TSM; decides closure after final consultation; approves reactivation. |
| Prospective distributor | Engages with MindDon, completes Jotform questionnaire and provides required information/clarifications. |
| Jotform | Online questionnaire platform; sends completed response directly to the TSM. |

## 4. Detailed AS-IS process

### 4.1 Receive assignment and make initial contact

The TSM receives the distributor company and contact details by email from the Sales Director. The TSM is expected to make initial contact within one week and arrange a meeting with the prospective distributor.

### 4.2 Manage stalled leads through staged escalation

MindDon uses the following escalation and accountability arrangement where a lead is not progressing:

| Period | Record owner | Operational responsibility and activity |
|---|---|---|
| Week 1 | TSM | TSM makes initial contact and attempts to arrange a meeting. |
| Week 2 | TSM | Sales Director coaches and advises the TSM. TSM continues direct engagement and retains responsibility. |
| Week 3 | TSM | Sales Director and TSM undertake a joint engagement with the prospective distributor if there has been no progress. TSM remains the record owner. |
| Week 4 to month 3 | TSM | Sales Director takes charge of operational follow-up. TSM remains the recorded owner and is copied on all correspondence. |
| Three-month decision | TSM retained in history | Sales Director consults the TSM one final time and decides whether to close the lead if required information has not been provided. |

The TSM remains the formal record owner during the Sales Director's operational involvement. This is an important distinction between record ownership and operational responsibility.

### 4.3 Issue distributor questionnaire

Once the TSM has engaged the prospective distributor and requested the required information, the TSM sends the distributor an online Jotform questionnaire link by email.

The distributor completes the questionnaire online. The submitted response is sent directly to the responsible TSM.

### 4.4 Review questionnaire completeness

The TSM reviews the submitted questionnaire to check whether the required information has been supplied.

If information is missing or incomplete:
1. The TSM emails the prospective distributor requesting the missing information.
2. The distributor supplies the outstanding information by email.
3. The TSM fills in the missing information in the questionnaire information/record.

The exact location where the TSM updates the information is not yet confirmed. It is not known whether the original Jotform submission is amended, a separate record is updated, or another document is maintained. The original response and subsequent TSM amendments should be distinguishable in any future solution.

### 4.5 Assess commercial suitability

After the completeness review, the TSM and Sales Director review the questionnaire information together to determine whether the prospective distributor is commercially suitable for MindDon.

If information remains incomplete or unclear, clarification is requested. The precise decision criteria and the formal outcomes for commercially unsuitable prospects require further validation.

If the prospect is commercially suitable, it proceeds directly to formal KYC/KYB under P03.

### 4.6 Close leads that do not provide required information

If the prospective distributor fails to provide the required information within three months, the Sales Director consults the TSM one final time and makes the closure decision.

The closed lead remains in the database. If the prospect subsequently re-engages, the existing record is retained and may be reactivated with Sales Director approval. A new duplicate lead should not be created for the same distributor relationship.

The exact start event for the three-month period (for example, initial assignment, first contact, questionnaire issue or first request for information) has not been confirmed.

## 5. AS-IS process flow

```mermaid
flowchart TD
    A([Assigned distributor prospect]) --> B["TSM receives company/contact details by email"]
    B --> C["TSM makes initial contact within one week"]
    C --> D{"Lead progressing?"}
    D -->|Yes| E["TSM arranges meeting and requests information"]
    D -->|No, week 2| F["Sales Director coaches TSM"]
    F --> G{"Progress by week 3?"}
    G -->|Yes| E
    G -->|No| H["Sales Director and TSM conduct joint engagement"]
    H --> I{"Progress after joint engagement?"}
    I -->|Yes| E
    I -->|No, from week 4| J["Sales Director takes operational charge"]
    J --> K["TSM remains record owner and is copied on all correspondence"]
    K --> L["Continue follow-up up to three-month decision"]
    E --> M["TSM emails Jotform questionnaire link"]
    M --> N["Distributor completes online questionnaire"]
    N --> O["Jotform response sent directly to TSM"]
    O --> P["TSM checks questionnaire completeness"]
    P --> Q{"Information complete?"}
    Q -->|No| R["TSM emails distributor for missing information"]
    R --> S["Distributor supplies missing information"]
    S --> T["TSM fills in outstanding information"]
    T --> P
    Q -->|Yes| U["TSM and Sales Director assess commercial suitability"]
    U --> V{"Commercially suitable?"}
    V -->|Yes| W["Proceed to P03: Formal KYC/KYB"]
    V -->|Clarification needed| X["Request clarification"]
    X --> U
    V -->|Not suitable| Y["Outcome/closure handling to be validated"]
    L --> Z{"Required information received within three months?"}
    Z -->|Yes| U
    Z -->|No| AA["Sales Director consults TSM one final time"]
    AA --> AB["Sales Director decides to close lead"]
    AB --> AC["Retain closed record for possible reactivation"]
    AC --> AD{"Prospect re-engages?"}
    AD -->|No| AE([Remain closed])
    AD -->|Yes| AF["TSM requests reactivation"]
    AF --> AG["Sales Director approval"]
    AG --> AH{"Approved?"}
    AH -->|Yes| AI["Reactivate existing lead record"]
    AH -->|No| AE
```

*The flow is a working representation of the discovered process. The exact three-month clock start, commercially unsuitable outcome and location of TSM amendments require validation.*

## 6. Current systems and information flows

| Activity | Current system/channel |
|---|---|
| Distributor assignment | Email from Sales Director to TSM |
| Initial contact and follow-up | Existing sales communication channels |
| Questionnaire delivery | Jotform link emailed by TSM |
| Questionnaire completion | Online Jotform |
| Submission routing | Completed response sent directly to TSM |
| Missing-information requests | Email between TSM and prospective distributor |
| Completion of missing information | TSM fills in outstanding information; exact record location to be confirmed |
| Weekly lead monitoring | Sales Director's weekly report based on TSM feedback |

## 7. Draft business rules

| ID | Draft rule |
|---|---|
| MND-BR-087 | During week two, the Sales Director coaches and advises the TSM where a distributor lead is not progressing. |
| MND-BR-088 | The TSM retains record ownership and responsibility for direct engagement during week-two coaching. |
| MND-BR-089 | Where there is no progress by week three, the Sales Director and TSM undertake a joint engagement with the prospective distributor. |
| MND-BR-090 | The TSM remains the record owner during week-three joint engagement. |
| MND-BR-091 | From week four, the Sales Director assumes operational responsibility for follow-up until the three-month decision point; the TSM remains the recorded owner. |
| MND-BR-092 | Where required information is not received within three months, the lead may be closed but must remain in the database for possible reactivation. |
| MND-BR-093 | During the Sales Director's operational management from week four, the TSM remains the record owner and is copied on all related correspondence. |
| MND-BR-094 | The Sales Director consults the TSM one final time before deciding to close a lead at the three-month point. |
| MND-BR-095 | A previously closed distributor lead may only be reactivated with Sales Director approval; the existing record should be reused. |
| MND-BR-096 | A completed Jotform distributor questionnaire is routed directly to the responsible TSM. |
| MND-BR-097 | The TSM reviews the submitted questionnaire for completeness before the commercial suitability assessment. |
| MND-BR-098 | Where questionnaire information is missing, the TSM requests it by email and fills in the outstanding information. The system/location of the amendment requires validation. |

All rules are candidate rules pending business validation and consolidation.

## 8. Candidate requirements

| ID | Candidate requirement |
|---|---|
| MND-REQ-066 | The solution should record the date a distributor prospect is assigned and support monitoring of the one-week initial follow-up expectation. |
| MND-REQ-067 | The solution should record coaching, joint engagement and management intervention activities against the distributor lead. |
| MND-REQ-068 | The solution should distinguish the recorded TSM owner from the person with operational responsibility during escalation. |
| MND-REQ-069 | The solution should retain the TSM's visibility of correspondence during the Sales Director's operational management of the lead. |
| MND-REQ-070 | The solution should record questionnaire issue date, submission date, completion status and the responsible TSM. |
| MND-REQ-071 | The solution should support a completeness review and record outstanding information requests and responses. |
| MND-REQ-072 | The solution should preserve the original questionnaire submission and identify subsequent amendments, including who made them and when. |
| MND-REQ-073 | The solution should record the joint commercial suitability assessment and its outcome. |
| MND-REQ-074 | The solution should track the three-month information deadline, closure consultation, closure decision, date and reason. |
| MND-REQ-075 | The solution should require Sales Director approval for reactivation and preserve the existing lead's history. |

These are candidate requirements, not approved functional specifications. Jotform integration and the appropriate storage of questionnaire data must be assessed before solution design.

## 9. Process gaps and risks

| ID | Finding | Potential impact |
|---|---|---|
| MND-GAP-006 | No standardised lead statuses are used in TSM feedback. | Progress is difficult to compare and report consistently. |
| MND-GAP-007 | Operational responsibility changes during escalation while the TSM remains the record owner. | A future CRM must represent ownership and operational responsibility separately. |
| MND-GAP-008 | Jotform response is routed directly to the TSM. | Management visibility may depend on email forwarding or manual updates. |
| MND-GAP-009 | TSM fills in missing questionnaire information received by email. | Original customer-provided information and TSM-entered amendments may not be clearly distinguishable. |
| MND-GAP-010 | Three-month clock start is not confirmed. | Closure decisions may be applied inconsistently. |
| MND-GAP-011 | Commercial suitability criteria and disqualification authority are not fully documented. | Different decision-makers may apply inconsistent criteria. |
| MND-GAP-012 | Reactivation is controlled by Sales Director but the request and approval record is not described. | Approval evidence and duplicate prevention may be difficult to demonstrate. |

## 10. Candidate performance measures

- Percentage of assigned leads contacted within one week.
- Number and proportion of leads receiving week-two coaching.
- Number and proportion of leads escalated to joint engagement in week three.
- Number of leads under Sales Director operational management from week four.
- Jotform questionnaire issue-to-submission time.
- Questionnaire completeness rate on first submission.
- Number of missing-information requests per prospect.
- Time from questionnaire submission to commercial suitability decision.
- Percentage of prospects progressing to formal KYC/KYB.
- Number of leads closed at the three-month point.
- Number and proportion of closed leads subsequently reactivated.

These are proposed measures, not confirmed existing KPIs.

## 11. Open questions for validation

1. What event starts the three-month period: lead assignment, first contact, questionnaire issue or first request for information?
2. Does the TSM update the original Jotform submission, or enter missing information into a separate record/document?
3. Can the TSM edit the original Jotform response, and is an audit history retained?
4. What exact fields and evidence are mandatory in the distributor questionnaire?
5. What are the agreed commercial suitability criteria used by the TSM and Sales Director?
6. Who makes the final decision when a prospect is commercially unsuitable, and what happens to the record?
7. What constitutes sufficient progress to stop the week-two/week-three escalation?
8. What is the formal method for the TSM to request reactivation, and what information does the Sales Director consider?
9. Does the one-week follow-up expectation and three-month closure period use calendar days or working days?
10. Does Jotform send any notification or confirmation to the distributor as well as the TSM?

## 12. Business Analyst assessment

The process contains meaningful management controls, but accountability is more nuanced than a simple change of lead owner. The TSM remains the record owner while the Sales Director progressively increases involvement and ultimately takes operational charge from week four.

The future-state solution should preserve this distinction, record all interventions, provide visibility of questionnaire progress and maintain a clear audit trail for customer-provided information and TSM amendments.

The Jotform-to-CRM integration should not be designed until the business confirms which questionnaire data must be stored in Salesforce, which system remains the authoritative questionnaire record, and how personal and commercially sensitive information will be protected.

**Document status:** Draft v0.1 — based on discovery to 11 December 2026; pending review and validation by Sales Director and Business Owner.
