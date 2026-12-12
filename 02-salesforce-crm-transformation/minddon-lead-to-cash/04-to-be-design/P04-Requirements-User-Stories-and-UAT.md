# P04 — Requirements, User Stories and UAT

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Approved working baseline — subject to future business and technical review  
**Related design:** [P04 TO-BE Process Design](P04-Opportunity-to-Order-TO-BE.md)

> MindDon is a fictional simulated portfolio case study. These requirements describe the approved working design for a simulated portfolio workflow, not a live implementation. UAT scenarios are planned test cases; they are not evidence that a system has been built or tested. The P04 requirement IDs are maintained within this process-level specification for traceability. Cross-register alignment and any implementation-level refinement remain subject to future review.

## 1. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| P04-FR-001 | The solution shall allow an Opportunity to be created only against a P03-approved customer Account. | Must |
| P04-FR-002 | The Opportunity shall retain the Account's FreshPortal customer ID reference. | Must |
| P04-FR-003 | The solution shall capture customer requirement date, product variety/grade, quantity and requested timing. | Must |
| P04-FR-004 | The solution shall record the Opportunity owner/TSM, stage, expected close date and agreed pipeline fields. | Must |
| P04-FR-005 | The solution shall support capture of availability or delivery-date estimates with source and date where provided. | Should |
| P04-FR-006 | The solution shall record quote line items, currency, unit price, quantity, discounts, validity and quotation-specific terms. | Must |
| P04-FR-007 | The solution shall retain quotation versions and identify the exact version submitted for approval. | Must |
| P04-FR-008 | Every quotation version intended for issue shall be routed to the Sales Director for approval. | Must |
| P04-FR-009 | The solution shall prevent an unapproved quotation version from being issued to the distributor. | Must |
| P04-FR-010 | The solution shall record Sales Director approver, decision, date and approved quote version. | Must |
| P04-FR-011 | The solution shall place the quote/order on hold when quotation-specific payment terms conflict with approved customer credit/payment terms, route the discrepancy to the Sales Director and Finance Director, and prevent progression until an authorised resolution is recorded. | Must |
| P04-FR-012 | The solution shall record quotation issue date, version and validity communicated to the distributor. | Must |
| P04-FR-013 | The solution shall record distributor PO reference, date and document reference. | Must |
| P04-FR-014 | The solution shall support TSM validation of PO line items, quantities, prices, currency and relevant terms against the applicable approved quotation. | Must |
| P04-FR-015 | The solution shall record PO match, discrepancy, correction action and validation outcome. | Must |
| P04-FR-016 | A PO discrepancy shall prevent successful progression to Finance-verified order pack status. | Must |
| P04-FR-017 | The solution shall retain references to original and corrected PO/quotation versions. | Must |
| P04-FR-018 | The solution shall link the existing Excel order sheet to the Opportunity, approved quotation version and PO. | Must |
| P04-FR-019 | The solution shall record submission of the order pack to Finance. | Must |
| P04-FR-020 | Finance shall be able to record the three-way check outcome for order sheet, approved quotation and distributor PO. | Must |
| P04-FR-021 | Finance shall be able to return an order pack with a reason for correction and record resubmission. | Must |
| P04-FR-022 | The solution shall prevent the order pack being marked Finance Verified until all three documents agree. | Must |
| P04-FR-023 | The solution shall record confirmation that Finance created the order in FreshPortal. | Must |
| P04-FR-024 | The solution shall record the FreshPortal order reference and creation date against the Opportunity. | Must |
| P04-FR-025 | The solution shall notify or make the ERP order reference available to the TSM for distributor confirmation. | Should |
| P04-FR-026 | The solution shall record the TSM's order confirmation to the distributor and confirmation date. | Should |
| P04-FR-027 | The solution shall link the confirmed ERP order to the P05 fulfilment handoff. | Must |
| P04-FR-028 | The solution shall maintain an audit history of quote versions, approvals, PO validation, Finance checks and ERP order reference updates. | Must |
| P04-FR-029 | The solution shall not create or represent Salesforce as the authoritative order master. | Must |
| P04-FR-030 | The solution shall not indicate sourcing/production is authorised solely because the P04 order is created. | Must |

## 2. Non-functional and integration requirements

