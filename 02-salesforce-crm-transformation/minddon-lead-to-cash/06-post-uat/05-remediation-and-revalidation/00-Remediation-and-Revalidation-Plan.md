# MindDon — Remediation and Revalidation Plan

**Project:** MINDDON-CRM-001  
**Phase:** 4.1 — Remediation and revalidation  
**Status:** Simulated portfolio exercise  
**Baseline:** Phase 4 NO-GO assessment, 13 December 2026

> **Simulation disclosure:** This is a fictional, synthetic remediation scenario. No Salesforce configuration, FreshPortal integration, code change, security rule, test execution or business approval has actually occurred. Build references, test outcomes and evidence identifiers in this phase are illustrative.

## 1. Objective

Address the three Critical release blockers retained at Phase 4, complete the two remaining blocked UAT scenarios, rerun impacted regression, and reassess business readiness. Phase 4 remains the historical NO-GO decision; this phase records a later hypothetical remediation cycle.

## 2. Defect remediation

| Defect | Control failure | Proposed remediation | Required negative tests | Required positive tests | Accountable role |
|---|---|---|---|---|---|
| SIM-DEF-003 | Restricted-party screening result is not enforced as a stop condition | Apply a fail-closed gate. A confirmed match, pending result, unavailable screening service or missing result prevents progression. Route potential matches to authorized Compliance review. Record decision, reviewer, timestamp and rationale. | Confirmed match blocked; pending result blocked; unavailable service blocked; missing result blocked; unauthorized override rejected. | Cleared result permits progression; authorized false-positive clearance permits progression only with recorded decision and evidence. | Compliance Owner / Solution Lead |
| SIM-DEF-008 | Sourcing can proceed while LC status is discrepant | Make the authoritative LC acceptance status a mandatory prerequisite to sourcing authorization. A discrepancy, rejection, expiry, missing event or stale status places the order on hold. Do not use a manually editable Salesforce field as proof of bank acceptance. | Discrepant, rejected, expired, missing and stale LC status all block sourcing; duplicate or out-of-sequence events do not release the gate. | Verified accepted LC event from the agreed authoritative source permits sourcing; event reference and timestamp are retained. | Finance / ERP Integration Lead |
| SIM-DEF-009 | Batch can reach Quality Released without both approvals | Enforce independent QA Manager and Production Manager approvals. Both must be authorized, distinct users and recorded against the same batch/version. No single-user self-approval or status-only bypass. | One approval only; unauthorized approver; same user acting twice; changed batch after approval; revoked approval; attempted direct status change all block release. | Two valid approvals against the unchanged batch/version release the quality gate with audit history. | QA and Production Owners / Solution Lead |

## 3. Control design and system ownership

- Salesforce is the proposed CRM workflow and visibility layer. It must not become the authoritative source for bank LC acceptance, ERP production/batch records or ERP financial records.
- FreshPortal remains authoritative for customer master, orders, production, inventory, procurement, invoicing and financial reconciliation.
- LC acceptance must be confirmed through an agreed authoritative source/event. The exact bank, document or ERP interface and event contract require technical validation.
- SharePoint remains the repository for KYC/KYB evidence. Salesforce should hold only approved status, reference and permitted metadata, subject to access and retention controls.
- Restricted-party screening provider, matching rules, list updates, escalation policy and regulatory interpretation require Compliance approval.
- The proposed dual-approval control must align with the approved production/quality operating procedure and role-access model.

## 4. Retest scope

Retest the original failed scenarios and execute focused boundary tests:
- P03-UAT-011 plus screening service unavailable, pending, match, false-positive clearance and unauthorized override cases.
- P05-UAT-005 plus accepted, discrepant, rejected, expired, missing, stale and duplicate LC event cases.
- P05-UAT-012 plus single approval, same-user approval, unauthorized approval, changed batch and valid dual approval cases.

Complete the two remaining blocked baseline scenarios:
- P02-UAT-004 — prerequisite/decision dependency must be approved and evidenced before execution.
- P05-UAT-034 — fulfilment/operational prerequisite must be available and evidenced before execution.

The scenarios above remain part of the existing 116-case baseline. Focused boundary tests are additional targeted regression evidence and must be identified separately; they do not silently alter the baseline count.

## 5. Exit criteria

1. All three Critical defects are fixed in the target test build and successfully retested.
2. The seven High defects previously closed remain closed after regression.
3. All 116 baseline scenarios have a final Pass outcome; no Fail or Blocked remains.
4. The agreed regression suite passes, including all critical control and cross-process tests.
5. Data ownership, migration, reconciliation, access and audit checks are evidenced.
6. Role-based training and competency checks are completed against the approved solution.
7. Support ownership, escalation, incident handling and hypercare arrangements are confirmed.
8. Process owners, Compliance, Finance, QA/Production, IT and the delegated sponsor record formal acceptance.

A pass percentage cannot override a failed critical control. Any new Critical/High defect or failed mandatory control returns the recommendation to NO-GO.

## 6. BA responsibilities

The BA maintains defect-to-requirement-to-test traceability, clarifies expected outcomes with process owners, coordinates retest, records evidence references, manages change impacts, updates risks and assumptions, and prepares the decision pack. Technical teams own implementation and technical diagnostics; business owners own process acceptance and risk decisions.

## 7. Portfolio limitation

This document demonstrates a plausible BA-led remediation approach. It is not a technical build specification, compliance opinion, verified integration design or evidence that remediation occurred.
