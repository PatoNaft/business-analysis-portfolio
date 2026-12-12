# P05 — Requirements, User Stories, Acceptance Criteria and UAT

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Proposed working baseline — subject to business and technical validation  
**Related process design:** [P05 TO-BE Process Design](P05-Order-to-Delivery-Invoice-and-Payment-TO-BE.md)  
**Related process map:** [P05 TO-BE BPMN — editable Draw.io](P05-Order-to-Delivery-Invoice-and-Payment-TO-BE.drawio)

> **Portfolio disclosure:** MindDon is fictional and the scenario is simulated. These are proposed requirements and planned UAT scenarios; they are not evidence of a configured Salesforce solution, a live FreshPortal integration or tests executed against a production system.

## 1. Purpose and scope

This document translates the P05 TO-BE workflow into testable requirements, user stories, acceptance criteria and a planned UAT catalogue. P05 covers the P04 order hand-off through LC acceptance, sourcing, production, inspection, quality release, export, delivery acceptance, invoicing, payment reconciliation and claims/credit-note processing.

FreshPortal remains the system of record for ERP and financial transactions. Salesforce is a proposed CRM visibility, communication and follow-up layer. The precise integration approach, FreshPortal capability, document repository, access model and automation must be validated.

## 2. Requirement conventions and priorities

- **High:** required to preserve a material process, financial, quality or audit control.
- **Medium:** useful operational capability; final priority subject to stakeholder review.
- Existing candidate IDs MND-REQ-105–124 are retained from the P03–P05 requirements addendum. Additional non-functional requirements use MND-REQ-125–134.
- Requirement status remains **Proposed — pending validation**. No stakeholder approval is implied.

## 3. Functional requirements

| ID | Requirement | Type | Priority |
|---|---|---|---|
| MND-REQ-105 | Record LC reference, amount, currency, dates, banks and documentary conditions against the relevant FreshPortal order. | Data | High |
| MND-REQ-106 | Record Finance LC review, acceptance/rejection, discrepancies and re-verification history, including decision-maker and timestamp. | Workflow/Audit | High |
| MND-REQ-107 | Prevent sourcing authorisation until Finance accepts the required LC and records the acceptance in FreshPortal. | Workflow/Control | High |
| MND-REQ-108 | Record sourcing plans, own-farm allocation and proposed external grower/auction allocations against the order. | Data/Workflow | High |
| MND-REQ-109 | Record Production Manager approval of sourcing plans and all external sourcing allocations. | Workflow/Audit | High |
| MND-REQ-110 | Record batch inspection results, quality failures, corrective action and links between rejected and replacement batches. | Data/Audit | High |
| MND-REQ-111 | Record QA Manager and Production Manager quality-release approvals separately, including evidence and timestamps. | Workflow/Audit | High |
| MND-REQ-112 | Require replacement batches to complete applicable inspection and release steps; approval of a rejected batch must not transfer to its replacement. | Workflow/Control | High |
| MND-REQ-113 | Record export documentation references, applicable phytosanitary evidence and dispatch authorisation. | Data/Audit | High |
| MND-REQ-114 | Record the agreed Incoterm and named place for each order/shipment. | Data | High |
| MND-REQ-115 | Track shipment milestones, ETA and relevant cold-chain or delivery exceptions. | Functional/Reporting | High |
| MND-REQ-116 | Record distributor receipt and acceptance evidence before operational order completion. | Workflow/Audit | High |
| MND-REQ-117 | Distinguish operational order completion from invoice issuance and payment settlement. | Data/Workflow | High |
| MND-REQ-118 | Record invoice reference, issue date, amount, currency and payment terms against the order. | Data/Integration | High |
| MND-REQ-119 | Record bank receipt and Finance reconciliation evidence before marking payment reconciled. | Data/Audit | High |
| MND-REQ-120 | Provide visibility of outstanding LC settlement and overdue follow-up activity for authorised users. | Reporting | High |
| MND-REQ-121 | Record Finance Director decisions to restrict new orders, including rationale, affected customer, effective date and communication to relevant users. | Workflow/Audit | High |
| MND-REQ-122 | Record product/delivery claims, supporting evidence, affected order/shipment/batch and QA validation outcome. | Functional/Audit | Medium |
| MND-REQ-123 | Record Sales Director credit-note authorisation and the resulting FreshPortal credit-note reference. | Workflow/Audit | High |
| MND-REQ-124 | Maintain distinct events for LC acceptance, sourcing authorisation, quality release, order completion, invoice issuance and payment reconciliation. | Data/Workflow | High |

