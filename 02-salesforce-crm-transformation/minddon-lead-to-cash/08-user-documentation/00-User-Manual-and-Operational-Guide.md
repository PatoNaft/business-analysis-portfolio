# MindDon — Salesforce User Manual and Operational Guide

**Project:** MINDDON-CRM-001  
**Phase:** 6 — User documentation  
**Audience:** Sales, Compliance, Finance, QA, Production, Operations and CRM Administration  
**Status:** Simulated portfolio user guide

> **Simulation disclosure:** MindDon is a fictional portfolio case study. This guide describes the proposed Salesforce CRM workflow and control design. It is not a guide to a live or configured Salesforce org. Screen names, buttons, page layouts, automation, integrations and permissions must be confirmed against an implemented solution. Any illustrative screen references are conceptual, not actual Salesforce screenshots.

## 1. Purpose and how to use this guide

This guide explains how proposed users would work with Salesforce as the CRM workflow and visibility layer for MindDon's lead-to-cash processes. It describes the expected business actions, control points, handoffs, records and escalation routes.

Use the role-specific sections relevant to your responsibilities. Follow approved SOPs and policies where they are more specific. Never bypass a mandatory compliance, credit, LC, quality or approval control to complete a transaction more quickly.

## 2. Systems and ownership boundaries

| System | Purpose and ownership |
|---|---|
| Salesforce Sales Cloud | Proposed CRM system for leads, sales activities, distributor relationships, opportunities, quotes and workflow/status visibility. |
| FreshPortal ERP | Authoritative system for customer master, orders, production, inventory, procurement, suppliers, credit/payment terms, invoicing and financial reconciliation. |
| SharePoint | Repository for sensitive KYC/KYB evidence and controlled documents. |
| Jotform | Distributor questionnaire platform unless a separately approved change replaces it. |
| Bank / authoritative LC source | Source of documentary evidence and accepted LC status, as defined by Finance. |
| Approved screening source/process | Source for restricted-party screening results and Compliance decisions. |

**Golden rule:** Salesforce must not become the master for information owned by FreshPortal, SharePoint, the bank or an approved screening source. A Salesforce status or reference must not be treated as authoritative evidence unless the approved integration and process design explicitly establish that status.

## 3. User roles and responsibilities

| Role | Main Salesforce responsibilities | Decisions that remain with the role / authoritative process |
|---|---|---|
| Marketing | Capture campaign responses and leads; record source and consent context; hand over leads | Marketing data and consent policy |
| Territory Sales Manager (TSM) | Review assigned leads, contact prospects, qualify distributor interest, maintain activities | Commercial qualification within delegated authority |
| Sales Director | Allocate/oversee sales opportunities; resolve commercial exceptions; approve designated decisions | Sales approvals and escalation |
| Customer Onboarding / Compliance | Coordinate KYC/KYB, screening and evidence references; record controlled outcomes | Compliance clearance and risk decision |
| Finance Director / Finance | Review credit risk, approve credit limits and terms, validate LC acceptance and financial status | Credit and finance approvals; ERP/bank records remain authoritative |
| QA Manager | Review quality evidence and approve quality release | Independent QA release |
| Production Manager | Approve production/batch release independently of QA | Production release |
| CRM Administrator | Manage approved access/configuration, support and audit controls | Technical administration; cannot grant business approval on behalf of process owners |
| Service Desk / Support | Log, triage and route incidents | Incident handling under support policy |

Access must be provisioned using least privilege. Users should only see records and evidence required for their role.

## 4. Core operating rules

1. Record activity promptly and accurately; do not create duplicate leads, accounts or opportunities.
2. Use approved identifiers to link CRM records to FreshPortal records.
3. Keep sensitive KYC/KYB documents in SharePoint; use approved references and access-controlled links.
4. Do not mark screening as cleared without an authorized, evidenced Compliance decision.
5. Do not treat a pending, missing, unavailable, expired or unresolved screening result as clearance.
6. Do not release sourcing until authoritative LC Accepted status is confirmed.
7. Do not release a production batch until separate authorized QA Manager and Production Manager approvals are recorded for the same batch/version.
8. Do not override credit terms or create an order to bypass an approval hold.
9. Distinguish order completion, invoice issuance and payment reconciliation; they are separate events.
10. Never share passwords, authentication codes or sensitive evidence through unapproved channels.

## 5. Lead and distributor management

### 5.1 Capture a lead

The proposed lead record should include, where applicable:
- Organization and contact details.
- Lead source/campaign and date received.
- Product interest, geography and distributor segment.
- Consent/contact preference context where required.
- Assigned owner and next action.
- Source reference and relevant notes.

Check for an existing lead/contact/account before creating a new record. Use approved validation rules and required fields. Do not invent missing customer information.

### 5.2 Assign and work the lead

The Sales Director or authorized allocator assigns leads according to the approved territory/ownership rules. The TSM:
1. Reviews the assigned lead and source information.
2. Records contact attempts and outcomes.
3. Schedules follow-up and maintains the next-action date.
4. Updates qualification using agreed criteria.
5. Records the reason when a lead is disqualified or returned.
6. Hands qualified distributor prospects into the customer qualification process.

### 5.3 Lead qualification and handover

Confirm business fit, product/geographic interest, distributor capability and contact legitimacy using the approved qualification criteria. Capture evidence and outstanding questions. Handover does not equal customer approval or permission to trade.

**Process boundary:** P01 Marketing to Lead ends at TSM handover. Ongoing lead monitoring and qualification are handled in P02.

