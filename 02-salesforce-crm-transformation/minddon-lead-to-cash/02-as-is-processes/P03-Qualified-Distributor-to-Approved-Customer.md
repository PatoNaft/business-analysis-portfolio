# P03 — Qualified Distributor to Approved Customer (AS-IS)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.3  
**Status:** Draft — pending business validation  
**Process owner:** Legal / Compliance (joint due diligence); Finance (customer master)  
**Date:** 11 December 2026

> MindDon is a fictional business in a simulated portfolio case study. This is a discovery-based current-state draft, not a live client process or implemented CRM workflow.

## 1. Purpose and boundary
Documents the transition from a commercially suitable distributor (P02) through KYC/KYB, risk assessment and approval, customer master creation in FreshPortal, credit approval and notification to Sales.

**Trigger:** P02 commercial suitability is passed.  
**End:** Required due-diligence/risk approvals are complete, the customer record exists in FreshPortal, and Sales is notified of the customer ID and approved terms.

## 2. Participants
| Role | Current responsibility |
|---|---|
| TSM | Obtains additional evidence from distributor when requested |
| Sales Director | Coordinates background checks with Legal/Compliance; reviews additional evidence before forwarding |
| Legal | Conducts KYC/KYB jointly with Compliance; signs assessment; instructs Finance after clearance |
| Compliance | Conducts KYC/KYB jointly with Legal; signs assessment |
| Finance | Participates in risk classification; checks for existing customer; creates customer in FreshPortal |
| Finance Director | Final authority for customer credit limit and payment terms |
| CEO | Final approval for high-risk applications; informed of failed due-diligence rejection and credit decision |
| FreshPortal | Authoritative customer master; generates customer ID |

## 3. Due-diligence information and checks
Standard evidence includes company registration certificate, tax/VAT registration, directors' details, beneficial ownership information, registered business address evidence, relevant trading licences/permits and financial statements.

Checks may cover office locations, years in service, credit history, revenue, expected volumes, product varieties/requirements, licences and relevant European standards/import licences, and storage capacity. Legal/Compliance may use external auditors. Legal must determine which AML/KYC/KYB frameworks apply; this document does not assume every UK or European framework applies directly to the Kenyan business.

Supporting documents are stored in SharePoint. The signed assessment form and email confirmation evidence the due-diligence outcome. Legal and Compliance sign the same assessment form.

## 4. Detailed AS-IS process

### 4.1 Handover and checks
1. A prospect that passes P02 commercial suitability enters formal due diligence.
2. The Sales Director works with Legal and Compliance to coordinate distributor background checks.
3. Legal and Compliance identify required checks and supporting evidence. External auditors may be used.
4. The TSM obtains additional evidence from the distributor when requested.
5. The Sales Director reviews and approves additional evidence before forwarding it to Legal and Compliance.

### 4.2 KYC/KYB outcome
6. Legal and Compliance jointly conduct KYC/KYB.
7. The outcome is Pass, Further Verification Required or Failed.
8. Where further verification is required, the TSM obtains requested information. The Sales Director reviews and approves it before forwarding it to Legal and Compliance for continued assessment.
9. Legal and Compliance jointly determine the final outcome and both sign the same assessment form.
10. Where the final outcome is Failed, Legal and Compliance jointly reject the application. The CEO is informed; CEO approval is not required. The process ends for the applicant.
11. A Further Verification Required case remains in due diligence until resolved. Detailed ownership and timeframes remain open.

### 4.3 Risk classification and approval
12. Legal, Compliance and Finance jointly determine risk classification: standard, medium or high.
13. Standard- and medium-risk applications require final approval by the Sales Director.
14. High-risk applications require final approval by the CEO, advised by Legal and Compliance. The CEO receives the signed assessment form.
15. If the CEO does not approve a high-risk application, it is automatically rejected; no further investigation or alternative route is undertaken.
16. CEO approval cannot override legal or sanctions prohibitions or replace mandatory legal or compliance clearance.
17. Evidence and handling of a Sales Director non-approval for standard/medium cases require validation.

### 4.4 FreshPortal customer creation and credit approval
18. Following required due-diligence clearance and risk approval, Legal instructs Finance to create the customer in FreshPortal.
19. Finance checks FreshPortal for an existing customer before creating a new record. Customer records must be unique.
20. Customer master details include registered company name and registration number, country, business address, tax/VAT number, contact details, bank details, credit assessment and approved payment terms.
21. The Finance Director has final authority to approve the credit limit and customer payment terms. The CEO is informed; this is notification, not approval.
22. Customer creation and Finance Director credit approval are separate milestones. The customer must remain blocked from trading and order placement until the Finance Director's credit decision and approved terms are recorded. Customer creation alone does not confer trading authority.
23. FreshPortal generates the customer ID. Finance emails the ID and approved terms to Sales.
24. The Sales Director notifies the responsible TSM that the distributor is ready to place orders.

## 5. Key decisions and controls
| Decision/control | Authority or rule |
|---|---|
| Final due-diligence outcome | Legal and Compliance jointly decide and sign |
| Failed due diligence | Legal and Compliance jointly reject; CEO informed |
| Risk classification | Legal, Compliance and Finance jointly determine |
| Standard/medium risk | Sales Director final approval |
| High risk | CEO final approval, advised by Legal and Compliance |
| High-risk non-approval | Automatic rejection |
| Legal/sanctions restrictions | CEO approval cannot override prohibitions or mandatory clearance |
| Customer uniqueness | Finance checks FreshPortal before creation |
| Credit limit/payment terms | Finance Director final authority; CEO informed |
| Customer master | FreshPortal is authoritative and generates customer ID |

## 6. Candidate data
Due-diligence case; evidence register and SharePoint references; assessment and joint sign-off; further-verification requests and responses; risk classification and rationale; approval decision/evidence; FreshPortal customer ID and customer master fields.

Sensitive identity and financial evidence should remain in an appropriately secured repository. Whether any such documents or sensitive attributes should be replicated into a future CRM requires data-protection and security assessment.

## 7. Handoffs
- **From P02:** commercially suitable prospect and assessment evidence.
- **To Finance:** Legal instruction following required clearance and risk approval.
- **To Sales:** FreshPortal customer ID and approved terms.
- **To P04:** distributor is ready to place orders.

## 8. Candidate rules and requirements
P03 candidate rules: MND-BR-105–119. Candidate requirements: MND-REQ-081–092. See the P03–P05 addendum in the registers folder.

## 9. Open questions
- What objective criteria define standard, medium and high risk?
- Who owns Further Verification Required cases and what are the target timeframes?
- What happens if the Sales Director does not approve a standard/medium-risk application?
- What evidence and rationale must be retained for each approval?
- What are SharePoint retention periods and access permissions?
- What FreshPortal status, permissions or operational control will ensure a newly created customer remains blocked from trading until the Finance Director's credit decision and terms are recorded?
- How does Finance handle a duplicate or conflicting FreshPortal record?
- Which customer fields are mandatory and how are they validated?
- What evidence of clearance is required before Legal instructs Finance?

## 10. Validation note
Commercial suitability (P02), due-diligence clearance (P03), risk-based approval (P03) and credit limit/payment-term approval (P03) are separate decisions and must not be collapsed into one generic customer-approval gateway.
