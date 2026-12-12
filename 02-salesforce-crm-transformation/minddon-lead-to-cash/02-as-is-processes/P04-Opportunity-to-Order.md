# P04 — Opportunity to Order (AS-IS)

**Project reference:** MINDDON-CRM-001  
**Version:** 0.3  
**Status:** Draft — pending business validation  
**Process owner:** Sales Director  
**Date:** 11 December 2026

> MindDon is a fictional business in a simulated portfolio case study. This is a discovery-based current-state draft, not a live client implementation.

## 1. Purpose and boundary
Documents how an approved distributor's requirement is priced, quoted, accepted by purchase order, checked and entered as an order in FreshPortal.

**Trigger:** An approved customer communicates a product requirement.  
**End:** Finance creates the order in FreshPortal and the TSM confirms it to the distributor.

## 2. Participants
| Role | Responsibility |
|---|---|
| Distributor | Communicates requirement and issues PO to accept quotation |
| TSM | Captures requirement, prepares quotation, checks PO, prepares Excel order sheet and confirms order |
| Sales Director | Determines pricing and quotation-specific payment terms; approves every quotation |
| Finance | Checks order sheet against approved quotation and PO; creates order in FreshPortal |
| Production | Provides initial availability/expected-date estimate where required |
| FreshPortal | ERP order record and order reference |

## 3. Pricing and quotation inputs
The Sales Director determines pricing considering product variety/grade, volume and discount, seasonal availability/market conditions and customer-negotiated prices. The Sales Director also determines quotation-specific commercial payment terms.

The TSM prepares the quotation. The Sales Director approves every quotation regardless of value. The CEO does not approve quotations under the current process.

**Authority distinction:** The Sales Director's authority over quotation-specific terms is separate from the Finance Director's authority in P03 to approve customer credit limits and customer payment terms. Where quotation-specific payment terms conflict with Finance Director-approved customer credit/payment terms, the quote/order is held pending resolution by the Sales Director and Finance Director. The Sales Director must not override Finance Director-approved customer credit arrangements.

## 4. Detailed AS-IS process

### 4.1 Capture requirement and establish pricing
1. An approved distributor communicates a requirement to the TSM.
2. The TSM captures product varieties/grades, quantities, requested timing and other commercial details needed for a quotation.
3. Production may provide an initial availability or expected shipment/delivery estimate. The exact timing and authority for this estimate require validation.
4. The Sales Director determines pricing and quotation-specific payment terms using the factors above.

### 4.2 Prepare and approve quotation
5. The TSM prepares the quotation using the current business process/template.
6. The TSM submits the quotation to the Sales Director.
7. The Sales Director reviews and approves every quotation, regardless of value.
8. The approved quotation is sent to the distributor.
9. The distributor formally accepts the quotation by issuing a purchase order (PO).

### 4.3 Validate the distributor PO
10. The TSM checks the PO against the approved quotation.
11. If the PO matches, proceed to order-sheet preparation.
12. If there is a discrepancy, the TSM seeks correction. This may require a revised quotation and/or corrected PO.
13. A revised quotation follows the applicable approval process. Whether every revision requires fresh Sales Director approval, including administrative corrections, remains to be confirmed.
14. The TSM verifies the corrected PO against the applicable approved quotation.

### 4.4 Order sheet and Finance validation
15. The TSM prepares an Excel order sheet and sends it to Finance.
16. Finance performs a three-way check of the Excel order sheet, approved quotation and distributor PO.
17. If documents do not agree or information is incomplete, Finance returns the issue for correction. The precise return workflow and evidence of resolution require validation.
18. Once the three-way check is satisfactory, Finance enters the order in FreshPortal.
19. FreshPortal generates an ERP order reference.
20. Finance emails the order reference to the TSM.
21. The TSM confirms the order to the distributor, including the expected shipment/delivery date as currently communicated.
22. The confirmed order proceeds to P05. The distributor arranges the required LC after order confirmation and before sourcing/production begins.

## 5. Key controls and authorities
| Control | Current rule |
|---|---|
| Pricing authority | Sales Director |
| Quotation payment terms | Sales Director determines quotation-specific commercial terms |
| Quotation approval | Sales Director approves every quotation |
| PO acceptance | Distributor issues PO to formally accept quotation |
| PO validation | TSM checks PO against approved quotation |
| Revised quotation | Must follow applicable approval process; exact reapproval rule open |
| Order-sheet validation | Finance checks order sheet, approved quotation and PO |
| ERP order creation | Finance enters order after satisfactory checks |
| Customer credit terms | Finance Director final authority under P03; distinct from quotation authority |

## 6. Candidate data
Customer ID; TSM; requirement date; product variety/grade; quantity; requested timing; pricing basis and currency; quote reference/version/date/validity/line items/terms; Sales Director approval and version; distributor PO reference/date/line items; order sheet; FreshPortal order ID and linked source references.

## 7. Handoffs
- **From P03:** approved customer, FreshPortal customer ID and Finance Director-approved customer credit/payment terms.
- **To Finance:** order sheet, approved quotation and distributor PO for three-way verification.
- **To P05:** confirmed FreshPortal order; LC process begins after order confirmation.

## 8. Candidate rules and requirements
P04 candidate rules: MND-BR-120–132. Candidate requirements: MND-REQ-093–104. See the P03–P05 addendum in the registers folder.

## 9. Open questions
- How are opportunities and early customer requirements tracked before quotation?
- What is the quotation template and which fields are mandatory?
- How are quotation versions and approval evidence retained?
- Are there exceptional discount/margin rules beyond Sales Director approval of every quotation?
- Does every revised quotation require fresh Sales Director approval?
- What detailed workflow, evidence and status control are required to record a quote/order hold and the joint resolution of conflicting quotation and approved credit terms?
- What fields are mandatory in the Excel order sheet?
- What is the return/rework process when Finance identifies a mismatch?
- When and by whom is the expected shipment/delivery date confirmed?
- How are changes handled after PO acceptance or ERP order creation?

## 10. Validation note
Do not merge the P03 Finance Director customer-credit decision with the P04 Sales Director quotation decision. The hold-and-resolution control is confirmed; detailed evidence and workflow remain subject to validation.
