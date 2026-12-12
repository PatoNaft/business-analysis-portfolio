# P01 — Marketing to Lead (AS-IS)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.3  
**Status:** Draft — pending business validation  
**Process owner:** Marketing Director  
**Business owner:** Pete Sinclair  
**Prepared by:** Project Business Analyst  
**Date:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business in a simulated portfolio case study. All business context and process details are illustrative and must not be represented as a live client implementation.

## 1. Purpose

Document how MindDon currently generates potential distributor contacts, screens exhibition contacts, captures company and individual details, and transfers screened prospects to Sales.

## 2. Process boundary

**Trigger:** Marketing plans or undertakes a marketing activity or engages a potential business contact.

**End:** The Sales Director assigns the distributor prospect to one TSM and communicates the assignment by email. The TSM then begins the P02 lead qualification process.

**Included:** Marketing channels, initial contact screening, organisation/contact capture, marketing reporting, Sales handover and TSM assignment.

**Excluded:** Weekly lead monitoring and follow-up (covered in P02), detailed distributor qualification, questionnaire assessment, formal KYC/KYB, customer approval and opportunity management.

## 3. Participants and responsibilities

| Participant | Current responsibility |
|---|---|
| Marketing Team | Plans and executes marketing activity; identifies prospects; screens exhibition contacts; captures confirmed company and contact details; prepares follow-up information. |
| Marketing Director | Receives marketing performance reports and oversees marketing activity. |
| Sales Director | Reviews screened prospects; allocates each distributor to one TSM and communicates the assignment. |
| Territory Sales Manager (TSM) | Receives the assigned distributor prospect and becomes accountable for the P02 lead qualification process. |

## 4. Lead generation channels

MindDon uses a combination of:
- International trade fairs and exhibitions.
- Referrals and existing business relationships.
- Website and digital marketing.
- Direct sales prospecting.
- Agents and export intermediaries.

An agent or intermediary is not automatically a prospective distributor. Its role in the commercial relationship must be established rather than assumed.

## 5. Detailed AS-IS activities

### 5.1 Plan and execute marketing activity

Marketing identifies and undertakes relevant campaigns, exhibitions, trade fairs, digital activities and direct prospecting.

### 5.2 Identify and screen potential contacts

At exhibitions and trade fairs, Marketing engages business representatives and collects business cards or contact details. Marketing determines whether the individual is the appropriate contact for the distributor or a relevant decision-maker.

A collected business card is not automatically treated as a confirmed distributor lead. The contact is screened first.

### 5.3 Capture organisation and individual details

Once the appropriate contact has been confirmed, Marketing captures and updates both the prospective distributor company's details and the individual's contact details and relationship to that company in Excel.

**Unverified contact outcome (confirmed business decision):** Retain the prospective distributor company record, but remove the unverified individual's contact details. Do not hand over that individual as a verified contact. If a suitable contact is verified later, capture the new contact and associate it with the retained company record. The exact mandatory company and individual fields have not yet been confirmed.

The organisation and person must be understood as distinct but related records: one distributor company may have more than one associated contact.

### 5.4 Prepare marketing performance report

Following a campaign or event, Marketing prepares a PowerPoint report for the Marketing Director and Sales Director. The report includes the number of potential clients met and a follow-up plan.

The report is referred to as an ROI report, but the actual ROI formula and whether it uses attributable revenue, pipeline value or another measure have not been established.

### 5.5 Prepare and hand over screened prospects

Marketing prepares the screened contact list and follow-up plan and emails them to the Sales Director.

### 5.6 Allocate distributor prospect to one TSM

The Sales Director reviews the prospect and assigns the distributor to one TSM, taking territory or prospect size into account. The assignment covers the distributor organisation and its associated contacts.

The Sales Director communicates the assignment by email to the TSM, including the company and contact details.

### 5.7 Complete handover to Sales

The Sales Director assigns the distributor organisation to one TSM and communicates the assignment by email. The handover is complete when the assigned TSM receives the company and verified contact information. The TSM's initial contact and subsequent lead monitoring are covered in P02.

## 6. AS-IS process flow

```mermaid
flowchart TD
    A([Start]) --> B["Marketing plans and undertakes activity"]
    B --> C["Engage potential business contacts"]
    C --> D["Capture prospect contact information"]
    D --> E{"For exhibition contacts: is this the appropriate distributor contact or decision-maker?"}
    E -->|Yes / confirmed| F["Capture company and individual details in Excel"]
    E -->|No / not confirmed| G["Unverified individual contact details removed; retain company record"]
    G --> H["Screened contact and prospect information available"]
    F --> H
    H --> I["Prepare campaign/event performance report for Marketing Director and Sales Director"]
    H --> J["Prepare screened prospect list and follow-up plan"]
    I --> K["Send campaign/event report"]
    J --> L["Email screened list and follow-up plan to Sales Director"]
    K --> M["Sales Director reviews prospect"]
    L --> M
    M --> N["Assign distributor to one TSM"]
    N --> O["Email company and contact details to TSM"]
    O --> P["Handover complete: TSM receives distributor organisation and verified contact details"]
    P --> T([P02: Lead to Qualified Distributor])
```

