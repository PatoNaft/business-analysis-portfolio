<div align="center">

# PROJECT 02 — SALESFORCE CRM TRANSFORMATION

### Client: MindDon | Lead-to-Cash Business Process Analysis & CRM Solution Design

![Project](https://img.shields.io/badge/PROJECT-02%20%7C%20SALESFORCE-16865F?style=for-the-badge)
![Platform](https://img.shields.io/badge/PROPOSED%20CRM-SALESFORCE%20SALES%20CLOUD-16865F?style=for-the-badge)
![Case study](https://img.shields.io/badge/CASE%20STUDY-SIMULATED-64736D?style=for-the-badge)

**From fragmented spreadsheets, email and manual hand-offs to a structured, traceable Lead-to-Cash process supported by a proposed Salesforce CRM solution.**

[**START HERE — Project brief & evidence ↓**](#project-at-a-glance) · [**Project sections and artefacts**](#project-sections-and-artefacts) · [**Back to portfolio**](../README.md)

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





---

## Project sections and artefacts

This is the **single project README and entry point** for Project 02. MindDon is the fictional client; all phases and artefacts below belong to this same Salesforce CRM Transformation project. Supporting files remain organised in folders so reviewers can open the detailed evidence without navigating to another README.

## Business context
MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter serving B2B distributors and intermediaries in the UK and Europe. It sources from its own farms, qualified third-party growers and a monthly auction arrangement.

Current processes use spreadsheets, email, WhatsApp, Jotform and FreshPortal ERP. FreshPortal remains the authoritative system for customer master, orders, production, inventory, procurement and finance. Salesforce Sales Cloud is the proposed CRM layer; no implementation or integration is assumed to have taken place.

## Phase 0 — Business understanding and discovery

Before defining Salesforce requirements or designing future-state processes, the BA establishes an understanding of the business: its strategic direction, operating model, organizational responsibilities, stakeholders, current systems and business problems.

This simulated discovery pack provides that introductory context. It demonstrates how the assignment could begin with business understanding rather than starting with a technology solution.

> **Discovery artefact disclosure:** The V2MOM, organizational model, stakeholder analysis and discovery approach are illustrative portfolio artefacts for the fictional MindDon scenario. They are not verified company records, real executive commitments, an approved organization chart or evidence of a live client discovery engagement. Proposed assumptions and decision authorities require validation.

| Discovery artefact | Purpose |
|---|---|
| [Discovery Pack Index](01-discovery/00-Discovery-Pack-Index.md) | Entry point and guide to the business understanding pack. |
| [Business Context and Company Overview](01-discovery/Business-Context-and-Company-Overview.md) | Business model, market context, value chain, operating environment and transformation rationale. |
| [Executive V2MOM](01-discovery/Executive-V2MOM.md) | Illustrative Vision, Values, Methods, Obstacles and candidate Measures to align strategic intent with the project. |
| [Organisational Structure and Functional Responsibilities](01-discovery/Organisational-Structure-and-Functional-Responsibilities.md) | Role-based organizational view, functional accountabilities, decision authorities and cross-functional handovers. |
| [Stakeholder Register and RACI](01-discovery/Stakeholder-Register-and-RACI.md) | Proposed stakeholder groups, engagement needs and responsibility model for discovery and design. |
| [BA Discovery Approach and Project Scope](01-discovery/BA-Discovery-Approach-and-Project-Scope.md) | BA approach, business problem, proposed objectives, scope boundaries, assumptions, dependencies and discovery exit criteria. |

The intended analysis sequence is:

**Business strategy → Organizational understanding → Stakeholder discovery → Business problems and outcomes → AS-IS analysis → TO-BE design → Requirements and planned UAT.**

V2MOM is used as a strategic alignment aid, not as a replacement for stakeholder interviews, process walkthroughs, requirements elicitation or business validation. The discovery pack provides context for the detailed P01–P05 analysis below; it does not replace or amend the existing process artefacts.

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
### Business understanding and discovery
- [Discovery Pack Index](01-discovery/00-Discovery-Pack-Index.md)
- [Business Context and Company Overview](01-discovery/Business-Context-and-Company-Overview.md)
- [Executive V2MOM](01-discovery/Executive-V2MOM.md)
- [Organisational Structure and Functional Responsibilities](01-discovery/Organisational-Structure-and-Functional-Responsibilities.md)
- [Stakeholder Register and RACI](01-discovery/Stakeholder-Register-and-RACI.md)
- [BA Discovery Approach and Project Scope](01-discovery/BA-Discovery-Approach-and-Project-Scope.md)

### UAT preparation and simulated execution
- [UAT Strategy and Test Approach](05-uat/00-UAT-Strategy-and-Test-Approach.md)
- [Simulated UAT Execution Register (CSV)](05-uat/01-Simulated-UAT-Execution-Register.csv)
- [Simulated UAT Defect Log](05-uat/02-Simulated-UAT-Defect-Log.md)
- [Simulated UAT Summary Report](05-uat/03-Simulated-UAT-Summary-Report.md)

### Detailed process analysis and design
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

## Phase 3 — UAT preparation and simulated execution

The existing P02–P05 requirements packages define **116 planned UAT scenarios**. This portfolio extension demonstrates how a BA would prepare the UAT approach, manage execution evidence, record defects, report outcomes and assess readiness.

> **Simulation disclosure:** The execution register, outcomes, defect references, dates, tester roles and evidence identifiers are synthetic portfolio data. No Salesforce org or FreshPortal sandbox was used. No actual UAT execution, defect fix, retest, stakeholder sign-off or deployment approval is claimed.

| UAT artefact | Purpose |
|---|---|
| [UAT Strategy and Test Approach](05-uat/00-UAT-Strategy-and-Test-Approach.md) | Scope, entry/exit criteria, roles, test approach, outcome definitions and defect severity. |
| [Simulated UAT Execution Register (CSV)](05-uat/01-Simulated-UAT-Execution-Register.csv) | One synthetic execution row for each of the 116 existing planned scenario IDs. |
| [Simulated UAT Defect Log](05-uat/02-Simulated-UAT-Defect-Log.md) | Illustrative defects, severity, ownership and retest lifecycle. |
| [Simulated UAT Summary Report](05-uat/03-Simulated-UAT-Summary-Report.md) | Process-level outcomes, blocker position and an illustrative go-live recommendation. |

The synthetic snapshot records 94 Pass, 10 Fail and 12 Blocked outcomes. These figures demonstrate reporting only; they are not a measure of a real solution's quality. The three illustrative Critical defects and all unresolved blockers would prevent a real go-live recommendation.

The existing requirements documents remain the authoritative source for scenario definitions and expected results. A real UAT cycle would require an approved test environment, safe synthetic data, validated integration test arrangements, actual evidence capture, defect resolution, retesting, regression and formal business sign-off.

## Phase 4 — Post-UAT and business readiness

This phase demonstrates the controls that follow initial UAT: defect triage and resolution, retesting, regression, residual-risk assessment and business readiness.

> **Simulation disclosure:** Phase 4 retest outcomes, defect dispositions, regression results, readiness ratings and training needs are synthetic examples. No actual fixes, retests, regression execution, user training, business approval or deployment decision has occurred.

| Post-UAT artefact | Purpose |
|---|---|
| [Post-UAT Approach and Defect Management](06-post-uat/00-Post-UAT-Approach-and-Defect-Management.md) | Defect lifecycle, retest controls, regression, roles and exit criteria. |
| [Simulated Defect Retest and Closure Register (CSV)](06-post-uat/01-Simulated-Defect-Retest-and-Closure-Register.csv) | Tracks all 10 illustrative defects and their synthetic retest/closure positions. |
| [Simulated Regression Test Results (CSV)](06-post-uat/02-Simulated-Regression-Test-Results.csv) | Additional 20-case regression sample across P02–P05 and cross-process controls. |
| [Post-UAT Report and Exit Assessment](06-post-uat/03-Post-UAT-Report-and-Exit-Assessment.md) | Consolidated outcomes, unresolved defects, exit criteria and release recommendation. |
| [Business Readiness and Training Needs Assessment](06-post-uat/04-Business-Readiness-and-Training-Needs-Assessment.md) | Role-based learning needs, readiness dimensions and evidence checklist. |

The synthetic follow-up models seven High defects retested successfully, three Critical defects remaining open, ten formerly blocked scenarios passing after assumed prerequisites, and two scenarios remaining blocked. The resulting scenario position is 111 Pass, 3 Fail and 2 Blocked. The separate regression sample contains 17 Pass, 2 Fail and 1 Blocked. (The earlier report's 18 Pass figure was corrected as an arithmetic error.)

**Simulated decision: NO-GO.** Critical controls remain unresolved and regression is incomplete. This demonstrates why a high aggregate pass percentage does not override material control failures. The business readiness assessment is also Not Ready. Deployment must remain gated until critical defects are fixed and retested, regression passes, blockers are addressed, operational support and training are ready, and authorised business stakeholders formally accept the solution.


## Phase 4.1 — Remediation and revalidation

This follow-up phase demonstrates how the three Critical defects and two remaining blocked scenarios could be addressed before deployment planning. The original Phase 4 NO-GO remains the historical decision; this later hypothetical cycle records a conditional simulated GO.

> **Simulation disclosure:** All remediation, retest, regression and readiness outcomes are synthetic. No Salesforce configuration, FreshPortal integration, real test execution, training, migration, stakeholder sign-off or production deployment has occurred.

| Artefact | Purpose |
|---|---|
| [Remediation and Revalidation Plan](06-post-uat/05-remediation-and-revalidation/00-Remediation-and-Revalidation-Plan.md) | Defines fail-closed restricted-party screening, LC sourcing prerequisite, dual batch approval and retest scope. |
| [Simulated Critical Defect Retest Register (CSV)](06-post-uat/05-remediation-and-revalidation/01-Simulated-Critical-Defect-Retest-Register.csv) | Illustrative positive and negative retest outcomes for all three Critical defects. |
| [Simulated Final UAT Execution Register (CSV)](06-post-uat/05-remediation-and-revalidation/02-Simulated-Final-UAT-Execution-Register.csv) | Delta register for the five scenarios still Fail/Blocked at Phase 4; combined with the existing 111 Pass baseline, all 116 are assumed Pass. |
| [Simulated Final Regression Results (CSV)](06-post-uat/05-remediation-and-revalidation/03-Simulated-Final-Regression-Results.csv) | Twenty regression checks, all assumed Pass in the hypothetical final cycle. |
| [Business Readiness Reassessment](06-post-uat/05-remediation-and-revalidation/04-Simulated-Business-Readiness-Reassessment.md) | Assumed data, access, training, support and business acceptance evidence. |
| [Simulated Go-Live Decision Record](06-post-uat/05-remediation-and-revalidation/05-Simulated-Go-Live-Decision-Record.md) | Revised hypothetical decision and conditions before production release. |

**Simulated outcome: GO — eligible to proceed to Phase 5 deployment planning.** The hypothetical final position is 116/116 baseline scenarios Pass, zero open Critical/High defects, and 20/20 regression checks Pass. This is not a real production authorization. Any failed mandatory control or missing evidence returns the recommendation to NO-GO.


## Phase 5 — Deployment and cutover

Phase 5 translates the conditional simulated GO into a proposed controlled release approach. It covers deployment governance, migration/reconciliation, cutover, production decision controls, rollback, hypercare and service handover.

> **Simulation disclosure:** These are proposed plans and templates for a fictional portfolio case study. No Salesforce production environment, live integration, data migration, cutover, production release or operational handover has occurred. The Phase 4.1 simulated GO is not production authorization.

| Deployment artefact | Purpose |
|---|---|
| [Deployment Strategy and Release Plan](07-deployment/00-Deployment-Strategy-and-Release-Plan.md) | Release stages, governance, responsibilities and mandatory deployment gates. |
| [Data Migration and Reconciliation Plan](07-deployment/01-Data-Migration-and-Reconciliation-Plan.md) | Data ownership, migration boundaries, quality controls, reconciliation and privacy safeguards. |
| [Cutover Plan and Runbook](07-deployment/02-Cutover-Plan-and-Runbook.md) | Sequenced cutover activities, owners, smoke tests, communications and decision checkpoints. |
| [Production Go/No-Go Decision Record Template](07-deployment/03-Go-No-Go-Decision-Record-Template.md) | Evidence-led production release decision and sign-off template. |
| [Rollback and Contingency Plan](07-deployment/04-Rollback-and-Contingency-Plan.md) | Rollback triggers, containment, recovery, system-boundary safeguards and validation. |
| [Hypercare and Support Plan](07-deployment/05-Hypercare-and-Support-Plan.md) | Proposed incident model, support ownership, service measures and hypercare exit criteria. |
| [Production Handover Checklist](07-deployment/06-Production-Handover-Checklist.md) | Formal transfer of solution, data, controls, support and operational ownership. |

The deployment approach preserves FreshPortal as the system of record for ERP customer master, orders, production, inventory, procurement, invoicing and financial reconciliation. SharePoint remains the KYC/KYB evidence repository. Salesforce is the proposed CRM workflow and visibility layer. A production GO must be based on actual release-candidate evidence, successful production smoke tests, reconciled migration, security approval, operational readiness and authorized sign-off. Any failed mandatory control or missing evidence means NO-GO.


## P06 — Simulated deployment: static wireframes

This project phase places the static Balsamiq-style storyboard within the simulated deployment lifecycle. It translates the proposed requirements, process designs and control points into a visual illustration of the proposed Salesforce Sales Cloud experience. P06 is part of Project 02 — Salesforce CRM Transformation for the fictional client MindDon.

> **Simulation disclosure:** The 14 screens are conceptual, static wireframes using fictional records and synthetic values. They are not screenshots of a live Salesforce org and do not demonstrate configuration, implementation, FreshPortal integration, data migration, actual UAT, production deployment or business sign-off.

| Artefact | Purpose |
|---|---|
| [P06 — Simulated Deployment Illustration and Wireframe Index](07-deployment/07-Simulated-Deployment-Illustration-Wireframes.md) | Scope, disclosure, system boundaries, business rules and index of all 14 static wireframes for Project 02. |
| [View P06 wireframes within Project 02](https://id-preview--6cfdac96-4efc-457e-bf30-2371546af55a.lovable.app/projects/salesforce-crm-transformation#minddon-wireframes) | Visual storyboard embedded within the Salesforce CRM Transformation project page. |

The storyboard covers WF-01 Dashboard, WF-02 Leads / TSM handover, WF-03 Accounts / distributors, WF-04 Customer onboarding gates, WF-05 Opportunities, WF-06 Quotes / payment-term hold and dual resolution, WF-07 Orders / fulfilment, WF-08 LC acceptance / sourcing, WF-09 Quality / production / dual batch approval, WF-10 FreshPortal conceptual system boundary, WF-11 Reports / activity / audit, WF-12 Conceptual role/permission matrix, WF-13 End-to-end process map and WF-14 About / assumptions / scope / limitations.

The wireframes preserve the agreed ownership and control boundaries: FreshPortal remains authoritative for ERP customer master, orders, production, inventory, procurement, suppliers, credit/payment terms, invoicing and financial reconciliation; sensitive KYC/KYB evidence remains in SharePoint with CRM limited to permitted reference/status metadata. All wireframe screens carry the simulated-illustration disclaimer.

## Phase 6 — User documentation and operational guidance

Phase 6 translates the proposed CRM and lead-to-cash process design into role-based user guidance, work instructions and operational support material.

> **Simulation disclosure:** MindDon is a fictional portfolio case study. These documents describe the proposed workflow and control design; they are not instructions for a live configured Salesforce org. Actual navigation, field names, page layouts, screenshots, automation and permissions must be validated against an implemented solution.

| User documentation | Purpose |
|---|---|
| [Salesforce User Manual and Operational Guide](08-user-documentation/00-User-Manual-and-Operational-Guide.md) | End-to-end operating guide, system boundaries, roles, controls, security and support. |
| [Role-Based User Quick Reference](08-user-documentation/01-Role-Based-Quick-Reference.md) | Responsibilities and stop/escalation rules for Marketing, Sales, Compliance, Finance, QA, Production and CRM Support. |
| [Process Work Instructions](08-user-documentation/02-Process-Work-Instructions.md) | Step-by-step instructions for P01–P05, integration exceptions, data correction and control breaches. |
| [Troubleshooting and Escalation Guide](08-user-documentation/03-Troubleshooting-and-Escalation-Guide.md) | Common issues, safe user actions, escalation routes, incident evidence and closure criteria. |

The guidance preserves the agreed ownership boundaries: Salesforce is the proposed CRM workflow and visibility layer; FreshPortal remains authoritative for ERP customer master, orders, production, inventory, procurement, suppliers, invoicing and financial reconciliation; SharePoint remains the KYC/KYB evidence repository; Jotform remains the questionnaire platform unless formally changed. Mandatory screening, LC acceptance and independent QA/Production approval controls must not be bypassed.

## Project closure and limitations

**Portfolio phase status:** Complete — the P01–P05 AS-IS process set, selected TO-BE designs, BPMN maps, requirements, user stories, acceptance criteria, planned UAT scenarios, business-rule register and validation logs have been assembled and quality-checked as a simulated Business Analysis portfolio package.

**Closure boundary:** This closes the portfolio's analysis and design documentation phase. It does not represent formal approval by a real client, a completed Salesforce implementation, a live FreshPortal integration, real UAT execution or production deployment. The Phase 3 execution register and Phase 4 post-UAT results are synthetic and must not be interpreted as actual test evidence.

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

[← Back to Project 02 — Salesforce CRM Transformation](../README.md) · [Back to main portfolio](../../README.md)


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