### 3.1 Proposed non-functional requirements

| ID | Requirement | Category | Priority |
|---|---|---|---|
| MND-REQ-125 | Restrict LC review/acceptance, payment reconciliation, quality release, dispatch authorisation and credit-note approval/processing actions to authorised roles. | Security/Access | High |
| MND-REQ-126 | Maintain an auditable history of status changes, approvals, rejections, corrections and key record updates, including user and timestamp. | Auditability | High |
| MND-REQ-127 | Preserve referential links between customer, FreshPortal order, LC, sourcing plan, batch, inspection, shipment, invoice, payment, claim and credit note. | Data Integrity | High |
| MND-REQ-128 | Display the source system and last successful update timestamp for ERP-derived status/reference information shown in Salesforce. | Integration/Data Quality | High |
| MND-REQ-129 | Prevent users from interpreting stale, missing or failed ERP updates as confirmed current status; expose an appropriate data freshness/error indicator. | Integration/Resilience | High |
| MND-REQ-130 | Protect LC, bank, export, quality and customer evidence in approved repositories using role-based access and applicable retention controls. | Security/Records | High |
| MND-REQ-131 | Provide searchable operational views of orders by LC status, sourcing/production status, quality status, shipment status, invoice status and payment status. | Usability/Reporting | Medium |
| MND-REQ-132 | Support retrieval of approval and transaction evidence for authorised audit/review without altering the ERP source record. | Auditability | High |
| MND-REQ-133 | Where integration is implemented, provide monitored, recoverable handling of failed or delayed status/message exchange without silently losing events. | Integration/Resilience | High |
| MND-REQ-134 | Use agreed date/time, currency, amount and reference formats consistently across displayed CRM information and ERP source records. | Data Quality | Medium |

**NFR validation note:** Specific response-time, availability, recovery-time, retention-period and data-volume targets have not been supplied. They must be agreed with business and technical stakeholders rather than invented.

## 4. User stories and acceptance criteria

### US-P05-01 — Finance LC review and decision
**As a Finance user,** I want to record the LC details and review outcome against the order, **so that** acceptance and discrepancies are evidenced before sourcing begins.

- **AC1:** Given an LC is received, when Finance records it, then its reference and available key terms are linked to the correct order.
- **AC2:** Given the LC is under review, when Finance identifies discrepancies, then the discrepancies, reviewer and date/time are recorded and the LC is not marked Accepted.
- **AC3:** Given a corrected LC is resubmitted, when Finance re-verifies it, then the revised review outcome and history are retained.
- **AC4:** Given the LC meets the approved acceptance criteria, when Finance accepts it, then the acceptance decision, authorised user, date/time and evidence/reference are recorded in FreshPortal.

### US-P05-02 — Enforce the LC sourcing gate
**As a Production Manager,** I want sourcing authorisation to depend on Finance's recorded LC acceptance, **so that** sourcing does not begin prematurely.

- **AC1:** Given an LC is Received, Under Review or Discrepant, when a user attempts to authorise sourcing, then the action is blocked.
- **AC2:** Given Finance has recorded LC Accepted, when the required control evidence is available, then the order may progress to Sourcing Authorised.
- **AC3:** Given the LC acceptance status cannot be confirmed, when a user views the order, then the order remains blocked and the uncertainty is visible.

