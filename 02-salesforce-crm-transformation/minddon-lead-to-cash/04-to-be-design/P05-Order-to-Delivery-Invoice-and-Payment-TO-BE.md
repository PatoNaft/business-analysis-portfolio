# P05 — Order to Delivery, Invoice and Payment (TO-BE Design)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Proposed working design — subject to business and technical validation  
**Process owner:** Operations / Export and Finance (shared process)  
**Platform boundary:** Proposed Salesforce Sales Cloud + FreshPortal ERP

> MindDon is a fictional business in a simulated portfolio case study. This document is a proposed process design, not evidence of a live implementation. The detailed workflow, role permissions, FreshPortal capabilities, integrations, document controls and market-specific export requirements must be validated before configuration.

## 1. Purpose and scope

Define the controlled process from the P04 hand-off (FreshPortal order created and confirmed to distributor) through Letter of Credit (LC) review, sourcing, production, quality release, export, shipment, delivery acceptance, invoice issuance, payment reconciliation and claims/credit-note handling.

**Entry:** P04 order exists in FreshPortal, its ERP reference is recorded, and the TSM has confirmed the order to the distributor.  
**Exit:** Operational fulfilment, invoice issuance and financial settlement have each reached their separately recorded outcomes. Any claims/credit-note activity is linked to the relevant order and shipment.  
**Important:** P05 does not treat operational completion as proof of invoice payment. Payment is complete only when Finance confirms actual receipt and reconciliation.

## 2. Design principles and system boundaries

1. FreshPortal remains authoritative for sales orders, LC/finance records, sourcing/production, inventory, shipment/fulfilment, invoices, credit notes and payment reconciliation, subject to confirmation of its actual modules and capabilities.
2. Salesforce is the proposed CRM visibility and customer-communication layer. It may display agreed milestone statuses, references, exception summaries and follow-up tasks; it must not become a duplicate ERP transaction master.
3. A status in Salesforce must not imply that an ERP action occurred unless a confirmed ERP event, reference or authorised manual confirmation supports it.
4. Each control gate must identify the responsible role, evidence, decision and timestamp.
5. Do not assume an Incoterm, named place, export document set, LC condition or regulatory inspection requirement. These vary by contract, product, destination and shipment.
6. Do not allow downstream steps to bypass Finance LC acceptance, joint quality release or dispatch-document controls.

### 2.1 Proposed system responsibilities

| System / role | Proposed responsibility |
|---|---|
| FreshPortal ERP | Authoritative order, LC status, sourcing/production, inventory/batch records, shipment/fulfilment, invoice, credit note and payment/reconciliation records |
| Salesforce Sales Cloud | Customer-facing milestone visibility, communication history, TSM follow-up tasks, agreed status/reference display and claim/customer relationship tracking where appropriate |
| SharePoint / approved document repository | Controlled storage of LC and export/quality/customer evidence where policy permits; exact repository and retention rules require validation |
| Distributor | Arranges LC, responds to discrepancies, receives shipment and provides receipt/acceptance evidence |
| TSM | Coordinates LC transmission/corrections and customer communication; follows up overdue settlement with Sales Director |
| Finance | Reviews and accepts LC, updates FreshPortal, issues invoice and monitors/reconciles payment |
| Finance Director | Decides case-by-case whether new orders should be restricted for overdue settlement; decision and communication must be evidenced |
| Production Manager | Approves sourcing plan and external allocations; oversees production and joint quality-release decision |
| Production | Sources/prepares product, performs initial inspection and coordinates correction/replacement |
| QA Manager | Conducts formal QA inspection, validates claims and jointly authorises quality release |
| Export Manager | Coordinates export documentation, dispatch authorisation, freight tracking and delivery acceptance evidence |

## 3. Proposed end-to-end TO-BE workflow

### Stage 1 — P04 hand-off and LC arrangement

**Trigger:** FreshPortal order has been created and the TSM has confirmed the order to the distributor.

