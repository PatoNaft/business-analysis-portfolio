# MindDon — Stakeholder Register and RACI

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Proposed stakeholder analysis — pending validation

> **Portfolio disclosure:** MindDon is fictional. Stakeholder roles are derived from the simulated process documentation or proposed for discovery. No real individuals, availability, influence ratings or formal appointments are asserted.

## 1. Purpose

The stakeholder register helps the BA identify who is affected by the proposed Lead-to-Cash transformation, who provides process knowledge, who makes decisions and who needs to be consulted or informed.

The RACI is a starting hypothesis for workshop planning. It must be confirmed with the sponsor and process owners.

**RACI key:** R = Responsible for doing the work; A = Accountable for the outcome/decision; C = Consulted; I = Informed. One A is shown for each activity as a proposed governance model; actual delegations must be validated.

## 2. Stakeholder register

| Stakeholder / role | Interest in the project | Expected contribution | Initial engagement |
|---|---|---|---|
| CEO / Managing Director | Strategic outcomes, risk, investment and executive decisions | Confirm vision, priorities, sponsorship and executive approval boundaries | Sponsor interview / decision workshop |
| Sales Director | Pipeline performance, lead allocation, qualification and commercial controls | Explain lead management, ownership, escalation, suitability and quotation approval | Process workshop and playback |
| Marketing Director | Campaign effectiveness, prospect quality and handover | Explain channels, screening, campaign reporting and lead handover | Discovery interview |
| Marketing Team | Practical prospect capture and reporting | Demonstrate current tools, data fields and handover tasks | User interview / observation |
| Territory Sales Managers | Usability, customer relationship management and daily sales execution | Walk through lead follow-up, questionnaires, customer engagement and quotations | User workshops |
| Legal | Due diligence, legal clearance and risk | Explain legal requirements, evidence and decision points | Control workshop |
| Compliance | KYC/KYB, screening and compliance risk | Explain due-diligence controls, evidence, risk and access restrictions | Control workshop |
| Finance Director | Credit exposure, payment terms and financial controls | Confirm credit approval, payment terms and financial decision boundaries | Finance workshop |
| Finance operations | Customer and order records, invoicing and payment reconciliation | Demonstrate FreshPortal tasks, checks, handoffs and data ownership | Process walkthrough |
| Production | Supply planning, sourcing and quality | Explain sourcing, production and quality milestones | Operational workshop |
| Export Manager / Export function | Export documentation, dispatch and delivery | Explain export milestones, Incoterms dependencies and delivery confirmation | Operational workshop |
| FreshPortal system owner / IT | ERP integrity, integrations, security and technical constraints | Confirm data ownership, interfaces, identifiers and integration feasibility | Technical discovery |
| Salesforce solution / technical lead (proposed) | Feasibility, architecture, configuration and integration | Assess solution options and constraints after business requirements are understood | Technical design consultation |
| Project Business Analyst | Understanding, analysis, traceability and communication | Plan discovery, document processes, elicit requirements and manage validation | Throughout |

## 3. Stakeholder engagement principles

- Engage decision-makers early to establish objectives, authority and constraints.
- Include front-line users to understand how work is actually performed, not just how procedures say it should work.
- Include Legal, Compliance and Finance before designing customer onboarding and approval workflows.
- Include Production and Export when defining order milestone visibility and system boundaries.
- Involve IT and system owners to validate technical feasibility after business needs and data ownership are understood.
- Record conflicting viewpoints, assumptions, decisions and unresolved questions rather than silently choosing one interpretation.

## 4. Proposed RACI — discovery and design activities

| Activity | CEO / MD | Sales Director | Marketing Director | TSMs | Legal / Compliance | Finance Director / Finance | Production / Export | BA |
|---|---|---|---|---|---|---|---|---|
| Confirm business vision and priorities | A | C | C | I | C | C | C | R |
| Confirm project objectives and high-level scope | A | R | C | C | C | C | C | R |
| Document marketing-to-lead process | I | C | A | C | I | I | I | R |
| Document lead qualification and allocation | I | A | C | R | I | I | I | R |
| Document KYC/KYB and risk controls | I | C | I | C | A/R | C | I | R |
| Document customer credit and FreshPortal setup | I | C | I | C | C | A/R | I | R |
| Document quotation and order handover | I | A | I | R | I | R | C | R |
| Document fulfilment and export milestones | I | C | I | C | I | C | A/R | R |
| Validate business rules and requirements | I | A* | C* | C | A* | A* | A* | R |
| Confirm solution design and technical feasibility | I | A* | C | C | C | C | C | R |

*Accountability for validation belongs to the relevant process owner or delegated decision authority for that subject, not to a single universal approver. The table marks the likely accountable role at a high level; workshop outputs must identify the specific approver for each requirement and control.

## 5. Decision and escalation approach

The BA should maintain a decision log capturing:

- Decision reference and subject.
- Decision required and reason.
- Options considered.
- Decision owner and contributors.
- Decision, rationale and date.
- Impact on scope, process, data, controls or requirements.
- Related open questions and artefacts.

Where Legal, Compliance, Finance and Sales have different views, the BA documents the conflict and obtains a decision from the role with the appropriate authority. The BA does not assume business decision rights.

## 6. Stakeholder validation questions

1. Are all affected teams represented?
2. Who is the named process owner for each P01–P05 process?
3. Who can approve changes to policy, credit, compliance and commercial controls?
4. Which front-line users should participate in process walkthroughs and UAT planning?
5. Who owns FreshPortal, Jotform, SharePoint and Microsoft 365?
6. Who will own CRM data quality, user access and ongoing administration?
7. Are external growers, agents, freight partners or distributors required as stakeholder groups for any process boundary?

**BA checkpoint:** Confirm the stakeholder list, engagement plan and RACI with the sponsor and process owners before treating them as project governance.