### US-P05-03 — Approve sourcing plan and allocations
**As a Production Manager,** I want to review and approve the sourcing plan and external allocations, **so that** product sourcing is controlled and traceable.

- **AC1:** Given an order is Sourcing Authorised, when Production prepares a plan, then own-farm and external allocations are recorded against the order.
- **AC2:** Given the plan includes an external grower or auction vendor, when approval is requested, then Production Manager approval is recorded before execution.
- **AC3:** Given the plan is changed after approval, when a material allocation changes, then the revised version is submitted for the required approval and the previous version remains traceable.

### US-P05-04 — Inspect and release batches
**As a QA Manager,** I want inspection results and joint release approvals recorded by batch, **so that** only conforming product is released.

- **AC1:** Given a batch is ready for inspection, when Production/QA record an inspection, then batch ID, quantity, criteria, result, inspector and date are captured.
- **AC2:** Given a batch fails inspection, when the result is recorded, then the batch remains unreleased and corrective/replacement action is linked.
- **AC3:** Given a replacement batch is created, when it is submitted for inspection, then it undergoes the applicable inspection and release process independently.
- **AC4:** Given a batch conforms, when QA Manager and Production Manager both authorise release, then both approvals and timestamps are retained and the batch status becomes Quality Released.
- **AC5:** Given only one of the two required approvals exists, when release is attempted, then the batch remains unreleased.

### US-P05-05 — Control export documentation and dispatch
**As an Export Manager,** I want to verify shipment documentation and record dispatch authorisation, **so that** dispatch occurs only when applicable controls are satisfied.

- **AC1:** Given quality-released product is ready for export, when shipment preparation begins, then shipment details, applicable document references, Incoterm and named place can be recorded.
- **AC2:** Given a required document is missing or invalid, when dispatch readiness is checked, then dispatch remains on hold and the missing item/action is visible.
- **AC3:** Given the applicable document pack is complete, when the Export Manager authorises dispatch, then the decision, user and timestamp are recorded.
- **AC4:** Given an Incoterm and named place are recorded, when responsibilities are reviewed, then the agreed values are displayed without applying a universal freight/customs responsibility assumption.

### US-P05-06 — Track shipment and confirm delivery acceptance
**As an Export Manager,** I want shipment milestones and distributor receipt evidence recorded, **so that** operational completion is based on confirmed delivery acceptance.

- **AC1:** Given a shipment is dispatched, when milestones are received, then the milestone, date/time, ETA and relevant exception information can be recorded.
- **AC2:** Given physical delivery is reported but acceptance evidence is missing, when the order is reviewed, then the status remains Delivered — Acceptance Pending and not Order Completed.
- **AC3:** Given acceptable receipt/acceptance evidence is obtained, when the Export Manager records it, then the evidence reference and decision are retained and FreshPortal may be updated to operationally complete.
- **AC4:** Given FreshPortal confirms operational completion, when Salesforce displays the milestone, then it identifies the ERP source/reference and does not create an independent ERP completion event.

### US-P05-07 — Issue invoice after operational completion
**As a Finance user,** I want the invoice workflow to follow the confirmed FreshPortal completion event, **so that** invoice issuance is based on the completed order record.

- **AC1:** Given an order is not operationally complete in FreshPortal, when invoice issuance is attempted through the proposed controlled workflow, then the completion prerequisite is not satisfied.
- **AC2:** Given FreshPortal records operational completion and sends the agreed notification, when Finance issues the invoice, then invoice reference, issue date, amount, currency and terms are linked to the order.
- **AC3:** Given an invoice is issued, when the order status is displayed, then Invoice Issued is distinct from Order Completed and Payment Reconciled.

### US-P05-08 — Reconcile actual payment
**As a Finance user,** I want to record actual funds received and reconcile them to the invoice, **so that** payment is not marked complete on the basis of an advice or expected remittance alone.

