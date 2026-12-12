# MindDon — P03–P05 Business Rules and Requirements Addendum

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Candidate statements — pending validation  
**Date:** 11 December 2026

> Supplements the existing P01/P02 master register. All statements are candidates derived from simulated discovery, not approved solution requirements.

## 1. Candidate business rules

| ID | Process | Candidate business rule | Status |
|---|---|---|---|
| MND-BR-105 | P03 | Legal and Compliance jointly conduct KYC/KYB and determine the final due-diligence outcome. | Pending |
| MND-BR-106 | P03 | Legal and Compliance sign the same due-diligence assessment form. | Pending |
| MND-BR-107 | P03 | Due-diligence outcomes are Pass, Further Verification Required or Failed. | Pending |
| MND-BR-108 | P03 | Legal, Compliance and Finance jointly determine risk classification as standard, medium or high. | Pending |
| MND-BR-109 | P03 | Standard- and medium-risk applications require final approval by the Sales Director. | Pending |
| MND-BR-110 | P03 | High-risk applications require CEO approval, advised by Legal and Compliance. | Pending |
| MND-BR-111 | P03 | A high-risk application not approved by the CEO is automatically rejected. | Pending |
| MND-BR-112 | P03 | CEO approval cannot override legal or sanctions prohibitions or replace mandatory Legal/Compliance clearance. | Pending |
| MND-BR-113 | P03 | Legal and Compliance jointly reject failed due diligence; CEO is informed but does not approve the rejection. | Pending |
| MND-BR-114 | P03 | Additional evidence is obtained by the TSM and reviewed/approved by the Sales Director before forwarding to Legal and Compliance. | Pending |
| MND-BR-115 | P03 | Following required clearance and risk approval, Legal instructs Finance to create the customer in FreshPortal. | Pending |
| MND-BR-116 | P03 | Finance checks FreshPortal for an existing customer before creating a new record; customer records must be unique. | Pending |
| MND-BR-117 | P03 | Finance Director has final authority to approve customer credit limits and payment terms; CEO is informed. | Pending |
| MND-BR-118 | P03 | FreshPortal is the authoritative customer master and generates the customer ID. | Pending |
| MND-BR-153 | P03 | Customer creation and Finance Director credit approval are separate milestones; the customer must remain blocked from trading and order placement until credit approval and terms are recorded. | Pending |
| MND-BR-119 | P03 | KYC/KYB supporting documents are stored in SharePoint; signed assessment and email confirmation evidence the outcome. | Pending |
| MND-BR-120 | P04 | Sales Director determines quotation pricing using product variety/grade, volume/discount, seasonal availability/market and negotiated customer prices. | Pending |
| MND-BR-121 | P04 | Sales Director determines quotation-specific commercial payment terms. | Pending |
| MND-BR-122 | P04 | Every quotation requires Sales Director approval, regardless of value. | Pending |
| MND-BR-123 | P04 | Distributor formally accepts a quotation by issuing a purchase order. | Pending |
| MND-BR-124 | P04 | TSM checks the distributor PO against the applicable approved quotation before preparing the order sheet. | Pending |
| MND-BR-125 | P04 | Finance performs a three-way check of Excel order sheet, approved quotation and distributor PO before ERP order creation. | Pending |
| MND-BR-126 | P04 | Finance creates the FreshPortal order only after the three-way check is satisfactory. | Pending |
| MND-BR-127 | P04 | Finance communicates the FreshPortal order reference to the TSM, who confirms the order to the distributor. | Pending |
| MND-BR-128 | P04 | Finance Director-approved customer credit/payment terms are distinct from Sales Director-determined quotation terms. | Pending |
| MND-BR-154 | P04 | A conflict between quotation-specific payment terms and approved customer credit/payment terms places the quote/order on hold until the Sales Director and Finance Director resolve it; no informal override is permitted. | Pending |
| MND-BR-129 | P04 | A quotation revision arising from a PO discrepancy follows the applicable quotation approval process. | Pending |
| MND-BR-130 | P04 | TSM resolves PO discrepancies before submitting the order for Finance's three-way check. | Pending |
| MND-BR-131 | P04 | Order sheet, approved quotation and distributor PO must agree before ERP order creation. | Pending |
| MND-BR-132 | P04 | Confirmed FreshPortal order is handed to P05 for LC arrangement before sourcing/production. | Pending |
| MND-BR-133 | P05 | Distributor arranges the LC after order confirmation and before production or third-party sourcing begins. | Pending |
| MND-BR-134 | P05 | Finance reviews the LC, including amount, currency and terms, before accepting it. | Pending |
| MND-BR-135 | P05 | LC discrepancies are returned through the TSM to the distributor; Finance re-verifies the corrected LC. | Pending |
| MND-BR-136 | P05 | Production/sourcing may commence only after Finance accepts the LC and updates FreshPortal. | Pending |
| MND-BR-137 | P05 | Production Manager prioritises own-farm stock considering freshness/perishability and storage capacity. | Pending |
| MND-BR-138 | P05 | Production Manager approves the sourcing plan and all external sourcing allocations. | Pending |
| MND-BR-139 | P05 | Product batches undergo required quality inspections before release. | Pending |
| MND-BR-140 | P05 | QA Manager and Production Manager jointly authorise release of conforming product. | Pending |
| MND-BR-141 | P05 | Replacement batches undergo the required inspection and release controls. | Pending |
| MND-BR-142 | P05 | Export Manager authorises dispatch subject to required export documentation. | Pending |
| MND-BR-143 | P05 | Freight, insurance, customs and delivery responsibilities follow the agreed Incoterm and named place. | Pending |
| MND-BR-144 | P05 | Export Manager confirms distributor receipt and acceptance before marking the FreshPortal order completed. | Pending |
| MND-BR-145 | P05 | Order completion represents operational fulfilment, not invoice payment or financial settlement. | Pending |
| MND-BR-146 | P05 | Finance issues the invoice after receiving the FreshPortal order-completion notification. | Pending |
| MND-BR-147 | P05 | Payment is reconciled only after Finance confirms actual funds received and completes reconciliation. | Pending |
| MND-BR-148 | P05 | TSM and Sales Director follow up overdue LC settlement; Finance Director may restrict new orders case-by-case. | Pending |
| MND-BR-149 | P05 | Finance Director's new-order restriction decision is communicated manually and is not currently enforced automatically in FreshPortal. | Pending |
| MND-BR-150 | P05 | QA validates product/delivery claims before a credit note is authorised. | Pending |
| MND-BR-151 | P05 | Sales Director authorises credit notes and Finance processes the official credit note in FreshPortal. | Pending |
| MND-BR-152 | P05 | LC acceptance, sourcing authorisation, quality release, order completion, invoice issuance and payment reconciliation are distinct events. | Pending |

