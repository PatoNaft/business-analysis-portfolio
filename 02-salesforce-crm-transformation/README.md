<div align="center">

# PROJECT 02 — SALESFORCE CRM TRANSFORMATION

### Client: MindDon | Lead-to-Cash Business Process Analysis & CRM Solution Design

![Project](https://img.shields.io/badge/PROJECT-02%20%7C%20SALESFORCE-16865F?style=for-the-badge)
![Platform](https://img.shields.io/badge/PROPOSED%20CRM-SALESFORCE%20SALES%20CLOUD-16865F?style=for-the-badge)
![Case study](https://img.shields.io/badge/CASE%20STUDY-SIMULATED-64736D?style=for-the-badge)

**From fragmented spreadsheets, email and manual hand-offs to a structured, traceable Lead-to-Cash process supported by a proposed Salesforce CRM solution.**

[**START HERE — Project brief & evidence ↓**](#project-at-a-glance) · [**Open all MindDon artefacts**](minddon-lead-to-cash/README.md) · [**Back to portfolio**](../README.md)

</div>

> **Case-study disclosure:** MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter created for this portfolio. The business context, processes and data are simulated. This is a Business Analysis and solution-design case study—not a commissioned Salesforce implementation or a live deployment. Proposed Salesforce capabilities and integrations remain subject to validation.

---

## Project at a glance

MindDon manages distributor acquisition and sales activities through a combination of **Excel spreadsheets, email, WhatsApp, Jotform and FreshPortal ERP**. This creates fragmented prospect information, manual follow-ups, duplicated hand-offs and limited end-to-end visibility across the commercial journey.

The project examines how Salesforce Sales Cloud could provide a structured CRM layer for marketing leads, distributor qualification, customer onboarding and opportunity management—while **FreshPortal remains the system of record** for customer master data, orders, inventory, production and finance.

| Project dimension | Summary |
|---|---|
| **Business** | MindDon — fictional Kenyan flower and horticultural exporter |
| **Business challenge** | Legacy Excel-based lead capture and fragmented manual processes across email, WhatsApp and Jotform |
| **Transformation objective** | Analyse and redesign the Lead-to-Cash journey and define requirements for a proposed Salesforce CRM solution |
| **Proposed CRM** | Salesforce Sales Cloud |
| **Existing ERP** | FreshPortal — retained as system of record |
| **My role** | Project Business Analyst — process analysis, requirements, solution design and validation planning |
| **Current status** | AS-IS analysis and selected TO-BE designs; working baselines subject to review and validation |

## What I worked on

The Business Analysis work is organised around the following activities:

1. **Business context and discovery** — understand the operating model, stakeholders, existing tools, process boundaries and business objectives.
2. **AS-IS process analysis** — document how leads are generated, captured in Excel, handed over by email, assigned to sales and qualified through manual follow-up and Jotform.
3. **Process architecture and BPMN** — define process stages, roles, decisions, hand-offs, exceptions and system boundaries.
4. **TO-BE solution design** — design proposed Salesforce-supported workflows, lifecycle statuses, data structures, approvals and controls.
5. **Requirements engineering** — develop business and functional requirements, business rules, user stories and acceptance criteria.
6. **UAT planning and traceability** — define test scenarios and connect requirements to validation evidence.
7. **Open questions and governance** — identify assumptions, decisions, dependencies and items requiring business, technical, security or legal validation.

## The transformation story

### Current state — fragmented and manual

The current-state analysis identifies Excel as the capture point for confirmed company and contact details, email for marketing-to-sales handover and TSM assignment, Jotform for distributor questionnaires, and manual reporting for lead monitoring.

```mermaid
flowchart LR
 A[Marketing activity / exhibition] --> B[Screen potential contacts]
 B --> C[Capture company & contact in Excel]
 C --> D[Prepare prospect list and follow-up plan]
 D --> E[Email handover to Sales Director]
 E --> F[Sales Director assigns one TSM by email]
 F --> G[TSM contacts prospect]
 G --> H[Send Jotform questionnaire]
 H --> I[Manual completeness review and follow-up]
 I --> J[Sales Director & TSM assess suitability]
 J --> K[Weekly lead updates and monitoring]
```

**Key issue:** prospect information and activity are spread across files, inboxes and separate tools. Lead ownership, follow-up progress and qualification decisions rely on manual coordination.

### Future state — proposed Salesforce-supported process

The proposed design introduces a structured Lead record, campaign/source association, activities and follow-up, qualification stages, controlled assessment and approval records, and reporting. Sensitive due-diligence documents remain in controlled SharePoint storage where appropriate; FreshPortal remains authoritative for customer master and order/finance records.

```mermaid
flowchart LR
 A[Campaign / prospect source] --> B[Salesforce Lead]
 B --> C[Assign owner & track activities]
 C --> D[Qualification and information review]
 D --> E{Commercially qualified?}
 E -->|No| F[Close / retain / reconsider under approval]
 E -->|Yes| G[P03 due diligence and risk approval]
 G --> H[Finance creates customer in FreshPortal]
 H --> I[Approved Account and ERP customer ID]
 I --> J[Salesforce Opportunity]
 J --> K[Approved quote and customer PO]
 K --> L[Finance verification and ERP order]
```

**Design boundary:** this is a proposed target operating model. It does not claim Salesforce has been implemented or that integrations, automations or custom objects have been built.

---

## Process maps — view the work

The process maps are central evidence in this case study. GitHub renders the Mermaid previews below directly on this page. The editable Draw.io diagrams are also available through the linked files.

### AS-IS process maps

**P01 — Marketing to Lead**

The process covers marketing activity, screening, Excel capture of company and contact details, performance reporting, email handover and TSM assignment.

```mermaid
flowchart TD
 A([Start]) --> B[Marketing plans and undertakes activity]
 B --> C[Engage potential business contacts]
 C --> D[Screen and confirm relevant contact]
 D --> E[Capture company and individual details in Excel]
 E --> F[Prepare campaign / event report]
 E --> G[Prepare screened prospect list]
 F --> H[Email report to Marketing and Sales Directors]
 G --> I[Email prospect list to Sales Director]
 H --> J[Sales Director reviews prospect]
 I --> J
 J --> K[Assign distributor to one TSM]
 K --> L[Email details and assignment to TSM]
 L --> M[TSM starts lead follow-up]
 M --> N[Weekly updates and monitoring]
 N --> O([Handover to P02])
```

[**Open P01 AS-IS process narrative and controls →**](minddon-lead-to-cash/02-as-is-processes/P01-Marketing-to-Lead.md)

**P02 — Lead to Qualified Distributor**

The process covers initial contact, staged escalation, Jotform questionnaire, completeness review, commercial suitability and closure/reconsideration routes.

```mermaid
flowchart TD
 A([Assigned prospect]) --> B[TSM makes initial contact]
 B --> C{Lead progressing?}
 C -->|Yes| D[Arrange meeting and request information]
 C -->|No| E[Week 2: Sales Director coaches TSM]
 E --> F{Progress by week 3?}
 F -->|Yes| D
 F -->|No| G[Week 3: joint engagement]
 G --> H{Progress?}
 H -->|Yes| D
 H -->|No| I[Week 4 onward: Sales Director leads follow-up]
 I --> J[TSM remains record owner]
 J --> K[Three-month decision]
 D --> L[Send Jotform questionnaire]
 L --> M[Review completeness and request missing information]
 M --> N{Information complete?}
 N -->|No| M
 N -->|Yes| O[TSM and Sales Director assess suitability]
 O --> P{Commercially suitable?}
 P -->|Yes| Q([Proceed to P03])
 P -->|No| R[Rejection recommendation and CEO decision]
 K --> S[Close or continue based on information received]
```

[**Open P02 AS-IS process narrative and controls →**](minddon-lead-to-cash/02-as-is-processes/P02-Lead-to-Qualified-Distributor.md)

### TO-BE process maps

The following are the proposed future-state workflows. Each preview is a readable process summary; the linked Draw.io file is the editable source diagram.

**P02 — Lead to Qualified Distributor**

```mermaid
flowchart TD
 A([Lead assigned in Salesforce]) --> B[TSM activities and follow-up tracked]
 B --> C[Questionnaire and information review]
 C --> D{Complete information?}
 D -->|No| E[Request missing information and track task]
 E --> C
 D -->|Yes| F[Commercial assessment against criteria]
 F --> G{All criteria pass?}
 G -->|Yes| H[Commercially Qualified]
 G -->|More evidence| I[Further evidence / reassessment]
 I --> F
 G -->|No| J[Sales Director rejection recommendation]
 J --> K[CEO decision]
 K --> L[Retain decision and audit trail]
 H --> M([Handover to P03])
```

[**Open editable P02 TO-BE BPMN in Draw.io →**](https://app.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2FPatoNaft%2Fbusiness-analysis-portfolio%2Fmain%2F02-salesforce-crm-transformation%2Fminddon-lead-to-cash%2F04-to-be-design%2FP02-Lead-to-Qualified-Distributor-TO-BE.drawio)

**P03 — Qualified Distributor to Approved Customer**

```mermaid
flowchart TD
 A([P02 commercially qualified]) --> B[Open onboarding work item]
 B --> C[Request and collect due-diligence evidence]
 C --> D[Legal and Compliance review]
 D --> E{Due diligence passed?}
 E -->|Further verification| C
 E -->|Failed| F[Record rejection and notify CEO]
 E -->|Passed| G[Joint risk classification]
 G --> H{Risk category}
 H -->|Standard / Medium| I[Sales Director approval]
 H -->|High| J[CEO approval]
 I --> K[Finance creates customer in FreshPortal]
 J --> K
 K --> L[Finance Director credit / terms decision]
 L --> M[Record ERP customer ID and readiness]
 M --> N([Approved customer — ready for P04])
```

[**Open editable P03 TO-BE BPMN in Draw.io →**](https://app.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2FPatoNaft%2Fbusiness-analysis-portfolio%2Fmain%2F02-salesforce-crm-transformation%2Fminddon-lead-to-cash%2F04-to-be-design%2FP03-Qualified-Distributor-to-Approved-Customer-TO-BE.drawio)

**P04 — Opportunity to Order**

```mermaid
flowchart TD
 A([Approved customer and ERP ID]) --> B[TSM captures requirement in Salesforce Opportunity]
 B --> C[Sales Director determines pricing and terms]
 C --> D[TSM prepares quotation]
 D --> E[Sales Director approves quotation]
 E --> F[Send approved quote to distributor]
 F --> G[Receive and validate customer PO]
 G --> H{PO matches approved quote?}
 H -->|No| I[Resolve discrepancy and revise quote if required]
 I --> D
 H -->|Yes| J[Prepare order pack]
 J --> K[Finance performs three-way verification]
 K --> L{Order pack agrees?}
 L -->|No| M[Return for correction]
 M --> J
 L -->|Yes| N[Finance creates order in FreshPortal]
 N --> O[Record ERP order reference in Salesforce]
 O --> P([Handover to P05])
```

[**Open editable P04 TO-BE BPMN in Draw.io →**](https://app.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2FPatoNaft%2Fbusiness-analysis-portfolio%2Fmain%2F02-salesforce-crm-transformation%2Fminddon-lead-to-cash%2F04-to-be-design%2FP04-Opportunity-to-Order-TO-BE.drawio)

---

## Requirements, design and validation evidence

| Evidence area | What it demonstrates | Open artefact |
|---|---|---|
| Process discovery | Process architecture, boundaries and hand-offs | [AS-IS Process Catalogue](minddon-lead-to-cash/01-discovery/AS-IS-Process-Catalogue.md) |
| AS-IS process documentation | Current activities, roles, rules, exceptions and gaps | [P01](minddon-lead-to-cash/02-as-is-processes/P01-Marketing-to-Lead.md) · [P02](minddon-lead-to-cash/02-as-is-processes/P02-Lead-to-Qualified-Distributor.md) |
| TO-BE process design | Proposed workflows, data structures, statuses and controls | [P02 design](minddon-lead-to-cash/04-to-be-design/P02-Lead-to-Qualified-Distributor-TO-BE.md) · [P03 design](minddon-lead-to-cash/04-to-be-design/P03-Qualified-Distributor-to-Approved-Customer-TO-BE.md) · [P04 design](minddon-lead-to-cash/04-to-be-design/P04-Opportunity-to-Order-TO-BE.md) |
| Requirements and UAT | Requirements, user stories, acceptance criteria and test scenarios | [P02 requirements/UAT](minddon-lead-to-cash/04-to-be-design/P02-Requirements-User-Stories-and-UAT.md) · [P03 requirements/UAT](minddon-lead-to-cash/04-to-be-design/P03-Requirements-User-Stories-and-UAT.md) · [P04 requirements/UAT](minddon-lead-to-cash/04-to-be-design/P04-Requirements-User-Stories-and-UAT.md) |
| Business rules | Rules, decision authority and process controls | [Business Rules and Requirements Register](minddon-lead-to-cash/03-registers/Business-Rules-and-Requirements.md) |
| Validation and governance | Assumptions, dependencies and decisions still requiring confirmation | [Open Questions and Validation Log](minddon-lead-to-cash/03-registers/Open-Questions-and-Validation-Log.md) |

## P06 — Simulated deployment

**P06 is the simulated deployment illustration within this Salesforce CRM Transformation project.** MindDon is the fictional client for the project; it is not a separate project. The static, low-fidelity Balsamiq-style storyboard illustrates how the proposed Salesforce Sales Cloud experience could be presented at the deployment-planning stage. It is included as deployment evidence in this same case study.

**[View the P06 simulated deployment wireframes embedded in the portfolio project →](https://id-preview--6cfdac96-4efc-457e-bf30-2371546af55a.lovable.app/projects/salesforce-crm-transformation#minddon-wireframes)**

[**Open P06 — Simulated Deployment: scope, disclosures and 14-screen wireframe index →**](minddon-lead-to-cash/07-deployment/07-Simulated-Deployment-Illustration-Wireframes.md)

> **Simulation disclosure:** the client, records and values are fictional/synthetic; the wireframes are static conceptual drawings only. No Salesforce org/licence, configuration, implementation, FreshPortal integration, migration, actual UAT execution, production deployment or business sign-off is claimed.

## System and data boundaries

| Component | Role in the proposed design |
|---|---|
| **Salesforce Sales Cloud** | CRM lead, campaign, contact/account relationship, sales activity, qualification, opportunity and pipeline visibility |
| **FreshPortal ERP** | Authoritative customer master, orders, production, inventory, procurement, invoicing and finance |
| **Jotform** | Existing distributor questionnaire channel in the AS-IS process; future integration/replacement is not assumed |
| **SharePoint** | Controlled location for KYC/KYB supporting documents in the proposed onboarding design |
| **Microsoft 365 / email** | Current communication and collaboration environment; future workflow dependencies require validation |

## What this case study demonstrates

- Understanding a commercial operating model and legacy process environment.
- Mapping AS-IS workflows and identifying manual hand-offs and control points.
- Designing TO-BE BPMN processes and clarifying system boundaries.
- Translating business needs into requirements, user stories and acceptance criteria.
- Designing status models, approval routes, data structures and exception handling.
- Maintaining traceability and making assumptions, risks and open decisions visible.

## Important assumptions and validation points

MindDon is simulated. Salesforce licensing, edition-specific functionality, custom objects, automation, integrations, identity verification, legal requirements, information security, retention and data-protection arrangements require validation before implementation. The proposed FreshPortal integration is a design consideration, not a delivered integration.

## Contact

- **Email:** [patrick_ogangah@outlook.com](mailto:patrick_ogangah@outlook.com)
- **LinkedIn:** [linkedin.com/in/patrick-ogangah](https://www.linkedin.com/in/patrick-ogangah/)
- **GitHub:** [github.com/PatoNaft](https://github.com/PatoNaft)

---

[← Back to portfolio](../README.md) · [Project 01 — ActiveCampaign CRM →](../01-activecampaign-crm-implementation/README.md)