- **AC1:** Given a bank advice or payment release notification is received but funds are not confirmed, when payment status is reviewed, then it is not marked Payment Reconciled.
- **AC2:** Given actual funds are received, when Finance allocates and reconciles them, then bank reference, value date, amount, currency, invoice allocation and reconciliation evidence are recorded.
- **AC3:** Given funds are partial or do not match the amount due, when Finance records the receipt, then the outstanding balance/variance remains visible and the payment is not marked fully reconciled.
- **AC4:** Given Finance completes reconciliation, when the status is updated, then the authorised Finance user and reconciliation reference/date are retained.

### US-P05-09 — Manage overdue settlement and order restriction decision
**As a Finance Director,** I want overdue settlement follow-up and any new-order restriction decision documented, **so that** commercial restrictions are deliberate and communicated.

- **AC1:** Given settlement is overdue under the agreed terms, when follow-up is initiated, then the customer/order, owner, action and follow-up history are visible to authorised users.
- **AC2:** Given a restriction decision is made, when the Finance Director records it, then rationale, affected customer, effective date and decision-maker are retained.
- **AC3:** Given the decision is recorded, when relevant Sales/Finance users are notified, then the communication is evidenced.
- **AC4:** The workflow must not claim automatic FreshPortal enforcement unless that capability is confirmed and implemented.

### US-P05-10 — Investigate claims and process credit notes
**As a Sales Director,** I want QA's claim findings and my credit-note authorisation linked to the order, **so that** credit notes are supported by evidence and processed through Finance.

- **AC1:** Given a distributor raises a claim, when it is recorded, then it is linked to the customer, order, shipment and affected batch/invoice where known.
- **AC2:** Given QA investigates the claim, when the outcome is recorded, then findings, supporting evidence, reviewer and rationale are retained.
- **AC3:** Given a claim is substantiated, when the Sales Director authorises a credit note, then the authorisation and date are recorded.
- **AC4:** Given Finance processes the credit note in FreshPortal, when the ERP reference is available, then the credit-note reference, amount, currency and linked invoice/order are recorded.
- **AC5:** Given a claim is not substantiated, when it is closed, then the decision rationale and customer communication outcome are retained.

## 5. Planned UAT scenario catalogue

**Test status for all scenarios:** Not executed — planned portfolio test cases.  
**Test data:** Synthetic MindDon order, distributor, LC, batch, shipment, invoice and payment records only.

