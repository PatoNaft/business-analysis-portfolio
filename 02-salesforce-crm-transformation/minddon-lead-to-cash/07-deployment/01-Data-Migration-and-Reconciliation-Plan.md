# MindDon — Data Migration and Reconciliation Plan

**Project:** MINDDON-CRM-001  
**Phase:** 5 — Deployment and cutover  
**Status:** Simulated portfolio plan

> **Simulation disclosure:** No source extract, data profiling, migration, production load or reconciliation has occurred. This document defines a proposed approach and control framework.

## 1. Objective

Migrate only the data required to support approved Salesforce CRM processes, while preserving the authoritative ownership of ERP transactions and sensitive compliance evidence.

## 2. Data ownership and migration boundary

| Data domain | Authoritative source | Salesforce treatment | Migration / integration rule |
|---|---|---|---|
| Leads, campaign responses and sales activities | Approved CRM sources | Salesforce-owned CRM records | Migrate only approved, relevant and lawful records with source and consent context where applicable. |
| Contacts and CRM account relationships | Existing approved CRM records; FreshPortal remains customer-master authority | Salesforce CRM representation linked to ERP customer ID | Match to ERP master; do not create duplicate ERP customer records through migration. |
| Approved customer master attributes | FreshPortal ERP | Reference/selected CRM fields | Load only approved attributes and stable FreshPortal identifier; ERP remains master. |
| Credit limits and payment terms | FreshPortal / Finance | Display approved summary or reference only | No Salesforce ownership or unilateral editing. |
| Opportunities and quotations | Salesforce CRM for opportunity pipeline; ERP for resulting order/financial transactions | Salesforce-owned opportunity/quote workflow as approved | Preserve link to ERP order after handoff; no duplicate ERP order creation. |
| Orders, production, inventory, procurement and suppliers | FreshPortal ERP | Selected status and reference visibility | Do not migrate ERP transactional ownership into Salesforce. |
| Invoices, credit notes, payments and reconciliation | FreshPortal ERP / Finance | Selected status or reference visibility | No financial ledger or reconciliation master in Salesforce. |
| KYC/KYB evidence documents | SharePoint | Evidence reference/status metadata only where approved | Do not bulk-copy sensitive documents into Salesforce. Validate access and link permissions. |
| Distributor questionnaire responses | Jotform, unless formally changed | Approved outcome/summary and source reference | Retain source, consent and retention controls; do not assume a platform replacement. |
| Restricted-party screening decisions | Approved screening process/provider and Compliance record | Controlled status, decision reference and audit metadata as approved | Validate list/source, matching rules, decision ownership and retention with Compliance. |
| LC acceptance | Authoritative bank/Finance/ERP confirmation source to be agreed | Status/reference visibility only | A user-editable CRM status is not evidence of acceptance. |

## 3. Migration lifecycle

1. **Discover and profile:** inventory sources, owners, volumes, formats, quality issues, retention basis and data classification.
2. **Approve scope:** agree inclusion, exclusion, history window, retention, lawful basis and accountable owner.
3. **Map:** define source-to-target mapping, transformation rules, mandatory fields, reference keys and default handling.
4. **Cleanse:** resolve duplicates, invalid values, incomplete records and inconsistent identifiers at source where possible.
5. **Prepare:** create controlled extracts, secure transfer, access restrictions and migration logs.
6. **Rehearse:** load representative non-production data and record timings, errors and reconciliation outcomes.
7. **Approve:** business data owners approve mapping, quality thresholds and unresolved exceptions.
8. **Load:** execute controlled production migration under change control.
9. **Reconcile:** compare counts, keys, field-level checks, duplicates, rejects and control totals.
10. **Accept:** obtain data-owner sign-off before opening the migrated data to business use.

## 4. Reconciliation controls

For each approved data set, capture:
- Source system, extract timestamp, query/filter and record count.
- Target object, load batch ID, start/end time and record count.
- Inserted, updated, rejected, duplicate and skipped counts.
- Unique-key match rate and mandatory-field completeness.
- Field-level validation for agreed critical attributes.
- Relationship integrity, including account/contact and ERP reference links.
- Exception IDs, reasons, owner, resolution and approval.
- Control totals and business-owner sign-off.

**Control equation:** Source records in approved scope = successfully loaded + formally excluded with approval + rejected/unresolved. Unexplained variance must be zero before acceptance.

## 5. Security and privacy controls

- Apply least-privilege access to extracts, staging locations and target records.
- Encrypt data in transit and at rest using approved organizational controls.
- Do not place passwords, secrets, bank details or unnecessary personal/sensitive data in migration files or logs.
- Keep KYC/KYB documents in SharePoint; validate references and permissions rather than copying documents into Salesforce.
- Apply retention, deletion, data minimization and jurisdictional requirements after review by the accountable privacy/compliance owner.
- Securely dispose of temporary extracts and staging copies under the approved retention schedule.

## 6. Exception management

No record should be silently dropped or assigned an invented default. Exceptions must be categorized, assigned, resolved at source or explicitly excluded by an authorized data owner. Critical customer identity, compliance, credit, order and payment reference discrepancies block acceptance.

## 7. Entry and exit criteria

**Entry:** approved scope, mapping, owners, data protection review, target configuration, rehearsal results and recovery plan.

**Exit:** source/target counts reconciled, mandatory fields and key relationships validated, exceptions resolved or formally accepted, no unexplained variance, and business data-owner sign-off recorded.

## 8. Portfolio limitation

Thresholds, migration volumes, source extracts, mappings and actual reconciliation evidence remain to be agreed in a real implementation. This plan does not claim that any migration has occurred.
