# MindDon — Rollback and Contingency Plan

**Project:** MINDDON-CRM-001  
**Phase:** 5 — Deployment and cutover  
**Status:** Simulated portfolio plan

> **Simulation disclosure:** No production system or rollback has been executed. Technical recovery methods and recovery objectives must be validated by the responsible platform and integration teams.

## 1. Objective

Define how the project will stop, contain or reverse a release when business-critical controls, data integrity, security or service availability are compromised.

## 2. Rollback principles

- Protect customer, order, production, financial and compliance data integrity.
- Do not assume that reverting Salesforce metadata reverses external ERP transactions.
- Stop outbound processing before replaying or reversing integration events.
- Preserve audit logs, error queues and decision evidence.
- Prefer controlled containment and recovery over destructive reversal.
- Require explicit authority before rollback or restoration actions.
- Communicate impact and workaround clearly to affected users.

## 3. Rollback / containment triggers

| Trigger | Immediate response | Decision owner |
|---|---|---|
| Restricted-party screening allows prohibited or unresolved progression | Stop affected onboarding/transaction progression; disable affected automation/path; notify Compliance and Security | Compliance Owner / Sponsor |
| Sourcing proceeds without authoritative accepted LC status | Place affected orders on hold; stop further sourcing release; reconcile ERP and CRM states | Finance / Operations Owner |
| Batch released without required dual approval | Stop affected batch movement/release; initiate QA/Production containment and traceability review | QA / Production Owner |
| Material data loss, corruption or unreconciled migration | Stop migration and affected updates; preserve extracts/logs; invoke approved recovery and reconciliation | Data Owner / Technical Lead |
| Duplicate or incorrect ERP orders caused by integration | Pause affected interface; identify idempotency keys and transactions; reconcile with ERP before replay | Integration Lead |
| Security breach or unauthorized sensitive-data access | Contain access, invoke security incident process and preserve evidence | Security / Privacy Owner |
| Widespread service unavailability beyond agreed tolerance | Activate continuity workaround and recovery process | Service Owner / Sponsor |

## 4. Proposed rollback sequence

1. Declare incident/change failure and record decision authority.
2. Stop or pause affected user access, automation or integration route using approved controls.
3. Preserve logs, event IDs, data extracts, timestamps and audit evidence.
4. Identify transactions already committed in FreshPortal or other authoritative systems.
5. Prevent duplicate processing; quarantine failed/replayed messages.
6. Restore the last validated Salesforce release/configuration using the platform-approved recovery method, where safe and supported.
7. Restore or correct data only from verified recovery points and approved reconciliation instructions.
8. Validate critical security and business controls before reopening service.
9. Obtain business and technical approval to resume.
10. Record root cause, impact, corrective action and lessons learned.

## 5. Important system boundary

Salesforce rollback does not automatically reverse FreshPortal orders, production, inventory movements, invoices, payments or bank-related actions. ERP transactions require their own authorized correction, cancellation or reversal process, with Finance/Operations approval and full audit trail. SharePoint evidence must not be deleted or moved as part of a CRM rollback unless the records owner approves a separate controlled action.

## 6. Contingency operations

If CRM service is unavailable, use only a pre-approved temporary process with controlled forms/registers, named approvers, restricted access, unique transaction references and subsequent reconciliation. Do not bypass restricted-party screening, LC acceptance or dual batch approval controls. No manual workaround may weaken a mandatory control.

## 7. Recovery validation

Before service resumes:
- Validate Salesforce configuration/version and access controls.
- Reconcile affected CRM records against FreshPortal.
- Confirm no duplicate or missing integration events.
- Re-run restricted-party screening, LC and batch-release control tests as relevant.
- Confirm queues, monitoring and alerts are operational.
- Obtain business process-owner and technical approval.

## 8. Recovery objectives

Recovery Time Objective (RTO), Recovery Point Objective (RPO), acceptable data loss, service tolerance and rollback decision deadlines must be agreed by the business and technical owners. Do not invent targets before platform capability and business impact are assessed.

## 9. Closure

Close the rollback/contingency event only after service restoration, reconciliation, control validation, stakeholder communication and incident review are complete.