1. Finance/ERP order reference and customer/order details are available to the P05 process. The TSM confirms that the distributor has been asked to arrange the LC in accordance with the agreed contract/order terms.
2. Distributor arranges the LC and sends it to the TSM or agreed receiving channel.
3. TSM forwards the LC and associated order reference to Finance without changing the original document.
4. Finance records the LC reference and links it to the FreshPortal order. Capture available details including issuing/advising banks, applicant/beneficiary, amount, currency, issue/expiry dates and documentary conditions, subject to approved data and document controls.
5. Finance reviews the LC against the order and applicable commercial/documentary requirements. The detailed checklist and acceptance authority must be approved by Finance.
6. **Gateway — LC satisfactory?**
   - **No:** Finance records each discrepancy and returns it through the TSM to the distributor for amendment. The corrected LC is re-submitted to Finance and re-verified. The case remains blocked.
   - **Yes:** Finance records acceptance in FreshPortal, including decision-maker, date/time and evidence/reference.
7. Production must not commence sourcing or external procurement until the Finance acceptance is recorded and the required sourcing-authorisation status/evidence is visible.

**Control:** LC Received / Under Review / Discrepant / Accepted are distinct states. An LC being received, uploaded or under review is not acceptance.

### Stage 2 — Sourcing and production planning

8. Following Finance LC acceptance, Production prepares a sourcing/production plan against the confirmed order, required quantities, product varieties/grades and required shipment timing.
9. Production Manager assesses available own-farm stock, taking account of freshness/perishability and storage capacity.
10. Remaining requirements may be allocated to qualified third-party growers or approved monthly auction-house vendors.
11. Production Manager reviews and approves the sourcing plan and all external sourcing allocations. The approval, version, date and relevant supplier/allocation references are retained in FreshPortal or the approved operational record.
12. Production executes the approved plan and records sourcing/production progress and batch references.
13. Any shortage, supplier failure, material quantity change or timing risk is escalated to the Production Manager. Changes affecting the customer commitment are communicated through the TSM and recorded against the order.

**Control:** No sourcing before Finance LC acceptance; external sourcing allocations require Production Manager approval. Exact allocation and traceability rules require operational validation.

### Stage 3 — Inspection, correction and quality release

14. Production performs the initial inspection and records batch details and findings.
15. QA Manager conducts formal inspection against the applicable product, buyer and destination specifications. External/buyer inspections (for example, KEPHIS, Kenya Flower Council or buyer agents) are included where required for the product, market or contract.
16. Inspection evidence records batch ID, source, inspected quantity, inspection date, criteria/specification version, results, inspector and decision.
17. **Gateway — Batch conforms to required specification?**
   - **No:** Batch is rejected, segregated or sent for correction/replacement as appropriate. Production Manager approves the replacement/correction plan. The failed batch remains unreleased and the reason/action is recorded.
   - **Yes:** Proceed to joint release authorisation.
18. Replacement batches are assigned traceable batch references and repeat all applicable inspection and release steps. Replacement does not inherit approval from the rejected batch.
19. QA Manager and Production Manager jointly authorise release of conforming product. Both decisions and supporting evidence are retained.
20. Only quality-released quantities proceed to export preparation/dispatch.

**Control:** Quality Released is a controlled approval event, not merely a Production completion flag. No single role substitutes for the required joint authorisation.

### Stage 4 — Export documentation and dispatch

21. Export Manager confirms that released quantities and shipment details are ready for export preparation.
22. Exporter/packhouse prepares packaging and applicable export documentation. KEPHIS issues phytosanitary certification where required.
23. Export Manager checks the shipment document pack against the order, destination, buyer requirements and agreed Incoterm/named place. The applicable document checklist must be validated for each market/product/shipment type.
24. Record the agreed Incoterm and named place against the shipment/order. Allocate freight, insurance, customs clearance and delivery responsibilities according to that agreed term; do not hard-code a universal responsibility split.
25. **Gateway — Required documents complete and dispatch authorised?**
   - **No:** Hold dispatch, record missing/incorrect documents and assign corrective action to the responsible party.
   - **Yes:** Export Manager records dispatch authorisation and date/time.