| Test ID | Requirement / story | Scenario | Expected result |
|---|---|---|---|
| P05-UAT-001 | REQ-105 / US-01 | Record a newly received LC against the correct order. | LC reference and available terms are linked to the correct order. |
| P05-UAT-002 | REQ-106 / US-01 | Finance records an LC discrepancy. | Discrepancy, reviewer and timestamp are retained; LC is not Accepted. |
| P05-UAT-003 | REQ-106 / US-01 | Distributor submits a corrected LC for re-verification. | Revised review is recorded and prior discrepancy history remains available. |
| P05-UAT-004 | REQ-107 / US-02 | Attempt sourcing while LC is Under Review. | Sourcing authorisation is blocked. |
| P05-UAT-005 | REQ-107 / US-02 | Attempt sourcing while LC is Discrepant. | Sourcing authorisation is blocked and discrepancy remains visible. |
| P05-UAT-006 | REQ-107 / US-02 | Finance accepts LC and records acceptance in FreshPortal. | Sourcing gate can progress only after the acceptance evidence is confirmed. |
| P05-UAT-007 | REQ-108/109 / US-03 | Prepare a plan containing own-farm and external allocations. | Allocation quantities and source references are recorded against the order. |
| P05-UAT-008 | REQ-109 / US-03 | Attempt execution of an external allocation without Production Manager approval. | Allocation remains pending approval and cannot be treated as approved. |
| P05-UAT-009 | REQ-109 / US-03 | Production Manager approves the sourcing plan. | Approver, approved plan version and timestamp are retained. |
| P05-UAT-010 | REQ-110 / US-04 | Record an inspection failure. | Failed batch remains unreleased and failure evidence is retained. |
| P05-UAT-011 | REQ-110/112 / US-04 | Create a replacement batch for a rejected batch. | Replacement is linked to failed batch and must undergo its own applicable checks. |
| P05-UAT-012 | REQ-111 / US-04 | QA Manager approval exists but Production Manager approval is absent. | Batch cannot become Quality Released. |
| P05-UAT-013 | REQ-111 / US-04 | Both required quality-release approvals are recorded. | Batch is Quality Released with both approvers and timestamps. |
| P05-UAT-014 | REQ-113/114 / US-05 | Record export documentation, Incoterm and named place. | References and agreed terms are linked to the shipment/order. |
| P05-UAT-015 | REQ-113 / US-05 | Attempt dispatch with a required document missing. | Dispatch remains on hold; missing evidence is identified. |
| P05-UAT-016 | REQ-113 / US-05 | Export Manager authorises dispatch after document checks. | Authorisation and timestamp are retained. |
| P05-UAT-017 | REQ-115 / US-06 | Record shipment milestone and ETA update. | Milestone and timestamp are visible to authorised users. |
| P05-UAT-018 | REQ-115 / US-06 | Record a cold-chain exception. | Exception is linked to shipment and made visible for follow-up. |
| P05-UAT-019 | REQ-116 / US-06 | Mark physical delivery reported without acceptance evidence. | Status remains Delivered — Acceptance Pending. |
| P05-UAT-020 | REQ-116 / US-06 | Record acceptable distributor receipt/acceptance evidence. | Evidence is retained and operational completion can be recorded in FreshPortal. |
| P05-UAT-021 | REQ-117 / US-07 | Display an operationally completed order with no invoice yet. | Order Completed is shown separately from Invoice Issued. |
| P05-UAT-022 | REQ-118 / US-07 | Finance issues invoice after confirmed ERP completion. | Invoice details are linked to the correct order and status is Invoice Issued. |
| P05-UAT-023 | REQ-119 / US-08 | Receive bank advice but no confirmed funds. | Payment is not marked Payment Reconciled. |
| P05-UAT-024 | REQ-119 / US-08 | Reconcile a partial payment. | Partial settlement and outstanding balance/variance remain visible. |
| P05-UAT-025 | REQ-119 / US-08 | Finance confirms actual funds and completes reconciliation. | Payment Reconciled is recorded with bank and reconciliation evidence. |
| P05-UAT-026 | REQ-120/121 / US-09 | Record overdue settlement follow-up. | Owner, customer/order, action and follow-up history are visible. |
| P05-UAT-027 | REQ-121 / US-09 | Finance Director records a new-order restriction decision. | Rationale, affected customer, effective date and communication are retained. |
| P05-UAT-028 | REQ-122 / US-10 | Log a delivery/product claim and QA validation. | Claim is linked to relevant records and QA findings are recorded. |
| P05-UAT-029 | REQ-123 / US-10 | Sales Director authorises a substantiated credit note and Finance processes it. | Approval and FreshPortal credit-note reference are linked to the original order/invoice. |
| P05-UAT-030 | REQ-124 / US-01–10 | Review an order across LC, sourcing, quality, delivery, invoice and payment milestones. | Each event remains separately identifiable; no generic completion flag collapses them. |
| P05-UAT-031 | REQ-125 | An unauthorised user attempts a restricted approval or reconciliation action. | Access is denied and the attempt is handled according to the agreed audit/security design. |
| P05-UAT-032 | REQ-126/132 | An authorised reviewer inspects approval and status history. | Relevant user, timestamp, decision and evidence trail can be retrieved. |
| P05-UAT-033 | REQ-127 | Review linked order, LC, batch, shipment, invoice and payment records. | Relationships resolve to the correct underlying records without orphaned/mismatched links. |
| P05-UAT-034 | REQ-128/129 | Simulate stale or failed ERP status synchronisation. | Salesforce identifies stale/failed data and does not present it as a confirmed current ERP status. |
| P05-UAT-035 | REQ-130 | Attempt access to restricted LC or bank evidence using an unauthorised role. | Access is denied in accordance with the approved permissions model. |
| P05-UAT-036 | REQ-133 | Simulate a failed integration message and recovery. | Failure is visible, recoverable and not silently lost or duplicated. |
| P05-UAT-037 | REQ-134 | Review date, amount, currency and reference display across CRM/ERP views. | Values use the agreed consistent formats and preserve source values. |

