# MindDon — Salesforce Lead-to-Cash Transformation

**Project reference:** MINDDON-CRM-001  
**Case-study type:** Simulated portfolio project  
**Status:** AS-IS analysis — draft, pending business validation  
**Last updated:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business created for this portfolio case study. The business context, processes and data are simulated. This work demonstrates a structured Business Analysis approach; it is not evidence of a commissioned Salesforce implementation or a live Salesforce deployment.

## Business context
MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter serving B2B distributors and intermediaries in the UK and Europe. It sources from its own farms, qualified third-party growers and a monthly auction arrangement.

Current processes use spreadsheets, email, WhatsApp, Jotform and FreshPortal ERP. FreshPortal remains the authoritative system for customer master, orders, production, inventory, procurement and finance. Salesforce Sales Cloud is being evaluated as the proposed CRM layer; no implementation or integration is assumed to have taken place.

## Project objective
Analyse and improve MindDon's end-to-end Lead-to-Cash business processes, from marketing and distributor acquisition through customer onboarding, opportunity management, order processing, fulfilment, invoicing and payment. Identify process inefficiencies, control gaps and information requirements, and develop a traceable foundation for a proposed Salesforce CRM solution integrated with the existing ERP.

## Published artefact set
| Artefact | Description | Status |
|---|---|---|
| AS-IS Process Catalogue | Process architecture, boundaries and hand-offs | Draft v0.3 |
| P01 — Marketing to Lead | Marketing, screening, capture, handover and lead monitoring | Draft v0.3 |
| P02 — Lead to Qualified Distributor | Follow-up, questionnaire, suitability and reconsideration | Draft v0.2 |
| P03 — Qualified Distributor to Approved Customer | KYC/KYB, risk classification, approvals and ERP customer creation | Draft v0.2 |
| P04 — Opportunity to Order | Pricing, quotation, PO validation and ERP order creation | Draft v0.2 |
| P05 — Order to Delivery, Invoice and Payment | LC, sourcing, QA, export, delivery, invoicing and settlement | Draft v0.2 |
| Business Rules and Requirements | P01/P02 master register plus P03–P05 addendum | Draft |
| Open Questions and Validation Log | P01/P02 master log plus P03–P05 addendum | Draft |

## Process architecture
1. P01 — Marketing to Lead.
2. P02 — Lead to Qualified Distributor.
3. P03 — Qualified Distributor to Approved Customer.
4. P04 — Opportunity to Order.
5. P05 — Order to Delivery, Invoice and Payment.

## System boundaries
- **Proposed Salesforce CRM:** potential future management of campaigns, leads, contacts, accounts, sales activities, opportunities and pipeline reporting.
- **FreshPortal ERP:** authoritative customer master, orders, production, inventory, procurement, suppliers, invoicing, credit notes, payment monitoring and reconciliation.
- **Jotform:** current distributor questionnaire.
- **Microsoft 365:** current email and collaboration environment.
- **SharePoint:** current location for KYC/KYB supporting documents.

Future Salesforce integrations, workflow automation, migration and data storage decisions remain subject to technical, security, licensing and data-protection validation.

## Repository contents
- [AS-IS Process Catalogue](01-discovery/AS-IS-Process-Catalogue.md)
- [P01 — Marketing to Lead](02-as-is-processes/P01-Marketing-to-Lead.md)
- [P02 — Lead to Qualified Distributor](02-as-is-processes/P02-Lead-to-Qualified-Distributor.md)
- [P03 — Qualified Distributor to Approved Customer](02-as-is-processes/P03-Qualified-Distributor-to-Approved-Customer.md)
- [P04 — Opportunity to Order](02-as-is-processes/P04-Opportunity-to-Order.md)
- [P05 — Order to Delivery, Invoice and Payment](02-as-is-processes/P05-Order-to-Delivery-Invoice-and-Payment.md)
- [Business Rules and Requirements Register](03-registers/Business-Rules-and-Requirements.md)
- [P03–P05 Business Rules and Requirements Addendum](03-registers/P03-P05-Business-Rules-and-Requirements-Addendum.md)
- [Open Questions and Validation Log](03-registers/Open-Questions-and-Validation-Log.md)
- [P03–P05 Open Questions Addendum](03-registers/P03-P05-Open-Questions-and-Validation-Addendum.md)

## Analysis principles
- Distinguish confirmed current-state facts from assumptions, candidate rules and TO-BE recommendations.
- Do not represent proposed Salesforce capabilities as existing business practice.
- Preserve FreshPortal as the ERP system of record.
- Separate commercial suitability, legal/compliance clearance, risk approval, customer credit approval and quotation approval.
- Separate operational order completion from invoice issuance and payment reconciliation.
- Treat candidate rules and requirements as drafts until validated by business owners.
- Do not publish real customer information, personal data, confidential records or credentials.
