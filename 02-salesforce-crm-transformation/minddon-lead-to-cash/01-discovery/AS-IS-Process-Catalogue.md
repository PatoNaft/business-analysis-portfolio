# MindDon — AS-IS Process Catalogue

**Project reference:** MINDDON-CRM-001  
**Version:** 0.2  
**Status:** Draft — pending business validation  
**Date:** 11 December 2026

## 1. Purpose

This catalogue establishes the high-level current-state process architecture for MindDon's simulated Lead-to-Cash transformation. It identifies process boundaries, major hand-offs and the sequence in which detailed process analysis will be completed.

The catalogue is based on discovery information gathered for this fictional portfolio scenario. It is not a statement that Salesforce has been implemented.

## 2. Business context

MindDon is modelled as a medium-sized Kenyan exporter of flowers and horticultural products selling exclusively through B2B distributors, wholesalers and other intermediaries into UK and European markets. It does not sell directly to retailers or end consumers.

The current business uses spreadsheets, email, WhatsApp, Jotform and FreshPortal ERP. There is no existing CRM integrated with FreshPortal.

## 3. End-to-end process architecture

| Process ID | Process name | Start | End | Status |
|---|---|---|---|---|
| P01 | Marketing to Lead | Marketing activity or prospect engagement | Screened distributor prospect handed to Sales Director for assignment | Documented draft v0.3 |
| P02 | Lead to Qualified Distributor | TSM receives an assigned prospect | Prospect is commercially suitable and ready for formal KYC/KYB, or is closed | Documented draft v0.2 |
| P03 | Qualified Distributor to Approved Customer | Commercially suitable prospect enters formal due diligence | Legal/Compliance clearance and customer creation in FreshPortal | Identified; detailed documentation outstanding |
| P04 | Opportunity to Order | Approved distributor has a sales requirement | Finance creates an order in FreshPortal and TSM confirms it to the distributor | Identified; detailed documentation outstanding |
| P05 | Order to Delivery, Invoice and Payment | Confirmed order and LC process | Distributor receipt/acceptance, invoice and payment reconciliation | Identified; detailed documentation outstanding |

## 4. High-level process flow

```mermaid
flowchart TD
    A["Marketing activities and prospecting"] --> B["P01: Marketing to Lead"]
    B --> C["P02: Lead to Qualified Distributor"]
    C --> D{"Commercially suitable?"}
    D -->|Yes| E["P03: Qualified Distributor to Approved Customer"]
    D -->|No / no response| F["Closed or disqualified lead retained for history"]
    E --> G["P04: Opportunity to Order"]
    G --> H["P05: Order to Delivery, Invoice and Payment"]
    H --> I["Customer receipt, acceptance and financial reconciliation"]
```

## 5. Process descriptions

### P01 — Marketing to Lead

Marketing generates potential distributor contacts through international trade fairs and exhibitions, referrals and existing relationships, website/digital marketing, direct prospecting, and agents/export intermediaries.

For exhibition contacts, Marketing screens whether the individual is the appropriate contact for the distributor or a decision-maker. Once confirmed, Marketing captures both the company and individual contact details in Excel. Marketing sends the screened prospect list and follow-up plan to the Sales Director. The Sales Director allocates each distributor prospect to one TSM and emails the company and contact details to that TSM.

The Sales Director prepares a weekly leads report from TSM feedback, including individual lead updates, overall numbers and commentary. TSM feedback is currently narrative rather than based on standardised lead statuses.

### P02 — Lead to Qualified Distributor

The assigned TSM is expected to make initial contact within one week. During week two, the Sales Director coaches the TSM if the lead is not progressing. During week three, the Sales Director and TSM undertake a joint engagement if there is still no progress. From week four, the Sales Director takes operational charge of follow-up until the three-month point; the TSM remains the recorded owner and is copied on all correspondence.

The TSM emails the prospect a Jotform questionnaire link. The completed response is routed directly to the TSM. The TSM checks completeness. Missing information is requested by email and entered by the TSM into the original Jotform submission; Jotform retains the original answers and full amendment history. The TSM and Sales Director jointly assess commercial suitability using a standardised Pass/Fail form covering financial strength, expected order volumes, market coverage, product requirements, storage capacity, years in business, potential revenue, credit rating/history and references. All criteria must pass. A failed criterion may be reassessed following additional evidence, with joint TSM/Sales Director approval.

