# MindDon — Cutover Plan and Runbook

**Project:** MINDDON-CRM-001  
**Phase:** 5 — Deployment and cutover  
**Status:** Simulated portfolio runbook template

> **Simulation disclosure:** The steps below are a proposed controlled sequence. No actual cutover, production activation or business downtime is represented.

## 1. Purpose

Coordinate the transition from the approved pre-production release to controlled production use, with named owners, decision points, validation evidence, communications and rollback triggers.

## 2. Cutover command structure

| Role | Responsibility |
|---|---|
| Cutover Manager | Owns timeline, checklist, command bridge, status and decision log. |
| Release Manager | Executes/coordinates approved release deployment and records results. |
| Salesforce Technical Lead | Validates Salesforce deployment, configuration and access. |
| Integration Lead | Controls FreshPortal integration activation, queue monitoring and reconciliation. |
| Data Lead | Executes approved migration and reports reconciliation. |
| Business Process Owners | Validate end-to-end business scenarios and operational acceptance. |
| Compliance / Security | Confirms mandatory controls and access/security readiness. |
| Service Owner | Confirms support coverage and hypercare commencement. |
| Sponsor / delegated authority | Makes final go/no-go and rollback decisions. |

## 3. Pre-cutover checklist

- [ ] Approved release scope, component manifest and change record.
- [ ] Phase 4.1 simulated criteria replaced by actual project evidence and approvals.
- [ ] No open Critical/High defects; all mandatory controls pass on release candidate.
- [ ] Production org, access, endpoints, certificates/secrets and monitoring verified.
- [ ] Approved migration scope, mapping, rehearsal and reconciliation approach.
- [ ] FreshPortal integration dependencies, error handling, retry and idempotency verified.
- [ ] SharePoint evidence references and permissions validated.
- [ ] Backup/export and recovery points confirmed where technically supported.
- [ ] Rollback triggers, owner, authority and communication templates approved.
- [ ] User training, support rota and escalation contacts confirmed.
- [ ] Cutover rehearsal completed and material findings closed.
- [ ] Business, technical, security and sponsor approvals recorded.

## 4. Cutover run sequence

| Sequence | Activity | Responsible role | Required evidence / checkpoint |
|---|---|---|---|
| 1 | Open cutover bridge; confirm attendance, scope and change window | Cutover Manager | Start time, attendees, change ID |
| 2 | Confirm go/no-go authorization | Sponsor / delegated authority | Signed decision record |
| 3 | Apply agreed change freeze to affected CRM data/configuration | Business Owner / Release Manager | Freeze confirmation and exceptions |
| 4 | Capture approved recovery point and export/configuration baseline | Technical Lead | Backup/export reference and validation |
| 5 | Deploy approved Salesforce release components | Release Manager / Salesforce Lead | Deployment log and component version |
| 6 | Validate security, sharing, roles and audit settings | Salesforce Lead / Security | Access-control test results |
| 7 | Execute approved CRM data migration | Data Lead | Batch ID and load report |
| 8 | Reconcile migration and resolve/hold exceptions | Data Lead / Business Data Owners | Signed reconciliation report |
| 9 | Activate agreed integration flows in controlled sequence | Integration Lead | Endpoint/queue status and test event references |
| 10 | Execute production smoke tests | Business Testers / Technical Leads | Signed smoke-test results |
| 11 | Review incidents, reconciliation and control outcomes | Cutover Manager / Owners | Decision log and open issue position |
| 12 | Confirm release or invoke rollback/containment | Sponsor / delegated authority | Final decision and timestamp |
| 13 | Communicate service status and start hypercare | Service Owner | User communication and support handover |

## 5. Mandatory production smoke tests

- Authorized user login and role-based access.
- Lead capture, assignment and audit history.
- Restricted-party screening: match, pending, unavailable and missing result must prevent progression; authorized Compliance clearance is controlled and logged.
- Distributor/customer approval sequence and ERP customer reference handling.
- Opportunity and quotation workflow with credit/terms exception hold.
- ERP order handoff and duplicate/retry handling.
- LC acceptance gate: sourcing remains blocked until authoritative accepted status is confirmed.
- Batch quality release: distinct authorized QA and Production approvals required.
- Delivery, invoice and payment status visibility without confusing order completion with payment reconciliation.
- SharePoint evidence reference access restricted to authorized roles.
- Integration queue monitoring, failure alerting and reconciliation.

## 6. Go/no-go checkpoints

A GO requires all mandatory smoke tests to pass, no unresolved Critical/High issue, reconciled migration, stable integrations, security approval, business process-owner acceptance and support readiness. Missing evidence is not a pass.

## 7. Cutover communications

Prepare approved communications for:
- Planned change window and user restrictions.
- Start of cutover and expected service availability.
- Delay or extension.
- Go-live confirmation and known limitations.
- Rollback or service-containment decision.
- Hypercare support channels and escalation.

Use the organization's approved communication channels and contact lists; do not place sensitive data in broad announcements.

## 8. Cutover decision log

Record timestamp/time zone, decision, evidence reviewed, issue/risk, decision owner, action owner and next checkpoint. Retain the log with the change record.

## 9. Completion

Cutover is complete only when the authorized release decision is recorded, smoke tests pass, migration is reconciled, integration monitoring is stable and the Service Owner accepts the handover into hypercare. This runbook is a template, not evidence of a completed release.
