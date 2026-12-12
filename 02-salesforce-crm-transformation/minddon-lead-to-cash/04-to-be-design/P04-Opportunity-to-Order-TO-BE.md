# P04 — Opportunity to Order (TO-BE Design)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Approved working baseline — subject to future business and technical review  
**Process owner:** Sales Director  
**Platform boundary:** Proposed Salesforce Sales Cloud + FreshPortal ERP

> MindDon is a fictional business in a simulated portfolio case study. This is a proposed design, not a live implementation. Confirm Salesforce edition, licences, quote functionality and FreshPortal integration before configuration.

## 1. Purpose and scope

Manage an approved customer's product requirement from opportunity capture through pricing, quotation, customer purchase order (PO), Finance validation and FreshPortal order creation.

**Entry:** P03 confirms an Approved Customer — Ready for P04, with FreshPortal customer ID and required credit decision/terms.  
**Exit:** Finance creates the order in FreshPortal, the ERP order reference is recorded, and the TSM confirms the order to the distributor.  
**Next process:** P05 — Order to Delivery, Invoice and Payment.

This design does not move order, inventory, production, invoicing or payment ownership from FreshPortal into Salesforce.

## 2. Systems and responsibilities

| System / role | Proposed responsibility |
|---|---|
| Salesforce Sales Cloud | Opportunity pipeline, customer requirement, quote preparation/versions, Sales Director approval evidence, PO reference, order handoff status and FreshPortal order reference |
| FreshPortal ERP | Authoritative customer master and order record; downstream production, inventory, finance and fulfilment |
| TSM | Captures requirement, prepares quote, manages customer communication, checks PO, prepares order sheet and confirms order |
| Sales Director | Determines pricing and quotation-specific terms; approves every quotation |
| Production | Provides availability/expected-date input where required; final date ownership needs validation |
| Finance | Performs three-way verification and creates the FreshPortal order |
| Distributor | Reviews quotation and issues PO to formally accept it |

## 3. Proposed end-to-end workflow

### Stage 1 — Capture customer requirement
1. TSM opens an Opportunity against the approved Salesforce Account. The Account must be linked to the FreshPortal customer ID from P03.
2. TSM records customer requirement details: product variety/grade, quantity, requested timing, destination/other delivery information where known, and relevant customer specifications.
3. TSM records expected close date and opportunity stage using an agreed sales pipeline model. The exact stage definitions and probability rules require Sales Director approval.
4. Where availability or timing input is needed, TSM obtains an initial estimate from Production and records its source/date. Do not treat an estimate as a confirmed shipment date.

### Stage 2 — Determine price and prepare quotation
5. Sales Director determines pricing using product variety/grade, volume and discount, seasonal availability/market conditions and negotiated customer prices.
6. Sales Director determines quotation-specific commercial payment terms.
7. TSM prepares a quotation using the approved template and records currency, line items, quantities, unit prices, discounts, validity, delivery assumptions and terms.
8. Salesforce retains quote versions and identifies the exact version submitted for approval.
9. Every quotation is routed to the Sales Director for approval, regardless of value. CEO quotation approval is not part of the current process.
10. An unapproved or changed quotation must not be sent to the distributor as an approved offer.
11. Before approval/issue, the proposed control checks quotation payment terms against the Finance Director-approved customer credit/payment terms from P03. If they conflict, the quote/order is placed on hold until the Sales Director and Finance Director resolve the discrepancy. The Sales Director determines commercial pricing/quotation terms; the Finance Director retains authority over approved credit limits and customer payment terms. No informal override is permitted.
12. Once approved, the TSM sends the approved quotation to the distributor and records issue date, version and validity.

### Stage 3 — Receive and validate distributor PO
13. Distributor formally accepts the quotation by issuing a PO.
14. TSM records PO reference/date and checks its line items, quantities, pricing, currency, delivery expectations and terms against the applicable approved quotation.
15. If PO and quotation agree, proceed to order preparation.
16. If there is a discrepancy, TSM contacts the distributor to resolve it. If a quotation change is required, TSM creates a new version and routes it to the Sales Director for approval before it is reissued.
17. The exact rule for re-approval of administrative-only changes remains open. Until confirmed, treat every substantive quotation change as requiring fresh approval.
18. Retain the original PO/quote references and the correction history; do not overwrite prior versions.

