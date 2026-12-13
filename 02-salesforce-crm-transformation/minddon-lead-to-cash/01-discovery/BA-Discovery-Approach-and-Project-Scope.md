# MindDon — BA Discovery Approach and Project Scope

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Simulated portfolio baseline — proposed and pending validation

> **Portfolio disclosure:** This document describes how a Business Analyst would approach the fictional MindDon assignment. It is a simulated portfolio artefact, not evidence of a live client discovery engagement or approved project initiation.

## 1. Purpose

The BA's first task is to understand the business problem and the context in which it exists. The BA should not begin by assuming that Salesforce is the answer or by translating stakeholder requests directly into screens and fields.

The discovery phase establishes the strategic rationale, operating model, stakeholders, current processes, pain points, system boundaries, decision authorities and measurable outcomes needed to define a defensible project scope.

## 2. Proposed assignment approach

### Phase 0 — Business understanding and discovery

| Step | BA activity | Techniques / inputs | Expected output |
|---|---|---|---|
| 1. Understand strategy | Review business vision, priorities, values, obstacles and measures. | Executive interview, V2MOM workshop, strategy review | Validated business objectives and success measures |
| 2. Understand organization | Identify functions, process owners, decision rights and reporting relationships. | Organization review, role interviews, authority mapping | Organizational view and responsibility map |
| 3. Identify stakeholders | Identify affected groups, influence, interest and knowledge. | Stakeholder analysis, RACI, engagement planning | Stakeholder register and engagement plan |
| 4. Discover current work | Walk through real examples of lead capture, qualification, onboarding, opportunity, order and fulfilment. | Interviews, workshops, observation, document analysis | AS-IS process maps and narrative |
| 5. Understand pain points | Identify delays, duplication, rework, control gaps, workarounds and reporting limitations. | Root-cause analysis, 5 Whys, issue log | Problem statements and pain-point register |
| 6. Understand information and systems | Establish where data is created, maintained, approved and consumed. | Data inventory, system context mapping, interface questions | Data ownership and system-boundary view |
| 7. Define outcomes and scope | Agree objectives, inclusions, exclusions, assumptions, dependencies and constraints. | Scope workshop, MoSCoW, decision log | Scope baseline and initial requirements |
| 8. Validate understanding | Play back findings and resolve contradictions with stakeholders. | Playback workshop, review comments, sign-off/decision log | Validated discovery baseline and next-step plan |

### Phase 1 — Detailed process and requirements analysis

- Document and validate the P01–P05 AS-IS processes.
- Identify process gaps, risks, business rules and control requirements.
- Define TO-BE process options and system responsibilities.
- Elicit functional and non-functional requirements.
- Develop user stories, acceptance criteria and traceability.
- Validate the proposed Salesforce and FreshPortal boundary with technical and business owners.

### Phase 2 — Solution assessment and implementation readiness

- Assess Salesforce Sales Cloud capability and configuration options against approved requirements.
- Confirm FreshPortal integration feasibility and ownership of master data and transactions.
- Define data migration, access, privacy, audit, reporting and operational support requirements.
- Prepare UAT scenarios and implementation-entry dependencies.
- Obtain business and technical decisions before build and deployment.

The portfolio artefacts currently focus on analysis and design. They do not claim that implementation, integration, UAT execution or deployment has occurred.

## 3. Proposed business problem statement

MindDon's simulated Lead-to-Cash activities are distributed across spreadsheets, email, WhatsApp, Jotform, SharePoint and FreshPortal ERP. Prospect ownership, follow-up, customer qualification, onboarding and commercial handovers span multiple functions. This can make it difficult to maintain a consistent view of distributor relationships, monitor progression, evidence decisions and report pipeline performance.

The business needs to determine how customer relationship and sales processes can be made more consistent, traceable and visible while preserving the controls and authoritative transaction responsibilities held by Legal, Compliance, Finance, Operations and FreshPortal ERP.

This is a problem hypothesis to validate with stakeholders, not a quantified or independently verified finding.

## 4. Proposed project objective

Analyse and improve the end-to-end Lead-to-Cash processes, from marketing and distributor acquisition through customer onboarding, opportunity management, order processing, fulfilment, invoicing and payment. Develop a traceable business and process design foundation for a proposed Salesforce Sales Cloud CRM layer, with clearly defined responsibilities and integration boundaries with FreshPortal ERP.

## 5. Proposed scope

### In scope

- Business context, strategic objectives and stakeholder discovery.
- P01 — Marketing to Lead.
- P02 — Lead to Qualified Distributor.
- P03 — Qualified Distributor to Approved Customer.
- P04 — Opportunity to Order.
- P05 — Order to Delivery, Invoice and Payment.
- AS-IS process documentation and pain-point analysis.
- TO-BE process design for the documented processes where available.
- Business rules, requirements, user stories and acceptance criteria.
- Planned UAT scenarios and traceability.
- Salesforce CRM capability assessment for customer relationship and sales process support.
- FreshPortal system-of-record and proposed integration boundary analysis.
- Role, approval, reporting, audit and information requirements.

### Out of scope for this portfolio design phase