26. Shipment is handed to the nominated freight forwarder/airline/clearing agent in accordance with the agreed arrangement. Capture airway bill or equivalent transport reference and dispatch details.

**Control:** Product must be quality released and required export documentation must be in place before dispatch authorisation.

### Stage 5 — Shipment tracking, receipt and operational completion

27. Export Manager monitors shipment milestones, ETA, freight movement, customs progress and relevant cold-chain exceptions.
28. Delays, temperature excursions, damage, customs holds or other exceptions are recorded, assessed and escalated to the appropriate operational owner. TSM manages distributor communication.
29. Export Manager obtains and retains evidence of distributor receipt and acceptance (the exact acceptable evidence must be agreed, e.g. signed proof of delivery or buyer confirmation).
30. **Gateway — Receipt/acceptance evidence satisfactory?**
   - **No:** Keep the order operationally open and investigate the missing evidence, discrepancy or claim.
   - **Yes:** Export Manager records receipt/acceptance and updates FreshPortal to the appropriate operational completion status.
31. FreshPortal order completion triggers the existing Finance notification, subject to confirmation of the actual system event and notification behaviour.
32. Salesforce may display the confirmed operational milestone and reference for customer-facing visibility. It must not independently mark the ERP order complete.

**Control:** Order Completed means operational fulfilment/receipt acceptance. It does not mean invoice issued, funds received or payment reconciled.

### Stage 6 — Invoice issuance and payment reconciliation

33. Following the FreshPortal order-completion notification, Finance reviews the order/invoice data and issues the invoice in FreshPortal.
34. FreshPortal generates the invoice reference and sends the invoice to the distributor through the configured channel. Finance records invoice reference, issue date, amount, currency and applicable payment/LC terms.
35. Finance monitors LC settlement and bank notifications against the invoice/order and expected settlement conditions.
36. A bank advice, payment release message or expected remittance is not sufficient by itself to mark payment reconciled.
37. Finance confirms actual funds received, allocates the receipt to the relevant invoice/order and completes reconciliation in FreshPortal. Record bank receipt date, amount/currency, bank reference, allocation and any short/overpayment or discrepancy.
38. **Gateway — Funds received and reconciled in full?**
   - **No:** Keep payment outstanding/partially settled, record the variance and continue follow-up/escalation.
   - **Yes:** Finance records Payment Reconciled and the reconciliation reference/date.
39. TSM and Sales Director follow up overdue LC settlement. Finance Director may decide case-by-case to restrict new orders. The decision, rationale, affected customer, effective date and communication to Sales/Finance must be recorded. Any system enforcement is a separate FreshPortal capability decision.

**Control:** Invoice Issued and Payment Reconciled are separate statuses. Only Finance can confirm financial reconciliation.

### Stage 7 — Claims and credit-note handling

40. Distributor raises a product/delivery claim and supplies supporting evidence within the applicable contractual/market timeframe. Claim submission windows and evidence requirements remain to be confirmed.
41. TSM records the claim and links it to the customer, order, shipment and affected batch/invoice.
42. QA Manager investigates and validates the product/delivery claim, recording findings and evidence.
43. If the claim is not substantiated, record the decision and rationale and communicate through the TSM.
44. If substantiated, Sales Director authorises the credit note under the current stated process. Any additional Finance Director threshold/approval requirement must be confirmed before the process is configured.
45. Finance creates/processes the official credit note in FreshPortal and records its reference, amount, currency, reason and related invoice/order.
46. Any resulting balance adjustment or payment/refund treatment is completed and reconciled by Finance in FreshPortal.

**Control:** QA validation, Sales Director authorisation and Finance processing are separate responsibilities. Salesforce may track customer communication and claim status but FreshPortal remains authoritative for the credit note and financial adjustment.

## 4. Proposed process status model