### Stage 4 — Prepare order sheet and Finance verification
19. TSM prepares the existing Excel order sheet and links it to the Salesforce Opportunity, approved quotation version and distributor PO.
20. TSM submits the order pack to Finance: order sheet, approved quotation and PO.
21. Finance performs the three-way check. The order sheet, approved quotation and PO must agree.
22. If any document is incomplete or inconsistent, Finance returns the order pack to the TSM with the discrepancy recorded. TSM coordinates correction; the pack is resubmitted for a new check.
23. Finance records the successful check and enters the order in FreshPortal. Salesforce must not create or become the authoritative order record.
24. FreshPortal generates the ERP order reference. Finance sends the reference to the TSM.
25. TSM records the FreshPortal order reference in Salesforce and confirms the order to the distributor, including the expected shipment/delivery date as confirmed through the current business process.
26. The opportunity/order handoff is marked **Order Created in ERP** and linked to P05.

## 4. Proposed Salesforce lifecycle

| Record / status | Meaning |
|---|---|
| Opportunity — New Requirement | Approved customer requirement captured |
| Opportunity — Qualification / Scoping | TSM clarifies requirement and delivery needs |
| Quote — Draft | TSM preparing quotation |
| Quote — Pending Sales Director Approval | Approval required before issue |
| Quote — Approved | Sales Director approved this exact version |
| Quote — Issued to Customer | Approved version sent; issue date recorded |
| Quote — Revision Required | Discrepancy or change requires revision |
| Opportunity — Awaiting Customer PO | Approved quotation issued; customer response awaited |
| PO — Received / Under Review | Distributor PO received; TSM validation underway |
| PO — Discrepancy | PO does not match applicable approved quote |
| Order Pack — Finance Review | Order sheet, approved quote and PO submitted |
| Order Pack — Returned for Correction | Finance identified mismatch or missing information |
| Order Pack — Finance Verified | Three-way check passed |
| Order — Created in ERP | FreshPortal order ID received and recorded |
| Opportunity — Ordered / Closed Won | Order successfully created in FreshPortal; final opportunity closure semantics to be confirmed |

Salesforce standard Opportunity and Quote capabilities may support some of this lifecycle, but exact status fields, approvals, version handling and any custom records depend on selected edition/licences and solution design. Avoid creating a second order master in CRM.

## 5. Proposed data model

| Record / data group | Illustrative fields | System of record |
|---|---|---|
| Account | Approved customer, FreshPortal customer ID, approved customer terms reference | Salesforce reference; FreshPortal authoritative |
| Opportunity | Opportunity ID, Account, owner/TSM, requirement date, stage, expected close date, value/currency | Salesforce |
| Opportunity Line Items | Product/variety/grade, quantity, unit, customer specification | Salesforce; product master alignment to be designed |
| Quote | Quote number, version, currency, validity, line items, discount, terms, status | Salesforce proposed |
| Quote Approval | Approver, approved version, decision, date, comments | Salesforce audit evidence |
| Customer PO | PO reference/date, document reference, line details, validation status | Salesforce reference/document location per policy |
| Order Pack | Order sheet reference/version, quote version, PO reference, Finance check result | Salesforce metadata + existing Excel pack |
| ERP Order Reference | FreshPortal order ID, creation date, integration/confirmation status | FreshPortal authoritative; Salesforce reference |

## 6. Business rules and controls

- Only a P03-approved customer may enter the P04 order process.
- Every quotation requires Sales Director approval, regardless of value.
- Only the approved quote version may be sent to the distributor.
- A distributor PO is the formal acceptance of the quotation.
- TSM validates the PO against the applicable approved quotation before order pack submission.
- Finance performs the three-way check of order sheet, approved quotation and PO.
- FreshPortal order creation occurs only after Finance's check passes.
- FreshPortal remains authoritative for the order; Salesforce stores the ERP order reference and agreed status only.
- The Finance Director-approved customer credit/payment terms and Sales Director-determined quotation terms are distinct. A conflict places the quote/order on hold until the Sales Director and Finance Director resolve it; no informal override of approved credit terms is permitted.
- CEO quotation approval is not required under the current process.
- Preserve quote and PO version history and approval evidence.
- No sourcing or production authorisation is implied by P04 order creation; P05 requires Finance acceptance of the LC before sourcing begins.

