# P03 — Qualified Distributor to Approved Customer (TO-BE Design)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Proposed working design — updated for confirmed business decisions; subject to remaining business, legal, security and technical validation  
**Process owner:** Legal / Compliance (due diligence); Finance (ERP customer master and credit)  
**Platform boundary:** Proposed Salesforce Sales Cloud + SharePoint + FreshPortal ERP

> MindDon is a fictional business in a simulated portfolio case study. This is a proposed design, not a live implementation. Salesforce edition, licences, custom-object availability, integration design and legal requirements must be validated before build.

## 1. Purpose

Provide a controlled, traceable route from a commercially qualified distributor (P02) to an approved customer that can proceed to the opportunity-to-order process (P04). The design keeps four distinct decisions separate:

1. Commercial suitability (P02).
2. KYC/KYB due-diligence clearance.
3. Risk-based business approval.
4. Credit limit and payment-term approval.

## 2. Design principles and system responsibilities

| Component | Proposed responsibility |
|---|---|
| Salesforce Sales Cloud | Track onboarding status, accountable roles, due-diligence milestones, risk category, decision outcomes, approval evidence references, FreshPortal customer ID and readiness for Sales |
| SharePoint | Store KYC/KYB documents and signed assessment evidence in controlled folders; Salesforce stores references/links only where permitted |
| FreshPortal ERP | Remain authoritative for customer master, unique customer ID, credit limit, payment terms and downstream order processing |
| Email / Microsoft 365 | Continue to support external evidence requests and formal notifications where required |

**Sensitive-data rule:** Do not copy identity documents, beneficial ownership evidence, bank details or full financial statements into Salesforce by default. Store them in SharePoint with role-based access and retain only the minimum approved metadata and document references in CRM. Legal, Compliance and the Data Protection function must approve the data model, access, retention and lawful basis.

**Implementation dependency:** A dedicated onboarding/due-diligence record may require a Salesforce custom object or an approved alternative. Confirm edition, licences, security model and integration constraints before selecting the final configuration.

## 3. Proposed end-to-end workflow

### Stage 1 — P02 handover and onboarding record
1. A distributor reaches P03 only after P02 commercial suitability is approved.
2. Salesforce receives or retains the qualified prospect record and creates/opens a P03 onboarding work item.
3. The record captures the accountable TSM, Sales Director, Legal and Compliance owners, date entered, source P02 reference and current stage.
4. The TSM remains the commercial relationship owner; Legal and Compliance own the due-diligence decision.

### Stage 2 — Evidence request and collection
5. Legal and Compliance confirm the evidence checklist applicable to the distributor and jurisdiction.
6. The TSM requests missing evidence from the distributor and records request date, response date and outstanding items in Salesforce.
7. The distributor supplies documents through the approved secure channel. Documents are stored in the appropriate SharePoint location.
8. The Sales Director reviews additional evidence obtained by the TSM before forwarding it to Legal and Compliance.
9. Salesforce records document names/types, SharePoint references, received status and reviewer; it does not hold the underlying sensitive document unless separately approved.

### Stage 3 — Joint due diligence
10. Legal and Compliance independently complete their checks and jointly determine the outcome:
   - **Pass:** required due diligence is complete and cleared.
   - **Further Verification Required:** more evidence or investigation is needed; the case remains open.
   - **Failed:** Legal and Compliance jointly reject the application.
11. Both Legal and Compliance sign the same assessment form. The signed form is stored in SharePoint and its reference, date and signatories are recorded in Salesforce.
12. For Further Verification Required, Legal/Compliance specify the outstanding evidence/checks. The TSM obtains additional evidence; the Sales Director reviews it before submission. Legal and Compliance reassess and update the outcome while preserving prior decisions and history.
13. A Failed outcome closes the P03 application as rejected. Salesforce records the joint decision and evidence reference; the CEO is notified. No CEO approval is required for this rejection.

### Stage 4 — Risk classification and approval
14. After due-diligence clearance, Legal, Compliance and Finance jointly determine the risk category: Standard, Medium or High. Record the category, rationale, participants and date.
15. **Standard / Medium:** route to the Sales Director for final approval.
16. **High:** route the signed assessment and risk rationale to the CEO for final approval, with advice from Legal and Compliance.
17. If the CEO does not approve a High-risk application, the application is automatically rejected. There is no further investigation or alternative approval route.
18. CEO approval cannot override legal or sanctions prohibitions or substitute for mandatory Legal/Compliance clearance.
19. If the Sales Director declines a Standard- or Medium-risk application, the application is rejected and closed. Record the decision, rationale, approver and date; retain the application and decision history.