| Status / event | Definition | Responsible role / source |
|---|---|---|
| Order Confirmed — Awaiting LC | P04 order exists; LC not yet accepted | Finance / TSM; FreshPortal order reference |
| LC Received | LC document received for review | Finance |
| LC Under Review | Finance checking LC against order/terms | Finance |
| LC Discrepant | Corrections required; sourcing remains blocked | Finance |
| LC Accepted | Finance has accepted the LC and recorded the decision | Finance / FreshPortal |
| Sourcing Authorised | Required LC acceptance is recorded and Production may commence | Finance control / Production visibility |
| Sourcing / Production In Progress | Approved sourcing/production plan is being executed | Production |
| Quality Inspection | Batch inspection underway | Production / QA |
| Quality Failed — Correction Required | Batch not released; corrective/replacement action required | QA / Production |
| Quality Released | QA Manager and Production Manager jointly authorised conforming batch | QA / Production |
| Export Documentation in Progress | Required shipment documents being assembled/checked | Export Manager |
| Dispatch Authorised | Required documents complete and Export Manager authorised departure | Export Manager |
| Dispatched / In Transit | Shipment handed to carrier and tracking active | Export Manager |
| Delivered — Acceptance Pending | Physical delivery reported; acceptance evidence not yet confirmed | Export Manager |
| Order Completed | Distributor receipt/acceptance evidenced and FreshPortal updated | Export Manager / FreshPortal |
| Invoice Issued | Finance issued invoice in FreshPortal | Finance |
| Payment Outstanding / Partially Settled | Funds not fully received/reconciled | Finance |
| Payment Reconciled | Finance confirmed actual funds received and completed reconciliation | Finance / FreshPortal |
| Claim Open / Under Review / Resolved | Claim investigation and outcome states | QA / TSM |
| Credit Note Authorised / Processed | Sales Director approval and FreshPortal credit note reference recorded | Sales Director / Finance |

These are proposed analytical labels. Confirm actual FreshPortal statuses and whether each event is separately recorded before defining integration mappings. Do not collapse separate milestones into a single generic “Completed” status.

## 5. Proposed data and record model

| Record / data group | Illustrative data | System of record / owner |
|---|---|---|
| Sales Order | FreshPortal order ID, customer ID, order lines, quantities, agreed dates | FreshPortal |
| Letter of Credit | LC reference, bank parties, amount, currency, issue/expiry dates, terms, document reference, status, discrepancy history, acceptance evidence | FreshPortal or approved Finance repository; Finance |
| Sourcing Plan | Order, product/variety/grade, required quantity, own-farm allocation, external vendor allocations, approval | FreshPortal/operational record; Production |
| Supplier / Allocation | Grower/auction vendor reference, allocated quantity, source, approval and receipt details | FreshPortal procurement/production record |
| Batch | Batch ID, source, product, quantity, production date, traceability reference | FreshPortal |
| Inspection | Batch ID, criteria/specification, inspection type, result, findings, corrective action, inspector, date | FreshPortal/QA record |
| Quality Release | Batch/quantity, QA Manager approval, Production Manager approval, evidence and timestamp | FreshPortal/QA record |
| Shipment | Shipment ID, order/batches, Incoterm, named place, carrier, AWB, dispatch date, ETA, milestones and exceptions | FreshPortal/export record |
| Export Documents | Document type, reference, issuer, issue date, validity, shipment link and repository reference | Approved document repository / Export |
| Delivery Acceptance | Receipt date, recipient, evidence reference, discrepancy/claim indicator | FreshPortal/export record |
| Invoice | Invoice number, issue date, amount, currency, terms, order reference, status | FreshPortal |
| Payment / Reconciliation | Bank reference, value date, amount/currency, invoice allocation, variance, reconciliation status and approver | FreshPortal / Finance |
| Claim | Claim reference, customer, order/shipment/batch/invoice, description, evidence, QA finding, outcome | FreshPortal or approved claim record; QA |
| Credit Note | Credit note reference, reason, amount/currency, Sales Director approval, linked invoice/order | FreshPortal; Finance |
| Customer-facing milestone | Confirmed ERP status/reference, last update timestamp, TSM follow-up task | Salesforce display of ERP data; no duplicate transaction ownership |

