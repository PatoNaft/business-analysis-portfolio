# MindDon — Troubleshooting and Escalation Guide

**Project:** MINDDON-CRM-001  
**Phase:** 6 — User documentation  
**Status:** Simulated operational support guide

> Support contacts, queues, screen names and technical diagnostics must be configured and confirmed by the implementation team. Severity response targets are proposed in the Phase 5 Hypercare and Support Plan and are not contractual SLAs.

## 1. First response checklist

Before raising an incident, capture:
- Your user ID and role (never your password).
- Process and step where the issue occurred.
- Record identifier and ERP reference, if available.
- Date/time and time zone.
- Exact error text or approved screenshot with sensitive information masked.
- What you expected and what happened.
- Whether the issue affects one record, multiple users or a critical control.

Do not repeatedly submit a transaction when its outcome is uncertain. Check the authoritative system or contact support to avoid duplicate orders or records.

## 2. Common issues

| Issue | Safe user action | Escalation |
|---|---|---|
| Cannot access Salesforce | Check approved account/device and report access error; do not share credentials | Service Desk / CRM Administrator |
| Lead already exists | Stop duplicate creation; verify existing record and ownership | TSM / CRM Support |
| Required field missing | Check approved source and process; do not invent a value | Process Owner / CRM Support |
| Screening result is pending, missing or unavailable | Keep onboarding/transaction on hold; do not mark cleared | Compliance and Integration Support |
| Possible restricted-party match | Stop progression and preserve case reference | Compliance Owner immediately |
| KYC/KYB document link inaccessible | Do not copy evidence elsewhere or broaden access; request authorized SharePoint access | Onboarding / SharePoint Owner |
| Customer not approved for trading | Check approval and FreshPortal customer reference; do not create an order | Onboarding / Finance |
| Quote conflicts with credit/payment terms | Keep quote/order on hold | Sales Director and Finance Director |
| LC status not accepted or cannot be verified | Do not authorize sourcing | Finance / Integration Support |
| QA or Production approval missing | Do not release batch | QA Manager / Production Manager |
| Approvals relate to different batch/version | Stop release and reconcile identifiers | QA and Production Owners |
| ERP order handoff failed or timed out | Do not resubmit until FreshPortal checked for existing order | Integration Support / ERP Owner |
| CRM and ERP status differ | Treat ERP as authoritative for ERP-owned data; log discrepancy | Integration Support / Data Owner |
| Order complete but invoice/payment unclear | Check FreshPortal/Finance; do not infer payment | Finance |
| Suspected data disclosure or unauthorized access | Stop further sharing; preserve evidence; report immediately | Security / Privacy Incident route |

## 3. Escalation by issue type

- **Sales process / lead / opportunity:** TSM → Sales Director → Business Owner.
- **Customer onboarding / screening / KYC/KYB:** Onboarding → Compliance Owner → Security/Privacy as applicable.
- **Credit / payment terms / LC / invoice / payment:** Finance → Finance Director → Business Owner.
- **Quality / production release:** QA Manager and Production Manager → Operations Owner.
- **Salesforce access / configuration:** Service Desk → CRM Administrator → Salesforce Technical Lead.
- **FreshPortal interface / transaction duplication:** Integration Support → Integration Lead / ERP Owner.
- **Data quality / reconciliation:** Data Steward → Data Lead → relevant system-of-record owner.

## 4. Severity and containment

Use the incident severity model agreed for the service. Any suspected failure of restricted-party screening, LC sourcing gate, dual batch approval, security/privacy or data integrity must be treated as urgent and escalated immediately under the organization's incident policy.

**Do not continue the affected transaction to meet a sales or delivery target.** A safe hold is preferable to an uncontrolled release.

## 5. Evidence and privacy

- Use approved incident channels and restricted case access.
- Mask personal, financial and sensitive compliance data in screenshots.
- Do not attach KYC/KYB documents to broad support tickets.
- Reference the approved SharePoint location or secure case ID.
- Never include passwords, tokens, API keys or authentication codes.
- Preserve timestamps, record IDs and integration correlation IDs.

## 6. Incident closure

An incident may be closed when:
- The cause and impact are understood.
- The fix or approved workaround is documented.
- Relevant business and technical retests pass.
- Related records are reconciled in the authoritative systems.
- The process owner confirms safe resumption.
- Any required security/compliance reporting is complete.
- Lessons learned and repeat-problem actions are recorded.

## 7. Related documents

- [User Manual and Operational Guide](00-User-Manual-and-Operational-Guide.md)
- [Role-Based User Quick Reference](01-Role-Based-Quick-Reference.md)
- [Process Work Instructions](02-Process-Work-Instructions.md)
- [Phase 5 Hypercare and Support Plan](../07-deployment/05-Hypercare-and-Support-Plan.md)
- [Phase 5 Production Handover Checklist](../07-deployment/06-Production-Handover-Checklist.md)