### Stage 5 — FreshPortal customer creation and credit decision
20. Once required due-diligence clearance and risk approval are evidenced, Legal sends the formal instruction to Finance to create the customer in FreshPortal and complete the separate credit decision.
21. Finance searches FreshPortal for an existing customer using approved matching fields before creating a new record. Duplicate or uncertain matches are held for manual resolution; no duplicate customer is created.
22. Finance creates the customer master in FreshPortal. FreshPortal generates the unique customer ID.
23. The Finance Director separately approves the credit limit and customer payment terms. The CEO is informed; CEO approval is not required for this credit decision.
24. Customer creation and credit approval are separate milestones and may be completed as part of the same onboarding work package. The customer remains blocked from trading and order placement until the Finance Director's credit decision and terms are recorded. Customer creation alone does not confer trading authority.
25. Finance records the FreshPortal customer ID and approved credit/term decision in FreshPortal and sends the customer ID and terms to Sales.
26. The Sales Director notifies the TSM that the distributor is ready to place orders. Salesforce updates the onboarding status to **Approved Customer — Ready for P04** only when the FreshPortal customer ID, credit approval and terms, and all other mandatory gates are confirmed.

## 4. Proposed Salesforce status model

| Status | Meaning / entry condition |
|---|---|
| Qualified — Awaiting Onboarding | P02 suitability passed; P03 work item opened |
| Evidence Requested | Required evidence checklist issued |
| Evidence Under Review | Evidence received and being reviewed |
| Further Verification Required | Legal/Compliance jointly request more evidence/checks |
| Due Diligence Passed | Legal and Compliance jointly signed Pass |
| Due Diligence Failed | Legal and Compliance jointly signed Failed; application closed |
| Risk Assessment Pending | Due diligence passed; joint risk classification outstanding |
| Awaiting Sales Director Approval | Standard/Medium risk decision pending |
| Awaiting CEO Approval | High risk decision pending |
| Risk Approval Declined | Required approver declined; High-risk CEO decline is terminal rejection |
| Awaiting FreshPortal Setup | Required due-diligence and risk approvals complete; Legal instruction sent |
| FreshPortal Customer Created | Finance confirms customer ID |
| Credit Decision Pending | FreshPortal customer exists but Finance Director credit decision/terms are not yet recorded; trading remains blocked |
| Approved Customer — Ready for P04 | FreshPortal customer ID and required credit decision/terms confirmed; Sales notified |
| On Hold — Duplicate Check | Potential existing FreshPortal customer requires resolution |
| Rejected / Closed | Terminal rejection with reason and evidence recorded |

Status transitions must be controlled. Users should not be able to skip mandatory legal/compliance, risk or Finance gates.

## 5. Proposed data model

| Record / object | Key fields (illustrative) | System |
|---|---|---|
| Lead / Account / Contact | Company, contact, commercial qualification reference, owner | Salesforce |
| Distributor Onboarding | Onboarding ID, source Lead/Account, TSM, stage, dates, outcome, hold/rejection reason | Salesforce (custom object or validated alternative) |
| Evidence Register | Evidence type, requested/received dates, status, SharePoint link/reference, reviewer | Salesforce metadata + SharePoint documents |
| Due Diligence Assessment | Legal/Compliance outcomes, joint decision, signed-form reference, signatories, date | Salesforce metadata + SharePoint signed form |
| Risk Assessment | Standard/Medium/High, rationale, Legal/Compliance/Finance participants, decision date | Salesforce |
| Approval | Approval type, approver, outcome, date, comments/evidence reference | Salesforce |
| ERP Customer Reference | FreshPortal customer ID, creation confirmation date, integration status | Salesforce reference; FreshPortal authoritative |
| Credit Decision Reference | Finance Director decision, credit limit/terms reference, date, status | FreshPortal authoritative; minimum approved summary in Salesforce |

Avoid creating duplicate Account records during onboarding. The Lead-to-Account conversion point must be agreed with the business and designed to preserve the P02 history and prevent duplicate customers. Do not assume that conversion timing is settled by this design.

## 6. Automation and controls