## 6. Customer onboarding and approval

### 6.1 Start onboarding

The TSM or authorized onboarding user initiates the process for a qualified distributor and confirms that required questionnaire information has been received through Jotform or another formally approved channel.

### 6.2 Collect and store evidence

- Request documents using the approved onboarding checklist.
- Store KYC/KYB evidence in the controlled SharePoint location.
- Apply the correct customer folder permissions.
- Record only approved evidence references, document status and dates in Salesforce.
- Do not upload sensitive evidence to Salesforce unless a formal architecture, privacy and security approval explicitly changes this boundary.

### 6.3 Screening and compliance review

The approved screening process must be completed using the authorized source and rules. If a possible match, unresolved result, unavailable service, missing response, expired result or stale result occurs:
- Stop progression.
- Keep the onboarding/transaction on hold.
- Refer to Compliance.
- Record the case reference and status without exposing restricted details to unauthorized users.
- Proceed only after an authorized Compliance decision is documented.

A user must never manually change an unresolved screening result to cleared.

### 6.4 Risk and customer approval

Keep these decisions distinct:
1. KYC/KYB evidence collection and completeness.
2. Restricted-party screening and Compliance clearance.
3. Risk review/approval by the authorized decision-maker.
4. Customer master creation in FreshPortal.
5. Finance Director approval of credit limit and payment terms.

A customer must not trade until the required approvals and credit terms are recorded in the authoritative systems. A Salesforce CRM record or sales opportunity alone does not establish an approved ERP customer.

## 7. Opportunity, quotation and order management

### 7.1 Create and manage an opportunity

Create an opportunity for a genuine qualified commercial requirement. Capture customer/ERP reference where available, products, estimated quantity/value, destination, expected close date, owner, stage and next action. Keep stage changes supported by evidence and agreed definitions.

### 7.2 Prepare a quotation

Prepare the quote using approved commercial data and pricing rules. Validate:
- Customer approval and trading status.
- Product and quantity.
- Currency, destination and delivery assumptions.
- Approved credit/payment terms.
- Validity period and required approvals.

If quotation terms conflict with the approved customer credit/payment terms, place the quote/order on hold. Obtain Sales Director and Finance Director resolution before proceeding. Do not amend terms unilaterally.

### 7.3 Handover to FreshPortal

Once the required approvals are complete, follow the approved order-creation handoff. FreshPortal owns the authoritative order record. Capture the ERP order identifier and approved status reference in Salesforce. Check for an existing order before retrying a failed handoff to avoid duplicate orders.

## 8. Order fulfilment, LC, quality, delivery and finance visibility

### 8.1 LC acceptance and sourcing

Finance verifies LC acceptance using the authoritative bank/Finance/ERP source defined by the implementation. Only a valid accepted status may satisfy the sourcing prerequisite. Missing, pending, rejected, expired, discrepant or stale status means the order remains on hold. A CRM user-entered note is not sufficient proof.

### 8.2 Sourcing and production

Sourcing and production activities are managed in FreshPortal and relevant operational processes. Salesforce may display approved milestones and references but does not replace ERP inventory, procurement or production records.

### 8.3 Quality and batch release

For the same batch and version:
- QA Manager performs the independent quality review and records approval.
- Production Manager performs the separate production review and records approval.
- The two approvals must be from distinct authorized users.
- Missing, rejected or mismatched approvals prevent batch release.

Never use one person's approval twice or approve a different batch/version.

### 8.4 Delivery and completion

Record or view approved delivery milestones and supporting references. Keep the order status aligned to FreshPortal. Order Completed means fulfilment has reached its defined completion state; it does not mean the invoice has been paid.

### 8.5 Invoice and payment

FreshPortal/Finance remains authoritative for invoice issuance, payment receipt and financial reconciliation. Salesforce may show selected status/reference information. Do not mark an invoice paid or a payment reconciled based only on an order completion or dispatch update.

## 9. Security, privacy and acceptable use

- Use only your assigned account; never share credentials.
- Lock devices and sign out when finished, following company policy.
- Access only records needed for your role.
- Do not export customer data unless authorized.
- Do not store KYC/KYB evidence in personal drives or email folders.
- Do not copy sensitive data into free-text notes, case comments or broad communications.
- Report suspected unauthorized access, disclosure, phishing or data loss immediately through the approved incident route.
- Follow approved retention, privacy, data subject request and secure disposal processes.

## 10. Audit and record quality

Keep records factual, relevant, timely and professional. Record who made a decision, when, the outcome and an approved evidence reference. Do not overwrite history or backdate approvals. Corrections should follow the configured audit and data-correction process.

## 11. Getting help

For login/access issues, contact the Service Desk or CRM Administrator. For process decisions, contact the relevant Process Owner. For screening or sensitive evidence, contact Compliance. For credit, LC, invoice or payment questions, contact Finance. For production/quality release, contact QA or Production leadership. For integration or ERP transaction issues, contact the designated integration/ERP support team.

Use the incident process in the [Troubleshooting and Escalation Guide](03-Troubleshooting-and-Escalation-Guide.md). Do not bypass a control while waiting for support.

## 12. Document governance

This guide must be reviewed after approved process, Salesforce configuration, FreshPortal integration, policy or role changes. The Business Owner approves process content; Compliance/Security approves sensitive-data and control content; the Salesforce/Service Owner approves technical and support content.

**Implementation note:** Replace conceptual descriptions with verified screen names, screenshots, field labels, navigation steps and release-specific instructions only after a working Salesforce environment is configured and approved.