## 6. Traceability summary

| Process control / stage | Requirements | User stories | UAT coverage |
|---|---|---|---|
| LC capture, review and acceptance | REQ-105–107 | US-P05-01, US-P05-02 | 001–006 |
| Sourcing plan and approval | REQ-108–109 | US-P05-03 | 007–009 |
| Batch inspection and joint release | REQ-110–112 | US-P05-04 | 010–013 |
| Export documents and dispatch | REQ-113–114 | US-P05-05 | 014–016 |
| Shipment, delivery and completion | REQ-115–117 | US-P05-06 | 017–021 |
| Invoice and payment | REQ-118–119 | US-P05-07, US-P05-08 | 022–025 |
| Overdue settlement and restriction | REQ-120–121 | US-P05-09 | 026–027 |
| Claims and credit notes | REQ-122–123 | US-P05-10 | 028–029 |
| Distinct lifecycle events | REQ-124 | All | 030 |
| Cross-cutting non-functional controls | REQ-125–134 | Relevant stories | 031–037 |

## 7. Dependencies and validation points

The following decisions remain open in the [P03–P05 Open Questions and Validation Addendum](../03-registers/P03-P05-Open-Questions-and-Validation-Addendum.md):

- **P05-OQ-001:** Finance criteria for formal LC acceptance.
- **P05-OQ-002:** Evidence constituting distributor receipt and acceptance.
- **P05-OQ-003:** Overdue LC settlement timelines and escalation stages.
- **P05-OQ-004:** Additional credit-note approval thresholds/controls.
- **P05-OQ-005:** Actual FreshPortal LC/order status names and transitions.
- **P05-OQ-006:** Evidence authorising Production to start sourcing.
- **P05-OQ-007:** Allocation and batch-traceability rules.
- **P05-OQ-008–009:** Production, QA and external/buyer inspection sequence and requirements.
- **P05-OQ-010–011:** Incoterm/named place ownership and shipment-specific export document requirements.
- **P05-OQ-012:** Actual funds receipt and reconciliation evidence.
- **P05-OQ-013:** Evidence and communication for Finance Director new-order restriction decisions.
- **P05-OQ-014:** Claim submission windows and evidence requirements.
- **P05-OQ-015:** Which FreshPortal notifications/status updates are automatic or manual.

Additional technical dependencies include FreshPortal module capabilities, API/event availability, integration error handling, role-based permissions, document repository/retention controls, and Salesforce licensing/configuration. Do not assume these are available until confirmed.

## 8. UAT execution and sign-off

Before execution, agree test environment, synthetic test data, role permissions, expected results, defect severity, retest rules and business sign-off authority. Record for each test: tester, execution date, actual result, pass/fail/blocked status, defect reference, retest result and evidence link.

No UAT execution or stakeholder sign-off is claimed in this portfolio artefact. All 37 scenarios are planned tests.

## 9. Baseline statement

This P05 requirements and UAT package is a proposed working baseline for the simulated MindDon portfolio case study. It is suitable for structured review and future refinement, but remains subject to business validation and technical feasibility review. It does not assert that Salesforce or FreshPortal has been configured, integrated or tested.