- Create the P03 onboarding work item only when P02 commercial suitability is approved.
- Assign tasks to the relevant role and record ownership; do not treat the TSM as the due-diligence decision-maker.
- Require both Legal and Compliance sign-offs on the same final assessment before the due-diligence outcome can be Pass or Failed.
- Require a recorded joint risk classification by Legal, Compliance and Finance before approval routing.
- Route Standard/Medium to the Sales Director and High to the CEO.
- Block progression where due diligence has failed, required approvals are missing, or a legal/sanctions prohibition applies.
- On High-risk CEO decline, close the application as rejected and retain the decision history.
- Require a FreshPortal duplicate check before customer creation.
- Keep ERP customer ID, customer creation and credit approval as distinct fields/milestones.
- Set Ready for P04 only when the mandatory gates and Finance/Sales notifications are complete.
- Maintain audit history for status changes, approvals, evidence references and integration errors.
- Alert the responsible owner when a task is outstanding; target timeframes are not yet defined and must not be hard-coded.

## 7. Integration boundary

The proposed integration exchanges only agreed minimum data:
- Salesforce to FreshPortal: approved customer-creation instruction and agreed customer master fields, after required gates.
- FreshPortal to Salesforce: customer ID, creation outcome and selected status/credit summary fields, subject to data governance approval.
- SharePoint: secure evidence repository; Salesforce holds controlled links/references only.

FreshPortal remains authoritative for customer master and credit/terms. Integration error handling, retry, reconciliation, duplicate matching, API permissions and monitoring require detailed design by the appointed implementation partner and IT Manager. No sandbox is currently available; a safe test strategy is a prerequisite to build and UAT.

## 8. Acceptance criteria — high-level

1. A P03 onboarding record cannot be opened as eligible unless P02 suitability is approved.
2. The record identifies the TSM and the Legal/Compliance owners.
3. Evidence requests, receipt and SharePoint references are traceable.
4. Due diligence cannot be marked Pass or Failed without both Legal and Compliance sign-off on the same assessment.
5. Further Verification Required keeps the application open and records outstanding checks.
6. Failed due diligence closes the application and records CEO notification, without requiring CEO approval.
7. Risk classification records joint input from Legal, Compliance and Finance.
8. Standard/Medium risk routes to Sales Director; High risk routes to CEO.
9. High-risk CEO decline results in rejection; no bypass or override is available.
10. Legal/sanctions prohibitions block progression regardless of business approval.
11. Finance cannot create a duplicate FreshPortal customer.
12. Finance Director credit approval is recorded separately from risk approval and customer creation.
13. Ready for P04 is unavailable until the required customer and credit milestones are confirmed and Sales is notified.
14. The process retains an auditable history of decisions and changes.

## 9. Open decisions and validation

| ID | Decision / question | Owner |
|---|---|---|
| P03-OD-01 | Objective criteria and thresholds for Standard, Medium and High risk | Legal, Compliance, Finance |
| P03-OD-02 | Ownership and target timeframes for Further Verification Required cases | Legal, Compliance, Sales |
| P03-OD-03 | Objective criteria and thresholds for Standard, Medium and High risk | Legal, Compliance, Finance |
| P03-OD-04 | Ownership and target timeframes for Further Verification Required cases | Legal, Compliance, Sales |
| P03-OD-05 | Lead conversion timing and duplicate Account prevention | Sales, Finance, CRM partner |
| P03-OD-06 | Mandatory customer fields and duplicate matching rules in FreshPortal | Finance / IT |
| P03-OD-07 | SharePoint access, retention, lawful basis and evidence-link permissions | Legal / Compliance / Data Protection / IT |
| P03-OD-08 | Applicable AML/KYC/KYB, sanctions and import/trading requirements by jurisdiction | Legal / Compliance |
| P03-OD-09 | Salesforce edition, licences, custom-object and approval capability | IT / CRM partner |
| P03-OD-10 | Integration test approach given no FreshPortal sandbox | IT / CRM partner |
| P03-OD-11 | Whether any credit decision summary can be displayed in Salesforce | Finance / Data Protection |
| P03-OD-12 | Whether and how external auditors access evidence and record findings | Legal / Compliance |

## 10. Delivery note

This is a proposed process and solution design, not an implementation specification. Before configuration, confirm the open decisions, Salesforce licensing and security, SharePoint permissions, FreshPortal API contracts, data protection controls and test environment. Keep P03 distinct from P02 commercial qualification and P04 quotation/order approval.
