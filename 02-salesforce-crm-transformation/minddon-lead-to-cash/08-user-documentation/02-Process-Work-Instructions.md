# MindDon — Process Work Instructions

**Project:** MINDDON-CRM-001  
**Phase:** 6 — User documentation  
**Status:** Simulated process work instructions

> These instructions translate the proposed process design into user-facing steps. Exact Salesforce navigation, fields, buttons, automation and integration behavior require confirmation in a configured environment.

## WI-01 — Marketing response to TSM handover (P01)

**Owner:** Marketing; handover recipient: TSM

1. Receive response from approved campaign/channel.
2. Check whether the organization/contact already exists in CRM.
3. Create or update the lead using verified information and approved source/consent fields.
4. Record product interest, market, date received and source reference.
5. Route the lead to the authorized Sales Director/allocator.
6. Confirm assignment to the relevant TSM and record handover context.
7. Close the marketing handover activity.

**Control:** P01 ends at TSM handover. Lead qualification and ongoing monitoring are P02 responsibilities.

## WI-02 — Lead qualification to qualified distributor (P02)

**Owner:** TSM; oversight: Sales Director

1. Review assigned lead and available source details.
2. Check for duplicates and missing mandatory information.
3. Contact prospect using approved channels and record activity.
4. Assess distributor fit against agreed criteria.
5. Record qualification evidence, outcome and next action.
6. If qualified, initiate distributor onboarding and hand over required context.
7. If not qualified, record the reason and disposition; follow retention rules.

**Control:** Qualification does not equal compliance clearance, customer approval or trading authorization.

## WI-03 — Qualified distributor to approved customer (P03)

**Owners:** TSM, Onboarding, Compliance, authorized Risk approver, Finance Director

1. Confirm qualification and initiate onboarding.
2. Obtain required questionnaire information through Jotform or approved channel.
3. Store KYC/KYB documents in SharePoint and validate permissions.
4. Record approved document references/status metadata in CRM.
5. Complete restricted-party screening through the approved source/process.
6. If match, unresolved, missing, unavailable, expired or stale result: stop and refer to Compliance.
7. Record authorized Compliance decision and evidence reference.
8. Obtain required risk approval from the authorized decision-maker.
9. Create/confirm customer master in FreshPortal through its controlled process.
10. Obtain Finance Director approval for credit limit and payment terms.
11. Confirm the required approvals and ERP customer identifier are recorded before trading status is enabled.

**Control:** Evidence collection, Compliance clearance, risk approval, ERP customer creation and credit approval are separate steps. Do not collapse them into one CRM status.

## WI-04 — Opportunity to order (P04)

**Owners:** TSM / Sales; Sales Director; Finance Director; ERP order owner

1. Create an opportunity for a genuine qualified commercial requirement.
2. Maintain customer/ERP reference, product, quantity, destination, value, stage and expected close date.
3. Prepare a quote using approved price and commercial rules.
4. Validate approved customer status, credit/payment terms and quote validity.
5. If quote terms conflict with approved terms, place the quote/order on hold.
6. Obtain Sales Director and Finance Director resolution.
7. Submit the approved order handoff through the authorized integration/process.
8. Capture the FreshPortal order reference and returned status.
9. If handoff outcome is uncertain, check FreshPortal before retrying to avoid duplicate order creation.

**Control:** FreshPortal is authoritative for the resulting order. Salesforce is not the ERP order master.

## WI-05 — Order to delivery, invoice and payment (P05)

**Owners:** Finance, Sourcing, QA, Production, Operations, ERP/Integration support

1. Confirm the FreshPortal order reference and current authoritative order state.
2. Finance verifies LC acceptance using the agreed authoritative source.
3. Keep sourcing blocked until valid accepted LC status is confirmed.
4. Sourcing and production execute their ERP/operational activities.
5. QA Manager reviews and approves the correct batch/version.
6. Production Manager independently reviews and approves the same batch/version.
7. Release the batch only after both distinct authorized approvals are recorded.
8. Record or view delivery milestones and references.
9. Confirm order completion against the agreed definition.
10. Confirm invoice issuance separately in FreshPortal.
11. Confirm payment receipt and reconciliation separately through Finance/ERP.
12. Escalate discrepancies; do not infer payment from dispatch or order completion.

**Control:** LC Accepted, Sourcing Authorised, Quality Released, Order Completed, Invoice Issued and Payment Reconciled are distinct states.

## WI-06 — Handling an integration exception

1. Stop repeated submission if the transaction outcome is uncertain.
2. Capture the Salesforce record ID, ERP reference if available, timestamp and error/correlation ID.
3. Check the authoritative FreshPortal record before retrying.
4. Log an incident and route to Integration Support.
5. Do not manually create a duplicate ERP transaction.
6. Retry only after support confirms the safe recovery/replay approach.
7. Reconcile the final state in both systems and record the resolution.

## WI-07 — Correcting CRM data

1. Identify the incorrect record and the authoritative source.
2. Confirm whether the field is Salesforce-owned or mastered by FreshPortal/another system.
3. Correct source-owned information in its authoritative system through approved process.
4. Correct CRM-owned information using approved access and audit controls.
5. Record reason and evidence where required.
6. Confirm any integration update and related records.
7. Escalate potential privacy, financial or compliance impact.

## WI-08 — Escalation and control breach

If a mandatory control is bypassed or appears to have failed:
1. Stop the affected activity.
2. Preserve the record, timestamps, evidence and audit trail.
3. Notify the relevant Process Owner and Compliance/Security/Finance/QA as appropriate.
4. Log a high-priority incident.
5. Resume only after authorized clearance and documented validation.
