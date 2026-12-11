# P05 — Order to Delivery, Invoice and Payment (AS-IS)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.2  
**Status:** Draft — pending business validation  
**Process owner:** Operations / Export and Finance (shared process)  
**Date:** 11 December 2026

> MindDon is a fictional business in a simulated portfolio case study. This is a discovery-based current-state draft, not a live client implementation.

## 1. Purpose and boundary
Documents the process from confirmed FreshPortal order through Letter of Credit (LC) acceptance, sourcing, production, quality release, export, delivery acceptance, invoice issuance and payment reconciliation.

**Trigger:** TSM confirms the FreshPortal order to the distributor.  
**End states:** Operational fulfilment is recorded separately from invoice issuance and financial settlement. Payment is complete only when Finance confirms actual receipt and reconciliation.

## 2. Participants
| Role | Responsibility |
|---|---|
| Distributor | Arranges LC; receives shipment and confirms receipt/acceptance |
| TSM | Sends LC to Finance, coordinates corrections and supports customer follow-up |
| Finance | Reviews/accepts LC, updates FreshPortal, issues invoice and monitors/reconciles payment |
| Finance Director | Decides case-by-case whether to restrict new orders for overdue settlement |
| Production Manager | Plans production/sourcing, prioritises own-farm stock and approves external sourcing allocations |
| Production | Sources/prepares product and conducts initial inspection/correction |
| QA Manager | Formal quality inspection and joint release authorisation with Production Manager |
| Export Manager | Coordinates export documentation, dispatch, freight tracking and delivery confirmation |
| External parties | Growers, auction vendors, packhouse/exporter, KEPHIS, Kenya Flower Council, buyer agents, freight forwarders, clearing agents and airlines |

## 3. Detailed AS-IS process

### 3.1 LC arrangement and acceptance
1. After order confirmation, the distributor arranges the LC. It must be in place before production or third-party sourcing begins.
2. The distributor sends the LC to the TSM, who forwards it to Finance.
3. Finance checks the LC, including amount, currency and terms.
4. If a discrepancy is identified, Finance returns it through the TSM to the distributor for correction.
5. The corrected LC is sent through the TSM to Finance for re-verification.
6. Finance accepts the LC when checks are satisfactory and updates FreshPortal.
7. Production can see the LC status. Sourcing may commence only after Finance has accepted the LC.

### 3.2 Production planning and sourcing
8. Following LC acceptance, Production prepares the sourcing/production plan.
9. Supply may come from MindDon's own farms, qualified third-party growers or monthly auction-house qualified vendors.
10. The Production Manager decides and prioritises internal stock, considering freshness/perishability and storage capacity.
11. The Production Manager approves the sourcing plan and all external sourcing allocations.

### 3.3 Inspection, quality and release
12. Production conducts an initial inspection and arranges correction where possible.
13. Formal inspection is conducted by the QA Manager and may involve relevant external/buyer checks, including KEPHIS, Kenya Flower Council and buyer agents as applicable.
14. Checks include stem length, freshness, head size, cleanliness and buyer specifications.
15. A batch failing required checks is rejected or corrected/replaced. The Production Manager approves the replacement plan.
16. Replacement batches must return through the necessary inspection and release controls; replacement does not automatically mean release.
17. The QA Manager and Production Manager jointly authorise release of conforming product.

### 3.4 Export preparation and dispatch
18. The exporter/packhouse handles packaging and export documentation.
19. KEPHIS issues the phytosanitary certificate where required.
20. The Export Manager coordinates export documentation and authorises departure, subject to required documentation being in place.
21. Freight, insurance, export/import clearance and delivery responsibilities depend on the agreed Incoterm and named place. Do not assume all freight or customs responsibilities belong to MindDon or the distributor.
22. Freight forwarders, clearing agents and airlines may physically handle movement and clearance according to the agreed arrangement.

### 3.5 Shipment tracking, delivery and operational completion
23. The Export Manager tracks freight movement, cold-chain conditions, ETA, customs progress and delivery.
24. The Export Manager confirms distributor receipt and acceptance.
25. The Export Manager updates the order in FreshPortal as completed.
26. Order Completed represents operational fulfilment/receipt acceptance. It does not mean the invoice has been paid or LC proceeds reconciled.