A commercially unsuitable prospect is subject to a Sales Director rejection recommendation and CEO final approval; CEO-approved rejected records are retained. A previously rejected prospect may be reconsidered through a new assessment jointly reviewed by the Sales Director, CEO and Finance Director, with the CEO having final say. If approved, the prospect resumes at commercial assessment before KYC/KYB; if declined, a separate rejected record is created and linked to the original.

Where required information is not provided within three months from the date it was first requested, the Sales Director consults the TSM one final time and decides whether to close the lead. Closed leads remain in the database and require Sales Director approval for reactivation.

### P03 — Qualified Distributor to Approved Customer

The formal onboarding process includes KYC/KYB and compliance review by Legal and Compliance, with high-risk cases escalated to the CEO for approval based on Legal/Compliance advice. CEO approval does not override legal or sanctions prohibitions or replace any mandatory legal or compliance clearance. Following the required clearance, Legal instructs Finance to create the customer in FreshPortal. Finance sets the credit limit and payment terms and the ERP generates the customer ID. Detailed process documentation is outstanding.

### P04 — Opportunity to Order

The Sales Director determines commercial pricing and payment terms. The TSM prepares quotations and the Sales Director approves every quotation. The distributor issues a purchase order (PO); the TSM verifies it against the approved quotation. Finance performs a three-way commercial check of the order sheet, approved quotation and distributor PO before creating the order in FreshPortal. Detailed process documentation is outstanding.

### P05 — Order to Delivery, Invoice and Payment

The distributor arranges a Letter of Credit (LC) after order confirmation and before production/sourcing begins. Finance verifies and accepts the LC before Production starts sourcing. Production, quality assurance, export preparation, shipment and delivery then take place. After the Export Manager confirms distributor receipt and acceptance and marks the order completed in FreshPortal, Finance is notified, issues the invoice and monitors LC payment through receipt and reconciliation. Detailed process documentation is outstanding.

## 6. Systems and process boundaries

| System | Current role in the process | Boundary / design consideration |
|---|---|---|
| Excel | Marketing contact capture and other manual records | Existing spreadsheet-based capture and reporting should be assessed for migration/replacement. |
| Email | Marketing-to-Sales handover, TSM follow-up, questionnaire delivery and missing-information requests | Email is a current communication channel; future CRM email integration and activity capture require design. |
| Jotform | Online distributor questionnaire | Submission currently routes directly to the TSM. Integration and data amendment/audit approach are not yet defined. |
| FreshPortal ERP | Customer master and end-to-end operational/financial management | Remains the authoritative ERP; CRM should not duplicate ERP ownership of orders, finance, inventory or production. |
| WhatsApp | Used in existing business communications | Exact process usage and retention requirements require validation. |
| Proposed Salesforce | Future CRM option under evaluation | TO-BE only; not part of the current-state process. |

## 7. Cross-process control themes

- A distributor is an organisation; individuals are associated contacts. One distributor may have multiple contacts.
- Each prospective distributor is allocated to one TSM.
- The Sales Director controls distributor reassignment, lead escalation, closure and reactivation approval.
- Formal lead ownership and operational responsibility can differ during escalation.
- Current lead updates are narrative and not based on standardised statuses.
- The three-month closure period starts on the date MindDon first requests the required distributor information; calendar-day versus working-day calculation remains open.
- FreshPortal remains the authoritative ERP customer master.
- The TSM edits the original Jotform submission when adding missing information; Jotform retains original answers and a full amendment history.
- Commercial suitability uses a standardised Pass/Fail assessment, with all criteria required to pass; failed criteria can be reassessed with additional evidence and joint TSM/Sales Director approval.
- Commercial rejection requires a Sales Director recommendation and CEO final approval. Reconsideration of a previously rejected prospect follows a separate review involving the Sales Director, CEO and Finance Director, with CEO final authority.

## 8. Documentation status and limitations

P01 and P02 are draft process documents based on discovery. They require review by the relevant business stakeholders before being treated as validated AS-IS baselines. P03–P05 are high-level descriptions only and require detailed elicitation, process mapping and validation.

No future-state Salesforce process, automated workflow, integration or system control should be described as existing until implemented and evidenced.
