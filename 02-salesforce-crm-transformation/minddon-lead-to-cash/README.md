# MindDon — Salesforce Lead-to-Cash Transformation

**Project reference:** MINDDON-CRM-001  
**Case-study type:** Simulated portfolio project  
**Status:** Discovery and AS-IS analysis — draft  
**Last updated:** 11 December 2026

> **Portfolio disclosure:** MindDon is a fictional business created for this portfolio case study. The business context, processes and data are simulated. This work demonstrates a structured Business Analysis approach; it is not evidence of a commissioned Salesforce implementation or a live Salesforce deployment.

## Business context

MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter serving business-to-business distributors and intermediaries in the UK and European markets. It sources products from its own farms, qualified third-party growers and a monthly auction arrangement.

The simulated business currently relies on spreadsheets, email, WhatsApp and Jotform across marketing, lead management and sales qualification. FreshPortal is the existing ERP and remains the authoritative system for customer master data and operational/financial records. Salesforce Sales Cloud is being evaluated as the proposed CRM layer; no implementation or integration is assumed to have taken place.

## Project objective

Analyse and improve MindDon's end-to-end Lead-to-Cash business processes, from marketing and distributor acquisition through customer onboarding, opportunity management, order processing, fulfilment, invoicing and payment. Identify process inefficiencies, control gaps and information requirements, and develop a traceable foundation for a proposed Salesforce CRM solution integrated with the existing ERP.

## Current scope of published artefacts

| Artefact | Description | Status |
|---|---|---|
| AS-IS Process Catalogue | Overall process architecture and boundaries | Draft |
| P01 — Marketing to Lead | Marketing activity, contact screening, capture, handover and weekly reporting | Draft v0.3 |
| P02 — Lead to Qualified Distributor | Follow-up, escalation, Jotform questionnaire, commercial suitability and reconsideration | Draft v0.2 |
| Business Rules and Requirements | Candidate rules and requirements arising from P01 and P02 discovery | Draft v0.2 |
| Open Questions and Validation Log | Resolved discovery decisions and remaining validation items | Draft v0.2 |

## Process architecture

1. P01 — Marketing to Lead.
2. P02 — Lead to Qualified Distributor.
3. P03 — Qualified Distributor to Approved Customer.
4. P04 — Opportunity to Order.
5. P05 — Order to Delivery, Invoice and Payment.

P03–P05 are identified in the wider project architecture but are not documented in this publication set.

## Key system boundaries

- **Proposed Salesforce CRM:** marketing campaign attribution, lead/contact management, sales activities, distributor relationship visibility, opportunities and commercial pipeline reporting.
- **FreshPortal ERP:** authoritative customer master, orders, production, inventory, procurement, suppliers, invoicing, credit notes, payment monitoring and reconciliation.
- **Jotform:** current online distributor questionnaire. The completed response is sent directly to the responsible TSM.
- **Microsoft 365:** current business productivity environment, including email and collaboration.

The future Salesforce–FreshPortal and Salesforce–Jotform integration designs remain subject to technical, security, licensing and data-protection validation.

## Repository contents

- [AS-IS Process Catalogue](01-discovery/AS-IS-Process-Catalogue.md)
- [P01 — Marketing to Lead](02-as-is-processes/P01-Marketing-to-Lead.md)
- [P02 — Lead to Qualified Distributor](02-as-is-processes/P02-Lead-to-Qualified-Distributor.md)
- [Draft Business Rules and Requirements](03-registers/Business-Rules-and-Requirements.md)
- [Open Questions and Validation Log](03-registers/Open-Questions-and-Validation-Log.md)

## Analysis principles

- Distinguish confirmed current-state facts from assumptions, recommendations and future-state proposals.
- Do not represent proposed Salesforce capabilities as existing business practice.
- Preserve FreshPortal as the ERP system of record unless a formally approved architecture decision changes that boundary.
- Record organisation and individual contacts as related but distinct concepts.
- Preserve ownership, operational responsibility, approval authority and communication visibility as separate concepts.
- Treat all candidate requirements and business rules as drafts until validated by the relevant business owners.
- Do not publish real customer information, personal data, confidential records, credentials or commercially sensitive material.

## Project governance (simulated)

| Role | Named stakeholder |
|---|---|
| Executive Sponsor | Robert Bach, CEO |
| Project Manager | Elvis Yates, IT Director |
| Business Owner | Pete Sinclair |
| Project Business Analyst | Patrick Ogangah |

These names and roles are part of the fictional case-study scenario.

## Next analysis activities

1. Review and validate the P01 and P02 drafts with the relevant simulated business stakeholders.
2. Complete P03 — Qualified Distributor to Approved Customer, including KYC/KYB, compliance decisions and FreshPortal customer creation.
3. Complete the remaining AS-IS process maps and supporting requirements.
4. Build the AS-IS BPMN models and validate gateways, hand-offs, exceptions and ownership.
5. Develop the TO-BE process and trace requirements to user stories and acceptance criteria.
