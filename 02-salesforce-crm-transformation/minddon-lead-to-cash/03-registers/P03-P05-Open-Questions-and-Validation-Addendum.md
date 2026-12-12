# MindDon — P03–P05 Open Questions and Validation Addendum

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Open — pending stakeholder validation  
**Date:** 11 December 2026

This addendum supplements the existing P01/P02 validation log. Questions are intentionally retained rather than answered through assumptions.

## 1. P03 — Qualified Distributor to Approved Customer

| ID | Open question | Why it matters | Suggested owner |
|---|---|---|---|
| P03-OQ-001 | What evidence, status control and operational steps are required to keep a newly created FreshPortal customer blocked from trading until Finance Director credit approval and terms are recorded? | Prevents customer creation from being mistaken for trading authority. | Finance Director |
| P03-OQ-002 | What objective criteria and thresholds define standard, medium and high risk? | Makes risk classification consistent. | Legal / Compliance |
| P03-OQ-003 | Who owns Further Verification Required cases and what are the target timeframes? | Defines case ownership and service expectations. | Legal / Compliance |
| P03-OQ-004 | What evidence and rationale must be retained when the Sales Director rejects a Standard/Medium-risk application? | Supports auditability of the terminal decision. | Sales Director |
| P03-OQ-005 | What evidence and rationale must be retained for each approval? | Supports auditability. | Legal / Compliance |
| P03-OQ-006 | What are SharePoint retention periods and access permissions for KYC/KYB documents? | Supports privacy, security and records management. | Legal / DPO / IT |
| P03-OQ-007 | How does Finance handle a potential duplicate or conflicting FreshPortal record? | Prevents duplicate customer masters. | Finance |
| P03-OQ-008 | Which customer master fields are mandatory and how are they validated? | Supports data quality. | Finance |
| P03-OQ-009 | What evidence of completed clearance must Legal hold before instructing Finance? | Defines hand-off control evidence. | Legal |
| P03-OQ-010 | Which legal, AML/KYC/KYB and import-related frameworks apply to MindDon and each target market? | Avoids incorrect regulatory assumptions. | Legal / Compliance |

## 2. P04 — Opportunity to Order

| ID | Open question | Why it matters | Suggested owner |
|---|---|---|---|
| P04-OQ-001 | What detailed workflow, evidence and status control are required to record a quote/order hold and the joint resolution of conflicting quotation and approved credit terms? | Prevents conflicting terms. | Sales Director / Finance Director |
| P04-OQ-002 | Does every revised quotation require fresh Sales Director approval, including administrative corrections? | Defines approval/version control. | Sales Director |
| P04-OQ-003 | How are opportunities and early requirements tracked before quotation? | Establishes pipeline baseline. | Sales Director |
| P04-OQ-004 | What is the current quotation template and which fields are mandatory? | Supports process/data analysis. | Sales Director |
| P04-OQ-005 | How are quotation versions and approval evidence retained? | Establishes traceability. | Sales Director |
| P04-OQ-006 | Are there exceptional discount or margin approval rules beyond Sales Director approval of every quotation? | Clarifies pricing governance. | Sales Director |
| P04-OQ-007 | What fields are mandatory in the Excel order sheet? | Supports Finance validation. | Finance |
| P04-OQ-008 | What is the return/rework process when Finance identifies a mismatch in the order sheet, quotation or PO? | Defines exception ownership. | Finance |
| P04-OQ-009 | At what point and by whom is the expected shipment/delivery date confirmed? | Avoids unverified dates. | Production / Sales |
| P04-OQ-010 | How are changes handled after PO acceptance or ERP order creation? | Defines order change control. | Sales Director / Finance |

## 3. P05 — Order to Delivery, Invoice and Payment

| ID | Open question | Why it matters | Suggested owner |
|---|---|---|---|
| P05-OQ-001 | What bank, documentary and commercial conditions constitute formal LC acceptance? | Defines the sourcing gate. | Finance |
| P05-OQ-002 | What evidence constitutes distributor receipt and acceptance? | Defines operational completion. | Export Manager |
| P05-OQ-003 | What are overdue LC settlement timelines and escalation stages? | Establishes collection practice. | Finance Director |
| P05-OQ-004 | Are credit notes subject to additional Finance Director approval thresholds or controls? | Clarifies financial authorisation. | Finance Director |
| P05-OQ-005 | What are current FreshPortal LC/order status names and transitions? | Distinguishes analytical events from ERP configuration. | Finance / IT |
| P05-OQ-006 | What evidence authorises Production to start sourcing after LC acceptance? | Defines hand-off evidence. | Production Manager |
| P05-OQ-007 | How are quantities allocated across own farms, growers and auction vendors, and how is batch traceability maintained? | Supports operational traceability. | Production Manager |
| P05-OQ-008 | What is the required sequence of Production, QA and external/buyer inspections? | Clarifies quality release. | QA Manager |
| P05-OQ-009 | Which inspections are mandatory for each product, market and buyer? | Prevents inconsistent release criteria. | QA Manager / Export Manager |
| P05-OQ-010 | Which Incoterm and named place are recorded, and who confirms the responsibility split? | Establishes freight/customs responsibilities. | Sales Director / Export Manager |
| P05-OQ-011 | Which export documents are mandatory for each shipment and destination? | Supports dispatch readiness. | Export Manager |
| P05-OQ-012 | What confirms actual receipt of funds and what reconciliation evidence is retained? | Defines Payment Reconciled. | Finance |
| P05-OQ-013 | What evidence is required before Finance Director restricts new orders, and how is the decision recorded/communicated? | Supports controlled credit restriction. | Finance Director |
| P05-OQ-014 | What are claim submission windows and evidence requirements? | Defines credit-note initiation. | QA Manager / Sales Director |
| P05-OQ-015 | Which FreshPortal notifications/status updates are automatic and which are manual? | Establishes system/process boundary. | Finance / IT |

## 4. Confirmed business decisions — 12 December 2026

The following decisions were confirmed during portfolio stakeholder review and are reflected in the P01, P03 and P04 working designs:

| Process | Decision | Design consequence |
|---|---|---|
| P01 | P01 ends when the Sales Director assigns the distributor to a TSM and communicates the handover. Weekly monitoring and follow-up sit in P02. | Remove weekly monitoring from the P01 boundary and process flow; retain it in P02. |
| P01 | If an individual contact cannot be verified, retain the prospective distributor company record but remove the unverified individual's contact details. | Do not hand over an unverified individual as a verified contact; a later verified contact can be linked to the retained company. |
| P03 | Customer creation and credit approval are separate milestones; the customer remains blocked from trading until the Finance Director's credit decision and terms are recorded. | Track customer ID and credit decision separately; prevent P04 readiness until both are confirmed. |
| P03 | Sales Director non-approval of a Standard/Medium-risk application results in rejection and closure. | Record rejection reason, approver, date and evidence; retain the closed application. |
| P04 | A conflict between quotation-specific payment terms and approved credit terms places the quote/order on hold pending Sales Director and Finance Director resolution. | No informal override of approved credit terms; preserve the two authorities. |

## 5. Validation discipline
For each question, record the answer, evidence/source, decision-maker, date and affected process/rule/requirement. Update the process document and master registers only when the answer is sufficiently evidenced and accepted. Do not convert a proposed future control into an AS-IS fact.
