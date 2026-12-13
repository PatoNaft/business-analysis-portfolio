# P06 — Simulated Deployment Illustration: Static Wireframes

**Project:** Project 02 — Salesforce CRM Transformation  
**Client:** MindDon — fictional Kenyan flower and horticultural products exporter  
**Phase:** P06 — Simulated deployment  
**Artefact type:** Static, low-fidelity Balsamiq-style wireframe storyboard  
**Status:** Portfolio illustration only; not a live Salesforce environment

> **Disclosure:** MindDon is fictional. All records and values are synthetic. These screens illustrate how the proposed Salesforce Sales Cloud solution might be presented at the deployment-planning stage. They are not evidence of a configured, implemented, tested or deployed Salesforce solution.

## Purpose

The storyboard translates selected requirements, process designs, business rules and control points into a visual representation of the proposed CRM experience for MindDon, the fictional client in Project 02 — Salesforce CRM Transformation. It helps a reviewer understand how the proposed solution could support the P01–P05 Lead-to-Cash processes and where the CRM boundary sits relative to FreshPortal ERP and SharePoint.

**Project relationship:** P06 is the simulated deployment phase of the same Salesforce CRM Transformation project. MindDon is its client case study. This artefact and its 14 wireframes are not a separate project.

**[View P06 wireframes embedded in Project 02 — Salesforce CRM Transformation](https://id-preview--6cfdac96-4efc-457e-bf30-2371546af55a.lovable.app/projects/salesforce-crm-transformation#minddon-wireframes)**

The wireframes are embedded in the existing portfolio case study as Phase 5.1; they are not a separate portfolio project or standalone deliverable.

## Wireframe index

| ID | Screen | Illustrative purpose |
|---|---|---|
| WF-01 | Dashboard | Synthetic pipeline, lead funnel, near-term work and control alerts. |
| WF-02 | Leads / TSM handover | P01 capture and assignment handover, followed by P02 qualification and monitoring. |
| WF-03 | Accounts / distributors | CRM account visibility while FreshPortal remains authoritative for customer master and credit data. |
| WF-04 | Customer onboarding gates | P03 evidence, screening, clearance, risk, customer creation and credit approval gates. |
| WF-05 | Opportunities | Proposed CRM pipeline and stage controls for fictional UK and EU distribution opportunities. |
| WF-06 | Quotes / payment-term hold and dual resolution | P04 discrepancy handling requiring Sales Director and Finance Director resolution. |
| WF-07 | Orders / fulfilment | Proposed visibility of ERP-owned order progress without conflating order completion and payment. |
| WF-08 | LC acceptance / sourcing | Sourcing remains blocked until authoritative LC acceptance is confirmed. |
| WF-09 | Quality / production / dual batch approval | Distinct QA Manager and Production Manager approvals on the same batch/version before release. |
| WF-10 | FreshPortal conceptual system boundary | Illustrative system ownership boundary; no API, interface or synchronisation is implemented. |
| WF-11 | Reports / activity / audit | Proposed management reporting, activity history and audit visibility using synthetic examples. |
| WF-12 | Conceptual role / permission matrix | Proposed role visibility and decision ownership; not implemented access control. |
| WF-13 | End-to-end process map | Static reviewer path across P01–P05 and key blocked branches. |
| WF-14 | About / assumptions / scope / limitations | Scope, assumptions, system boundaries and portfolio limitations. |

## Business rules represented

- Screening fails closed: pending, possible match, unavailable, missing, expired or stale results block progression.
- Duplicate customer creation must be prevented.
- Trading is blocked until required compliance/risk and credit approvals are recorded.
- Quote/payment-term mismatches are held for Sales Director and Finance Director resolution.
- Sourcing is blocked until authoritative LC acceptance.
- Batch release requires separate QA Manager and Production Manager approvals against the same batch and version.
- LC Accepted, Sourcing Authorised, Quality Released, Order Completed, Invoice Issued and Payment Reconciled are distinct milestones and must not be treated as interchangeable.

## System boundaries

- **Salesforce Sales Cloud (proposed):** CRM workflow and visibility for campaigns, leads, contacts, accounts, activities, qualification, opportunities and pipeline reporting.
- **FreshPortal ERP (authoritative):** customer master, orders, production, inventory, procurement, suppliers, credit/payment terms, invoicing and financial reconciliation.
- **SharePoint:** controlled repository for KYC/KYB supporting evidence. CRM may hold permitted reference and status metadata only; sensitive evidence is not represented as stored in CRM.

## What this illustration does not claim

- No Salesforce org or licence was used.
- No Salesforce configuration, customisation or implementation was performed.
- No production or real customer data is shown.
- No FreshPortal API, integration, synchronisation or data exchange was built.
- No data migration was performed.
- No actual UAT execution, production deployment, operational handover or business sign-off is claimed.
- The wireframes are static drawings. They do not contain working CRM forms, buttons, backend services, authentication, role enforcement or workflow execution.

The wireframes are a visual requirements communication artefact within the simulated deployment-planning phase. They remain subject to business validation, Salesforce edition/licensing checks, technical architecture, security, privacy and implementation feasibility review.