## 6. Proposed controls and business rules

- A confirmed P04 FreshPortal order is the entry point to P05.
- Distributor LC must be in place and accepted by Finance before sourcing or third-party procurement begins.
- LC discrepancies must be corrected and re-verified by Finance before acceptance.
- Production Manager approves sourcing plans and all external sourcing allocations.
- Own-farm stock prioritisation considers freshness/perishability and storage capacity.
- Required batch inspections must be completed before release.
- QA Manager and Production Manager jointly authorise quality release.
- Replacement batches undergo the applicable inspection and release process.
- Export Manager authorises dispatch only when required documentation is complete.
- Freight, insurance, customs and delivery responsibilities follow the agreed Incoterm and named place.
- Export Manager confirms distributor receipt/acceptance before marking the order operationally complete.
- Operational completion is separate from invoice issuance and payment settlement.
- Finance issues the invoice after the FreshPortal order-completion notification, subject to confirmation of the ERP trigger.
- Payment is reconciled only when Finance confirms actual funds received and completes allocation/reconciliation.
- TSM and Sales Director follow up overdue settlement; Finance Director may restrict new orders case-by-case.
- QA validates claims; Sales Director authorises credit notes under the current stated process; Finance processes the official credit note in FreshPortal.
- FreshPortal remains the authoritative ERP for financial and operational transactions. Salesforce must not create false or unverified completion/payment statuses.

## 7. Proposed Salesforce visibility and automation

Subject to edition, licensing, data protection, integration and FreshPortal API capability:

- Display FreshPortal order reference and confirmed P05 milestone statuses against the Salesforce Account/Opportunity.
- Create TSM follow-up tasks for LC outstanding/discrepant, shipment exceptions, delivery acceptance queries, overdue settlement and customer claims.
- Notify authorised users when confirmed ERP milestone updates arrive.
- Display a read-only summary of LC acceptance, sourcing authorisation, quality release, dispatch, delivery acceptance, invoice and payment status where permitted.
- Link to controlled documents rather than copying sensitive LC, bank or export documents into Salesforce unless approved by security/data governance.
- Provide exception reporting for overdue LC, blocked sourcing, failed quality inspection, dispatch documentation gaps, shipment delays, overdue invoice settlement and unresolved claims.
- Record the source system, last refresh/update time and integration error state for each displayed ERP milestone.
- Do not trigger sourcing, quality release, dispatch, invoice issuance, credit-note posting or payment reconciliation solely from a Salesforce status change.
- If an integration fails, preserve the last confirmed ERP state, visibly flag stale/unavailable data and provide a controlled reconciliation/retry process. Do not display success without an ERP confirmation/reference.

## 8. High-level acceptance criteria

1. P05 starts only from a confirmed FreshPortal order reference handed over from P04.
2. LC details and review outcomes are linked to the correct order.
3. LC discrepancies block sourcing authorisation until corrected and accepted by Finance.
4. Finance acceptance and sourcing authorisation are separately evidenced.
5. Sourcing plans and external allocations have Production Manager approval.
6. Batch inspections, failures, corrections and replacement links are traceable.
7. Quality release requires both QA Manager and Production Manager authorisation.
8. Replacement batches complete applicable inspection and release controls.
9. Shipment records identify the agreed Incoterm and named place.
10. Dispatch cannot be authorised until required export documents are recorded as complete.
11. Shipment milestones and relevant exceptions are traceable.
12. Order completion requires distributor receipt/acceptance evidence and is not treated as payment.
13. Invoice issuance is separately recorded with an ERP invoice reference.
14. Payment is marked reconciled only after Finance confirms actual funds and records reconciliation.
15. Overdue settlement follow-up and any Finance Director new-order restriction decision are recorded.
16. Claims link to the relevant order/shipment/batch/invoice and include QA findings.
17. Credit-note authorisation and FreshPortal processing are separately evidenced.
18. Salesforce displays only confirmed ERP milestones and does not become the authoritative order, production, shipment or finance record.
19. Integration failures, stale data and retry/reconciliation states are visible to authorised users.
20. No proposed automation bypasses Finance, Production, QA, Export or Finance Director decision authorities.