| ID | Requirement |
|---|---|
| P04-NFR-001 | Opportunity, quote and approval records shall be accessible only to authorised users according to an approved role model. |
| P04-NFR-002 | Quote and PO documents shall be stored or linked using an approved document access and retention policy. |
| P04-NFR-003 | Approval and version history shall be auditable and protected from unauthorised alteration. |
| P04-NFR-004 | FreshPortal shall remain authoritative for customer master and sales order records. |
| P04-NFR-005 | FreshPortal order creation integration shall use approved credentials, least privilege, error logging and reconciliation controls. |
| P04-NFR-006 | The process shall prevent duplicate ERP order creation on retry or repeated submission, subject to API capability and agreed idempotency design. |
| P04-NFR-007 | The design shall be testable without creating unintended live orders; IT must approve the test approach because no sandbox is currently available. |
| P04-NFR-008 | Salesforce edition, licences, quote functionality, approval routing and version handling shall be confirmed before configuration. |
| P04-NFR-009 | Required quote, order and customer fields shall be validated for completeness and agreed formats. |
| P04-NFR-010 | Integration failures shall be visible to authorised users and must not display false order-creation success. |

## 3. User stories and acceptance criteria

### US-P04-01 — Capture a customer opportunity
**As a** TSM, **I want** to record an approved customer's product requirement, **so that** the potential sale is visible and managed.

- Given a customer has not completed P03, when a TSM attempts to create an active Opportunity, then the system prevents progression.
- Given the customer is approved, when the Opportunity is created, then it links to the correct Account and FreshPortal customer ID.
- Given requirement details are entered, when saved, then product variety/grade, quantity and requested timing are retained.

### US-P04-02 — Prepare and approve a quotation
**As a** TSM, **I want** to prepare a quotation and submit it to the Sales Director, **so that** only approved commercial offers reach distributors.

- Given a draft quote is ready, when submitted, then it routes to the Sales Director.
- Given the Sales Director has not approved the current version, when the TSM attempts to issue it, then the system blocks issue.
- Given the Sales Director approves a version, when approval is recorded, then the approver, date and exact version are retained.

### US-P04-03 — Check quotation terms
**As a** Finance/Sales user, **I want** quotation-specific payment terms checked against approved customer terms, **so that** conflicting commitments are resolved.

- Given quote terms conflict with approved customer terms, when the quote is reviewed, then the quote/order is held, the discrepancy is routed to the Sales Director and Finance Director, and progression remains blocked until an authorised resolution is recorded.
- Given the conflict is resolved by authorised business decision-makers, when the resolution is recorded, then the quote can continue through approval.

### US-P04-04 — Validate the customer PO
**As a** TSM, **I want** to compare the distributor PO with the approved quotation, **so that** the order pack reflects the accepted offer.

- Given the PO matches the applicable approved quote, when validation is recorded, then the order pack can be prepared.
- Given a discrepancy exists, when validation is recorded, then the PO is marked as discrepant and cannot proceed as matched.
- Given a new quote version is required, when revised, then the revised version must be approved before issue.

### US-P04-05 — Complete Finance three-way verification
**As a** Finance user, **I want** to compare the Excel order sheet, approved quotation and distributor PO, **so that** only consistent order details are entered into FreshPortal.

- Given the three documents agree, when Finance records the check, then the order pack becomes Finance Verified.
- Given a mismatch or missing field exists, when Finance records the check, then the pack is returned with a reason and cannot be marked Finance Verified.
- Given corrections are made, when the pack is resubmitted, then the new check result and history are retained.

### US-P04-06 — Record the ERP order
**As a** Finance user, **I want** the FreshPortal order reference linked to the Opportunity, **so that** Sales can trace the order in the ERP.

- Given Finance verification has passed, when Finance creates the order in FreshPortal, then the ERP order reference and creation date are recorded.
- Given integration or ERP creation fails, when the result is received, then Salesforce does not display a successful order status.

### US-P04-07 — Confirm and hand over the order
**As a** TSM, **I want** to confirm the ERP order to the distributor and hand it to P05, **so that** fulfilment can begin through the established process.

- Given the ERP order reference is available, when the TSM confirms the order, then the confirmation date and reference are recorded.
- Given the order is confirmed, when P04 is completed, then the record is ready for P05 but does not imply LC acceptance or sourcing authorisation.

## 4. UAT scenarios