## 7. Current systems and records

| Activity | Current tool / channel |
|---|---|
| Marketing activity | Existing marketing processes |
| Exhibition contact collection | Business cards and contact details |
| Confirmed company and contact capture | Excel |
| Marketing performance report | PowerPoint |
| Marketing-to-Sales handover | Email |
| Sales Director-to-TSM assignment | Email |
| Weekly lead updates and monitoring | Covered in P02; outside P01 boundary |

No integrated CRM currently connects campaign activity, distributor organisations, contacts, lead assignment, follow-up and commercial outcomes.

## 8. Draft business rules

| ID | Draft rule |
|---|---|
| MND-BR-076 | Exhibition contacts are screened to establish whether the individual is the appropriate distributor contact or a relevant decision-maker before being treated as a confirmed contact for Sales handover. |
| MND-BR-087 | Where an individual contact cannot be verified, retain the prospective distributor company record but remove the unverified individual's contact details; a later verified contact may be linked to the retained company. |
| MND-BR-077 | Once the appropriate contact is confirmed, Marketing captures and updates both the distributor organisation details and the individual's contact details in Excel. |
| MND-BR-078 | Marketing sends the screened prospect list and follow-up plan to the Sales Director. |
| MND-BR-079 | The Sales Director allocates each distributor prospect to a TSM based on territory or prospect size. |
| MND-BR-080 | The assigned TSM is expected to make initial contact within one week. |
| MND-BR-081 | Each prospective distributor organisation is assigned to one TSM. |
| MND-BR-082 | Only the Sales Director may decide and approve reassignment of a distributor to another TSM. |
| MND-BR-083 | The Sales Director communicates new distributor assignments to the responsible TSM by email. |
| MND-BR-084 | The assignment email includes the distributor company and associated contact details. |
| MND-BR-085 | A leads report is shared weekly and the Sales Director reviews follow-up timelines. |
| MND-BR-086 | The Sales Director prepares the weekly leads report using TSM feedback, including individual lead updates and overall numbers/commentary. |

All rules are candidate rules and remain subject to business validation and consolidation.

## 9. Candidate requirements

| ID | Candidate requirement |
|---|---|
| MND-REQ-059 | The future solution should maintain distributor organisation records and associated individual contact records as distinct, related entities. |
| MND-REQ-060 | The future solution should capture progress updates against each distributor lead. |
| MND-REQ-061 | The future solution should capture lead status, follow-up activity and TSM feedback using agreed structured fields while retaining narrative notes. |
| MND-REQ-062 | The future solution should provide aggregate lead pipeline figures across TSMs. |
| MND-REQ-063 | The future solution should support management commentary and reporting on overall lead progress. |
| MND-REQ-064 | The future solution should enable the Sales Director to monitor overdue follow-ups and lead progress by TSM. |
| MND-REQ-065 | The future solution should record one accountable TSM owner for each distributor organisation and maintain an auditable ownership history. |

Requirements MND-REQ-060–064 concerning lead progress, status, follow-up and reporting are addressed in P02, where weekly monitoring sits within the process boundary.

Candidate requirements are not approved or allocated to a Salesforce feature at this stage.

## 10. Gaps and risks identified

| ID | Finding | Potential impact |
|---|---|---|
| MND-GAP-001 | TSMs use narrative updates rather than standardised lead statuses. | Inconsistent reporting and manual interpretation of lead progress. |
| MND-GAP-002 | Company and contact information is maintained in Excel. | Duplicate, incomplete or inconsistent records may arise. |
| MND-GAP-003 | Marketing-to-Sales and Sales Director-to-TSM handovers use email. | Limited central visibility and reliance on inbox records. |
| MND-GAP-004 | Marketing ROI calculation is not established. | Campaign effectiveness and commercial contribution may be difficult to measure consistently. |
| MND-GAP-005 | Weekly reporting relies on TSM feedback and manual consolidation. | Reporting effort and timeliness depend on complete, consistent updates. |

## 11. Open questions

1. What exact criteria does Marketing use to identify the appropriate distributor contact or decision-maker?
2. What happens when the person first encountered is not the correct contact?
3. Which company and individual fields are mandatory in the Excel record?
4. Does the one-week initial follow-up period mean calendar days or working days?
5. What formula and attribution basis are used in the marketing ROI report?
6. Does Marketing receive feedback on lead qualification, conversion and resulting orders?
7. Where and how is distributor ownership reassignment recorded?
8. What exact information and reporting period are included in the weekly leads report?

## 12. Business Analyst assessment

The current process contains an informal contact-screening control and a centralised allocation model. The future CRM design should preserve the distinction between a distributor organisation and its individual contacts, while giving the Sales Director visibility of assignment and follow-up performance.

A future solution may replace manual email-based allocation and consolidated reporting with controlled ownership, activity history, notifications and dashboards. These are TO-BE opportunities only and must not be confused with the documented AS-IS process.

**Document status:** Draft v0.4 — process boundary and unverified-contact handling updated from stakeholder decisions; pending review and validation by Marketing Director, Sales Director and Business Owner.