## 7. Automation opportunities

- Create an Opportunity from an approved Account and associate the FreshPortal customer ID.
- Require core requirement fields before quote preparation.
- Route every quote version to Sales Director approval.
- Prevent issue of a quote version that is not approved.
- Record approval against the exact quote version.
- Place a quote/order on hold when quote-specific payment terms conflict with approved customer credit/payment terms; route the discrepancy to the Sales Director and Finance Director for resolution.
- Capture PO details and record TSM's match/discrepancy outcome.
- Route complete order packs to Finance and capture returned reasons.
- Do not mark an order created until a valid FreshPortal order reference is returned/confirmed.
- Notify the TSM when Finance verifies the pack and when the ERP order reference is available.
- Maintain audit history of quote versions, approvals, PO changes and Finance checks.

Automation and integrations are proposed and depend on Salesforce capability, FreshPortal APIs and partner design.

## 8. High-level acceptance criteria

1. Opportunity creation is restricted to an approved customer and links to the correct Account/FreshPortal customer ID.
2. Requirement details are captured and traceable to the Opportunity.
3. Every quotation is routed to the Sales Director for approval.
4. Only the approved quote version can be issued.
5. Quote versions and approval evidence are retained.
6. The solution places the quote/order on hold when quotation-specific payment terms conflict with approved customer credit/payment terms, routes the discrepancy to the Sales Director and Finance Director, and prevents progression until an authorised resolution is recorded.
7. The distributor PO is recorded and checked against the applicable approved quote.
8. A discrepancy prevents the order pack from proceeding to successful Finance verification.
9. Finance can record a three-way check against the order sheet, approved quotation and PO.
10. FreshPortal order creation is not represented as complete until an ERP order reference is confirmed.
11. The FreshPortal order reference is linked to the Opportunity and source quote/PO references.
12. The TSM can record distributor order confirmation and hand off to P05.
13. The CRM does not replace FreshPortal as order master or imply sourcing can begin before LC acceptance.

## 9. Open decisions

| ID | Decision / question | Owner |
|---|---|---|
| P04-OD-01 | Confirm sales pipeline stages, definitions and probability rules | Sales Director |
| P04-OD-02 | Confirm approved quotation template and mandatory fields | Sales Director |
| P04-OD-03 | Confirm whether all revisions or only substantive changes require reapproval | Sales Director |
| P04-OD-04 | Define the detailed workflow, evidence and authority for resolving a conflict between quotation-specific terms and approved customer credit/payment terms | Sales Director / Finance Director |
| P04-OD-05 | Confirm exceptional discount/margin approval rules | Sales Director |
| P04-OD-06 | Confirm Excel order sheet mandatory fields and ownership | Finance |
| P04-OD-07 | Define Finance rejection/rework workflow and service expectations | Finance |
| P04-OD-08 | Confirm who owns and validates expected shipment/delivery dates | Production / Sales |
| P04-OD-09 | Define changes after PO acceptance or FreshPortal order creation | Sales / Finance |
| P04-OD-10 | Confirm FreshPortal order API fields, response, duplicate handling and error recovery | IT / CRM partner |
| P04-OD-11 | Confirm Salesforce edition/licences and Quote/approval/version capabilities | IT / CRM partner |
| P04-OD-12 | Confirm customer PO and quote document storage, access and retention | Sales / Legal / IT |

## 10. Delivery note

This P04 design is closed as an approved working baseline for the simulated portfolio case study. The process design, controls, roles, data boundaries and hand-off to P05 are documented. Open decisions and technical dependencies remain in the validation log and must be revisited before implementation or any claim of stakeholder-validated requirements. This is not a live implementation or a claim that the outstanding business decisions have been resolved. P04 ends with ERP order creation and TSM confirmation; LC acceptance, sourcing, quality, shipment, invoice and payment belong to P05.
