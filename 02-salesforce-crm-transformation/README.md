<div align="center">

# Salesforce CRM & Business Process Transformation

### Business Analysis · Requirements · Process Design · CRM

![Focus](https://img.shields.io/badge/FOCUS-SALESFORCE%20CRM-239B72?style=for-the-badge)
![Approach](https://img.shields.io/badge/APPROACH-EVIDENCE%20LED-239B72?style=for-the-badge)
![Case study](https://img.shields.io/badge/MINDDON-SIMULATED%20CASE%20STUDY-239B72?style=for-the-badge)

**Connecting business processes, customer information and CRM-enabled ways of working.**

[**Explore the MindDon case study ↓**](minddon-lead-to-cash/README.md) · [**Back to portfolio**](../README.md)

</div>

## Featured project preview — MindDon Lead-to-Cash

<sub><strong>CASE STUDY TYPE:</strong> Simulated portfolio project · <strong>STATUS:</strong> AS-IS analysis and selected TO-BE design</sub>

A simulated end-to-end Salesforce CRM transformation case study for a fictional Kenyan flower and horticultural exporter. The work analyses the commercial journey from marketing and distributor acquisition through qualification, customer onboarding, opportunity management, order processing, fulfilment, invoicing and payment.

> **Important distinction:** MindDon is a fictional business created for this portfolio. The business context, processes and data are simulated. This work demonstrates a structured Business Analysis approach; it is not evidence of a commissioned Salesforce implementation or a live Salesforce deployment.

### Transformation scope preview

```mermaid
flowchart LR
    A[Marketing to Lead] --> B[Lead to Qualified Distributor]
    B --> C[Qualified Distributor to Approved Customer]
    C --> D[Opportunity to Order]
    D --> E[Order to Delivery]
    E --> F[Invoice and Payment]
    S[(FreshPortal ERP<br/>system of record)] -. customer, order, stock and finance data .- C
    S -. order and fulfilment .- D
    S -. invoice and payment .- F
```

| Project snapshot | Detail |
|---|---|
| **Business context** | Fictional Kenyan flower and horticultural products exporter |
| **Business objective** | Analyse and improve end-to-end Lead-to-Cash processes |
| **Proposed CRM** | Salesforce Sales Cloud |
| **ERP boundary** | FreshPortal remains the authoritative ERP/system of record |
| **Current-state inputs** | Spreadsheets, email, WhatsApp, Jotform and FreshPortal |
| **Published evidence** | Process catalogue, AS-IS/TO-BE designs, BPMN, requirements, user stories and UAT scenarios |

[**Open the full MindDon case study and artefact library →**](minddon-lead-to-cash/README.md)

**Quick navigation:** [MindDon preview](#featured-project-preview-minddon-lead-to-cash) · [Selected artefacts](#selected-artefacts) · [Process analysis and modelling](#process-analysis-and-modelling--minddon) · [Portfolio overview](#portfolio-overview) · [Broader Salesforce work](#broader-salesforce-ba-work) · [Contact](#contact)

### Selected artefacts

| Work area | Preview / evidence |
|---|---|
| Discovery | [AS-IS Process Catalogue](minddon-lead-to-cash/01-discovery/AS-IS-Process-Catalogue.md) |
| Current state | [P01 — Marketing to Lead](minddon-lead-to-cash/02-as-is-processes/P01-Marketing-to-Lead.md) |
| Current state | [P02 — Lead to Qualified Distributor](minddon-lead-to-cash/02-as-is-processes/P02-Lead-to-Qualified-Distributor.md) |
| Future state | [P02 — TO-BE BPMN process map](minddon-lead-to-cash/04-to-be-design/P02-Lead-to-Qualified-Distributor-TO-BE.drawio) |
| Requirements | [P02 — Requirements, User Stories and UAT](minddon-lead-to-cash/04-to-be-design/P02-Requirements-User-Stories-and-UAT.md) |
| Onboarding design | [P03 — TO-BE BPMN process map](minddon-lead-to-cash/04-to-be-design/P03-Qualified-Distributor-to-Approved-Customer-TO-BE.drawio) |
| Requirements | [Business Rules and Requirements Register](minddon-lead-to-cash/03-registers/Business-Rules-and-Requirements.md) |
| Validation | [Open Questions and Validation Log](minddon-lead-to-cash/03-registers/Open-Questions-and-Validation-Log.md) |

---

## Process analysis and modelling — MindDon

Process analysis and BPMN modelling are integral workstreams within the MindDon Lead-to-Cash transformation, not a separate portfolio project. The MindDon case study brings together discovery, current-state analysis, process architecture, future-state design and requirements validation.

### Methods and techniques
- AS-IS process discovery and documentation.
- TO-BE process design and gap analysis.
- BPMN 2.0 modelling, including events, tasks, gateways, lanes and hand-offs.
- UML use-case modelling to clarify actor and system interactions.
- Business rules, requirements, assumptions and open-question registers.
- Process validation and traceability to requirements and UAT scenarios.

### MindDon process evidence
| Work area | Evidence |
|---|---|
| Discovery | [AS-IS Process Catalogue](minddon-lead-to-cash/01-discovery/AS-IS-Process-Catalogue.md) |
| Current state | [P01 — Marketing to Lead](minddon-lead-to-cash/02-as-is-processes/P01-Marketing-to-Lead.md) · [P02 — Lead to Qualified Distributor](minddon-lead-to-cash/02-as-is-processes/P02-Lead-to-Qualified-Distributor.md) |
| Future state | [P02 — TO-BE BPMN process map](minddon-lead-to-cash/04-to-be-design/P02-Lead-to-Qualified-Distributor-TO-BE.drawio) · [P03 — TO-BE BPMN process map](minddon-lead-to-cash/04-to-be-design/P03-Qualified-Distributor-to-Approved-Customer-TO-BE.drawio) |
| Requirements and validation | [P02 — Requirements, User Stories and UAT](minddon-lead-to-cash/04-to-be-design/P02-Requirements-User-Stories-and-UAT.md) · [Business Rules and Requirements Register](minddon-lead-to-cash/03-registers/Business-Rules-and-Requirements.md) · [Open Questions and Validation Log](minddon-lead-to-cash/03-registers/Open-Questions-and-Validation-Log.md) |

The ActiveCampaign BPMN artefacts remain within the separate ActiveCampaign CRM implementation case study, where they belong to that project's evidence.

[**Open the complete MindDon Lead-to-Cash case study →**](minddon-lead-to-cash/README.md)

## Portfolio overview

This section brings together selected Salesforce Business Analysis case studies and artefacts that are approved for public sharing, alongside a clearly labelled simulated end-to-end transformation project.

The work demonstrates:
- Business context, scope and objectives.
- Stakeholder analysis and elicitation approach.
- AS-IS / TO-BE process models.
- Business and functional requirements.
- User stories and acceptance criteria.
- Data, integration and workflow considerations.
- UAT approach, outcomes and lessons learned.

Only genuine project experience and evidence-backed outcomes will be presented. Client-sensitive information will be anonymised or excluded.

## Broader Salesforce BA work

The portfolio may also include approved examples of:
- Stakeholder workshops and requirements elicitation.
- Salesforce Sales Cloud process analysis.
- KYC/KYB customer onboarding process mapping.
- Functional requirements, user stories and acceptance criteria.
- Wireframes, traceability and UAT support.

Any client-related material will be included only where it is approved for public sharing and appropriately anonymised.

## Contact

- **Email:** [patrick_ogangah@outlook.com](mailto:patrick_ogangah@outlook.com)
- **LinkedIn:** [linkedin.com/in/patrick-ogangah](https://www.linkedin.com/in/patrick-ogangah/)
- **GitHub:** [github.com/PatoNaft](https://github.com/PatoNaft)

---

[← Back to portfolio](../README.md) · [View ActiveCampaign CRM case study →](../01-activecampaign-crm-implementation/README.md)
