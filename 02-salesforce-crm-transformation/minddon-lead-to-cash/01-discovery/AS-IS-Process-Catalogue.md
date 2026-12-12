# MindDon — AS-IS Process Catalogue

**Project reference:** MINDDON-CRM-001  
**Version:** 0.4  
**Status:** Draft — pending business validation  
**Date:** 12 December 2026

## 1. Purpose
This catalogue defines the high-level current-state Lead-to-Cash process architecture for the simulated MindDon case study. It identifies process boundaries, hand-offs, decision authorities and system boundaries. It does not describe an implemented Salesforce solution.

## 2. End-to-end process architecture

| ID | Process | Start | End | Status |
|---|---|---|---|---|
| P01 | Marketing to Lead | Marketing activity or prospect engagement | Screened prospect assigned to a TSM by Sales Director | Documented draft v0.4 |
| P02 | Lead to Qualified Distributor | TSM receives assigned prospect | Commercially suitable prospect ready for KYC/KYB, or closed | Documented draft v0.2 |
| P03 | Qualified Distributor to Approved Customer | Commercially suitable prospect enters due diligence | Required due-diligence/risk approvals complete, FreshPortal customer created, credit decision recorded and Sales notified | Documented draft v0.3 |
| P04 | Opportunity to Order | Approved distributor has a sales requirement | Finance creates FreshPortal order and TSM confirms to distributor | Documented draft v0.3 |
| P05 | Order to Delivery, Invoice and Payment | Confirmed order enters LC process | Delivery acceptance, invoice issuance and payment reconciliation tracked separately | Documented draft v0.2 |

## 3. High-level flow
```mermaid
flowchart TD
 A[Marketing and prospecting] --> B[P01 Marketing to Lead]
 B --> C[P02 Lead to Qualified Distributor]
 C --> D{Commercially suitable?}
 D -->|No| E[Rejected or non-response closure]
 D -->|Yes| F[P03 KYC/KYB and customer approval]
 F --> G{Required clearance and approval?}
 G -->|No| E
 G -->|Yes| H[FreshPortal customer record]
 H --> I[P04 Opportunity to Order]
 I --> J[FreshPortal order confirmed]
 J --> K[P05 Order to Delivery, Invoice and Payment]
 K --> L[Receipt and acceptance]
 K --> M[Invoice issued]
 K --> N[Payment reconciled]
```

## 4. Process summaries

### P01 — Marketing to Lead
Marketing generates prospects through trade fairs/exhibitions, referrals, existing relationships, digital channels, direct prospecting and agents/intermediaries. At exhibitions, Marketing screens whether the person is an appropriate distributor contact or decision-maker. Once confirmed, company and individual contact details are captured in Excel. Marketing sends a screened prospect list and follow-up plan to the Sales Director, who allocates each distributor prospect to one TSM and communicates the handover. Weekly lead monitoring and reporting begin in P02 after assignment.

### P02 — Lead to Qualified Distributor
The assigned TSM is expected to make initial contact within one week. The TSM sends the prospect a Jotform questionnaire; completed responses route to the TSM. Missing information is requested by email and entered into the original Jotform response, which retains amendment history. The TSM and Sales Director jointly assess commercial suitability using a standardised Pass/Fail form; all criteria must pass. Failed criteria may be reassessed after additional evidence. Commercial rejection requires a Sales Director recommendation and CEO approval. Reconsideration of previously rejected prospects follows a separate review. Non-response escalation progresses from TSM-led follow-up to Sales Director operational management; at three months from the first information request, the Sales Director consults the TSM and decides whether to close. Closed leads are retained; Sales Director approval is required for reactivation.

### P03 — Qualified Distributor to Approved Customer
Legal and Compliance jointly conduct KYC/KYB and sign the same due-diligence assessment. Legal, Compliance and Finance jointly determine risk classification: standard, medium or high. Standard/medium cases require Sales Director final approval. High-risk cases require CEO approval, advised by Legal and Compliance. Failed due diligence is jointly rejected by Legal and Compliance; the CEO is informed. CEO approval cannot override legal or sanctions prohibitions or replace mandatory clearance. Following required clearance, Legal instructs Finance to create the customer in FreshPortal. Finance checks for an existing customer. Finance creates the FreshPortal customer record and the Finance Director separately approves the credit limit and payment terms. The customer remains blocked from trading and order placement until the credit decision and terms are recorded. FreshPortal generates the customer ID.

### P04 — Opportunity to Order
The Sales Director determines quotation pricing and quotation-specific commercial payment terms. The TSM prepares each quotation and the Sales Director approves every quotation regardless of value. The distributor accepts by issuing a PO. The TSM checks the PO against the approved quotation. Discrepancies require correction and may require a revised quotation subject to the applicable approval process. The TSM prepares an Excel order sheet. Finance checks the order sheet, approved quotation and PO before creating the order in FreshPortal. Finance emails the ERP order reference to the TSM, who confirms the order to the distributor. If quotation-specific payment terms conflict with Finance Director-approved customer credit/payment terms, the quote/order is held until the Sales Director and Finance Director resolve the discrepancy. No informal override is permitted.

### P05 — Order to Delivery, Invoice and Payment
After order confirmation, the distributor arranges an LC before production/sourcing begins. Finance reviews and accepts the LC before Production starts sourcing. Production plans supply from own farms, approved third-party growers and monthly auction vendors. Quality checks include Production inspection, formal QA inspection and relevant external/buyer checks. Failed batches are rejected/replaced; replacement batches must pass required inspection and release controls. Export documentation and dispatch are coordinated by the Export Manager. Freight and customs responsibilities depend on the agreed Incoterm and named place. The Export Manager confirms distributor receipt and acceptance and marks the order completed in FreshPortal. Finance is notified, issues the invoice and monitors LC settlement. Payment is complete only when Finance confirms actual receipt and reconciliation.

## 5. Cross-process distinctions
- Commercial suitability (P02) is not KYC/KYB clearance (P03).
- Due-diligence clearance, risk classification/approval and credit approval are distinct decisions (P03).
- Finance Director approval of customer credit terms is distinct from Sales Director authority over quotation-specific commercial terms (P03/P04).
- Every quotation requires Sales Director approval (P04).
- LC Accepted is not Sourcing Authorised (P05).
- Quality Released, Order Completed, Invoice Issued and Payment Reconciled are distinct events (P05).
- Order Completed means operational delivery acceptance; it does not mean paid.
- FreshPortal remains authoritative ERP. Salesforce is proposed and is not part of the current-state process.

## 6. Current systems and boundaries
| System | Current role |
|---|---|
| Excel | Marketing capture, quotation/order sheet and management reporting |
| Email | Prospect handover, follow-up, approvals/communications and invoice delivery |
| Jotform | Distributor questionnaire and amendment history |
| SharePoint | KYC/KYB supporting document storage |
| FreshPortal ERP | Customer master, order, operational and financial records |
| WhatsApp | Business communication; detailed usage and retention require validation |
| Salesforce Sales Cloud | Proposed future CRM only; not implemented |

## 7. Documentation status
P01–P05 have detailed draft process documents. They remain unvalidated drafts. Candidate rules, requirements and open questions must be reviewed with the relevant simulated process owners before the AS-IS baseline is approved.
