# MindDon — UAT Strategy and Test Approach

**Project:** MINDDON-CRM-001  
**Phase:** 3 — UAT preparation and simulated execution  
**Status:** Portfolio simulation — not executed in a live environment  
**Version:** 1.0  
**Date:** 13 December 2026

> **Simulation disclosure:** MindDon is fictional. All users, test records, dates, execution outcomes, defect references and evidence identifiers in this phase are synthetic examples created for portfolio demonstration. No Salesforce org, FreshPortal sandbox, integration, or production environment was accessed. No actual UAT, business approval or deployment has occurred.

## 1. Purpose

Define how business users would validate the proposed P02–P05 Salesforce-supported processes against the existing requirements, user stories, acceptance criteria and 116 planned UAT scenarios.

The BA coordinates test preparation, traceability, facilitation, evidence capture, defect management, retesting and reporting. Business process owners remain accountable for accepting business outcomes. IT/implementation specialists own technical environment and integration controls.

## 2. Scope and baseline

| Process | Planned scenarios | Scope |
|---|---:|---|
| P02 — Lead to Qualified Distributor | 22 | Lead assignment, engagement, Jotform association, commercial assessment, escalation, rejection, reactivation and reconsideration |
| P03 — Qualified Distributor to Approved Customer | 29 | Due diligence, evidence controls, risk classification, approvals, FreshPortal customer creation and credit approval |
| P04 — Opportunity to Order | 28 | Opportunity, quotation, terms, PO validation, Finance checks, ERP order handoff and TSM confirmation |
| P05 — Order to Delivery, Invoice and Payment | 37 | LC, sourcing, batch/quality release, export, delivery acceptance, invoice, payment reconciliation and claims |
| **Total** | **116** | Existing planned scenario baseline; no new test cases are silently added to this count |

The authoritative scenario definitions remain in the existing P02, P03, P04 and P05 Requirements, User Stories and UAT Traceability documents in `04-to-be-design/`.

## 3. Entry criteria

Before real UAT begins, the project should confirm:

- Business and process owners have reviewed the process and requirements baselines.
- Test environment, build/version and access roles are agreed.
- Test data is synthetic or appropriately masked and approved.
- Salesforce configuration and any integration components are deployed to the test environment.
- FreshPortal sandbox or a formally approved safe test method is available; no live ERP customer/order creation is used for testing.
- Test scripts, expected results, evidence locations and defect severity definitions are agreed.
- Dependencies and open questions affecting expected results are resolved or explicitly excluded from the relevant test.

## 4. Test approach

1. **Preparation:** map each existing scenario to requirement IDs, user story, test data, role, preconditions and expected result.
2. **Smoke testing:** confirm test environment access, core records and required integrations are available.
3. **Business scenario execution:** process owners and representative users execute scenarios using role-appropriate accounts.
4. **Evidence capture:** record actual result, timestamp, tester role, environment/build, evidence reference and outcome.
5. **Defect management:** log deviations, assess severity/priority, assign ownership and agree target resolution.
6. **Retesting:** repeat failed scenarios after a fix and retain the original result and retest evidence.
7. **Regression:** rerun impacted scenarios and agreed cross-process controls.
8. **Acceptance:** process owners review residual risks and formally record acceptance or rejection.

## 5. Outcome definitions

| Outcome | Definition |
|---|---|
| Not Run | No execution evidence exists. |
| Pass | Actual result meets all stated expected-result criteria and evidence is recorded. |
| Fail | Actual result does not meet one or more expected-result criteria; defect raised where appropriate. |
| Blocked | Execution cannot proceed because a prerequisite, environment, data, access or decision is unavailable. |
| Not Applicable | Approved rationale confirms the scenario is outside the agreed test scope; requires test lead approval. |

A test must not be marked Pass merely because the design or expected result appears reasonable.

## 6. Defect severity and priority

| Severity | Meaning | Example |
|---|---|---|
| Critical | Material business/control failure with no acceptable workaround; threatens data integrity, regulatory control or a core transaction gate. | Unauthorised customer credit approval or sourcing before LC acceptance. |
| High | Major process failure or material incorrect outcome; workaround is limited or risky. | Incorrect customer-to-order association or missing approval history. |
| Medium | Functionality is impaired but a controlled workaround exists. | A report filter or non-critical notification is incorrect. |
| Low | Cosmetic or minor usability issue with negligible process impact. | Label, spacing or non-essential display issue. |

Priority and severity should be assessed by the UAT lead and relevant process owner. A defect is not closed until the fix is verified and evidence is retained.

## 7. Roles and responsibilities

| Role | UAT responsibility |
|---|---|
| Business Owner / Process Owner | Owns business acceptance and residual-risk decisions. |
| TSM / Sales users | Execute lead, qualification, opportunity and customer-facing scenarios. |
| Legal / Compliance | Validate due-diligence evidence, restrictions and approval controls. |
| Finance / Finance Director | Validate credit, terms, LC, invoice and payment controls. |
| Production / QA / Export | Validate sourcing, batch release, dispatch and delivery controls. |
| IT / Implementation Partner | Provide test environment, configuration, integration diagnostics and fixes. |
| Business Analyst | Maintain traceability, prepare scripts, facilitate testing, record evidence, manage defects and report outcomes. |
| UAT Lead | Coordinates schedule, readiness, execution progress and exit assessment. |

Role assignments are proposed for the simulated MindDon scenario and require confirmation in a real project.

## 8. Exit criteria and sign-off

Proposed exit criteria:
- All 116 planned scenarios have an agreed final status, or an approved exclusion rationale.
- All Critical and High defects are resolved and successfully retested, or explicitly accepted by the authorised business owner with documented risk controls.
- Medium/Low residual defects have owners, target dates and agreed workarounds.
- Requirements coverage and evidence are reviewed.
- Regression testing is completed for affected controls.
- Process owners record a formal UAT decision.

UAT completion does not itself authorise production deployment. Deployment readiness, operational support, data migration, security and technical release approvals are separate gates.

## 9. Dependencies and limitations

The requirements packages identify unresolved business and technical dependencies, including FreshPortal sandbox/API capability, customer and order creation controls, Salesforce edition/licences, role permissions, data protection, evidence retention and detailed process decisions. These must be resolved before real execution.

This strategy is a simulated portfolio deliverable. It is not an approved test strategy, executed test report, client sign-off or evidence of system configuration.