| Test ID | Scenario | Expected result |
|---|---|---|
| P04-UAT-001 | Create Opportunity for customer not approved in P03 | Active Opportunity progression is blocked |
| P04-UAT-002 | Create Opportunity for approved customer | Opportunity links to correct Account and ERP customer ID |
| P04-UAT-003 | Enter customer requirement details | Required product, quantity and timing data are retained |
| P04-UAT-004 | Prepare draft quotation | Quote fields and line items are saved |
| P04-UAT-005 | Submit quote for approval | Quote routes to Sales Director |
| P04-UAT-006 | Attempt to issue unapproved quote | Issue is blocked |
| P04-UAT-007 | Approve quote version | Approver, date and exact version are recorded |
| P04-UAT-008 | Amend a quote after approval | New version is created and routed for approval |
| P04-UAT-009 | Quote terms conflict with approved customer terms | Quote/order is held; discrepancy is routed to Sales Director and Finance Director; progression remains blocked until resolution is recorded |
| P04-UAT-010 | Issue approved quotation | Issued version, date and validity are recorded |
| P04-UAT-011 | Record distributor PO | PO reference/date/document reference are retained |
| P04-UAT-012 | PO matches approved quote | TSM records match and pack can proceed |
| P04-UAT-013 | PO quantity or price differs from quote | Discrepancy is recorded; progression is blocked |
| P04-UAT-014 | Revised quote required for PO discrepancy | New quote version requires approval before issue |
| P04-UAT-015 | Link Excel order sheet to quote and PO | Order pack references all required documents |
| P04-UAT-016 | Submit order pack to Finance | Finance review status and submission date are recorded |
| P04-UAT-017 | Finance finds mismatch in three-way check | Pack returned with reason; not Finance Verified |
| P04-UAT-018 | Finance verifies all three documents agree | Order pack becomes Finance Verified |
| P04-UAT-019 | Attempt ERP order creation before Finance verification | Order creation handoff is blocked |
| P04-UAT-020 | FreshPortal order creation succeeds | ERP order reference and date are recorded |
| P04-UAT-021 | FreshPortal order creation fails | No false success status; error is visible |
| P04-UAT-022 | Retry an order-creation request | Duplicate order is prevented or held for reconciliation according to integration design |
| P04-UAT-023 | TSM confirms order to distributor | Confirmation date/reference are recorded |
| P04-UAT-024 | Complete P04 handoff | P05 handoff is available with ERP order reference |
| P04-UAT-025 | Check P04 completion status | It does not imply LC acceptance or sourcing authorisation |
| P04-UAT-026 | Review audit history | Quote, approval, PO, Finance and ERP reference history is traceable |
| P04-UAT-027 | Unauthorised user attempts to approve quotation | Access/approval is denied |
| P04-UAT-028 | Review customer credit terms versus quotation terms | Quote/order is held; discrepancy is routed to Sales Director and Finance Director; progression remains blocked until resolution is recorded |

## 5. Traceability summary

| Process control / outcome | Requirements | UAT |
|---|---|---|
| Approved customer and opportunity | FR-001–005 | 001–003 |
| Quote preparation, approval and versioning | FR-006–010, FR-012 | 004–008, 010 |
| Customer terms check | FR-011 | 009, 028 |
| PO receipt and validation | FR-013–017 | 011–014 |
| Order pack and Finance three-way check | FR-018–022 | 015–018 |
| ERP order creation and reference | FR-023–025, NFR-004–007, NFR-010 | 019–022 |
| TSM confirmation and P05 handoff | FR-026–027, FR-030 | 023–025 |
| Audit and access controls | FR-028, NFR-001–003, NFR-008–009 | 026–027 |

## 6. Test execution and sign-off

- **Business UAT owner:** Sales Director / Business Owner.
- **Participants:** TSM, Sales Director, Finance, Production (for date/availability inputs) and IT.
- **BA support:** prepare scenarios, facilitate UAT, capture evidence, maintain traceability, log defects and coordinate retesting.
- **Acceptance:** Sales validates opportunity/quotation/PO controls; Finance validates three-way verification and ERP order creation; IT validates integration/security; Production validates availability/date information.
- **Environment:** no FreshPortal sandbox is currently available. IT and the implementation partner must agree a safe test approach before any live order creation or API test.
- **Exit:** all Must requirements tested; critical/high defects resolved or formally accepted; evidence retained; business owners sign UAT.

## 7. Dependencies and exclusions

- Approved P03 customer and FreshPortal customer ID.
- Agreed opportunity stages and mandatory customer requirement fields.
- Approved quotation template, version control and Sales Director approval route.
- Confirmed control: conflicting quotation-specific and Finance Director-approved customer terms place the quote/order on hold pending resolution by the Sales Director and Finance Director. Detailed workflow and evidence remain subject to validation.
- Confirmed Excel order sheet and Finance exception/rework process.
- FreshPortal order API, duplicate prevention/idempotency, error handling and test strategy.
- Confirmed Salesforce edition/licences and standard/custom configuration.

P04 does not authorise sourcing, production, quality release, shipment, invoicing or payment. Those activities are addressed in P05.