## 2. Candidate requirements

| ID | Process | Candidate requirement | Type | Priority |
|---|---|---|---|---|
| MND-REQ-081 | P03 | Record a due-diligence case linked to prospect and responsible TSM. | Functional/Data | High |
| MND-REQ-082 | P03 | Record required KYC/KYB evidence types, receipt status and secure evidence references. | Data/Audit | High |
| MND-REQ-083 | P03 | Record due-diligence outcomes and retain assessment history. | Functional/Audit | High |
| MND-REQ-084 | P03 | Capture joint Legal/Compliance assessment, sign-off and decision date. | Workflow/Audit | High |
| MND-REQ-085 | P03 | Record further-verification requests, evidence, TSM action and Sales Director review. | Workflow/Audit | High |
| MND-REQ-086 | P03 | Capture joint risk classification by Legal, Compliance and Finance with rationale. | Functional/Audit | High |
| MND-REQ-087 | P03 | Route standard/medium cases to Sales Director and high-risk cases to CEO for approval. | Workflow | High |
| MND-REQ-088 | P03 | Record approval decision, decision-maker, date, rationale and evidence reference. | Audit | High |
| MND-REQ-089 | P03 | Prevent customer creation proceeding without required due-diligence clearance and risk approval. | Workflow/Control | High |
| MND-REQ-090 | P03 | Record Finance's FreshPortal duplicate check and outcome before customer creation. | Functional/Audit | High |
| MND-REQ-091 | P03 | Record Finance Director credit-limit and customer-payment-term approval separately from risk approval. | Workflow/Audit | High |
| MND-REQ-092 | P03 | Store FreshPortal customer ID against customer relationship record and retain ERP as customer master. | Data/Integration | High |
| MND-REQ-093 | P04 | Record customer requirements linked to approved customer/FreshPortal ID. | Functional/Data | High |
| MND-REQ-094 | P04 | Capture product variety/grade, quantity, requested timing and required quotation inputs. | Functional/Data | High |
| MND-REQ-095 | P04 | Record quotation pricing basis, currency, discounts and quotation-specific terms. | Data | High |
| MND-REQ-096 | P04 | Maintain quotation versions and identify version submitted for Sales Director approval. | Data/Audit | High |
| MND-REQ-097 | P04 | Record Sales Director approval for every quotation, including date and approved version. | Workflow/Audit | High |
| MND-REQ-098 | P04 | Record distributor PO reference and compare PO details with applicable approved quotation. | Functional | High |
| MND-REQ-099 | P04 | Record discrepancies, correction actions and resulting approved quotation/PO versions. | Workflow/Audit | High |
| MND-REQ-100 | P04 | Capture Excel order sheet and link it to quotation and distributor PO references. | Data | High |
| MND-REQ-101 | P04 | Record Finance's three-way check outcome before FreshPortal order creation. | Workflow/Audit | High |
| MND-REQ-102 | P04 | Record FreshPortal order reference against customer, quotation and PO. | Data/Integration | High |
| MND-REQ-103 | P04 | Provide TSM with ERP order reference and confirmation details for distributor communication. | Functional | Medium |
| MND-REQ-104 | P04 | Support validation of quotation-specific terms against Finance Director-approved customer terms. | Business Rule/Control | High |
| MND-REQ-105 | P05 | Record LC reference, amount, currency, dates, banks and documentary conditions. | Data | High |
| MND-REQ-106 | P05 | Record Finance LC review, acceptance/rejection, discrepancies and re-verification history. | Workflow/Audit | High |
| MND-REQ-107 | P05 | Prevent sourcing authorisation until Finance accepts the required LC. | Workflow/Control | High |
| MND-REQ-108 | P05 | Record sourcing plans, own-farm allocation and approved external grower/auction allocations. | Data/Workflow | High |
| MND-REQ-109 | P05 | Record Production Manager approval of sourcing plans and external allocations. | Workflow/Audit | High |
| MND-REQ-110 | P05 | Record batch inspection results, quality failures, corrective action and replacement links. | Data/Audit | High |
| MND-REQ-111 | P05 | Record QA Manager and Production Manager quality-release approval. | Workflow/Audit | High |
| MND-REQ-112 | P05 | Require replacement batches to complete applicable inspection and release steps. | Workflow/Control | High |
| MND-REQ-113 | P05 | Record export documentation, phytosanitary evidence and dispatch authorisation. | Data/Audit | High |
| MND-REQ-114 | P05 | Record agreed Incoterm and named place for each order/shipment. | Data | High |
| MND-REQ-115 | P05 | Track shipment milestones, ETA and relevant cold-chain exceptions. | Functional/Reporting | High |
| MND-REQ-116 | P05 | Record distributor receipt and acceptance evidence before operational completion. | Workflow/Audit | High |
| MND-REQ-117 | P05 | Distinguish operational order completion from invoice issuance and payment settlement. | Data/Workflow | High |
| MND-REQ-118 | P05 | Record invoice reference, issue date, amount, currency and payment terms. | Data/Integration | High |
| MND-REQ-119 | P05 | Record bank receipt and Finance reconciliation evidence before marking payment reconciled. | Data/Audit | High |
| MND-REQ-120 | P05 | Provide visibility of outstanding LC settlement and overdue follow-up activity. | Reporting | High |
| MND-REQ-121 | P05 | Record Finance Director decisions to restrict new orders and communicate to relevant users. | Workflow/Audit | High |
| MND-REQ-122 | P05 | Record product/delivery claims and QA validation outcome. | Functional/Audit | Medium |
| MND-REQ-123 | P05 | Record Sales Director credit-note authorisation and FreshPortal credit-note reference. | Workflow/Audit | High |
| MND-REQ-124 | P05 | Maintain distinct events for LC acceptance, sourcing authorisation, quality release, order completion, invoice issuance and payment reconciliation. | Data/Workflow | High |

## 3. Register management
- P01 rules MND-BR-075–079 and MND-BR-081–084, and requirements MND-REQ-059 and MND-REQ-065, remain in the existing master register. P02 follow-up/reporting rules MND-BR-080 and MND-BR-085–104 and requirements MND-REQ-060–064 and MND-REQ-066–080 remain in the master register.
- P02 rules MND-BR-087–104 and requirements MND-REQ-066–080 remain in the existing master register.
- This addendum continues the sequence without reusing P01/P02 IDs.
- These are candidate statements, not approved TO-BE functionality. Validate, prioritise and trace them to process steps and acceptance criteria before baselining.