### 3.6 Invoice issuance and payment reconciliation
27. When the order is marked completed in FreshPortal, the system automatically notifies Finance.
28. Finance issues the invoice in FreshPortal, which emails the invoice to the distributor.
29. Finance monitors LC settlement and bank notifications.
30. Finance confirms actual funds received and reconciles payment. A bank release/advice notification alone is not sufficient to mark payment reconciled.
31. If LC settlement is overdue, the TSM and Sales Director follow up. No formal overdue LC settlement procedure is currently defined.
32. The Finance Director has final authority to restrict new orders case-by-case. The decision is communicated manually to Sales/Finance and is not automatically applied in FreshPortal.

### 3.7 Claims and credit notes
33. QA validates product/delivery claims.
34. The Sales Director authorises the credit note.
35. Finance processes the official credit note in FreshPortal.
36. Additional Finance Director approval thresholds and supporting-evidence requirements remain to be confirmed.

## 4. Distinct process events and statuses
| Event/status | Meaning |
|---|---|
| LC Received | Finance has received the LC for review |
| LC Under Review | Finance is checking the LC |
| LC Accepted | Finance has accepted the LC |
| Sourcing Authorised | LC control is satisfied and Production may commence sourcing |
| Quality Released | QA Manager and Production Manager have authorised the conforming batch |
| Order Completed | Export Manager confirmed distributor receipt/acceptance and updated FreshPortal |
| Invoice Issued | Finance issued the invoice in FreshPortal |
| Payment Reconciled | Finance confirmed actual funds received and completed reconciliation |

These are analytical labels for clarity. Exact current FreshPortal status names and whether each event is separately recorded require validation.

## 5. Key controls and authorities
| Control | Current rule |
|---|---|
| LC before sourcing | Finance must receive and verify LC before production or third-party sourcing begins |
| LC discrepancy | TSM coordinates correction; Finance re-verifies |
| Sourcing allocation | Production Manager approves plan and all external sourcing allocations |
| Internal stock prioritisation | Production Manager considers freshness/perishability and storage |
| Quality release | QA Manager and Production Manager jointly authorise release |
| Replacement batch | Must undergo required inspection and release controls |
| Export dispatch | Export Manager authorises departure subject to required documents |
| Freight/customs responsibility | Determined by agreed Incoterm and named place |
| Operational completion | Export Manager confirms distributor receipt/acceptance and marks order completed |
| Invoice | Finance issues after FreshPortal completion notification |
| Payment | Finance confirms actual receipt and reconciliation |
| Overdue settlement | TSM/Sales Director follow up; Finance Director may restrict new orders case-by-case |
| Credit note | QA validates claim; Sales Director authorises; Finance processes in FreshPortal |

## 6. Candidate data
LC reference/banks/applicant/beneficiary/amount/currency/dates/documentary conditions/status/discrepancies; sourcing plan and allocations; batch ID/source/quantity/inspection/correction/replacement/release; export documents/phytosanitary certificate/Incoterm/named place/carrier/dispatch; ETA/tracking/cold-chain exceptions/receipt evidence; invoice details; bank receipt/reconciliation; claim and credit-note evidence.

## 7. Handoffs
- **From P04:** confirmed FreshPortal order and distributor confirmation.
- **To Production:** Finance-confirmed LC acceptance.
- **To Export:** quality-released product and required export documentation.
- **To Finance:** FreshPortal completion notification for invoice issuance; bank information for reconciliation.
- **To Sales:** overdue settlement follow-up or Finance Director restriction decision.

## 8. Candidate rules and requirements
P05 candidate rules: MND-BR-133–152. Candidate requirements: MND-REQ-105–124. See the P03–P05 addendum in the registers folder.

## 9. Open questions
- What bank, documentary and commercial conditions constitute formal LC acceptance?
- What are current FreshPortal LC/order status names and transitions?
- What evidence authorises Production to start sourcing?
- How are quantities allocated between own farms, growers and auction vendors, and how is batch traceability maintained?
- What is the sequence of Production, QA and external/buyer inspections?
- Which inspections are mandatory for each product, market and buyer?
- What evidence constitutes distributor receipt and acceptance?
- Which Incoterm and named place are recorded, and who confirms responsibilities?
- Which export documents are mandatory for each shipment/market?
- What are overdue LC settlement timelines and escalation stages?
- What evidence is required before Finance Director restricts new orders, and how is the decision recorded?
- What confirms actual payment receipt and what reconciliation reference is retained?
- What are claim submission windows, evidence requirements and credit-note approval thresholds?
- Does Finance Director or another role approve credit notes above a defined value?
- Which FreshPortal notifications/status updates are automatic and which are manual?

## 10. Validation note
Operational completion, invoice issuance and payment reconciliation are separate outcomes. Do not invent exact Incoterm responsibilities, LC acceptance thresholds or overdue settlement service levels.
