# MindDon — Business Context and Company Overview

**Project reference:** MINDDON-CRM-001  
**Version:** 1.0  
**Status:** Simulated portfolio context — pending validation  
**Prepared by:** Project Business Analyst

> **Portfolio disclosure:** MindDon is a fictional medium-sized Kenyan flower and horticultural products exporter created for this portfolio case study. The profile below combines the established project scenario with clearly labelled assumptions to demonstrate business analysis practice. It must not be presented as verified information about a real company.

## 1. Executive overview

MindDon is modelled as a Kenyan horticultural exporter supplying flowers and related products to business customers, principally distributors and wholesale intermediaries in the United Kingdom and Europe.

The business model depends on developing trusted distributor relationships, confirming that prospective customers are commercially suitable, completing due diligence and credit approval, agreeing quotations and orders, and coordinating sourcing, quality, export, delivery, invoicing and payment.

The portfolio scenario describes supply from MindDon's own farms, qualified third-party growers and a monthly auction arrangement. This supply model creates dependencies across commercial, compliance, finance, production, quality and export activities.

## 2. Business profile

| Attribute | Portfolio scenario |
|---|---|
| Business name | MindDon |
| Industry | Flower and horticultural products export |
| Base market | Kenya |
| Customer model | Business-to-business (B2B) |
| Primary customer groups | UK and European distributors, wholesalers and intermediaries |
| Supply channels | Own farms, qualified third-party growers and monthly auction arrangement |
| Commercial relationship model | Distributor acquisition, qualification, onboarding and account development |
| Core value chain | Marketing and lead generation through customer onboarding, opportunity, order, fulfilment, invoicing and payment |
| Case-study status | Fictional / simulated |

The company size, turnover, workforce, legal structure, farm locations, export volumes, market share and customer counts are not established in the project evidence and are intentionally not invented.

## 3. Business model and value chain

MindDon's simulated value chain can be understood in six connected stages:

1. **Create market demand:** Marketing activity, trade fairs, referrals, digital channels, direct prospecting and agents/intermediaries generate potential distributor relationships.
2. **Acquire and qualify distributors:** Sales receives screened prospects, engages contacts, gathers questionnaire information and assesses commercial suitability.
3. **Approve customers:** Legal and Compliance complete KYC/KYB due diligence; risk classification and required approvals are completed; Finance creates the customer in FreshPortal and the Finance Director records the credit decision and payment terms.
4. **Convert opportunities into orders:** Sales prepares quotations, obtains Sales Director approval, validates purchase orders and hands complete order information to Finance for FreshPortal order creation.
5. **Source, fulfil and export:** Finance reviews the Letter of Credit (LC); Production coordinates supply and quality checks; Export manages documentation, dispatch and delivery acceptance.
6. **Invoice and collect:** Finance issues invoices, monitors settlement and reconciles actual payment receipt.

## 4. Operating environment and current systems

The existing simulated process documentation identifies a fragmented operating environment:

| Tool / platform | Current scenario role |
|---|---|
| Excel | Prospect and contact capture, quotation/order preparation and reporting |
| Email | Handover, follow-up, approvals and business communications |
| WhatsApp | Business communication; usage, record retention and controls require validation |
| Jotform | Distributor questionnaire and amendment history |
| SharePoint | KYC/KYB supporting evidence storage |
| FreshPortal ERP | Authoritative records for customer master, credit/payment terms, orders, production, inventory, procurement, suppliers, invoicing, credit notes and payment reconciliation |
| Salesforce Sales Cloud | Proposed future CRM layer only; not implemented in this case study |

The use of multiple tools creates a discovery question: how can MindDon improve customer and sales visibility without duplicating or undermining the ERP's authoritative records?

## 5. Business drivers and problem themes

The following themes are drawn from the documented process scenario and are framed as analysis findings to validate with business stakeholders:

- Prospect and contact information is captured and maintained in spreadsheets.
- Marketing-to-Sales and Sales Director-to-TSM handovers rely on email.
- Lead follow-up and management reporting require manual updates and consolidation.
- Distributor questionnaire completion and amendments take place in Jotform.
- Customer due diligence evidence is stored separately in SharePoint.
- Sales, customer approval, order processing and fulfilment span multiple teams and systems.
- Sales needs visibility of customer, opportunity and order progress while Finance and Operations retain control of ERP transactions.

These themes provide a rationale for investigating CRM-supported customer relationship management, workflow visibility, ownership, auditability and reporting. They do not, by themselves, prove that a particular Salesforce feature is the correct solution.

## 6. Business outcomes to explore

The BA should test whether the transformation can support the following outcomes:

- More consistent prospect capture, qualification and ownership.
- Clear accountability for follow-up and lead progression.
- Better visibility of distributor onboarding status and outstanding actions.
- Clear separation of commercial suitability, due diligence, risk approval and credit approval.
- Improved quotation and order handover controls.
- Better sales visibility of order and fulfilment milestones without moving ERP transaction ownership into CRM.
- More reliable management information and performance reporting.

Targets and baselines must be established through stakeholder discovery and available business data. No numerical benefits or improvement percentages are assumed in this pack.

## 7. Initial BA questions

Before requirements are defined, the BA should establish:

1. What are the business's strategic growth and customer priorities?
2. Which distributor segments and geographies matter most?
3. What does a successful distributor relationship look like?
4. Where are the greatest delays, rework, risks and information gaps across Lead-to-Cash?
5. Which roles own decisions and which roles execute activities?
6. Which data is authoritative in FreshPortal, Jotform, SharePoint and other tools?
7. What information should Sales see, and what information must remain controlled within Finance, Legal and Compliance?
8. What baseline measures are available to evaluate improvement?

## 8. Link to the detailed analysis

This business context leads into the P01–P05 process catalogue and the detailed AS-IS documentation. The next BA activity is to validate the business model and stakeholder assumptions, then confirm the current-state process boundaries and pain points before agreeing the future-state scope.