## 9. Open decisions and validation questions

| ID | Question / decision | Suggested owner |
|---|---|---|
| P05-OQ-001 | What bank, documentary and commercial conditions constitute formal LC acceptance? | Finance |
| P05-OQ-002 | What evidence constitutes distributor receipt and acceptance? | Export Manager |
| P05-OQ-003 | What are overdue LC settlement timelines and escalation stages? | Finance Director |
| P05-OQ-004 | Are credit notes subject to additional Finance Director approval thresholds or controls? | Finance Director |
| P05-OQ-005 | What are current FreshPortal LC/order status names and transitions? | Finance / IT |
| P05-OQ-006 | What evidence authorises Production to start sourcing after LC acceptance? | Production Manager |
| P05-OQ-007 | How are quantities allocated across own farms, growers and auction vendors, and how is batch traceability maintained? | Production Manager |
| P05-OQ-008 | What is the required sequence of Production, QA and external/buyer inspections? | QA Manager |
| P05-OQ-009 | Which inspections are mandatory for each product, market and buyer? | QA Manager / Export Manager |
| P05-OQ-010 | Which Incoterm and named place are recorded, and who confirms the responsibility split? | Sales Director / Export Manager |
| P05-OQ-011 | Which export documents are mandatory for each shipment and destination? | Export Manager |
| P05-OQ-012 | What confirms actual receipt of funds and what reconciliation evidence is retained? | Finance |
| P05-OQ-013 | What evidence is required before Finance Director restricts new orders, and how is the decision recorded/communicated? | Finance Director |
| P05-OQ-014 | What are claim submission windows and evidence requirements? | QA Manager / Sales Director |
| P05-OQ-015 | Which FreshPortal notifications/status updates are automatic and which are manual? | Finance / IT |

For each decision, record the answer, evidence/source, decision-maker, date and affected process/rule/requirement. Until validated, retain the item as open and do not treat the proposed design as confirmed current practice.

## 10. Dependencies and implementation considerations

- Confirm FreshPortal modules, data model, status transitions, user permissions and available APIs.
- Confirm whether LC, sourcing, batch, inspection, shipment, invoice, credit-note and payment records can be exposed to Salesforce as read-only milestones.
- Agree unique identifiers and order/batch/shipment/invoice relationships across systems.
- Define integration frequency, event triggers, error handling, retry, duplicate prevention, reconciliation and audit logging.
- Confirm approved document repository, access permissions, retention and handling of bank/customer/export-sensitive documents.
- Confirm Salesforce edition/licences and the minimum CRM fields, objects, reports and automation required.
- Agree a safe test strategy. Do not create live orders, send real financial instructions or alter production/finance records during UAT.
- Validate applicable export, phytosanitary, buyer and destination-market requirements with the responsible business specialists.

## 11. P05 hand-off and completion definition

P05 begins with the confirmed FreshPortal order and ends with separate recorded outcomes for:
- Operational fulfilment: distributor receipt/acceptance recorded and order marked completed.
- Financial billing: invoice issued and reference recorded.
- Financial settlement: actual funds received and payment reconciled.
- Claims/credit notes: any claim resolved and authorised credit note processed, where applicable.

These outcomes may occur at different times. A shipment can be operationally complete while the invoice remains outstanding; an invoice can be issued while payment remains unreconciled. The design must preserve these distinctions.

This is a proposed working design for a simulated portfolio project. It is subject to business-owner review, technical validation and future change control; it is not evidence of a commissioned or live implementation.
