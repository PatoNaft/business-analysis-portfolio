# MindDon — Organisational Structure and Functional Responsibilities

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Simulated role-based structure — pending validation

> **Portfolio disclosure:** This is a proposed organizational model for a fictional business. It is not a verified MindDon organization chart, employee list, reporting hierarchy or headcount. Existing process documents identify several decision-making roles; where the precise reporting line is not evidenced, the chart is illustrative and must be validated.

## 1. Purpose

The BA uses an organizational view to understand who performs work, who owns processes, who makes decisions, where handovers occur and which stakeholders need to be involved in discovery.

The model below is role-based. It deliberately avoids inventing employee names or headcount.

## 2. Illustrative organizational structure

The chart groups roles into functional areas for discovery. The exact reporting lines and whether some roles are combined or separate are open validation points.

```mermaid
flowchart TB
    CEO["CEO / Managing Director<br/>Executive sponsor and business authority"]
    CEO --> COMM["Commercial function"]
    CEO --> FIN["Finance function"]
    CEO --> LEGAL["Legal function"]
    CEO --> COMP["Compliance function"]
    CEO --> PROD["Production function"]
    CEO --> EXPORT["Export function"]

    COMM --> MKT["Marketing Director and Marketing Team"]
    COMM --> SALES["Sales Director"]
    SALES --> TSM["Territory Sales Managers (TSMs)"]

    FIN --> FD["Finance Director"]
    FIN --> FINOPS["Finance operations<br/>Customer setup, order processing, invoicing and reconciliation"]

    LEGAL --> LEGALOPS["Legal review and due diligence"]
    COMP --> COMPOPS["Compliance review and due diligence"]

    PROD --> SOURCING["Sourcing and production coordination"]
    PROD --> QA["Quality inspection and release"]

    EXPORT --> EXPORTOPS["Export documentation, dispatch and delivery coordination"]
```

**Interpretation:** The chart is a functional grouping for the case study. It does not assert that each box is a separate department, that all roles report directly to the CEO, or that this is MindDon's actual management structure. The existing process documents establish responsibilities and decision authorities more reliably than reporting lines.

## 3. Functional responsibilities and project relevance

| Function / role | Responsibilities evidenced or proposed in the scenario | Relevance to CRM discovery |
|---|---|---|
| CEO / Managing Director | Executive authority; final approval for specified commercial rejection and high-risk decisions. Exact title and wider remit require validation. | Strategic direction, sponsorship, escalation and executive decisions. |
| Marketing Director | Oversees marketing activity and receives campaign/event reporting. | Lead sources, campaign reporting and marketing-to-sales handover. |
| Marketing Team | Generates prospects, screens contacts, captures company/contact details and prepares follow-up information. | Lead capture, source attribution, organization/contact data and handover. |
| Sales Director | Allocates distributor prospects to TSMs; manages follow-up escalation; participates in suitability decisions; approves every quotation; exercises specified approval authority. | Lead ownership, qualification, escalation, opportunity and quotation controls. |
| Territory Sales Managers | Own assigned distributor relationships, initial engagement, questionnaire follow-up, suitability assessment, quotation preparation and customer communications. | Daily CRM users; lead, account, contact, activity and opportunity workflows. |
| Legal | Joint KYC/KYB due diligence with Compliance; participates in risk classification and legal clearance. | Controlled due-diligence status and evidence references; restricted access. |
| Compliance | Joint KYC/KYB due diligence with Legal; participates in risk classification and clearance. | Compliance workflow, evidence status, risk and audit requirements. |
| Finance Director | Approves customer credit limits and payment terms; participates in specified reconsideration decisions. | Credit decision status and separation of commercial terms from customer credit terms. |
| Finance operations | Checks customer records, creates customers and orders in FreshPortal, issues invoices and reconciles payments. | ERP handoffs, customer/order references and finance status visibility. |
| Production | Plans sourcing and production; coordinates supply and quality checks. | Agreed operational milestone visibility; ERP remains authoritative. |
| Export Manager / Export function | Coordinates export documentation and dispatch; confirms receipt and acceptance; updates operational completion in FreshPortal. | Delivery milestone visibility and handover to Finance. |

## 4. Decision authorities to preserve

The process documentation distinguishes responsibilities that should not be collapsed into a generic approval workflow:

- Sales Director allocates each distributor prospect to one TSM.
- Sales Director approves every quotation, regardless of value.
- Commercial rejection is recommended by the Sales Director and requires CEO final approval.
- Legal and Compliance jointly conduct KYC/KYB due diligence and sign the same assessment.
- Legal, Compliance and Finance jointly determine risk classification.
- Standard/medium-risk cases require Sales Director final approval; high-risk cases require CEO approval, advised by Legal and Compliance.
- Finance creates the customer in FreshPortal after required clearance.
- Finance Director separately approves customer credit limits and payment terms.
- Finance reviews and accepts the Letter of Credit before Production begins sourcing.
- Finance creates the FreshPortal order after checking the approved quotation and purchase order.

These are process-specific authorities from the simulated process baseline. They should be validated with the relevant business owners before solution configuration.

## 5. Cross-functional handovers

| Handover | From | To | Information / outcome |
|---|---|---|---|
| Screened prospect | Marketing | Sales Director | Company/contact details and follow-up plan |
| Lead assignment | Sales Director | TSM | Distributor assigned to one accountable TSM |
| Commercially suitable prospect | Sales / TSM | Legal and Compliance | Prospect ready for due diligence |
| Cleared customer | Legal / Compliance | Finance | Instruction and evidence to create customer in FreshPortal |
| Approved customer and credit decision | Finance | Sales / TSM | FreshPortal customer reference and trading readiness |
| Approved quotation and PO | TSM / Sales Director | Finance | Documents and checks for FreshPortal order creation |
| LC accepted | Finance | Production | Authority to begin sourcing |
| Delivery acceptance | Export | Finance | Trigger for invoicing and payment monitoring |

## 6. Organizational questions for discovery

1. Does the CEO and Managing Director refer to the same role in the business?
2. Which roles report to the CEO, and which functions sit under a Commercial or Operations Director?
3. Is Marketing organizationally separate from Sales?
4. Who is the formal owner of the end-to-end Lead-to-Cash process?
5. Are Legal and Compliance separate functions, and who resolves disagreement?
6. Which Finance role performs customer creation, credit approval, order creation, invoicing and reconciliation?
7. Who owns customer service and post-delivery claims?
8. Who is accountable for data quality, CRM administration and reporting?
9. Which approval decisions require delegation-of-authority documentation?

**BA checkpoint:** Confirm the organizational chart, role definitions, process owners and decision authorities with the executive sponsor and department representatives. Do not configure role hierarchy, sharing rules or approval routing from this illustrative chart alone.
