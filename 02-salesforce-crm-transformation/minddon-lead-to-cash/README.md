# MindDon — Salesforce Lead-to-Cash Transformation

**Project reference:** MINDDON-CRM-001  
**Case-study type:** Simulated portfolio project  
**Status:** Portfolio BA design package complete — working baselines documented; implementation validation outstanding  
**Last updated:** 12 December 2026

> **Portfolio disclosure:** MindDon is a fictional business created for this portfolio case study. The business context, processes and data are simulated. This work demonstrates a structured Business Analysis approach; it is not evidence of a commissioned Salesforce implementation or a live Salesforce deployment.

**Quick navigation:** [Business context](#business-context) · [Project objective](#project-objective) · [Artefacts](#published-artefact-set) · [Process architecture](#process-architecture) · [System boundaries](#system-boundaries) · [Analysis principles](#analysis-principles)

## Business context
MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter serving B2B distributors and intermediaries in the UK and Europe. It sources from its own farms, qualified third-party growers and a monthly auction arrangement.

Current processes use spreadsheets, email, WhatsApp, Jotform and FreshPortal ERP. FreshPortal remains the authoritative system for customer master, orders, production, inventory, procurement and finance. Salesforce Sales Cloud is the proposed CRM layer; no implementation or integration is assumed to have taken place.

## Project objective
Analyse and improve MindDon's end-to-end Lead-to-Cash business processes, from marketing and distributor acquisition through customer onboarding, opportunity management, order processing, fulfilment, invoicing and payment. Identify process inefficiencies, control gaps and information requirements, and develop a traceable foundation for a proposed Salesforce CRM solution integrated with the existing ERP.

## Published artefact set

| Artefact | Description | Status |
|---|---|---|
| AS-IS Process Catalogue | Process architecture, boundaries and hand-offs | Draft |
| P01 — Marketing to Lead | Marketing, screening, capture and TSM handover | AS-IS draft v0.4; boundary updated, pending business validation |
| P02 — Lead to Qualified Distributor | Follow-up, questionnaire, suitability and reconsideration | AS-IS draft |
| P02 TO-BE Process Design | Proposed Salesforce-supported qualification process, data model, automation and controls | Approved working baseline; subject to future review |
| P02 TO-BE BPMN | Editable Draw.io process map | Approved working baseline; subject to future review |
| P02 Requirements, User Stories and UAT | Functional/non-functional requirements, user stories, acceptance criteria and 22 UAT scenarios | Approved working baseline; subject to future review |
| P03 TO-BE Process Design | Proposed onboarding workflow, status model, data model, controls and system boundaries | Updated for confirmed decisions; remaining validation required |
| P03 TO-BE BPMN | Editable Draw.io process map | Proposed working design; validation required |
| P03 Requirements, User Stories and UAT | Functional/non-functional requirements, user stories, acceptance criteria and 29 UAT scenarios | Proposed working design; validation required |
| P04 TO-BE Process Design | Opportunity, quotation, PO validation, Finance checks and ERP order handoff | Approved working baseline; subject to future review |
| P04 TO-BE BPMN | Editable Draw.io process map | Approved working baseline; subject to future review |
| P04 Requirements, User Stories and UAT | Functional/non-functional requirements, user stories, acceptance criteria and 28 UAT scenarios | Approved working baseline; subject to future review |
| P03 — Qualified Distributor to Approved Customer | KYC/KYB, risk classification, approvals and ERP customer creation | Draft |
| P04 — Opportunity to Order | Pricing, quotation, PO validation and ERP order creation | Draft |
| P05 — Order to Delivery, Invoice and Payment | LC, sourcing, QA, export, delivery, invoicing and settlement | Draft |
| P05 TO-BE Process Design | LC acceptance, sourcing, production, quality release, export, delivery, invoicing, payment and claims | Proposed working design; validation required |
| P05 TO-BE BPMN | Editable Draw.io process map | Proposed working design; validation required |
| P05 Requirements, User Stories and UAT | Functional/non-functional requirements, 10 user stories and 37 planned UAT scenarios | Proposed working design; validation required |

| Business Rules and Requirements | P01/P02 master register plus P03–P05 addendum | Draft |
| Open Questions and Validation Log | P01/P02 master log plus P03–P05 addendum | Draft |

## Process architecture
1. P01 — Marketing to Lead.
2. P02 — Lead to Qualified Distributor.
3. P03 — Qualified Distributor to Approved Customer.
4. P04 — Opportunity to Order.
5. P05 — Order to Delivery, Invoice and Payment.

## System boundaries
- **Proposed Salesforce CRM:** future management of campaigns, leads, contacts, accounts, sales activities, qualification workflow, opportunities and pipeline reporting. It may display selected ERP references, milestone summaries and follow-up tasks, but it does not become the master for ERP transactions.
- **FreshPortal ERP:** authoritative system of record for customer master, credit limits and payment terms, orders, production, inventory, procurement, suppliers, invoicing, credit notes, payment monitoring and reconciliation. Salesforce stores the FreshPortal customer/order identifiers and only the agreed status/summary data needed for CRM visibility.
- **Jotform:** current distributor questionnaire.
- **Microsoft 365:** current email and collaboration environment.
- **SharePoint:** current location for KYC/KYB supporting documents.

Future Salesforce integrations, workflow automation, migration and data storage decisions remain subject to technical, security, licensing and data-protection validation.

## Repository contents
- [AS-IS Process Catalogue](01-discovery/AS-IS-Process-Catalogue.md)
- [P01 — Marketing to Lead](02-as-is-processes/P01-Marketing-to-Lead.md)
- [P02 — Lead to Qualified Distributor (AS-IS)](02-as-is-processes/P02-Lead-to-Qualified-Distributor.md)
- [P02 — Lead to Qualified Distributor (TO-BE Design)](04-to-be-design/P02-Lead-to-Qualified-Distributor-TO-BE.md)
- [P02 — Lead to Qualified Distributor (TO-BE BPMN — Draw.io)](04-to-be-design/P02-Lead-to-Qualified-Distributor-TO-BE.drawio)
- [P02 — Requirements, User Stories and UAT Traceability](04-to-be-design/P02-Requirements-User-Stories-and-UAT.md)
- [P03 — Qualified Distributor to Approved Customer (TO-BE Design)](04-to-be-design/P03-Qualified-Distributor-to-Approved-Customer-TO-BE.md)
- [P03 — Qualified Distributor to Approved Customer (TO-BE BPMN — Draw.io)](04-to-be-design/P03-Qualified-Distributor-to-Approved-Customer-TO-BE.drawio)
- [P03 — Requirements, User Stories and UAT Traceability](04-to-be-design/P03-Requirements-User-Stories-and-UAT.md)
- [P04 — Opportunity to Order (TO-BE Design)](04-to-be-design/P04-Opportunity-to-Order-TO-BE.md)
- [P04 — Opportunity to Order (TO-BE BPMN — Draw.io)](04-to-be-design/P04-Opportunity-to-Order-TO-BE.drawio)
- [P04 — Requirements, User Stories and UAT Traceability](04-to-be-design/P04-Requirements-User-Stories-and-UAT.md)
- [P05 — Order to Delivery, Invoice and Payment (TO-BE Design)](04-to-be-design/P05-Order-to-Delivery-Invoice-and-Payment-TO-BE.md)
- [P05 — Order to Delivery, Invoice and Payment (TO-BE BPMN — Draw.io)](04-to-be-design/P05-Order-to-Delivery-Invoice-and-Payment-TO-BE.drawio)
- [P05 — Requirements, User Stories and UAT Traceability](04-to-be-design/P05-Requirements-User-Stories-and-UAT.md)
- [P03 — Qualified Distributor to Approved Customer](02-as-is-processes/P03-Qualified-Distributor-to-Approved-Customer.md)
- [P04 — Opportunity to Order](02-as-is-processes/P04-Opportunity-to-Order.md)
- [P05 — Order to Delivery, Invoice and Payment](02-as-is-processes/P05-Order-to-Delivery-Invoice-and-Payment.md)
- [Business Rules and Requirements Register](03-registers/Business-Rules-and-Requirements.md)
- [P03–P05 Business Rules and Requirements Addendum](03-registers/P03-P05-Business-Rules-and-Requirements-Addendum.md)
- [Open Questions and Validation Log](03-registers/Open-Questions-and-Validation-Log.md)
- [P03–P05 Open Questions Addendum](03-registers/P03-P05-Open-Questions-and-Validation-Addendum.md)

## Project closure and limitations

**Portfolio phase status:** Complete — the P01–P05 AS-IS process set, selected TO-BE designs, BPMN maps, requirements, user stories, acceptance criteria, planned UAT scenarios, business-rule register and validation logs have been assembled and quality-checked as a simulated Business Analysis portfolio package.

**Closure boundary:** This closes the portfolio's analysis and design documentation phase. It does not represent formal approval by a real client, a completed Salesforce implementation, a live FreshPortal integration, executed UAT or production deployment.

**Outstanding implementation-entry actions:**
- Obtain business-owner and process-owner validation of the AS-IS baselines and proposed TO-BE controls.
- Resolve remaining P01–P05 open questions and approve the detailed requirements baseline.
- Confirm Salesforce edition, licences, object/automation capabilities, security and data-protection controls.
- Confirm FreshPortal API/event capability, integration design, test approach and error/reconciliation controls.
- Confirm records retention, evidence access, jurisdiction-specific compliance requirements and operational ownership.
- Build the solution, migrate/cleanse data, execute planned UAT, resolve defects and obtain formal acceptance before go-live.

The open-questions registers remain active as implementation-entry dependencies. Their presence does not prevent closure of this simulated portfolio documentation phase.

## Analysis principles
- Distinguish confirmed current-state facts from assumptions and TO-BE recommendations.
- Do not represent proposed Salesforce capabilities as existing business practice.
- Preserve FreshPortal as the ERP system of record.
- Separate commercial suitability, legal/compliance clearance, risk approval, customer credit approval and quotation approval.
- Separate operational order completion from invoice issuance and payment reconciliation.
- Treat the TO-BE design as a working baseline subject to future review and technical validation.
- Do not publish real customer information, personal data, confidential records or credentials.


## Contact

- **Email:** [patrick_ogangah@outlook.com](mailto:patrick_ogangah@outlook.com)
- **LinkedIn:** [linkedin.com/in/patrick-ogangah](https://www.linkedin.com/in/patrick-ogangah/)
- **GitHub:** [github.com/PatoNaft](https://github.com/PatoNaft)

---

[← Back to Salesforce portfolio](../README.md) · [Back to main portfolio](../../README.md)
