# MindDon — Role-Based User Quick Reference

**Project:** MINDDON-CRM-001  
**Phase:** 6 — User documentation  
**Status:** Simulated portfolio quick reference

> This is a role-based summary of the proposed workflow, not proof of a live Salesforce configuration. Follow approved SOPs and delegated authorities.

## Marketing

**Your responsibilities**
- Capture campaign responses and leads with source and relevant consent/contact context.
- Check for duplicates before creating a record.
- Record accurate organization/contact information and product interest.
- Assign or hand over leads through the approved process.

**Do not**
- Treat a response as a qualified distributor or approved customer.
- bypass the TSM handover or fabricate missing details.

## Territory Sales Manager (TSM)

**Your responsibilities**
- Review assigned leads and prioritize follow-up.
- Record contact attempts, outcomes and next actions.
- Qualify distributor prospects using approved criteria.
- Hand qualified prospects to onboarding with complete context.
- Maintain opportunity and quote information accurately.

**Do not**
- Mark a distributor approved or trading-ready without the required compliance, risk, customer-master and Finance approvals.

## Sales Director

**Your responsibilities**
- Oversee lead allocation and pipeline quality.
- Resolve sales exceptions within delegated authority.
- Review quote/order exceptions and obtain Finance Director resolution where credit/payment terms conflict.
- Escalate risk, capacity and customer issues.

**Do not**
- Override Finance, Compliance, QA or Production decisions.

## Customer Onboarding / Compliance

**Your responsibilities**
- Coordinate questionnaire and KYC/KYB completeness.
- Keep evidence in SharePoint with approved access controls.
- Record permitted references and status metadata.
- Review screening outcomes and document authorized decisions.

**Stop and escalate when**
- A possible match or unresolved screening result occurs.
- The screening service is unavailable or result is missing, expired or stale.
- Evidence is incomplete, inconsistent or potentially fraudulent.

**Never** manually clear an unresolved screening result.

## Finance Director / Finance

**Your responsibilities**
- Assess credit risk and approve limits/payment terms.
- Confirm authoritative LC acceptance.
- Resolve credit/payment-term exceptions with Sales.
- Maintain invoice, payment and reconciliation records in the authoritative finance/ERP process.

**Do not**
- Treat a CRM note as proof of LC acceptance, invoice issuance or payment reconciliation.
- Permit sourcing when LC status is pending, rejected, expired, discrepant or unverified.

## QA Manager

**Your responsibilities**
- Review quality records and evidence for the correct batch/version.
- Record independent QA approval or rejection.
- Escalate quality concerns and preserve traceability.

**Do not**
- Approve without evidence or allow another role to substitute for QA approval.

## Production Manager

**Your responsibilities**
- Independently review production readiness for the same batch/version.
- Record production approval or rejection.
- Ensure both required approvals exist before release.

**Do not**
- Release a batch with missing QA approval or use the same user for both approvals.

## CRM Administrator / Service Desk

**Your responsibilities**
- Provision approved role-based access.
- Support users, investigate technical incidents and preserve audit evidence.
- Maintain approved configuration and release controls.
- Route business decisions to authorized Process Owners.

**Do not**
- Grant business approvals, weaken validation/security controls or change production configuration outside change control.

## Universal stop rules

Stop the affected transaction and escalate if:
1. Screening is unresolved or unavailable.
2. Customer approval or credit terms are missing.
3. Quote/order terms conflict with approved terms.
4. LC acceptance is not authoritatively confirmed before sourcing.
5. Either independent QA or Production approval is missing.
6. ERP integration produces an uncertain or duplicate transaction.
7. Sensitive evidence is exposed to an unauthorized person.

**Remember:** Salesforce supports CRM workflow and visibility. FreshPortal owns ERP transactions and financial records. SharePoint stores sensitive KYC/KYB evidence.