- Actual Salesforce configuration, development or deployment.
- Live Salesforce–FreshPortal integration.
- Replacement of FreshPortal ERP or transfer of ERP transaction ownership to Salesforce.
- Production data migration or cleansing execution.
- Changes to Jotform, SharePoint or Microsoft 365 platforms.
- Legal or regulatory advice and formal compliance certification.
- Execution of UAT, production cutover or post-go-live support.
- Formal approval by a real client or business.

Out-of-scope items may be reconsidered through a separately approved implementation project.

## 6. System and data ownership boundaries

| System / platform | Current or proposed role | Boundary |
|---|---|---|
| Salesforce Sales Cloud | Proposed CRM for campaigns, leads, contacts, accounts, sales activities, qualification workflow, opportunities and pipeline reporting. | Not implemented; detailed capability and data decisions require validation. |
| FreshPortal ERP | Authoritative system for customer master, credit limits and payment terms, orders, production, inventory, procurement, suppliers, invoicing, credit notes and payment monitoring/reconciliation. | Remains the system of record for ERP transactions. |
| Jotform | Current distributor questionnaire. | Questionnaire platform; any replacement or integration requires a separate decision. |
| SharePoint | Current KYC/KYB evidence storage. | Evidence storage and access controls require security and retention validation. |
| Microsoft 365 / email | Current collaboration and communications environment. | Detailed integration and retention requirements remain to be confirmed. |
| Excel / PowerPoint | Current prospect capture, order preparation and reporting tools in the scenario. | Potential process improvement areas; replacement decisions require analysis. |
| WhatsApp | Business communication channel identified in the scenario. | Usage, retention, privacy and business-record controls require validation. |

## 7. Assumptions, constraints and dependencies

### Assumptions to validate

- MindDon intends to improve distributor acquisition, customer visibility and sales process control.
- Salesforce Sales Cloud is being considered as the CRM layer, not as an ERP replacement.
- FreshPortal remains the authoritative ERP.
- Existing process owners and users will be available to explain current work and validate findings.
- Business performance data may be available to establish baseline measures.

### Constraints and dependencies

- Salesforce edition, licensing and feature capability are not yet confirmed.
- FreshPortal APIs, integration events and technical constraints are not yet confirmed.
- Customer and due-diligence information requires appropriate access, security, privacy and retention controls.
- Legal, Compliance and Finance decision authorities must be preserved.
- Business process and requirements baselines require validation by the relevant owners.
- Any future implementation depends on technical design, data readiness, testing and formal approvals.

## 8. Discovery deliverables and exit criteria

| Deliverable | Exit criteria |
|---|---|
| Business context and V2MOM | Sponsor validates business direction, priorities and candidate measures. |
| Organizational structure | Functions, process owners and decision authorities are confirmed or exceptions recorded. |
| Stakeholder register and RACI | Affected groups and accountable decision-makers are identified. |
| AS-IS process catalogue and maps | Process boundaries, roles, systems, decisions and handoffs are reviewed by owners. |
| Pain-point and issue register | Findings are evidenced, prioritized and separated from assumptions. |
| System and data ownership view | Authoritative systems, data owners and integration questions are documented. |
| Business problem and objectives | Problem statement and intended outcomes are agreed. |
| Scope and requirements baseline | In-scope/out-of-scope, assumptions, dependencies and requirements are reviewed and approved through the agreed governance. |

## 9. How the BA moves from discovery to Salesforce requirements

The traceable reasoning should be:

**Business objective → Business problem → Stakeholder need → Process issue → Requirement → TO-BE process → Solution capability → Acceptance criteria → UAT scenario.**

For example:

- Business objective: improve visibility of distributor acquisition.
- Business problem: prospect ownership and follow-up are spread across spreadsheets and email.
- Stakeholder need: Sales Director needs to see lead ownership, progress and overdue follow-up.
- Requirement: provide structured lead status, accountable TSM ownership and follow-up activity history.
- TO-BE process: controlled assignment and follow-up workflow.
- Potential solution capability: Salesforce lead ownership, activities, status fields, automation and reporting, subject to fit-gap and technical validation.
- Acceptance criteria: a lead can be assigned to one accountable TSM, assignment is recorded, and the Sales Director can identify overdue follow-up.
- UAT: test assignment, ownership history, due-date monitoring and reporting.

This example demonstrates traceability; it does not claim that the capability has been configured or tested.

## 10. BA professional practice and evidence discipline

Throughout discovery, the BA should:

- Distinguish facts, assumptions, hypotheses, decisions and recommendations.
- Ask why a requested solution is needed before accepting it as a requirement.
- Capture source, owner, date and confidence for important findings.
- Document conflicting stakeholder views and route decisions to the correct authority.
- Avoid designing Salesforce around unvalidated processes.
- Preserve system-of-record ownership and control separation.
- Obtain process-owner review before treating AS-IS or TO-BE designs as approved.
- Maintain traceability from business outcomes through requirements and planned tests.

**Discovery phase outcome:** A validated understanding of the business, its stakeholders, operating environment, problems, objectives and scope. Only then should detailed solution design proceed.
