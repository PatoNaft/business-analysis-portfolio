# P03 — Requirements, User Stories and UAT

**Project reference:** MINDDON-CRM-001  
**Version:** 0.1  
**Status:** Proposed working baseline — subject to business, legal, security and technical validation  
**Related design:** [P03 TO-BE Process Design](P03-Qualified-Distributor-to-Approved-Customer-TO-BE.md)

> MindDon is a fictional simulated portfolio case study. Requirements below describe a proposed Salesforce-supported workflow, not a live implementation. IDs are illustrative and should be reconciled with the master register before formal baselining.

## 1. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| P03-FR-001 | The solution shall create or open a P03 onboarding work item only when the distributor has passed P02 commercial suitability. | Must |
| P03-FR-002 | The onboarding record shall link to the originating Lead/Account and retain the P02 qualification reference and history. | Must |
| P03-FR-003 | The record shall identify the TSM and the responsible Legal and Compliance owners. | Must |
| P03-FR-004 | The solution shall record evidence types requested, request dates, receipt dates, status and approved SharePoint references. | Must |
| P03-FR-005 | The solution shall record Sales Director review of additional evidence before it is forwarded to Legal and Compliance. | Must |
| P03-FR-006 | The solution shall support the due-diligence outcomes Pass, Further Verification Required and Failed. | Must |
| P03-FR-007 | The solution shall prevent a final Pass or Failed outcome unless both Legal and Compliance have signed the same assessment form. | Must |
| P03-FR-008 | The solution shall retain the assessment form reference, signatories, decision date and decision history. | Must |
| P03-FR-009 | The solution shall keep a Further Verification Required application open and record outstanding evidence/checks and reassessment history. | Must |
| P03-FR-010 | A Failed due-diligence outcome shall close the application as rejected and record CEO notification without requiring CEO approval. | Must |
| P03-FR-011 | The solution shall record the joint risk classification by Legal, Compliance and Finance as Standard, Medium or High, with rationale and date. | Must |
| P03-FR-012 | Standard- and Medium-risk applications shall route to the Sales Director for final approval. | Must |
| P03-FR-013 | High-risk applications shall route to the CEO with the signed assessment and Legal/Compliance advice. | Must |
| P03-FR-014 | A High-risk CEO decline shall reject and close the application; no further investigation or alternate approval route shall be offered. | Must |
| P03-FR-015 | The solution shall prevent progression where legal or sanctions prohibitions or mandatory clearance requirements are unresolved. | Must |
| P03-FR-016 | The solution shall record approval type, approver, outcome, date and supporting evidence reference. | Must |
| P03-FR-017 | Following required clearance and risk approval, the solution shall record Legal's instruction to Finance to create the customer in FreshPortal. | Must |
| P03-FR-018 | Finance shall be able to record completion of the FreshPortal duplicate check and its outcome before customer creation. | Must |
| P03-FR-019 | The solution shall record the FreshPortal customer ID and customer-creation outcome returned/confirmed by Finance or integration. | Must |
| P03-FR-020 | The solution shall record the Finance Director's credit-limit and payment-term decision separately from risk approval and customer creation; the customer shall remain blocked from trading until the decision and terms are recorded. | Must |
| P03-FR-021 | The solution shall record that the CEO was informed of the credit decision; this notification shall not be represented as CEO approval. | Should |
| P03-FR-022 | The solution shall not mark a distributor Ready for P04 until mandatory due-diligence, risk, FreshPortal customer and credit milestones are confirmed. Customer creation alone shall not confer trading authority. | Must |
| P03-FR-023 | The solution shall record the Finance notification to Sales and the Sales Director notification to the TSM. | Should |
| P03-FR-024 | The solution shall maintain an audit history of status changes, assignments, approvals and evidence-reference updates. | Must |
| P03-FR-025 | The solution shall support controlled role-based access to onboarding information and evidence references. | Must |
| P03-FR-026 | The solution shall prevent duplicate CRM Account creation during Lead conversion/onboarding, subject to agreed matching rules. | Must |
| P03-FR-027 | The solution shall display FreshPortal as the authoritative source for customer master and credit/terms data. | Must |
| P03-FR-028 | The solution shall record integration status and errors for FreshPortal customer creation exchange, where integration is implemented. | Should |
| P03-FR-029 | If the Sales Director declines a Standard- or Medium-risk application, the solution shall reject and close the application and retain the decision rationale, approver and date. | Must |

## 2. Non-functional and integration requirements

| ID | Requirement |
|---|---|
| P03-NFR-001 | Access shall be role-based and restricted to users with a legitimate business need. |
| P03-NFR-002 | Sensitive KYC/KYB source documents shall remain in the approved secure repository unless a separate data-protection and security assessment authorises CRM storage. |
| P03-NFR-003 | SharePoint links shall respect repository permissions; a CRM link must not grant access to an otherwise unauthorised user. |
| P03-NFR-004 | The solution shall retain an auditable history of decisions and status changes in accordance with an approved retention schedule. |
| P03-NFR-005 | FreshPortal shall remain authoritative for customer master, customer ID, credit limit and payment terms. |
| P03-NFR-006 | Integration shall use approved API credentials, least-privilege permissions, monitored retries and error logging, subject to technical design. |
| P03-NFR-007 | Duplicate matching shall be deterministic where possible and route uncertain matches to manual Finance review. |
| P03-NFR-008 | The process shall be testable without creating live or duplicate customer records; IT must approve the test approach because no sandbox is currently available. |
| P03-NFR-009 | Salesforce edition, licences, custom-object availability and approval functionality shall be confirmed before solution configuration. |
| P03-NFR-010 | Applicable legal, AML/KYC/KYB, sanctions, privacy and retention requirements shall be determined by Legal/Compliance for relevant jurisdictions. |

## 3. User stories and acceptance criteria

### US-P03-01 — Start onboarding after commercial qualification
**As a** TSM, **I want** a P03 onboarding record linked to the qualified prospect, **so that** due diligence can begin without losing the P02 history.

- Given a prospect has not passed P02, when a user attempts to start P03, then the system prevents the onboarding record from entering the active process.
- Given P02 suitability is approved, when P03 starts, then the onboarding record links to the originating prospect and records the owner and entry date.

### US-P03-02 — Manage evidence securely
**As a** Legal or Compliance user, **I want** to see the evidence checklist and secure document references, **so that** I can complete checks without exposing sensitive documents unnecessarily.

- Given evidence is requested, when the request is recorded, then evidence type, request date and responsible owner are visible.
- Given evidence is received, when the SharePoint reference is recorded, then the metadata and receipt date are traceable and repository permissions remain enforced.

### US-P03-03 — Record joint due-diligence outcome
**As a** Legal or Compliance user, **I want** both functions to sign the same assessment, **so that** the final outcome has joint accountability.

- Given only one function has signed, when a user attempts to set a final outcome, then the system prevents Pass or Failed.
- Given both functions have signed, when the outcome is saved, then the decision, signatories, date and assessment reference are retained.

### US-P03-04 — Manage further verification
**As a** TSM, **I want** outstanding evidence requests recorded, **so that** I can obtain the additional information and return it through the approved review route.

- Given Legal/Compliance select Further Verification Required, when the outcome is saved, then the case remains open and outstanding items are recorded.
- Given the TSM obtains additional evidence, when it is submitted, then Sales Director review is recorded before it is forwarded to Legal/Compliance.
- Given reassessment occurs, when the new outcome is recorded, then prior decisions and evidence references remain in the audit history.

### US-P03-05 — Apply risk-based approval
**As a** process owner, **I want** risk classification to route to the correct approver, **so that** authority levels are respected.

- Given a joint risk classification is Standard or Medium, when approval is requested, then it routes to the Sales Director.
- Given the classification is High, when approval is requested, then it routes to the CEO and includes the signed assessment reference and Legal/Compliance advice.
- Given the CEO declines a High-risk application, when the decision is saved, then the application is rejected and closed.

### US-P03-06 — Prevent prohibited progression
**As a** Compliance user, **I want** legal or sanctions prohibitions to block progression, **so that** commercial approval cannot override mandatory restrictions.

- Given a prohibition or mandatory clearance is unresolved, when a user attempts to progress the application, then the system blocks the transition and records the reason.

### US-P03-07 — Create a unique ERP customer
**As a** Finance user, **I want** to check FreshPortal for an existing customer before creation, **so that** duplicate customer records are avoided.

- Given a possible match is found, when Finance records the result, then customer creation is held for manual resolution.
- Given no duplicate is identified and all required approvals are evidenced, when Finance creates the customer, then the FreshPortal customer ID is recorded against the onboarding record.

### US-P03-09 — Record Sales Director rejection for Standard/Medium risk

**As a** Sales Director, **I want** a declined Standard- or Medium-risk application to be rejected and closed with an auditable decision record, **so that** the approval route has a clear terminal outcome.

- Given a Standard- or Medium-risk application is awaiting Sales Director approval, when the Sales Director declines it, then the application is rejected and closed.
- The decision rationale, approver, date and supporting evidence reference are retained.
- The CEO is not routed an approval task for this Standard/Medium decision.

### US-P03-08 — Record credit approval separately
**As a** Finance Director, **I want** to approve credit limit and payment terms as a separate decision, **so that** credit authority is not confused with due-diligence or risk approval.

- Given a customer has been created but credit approval is outstanding, when an order-readiness check is attempted, then trading and P04 readiness remain blocked.
- Given the Finance Director approves the credit limit and payment terms, when the decision is recorded, then the customer may proceed only after all other mandatory gates are confirmed.
- Given the CEO is notified, when notification is recorded, then it is not represented as a credit approval.

### US-P03-09 — Release customer to Sales
**As a** Sales Director, **I want** the TSM to be notified only after mandatory onboarding gates are complete, **so that** orders are not initiated for an unapproved customer.

- Given any mandatory P03 gate is incomplete, when readiness is evaluated, then Ready for P04 is unavailable.
- Given the customer ID and required credit decision are confirmed and Sales is notified, when readiness is set, then the record moves to Approved Customer — Ready for P04.

## 4. UAT scenarios

| Test ID | Scenario | Expected result |
|---|---|---|
| P03-UAT-001 | Attempt P03 start before P02 suitability passes | Active onboarding is blocked |
| P03-UAT-002 | Start P03 after P02 pass | Linked onboarding record and accountable roles are created |
| P03-UAT-003 | Record evidence request | Evidence type, owner and request date are captured |
| P03-UAT-004 | Record SharePoint evidence reference | Reference and metadata are retained; permissions remain controlled |
| P03-UAT-005 | Attempt final Pass with Legal signature only | System blocks final outcome |
| P03-UAT-006 | Record both Legal and Compliance signatures | Final outcome can be recorded with signatories and date |
| P03-UAT-007 | Set Further Verification Required | Case remains open with outstanding checks |
| P03-UAT-008 | Submit further evidence without Sales Director review | Forwarding/review gate prevents progression |
| P03-UAT-009 | Reassess after further evidence | New outcome recorded; previous history retained |
| P03-UAT-010 | Set Failed with both signatures | Application closes as rejected; CEO notification recorded |
| P03-UAT-011 | Attempt CEO approval as a substitute for Legal/Compliance clearance | Progression remains blocked |
| P03-UAT-012 | Jointly classify Standard risk | Classification and rationale recorded; Sales Director approval route starts |
| P03-UAT-013 | Jointly classify Medium risk | Sales Director approval route starts |
| P03-UAT-014 | Jointly classify High risk | CEO approval route starts with signed assessment reference |
| P03-UAT-015 | CEO declines High-risk application | Application closes as rejected; no alternative route offered |
| P03-UAT-016 | Attempt progression with unresolved sanctions/legal prohibition | System blocks progression |
| P03-UAT-017 | Finance duplicate check finds existing customer | Creation is held for manual resolution |
| P03-UAT-018 | Finance duplicate check finds no match | Customer creation may proceed once approvals are complete |
| P03-UAT-019 | Finance records FreshPortal customer ID | ID is linked to onboarding record; ERP remains authoritative |
| P03-UAT-020 | Finance Director records credit decision | Credit decision is separate from risk approval and customer creation |
| P03-UAT-021 | CEO notification of credit decision is recorded | Notification is not treated as approval |
| P03-UAT-022 | Attempt Ready for P04 with credit decision outstanding | Readiness is blocked |
| P03-UAT-023 | Attempt Ready for P04 without FreshPortal customer ID | Readiness is blocked |
| P03-UAT-024 | All gates complete and Sales notification recorded | Status becomes Approved Customer — Ready for P04 |
| P03-UAT-025 | Unauthorised user attempts to open sensitive SharePoint evidence | Access is denied by SharePoint permissions |
| P03-UAT-026 | Review audit history after reassessment and approval | Previous outcomes, signatories and status changes remain traceable |
| P03-UAT-027 | Integration call fails during customer creation | Error is logged; no false success/readiness status is displayed |
| P03-UAT-028 | CRM detects possible duplicate Account | Conversion/onboarding is held for agreed duplicate resolution |
| P03-UAT-029 | P03-FR-029 / US-P03-09 | Sales Director declines a Standard- or Medium-risk application | Application is rejected and closed; decision rationale, approver and date are retained |

## 5. Traceability summary

| Process control / outcome | Requirements | UAT |
|---|---|---|
| P02 gate and onboarding record | FR-001–003 | 001–002 |
| Evidence handling and review | FR-004–005, NFR-001–003 | 003–004, 008, 025 |
| Joint due diligence and further verification | FR-006–009 | 005–009 |
| Failed due diligence | FR-010 | 010 |
| Risk classification and approval routing | FR-011–016 | 012–015 |
| Legal/sanctions restriction | FR-015, NFR-010 | 011, 016 |
| FreshPortal duplicate check and creation | FR-017–019, FR-026–028, NFR-005–008 | 017–019, 027–028 |
| Credit approval and CEO notification | FR-020–021 | 020–021 |
| Ready for P04 | FR-022–023 | 022–024 |
| Audit and access controls | FR-024–025, NFR-001–004 | 025–026 |

## 6. Test execution and sign-off

- **Business UAT owner:** Business Owner / designated process owner.
- **Test participants:** TSM, Sales Director, Legal, Compliance, Finance, Finance Director and IT as applicable.
- **BA support:** prepare scenarios, facilitate execution, capture evidence, log defects, maintain traceability and support retesting.
- **Acceptance:** business owners confirm expected results; Legal/Compliance validate due-diligence and evidence controls; Finance validates ERP customer/credit controls; IT validates integration and access controls.
- **Environment:** no FreshPortal sandbox is currently available. IT and the implementation partner must agree a safe test method before any live customer creation or API test.
- **Exit:** all Must requirements tested; critical/high defects resolved or formally accepted; evidence retained; process owners sign UAT.

## 7. Dependencies and exclusions

- Final risk thresholds and approval delegation.
- Objective risk thresholds for Standard, Medium and High risk.
- Confirmed Lead conversion and duplicate-account strategy.
- Confirmed Salesforce edition, licences, custom-object and approval capability.
- Approved SharePoint access, retention and privacy model.
- FreshPortal API design, credentials, duplicate matching, error handling and test strategy.
- Ownership and target timeframes for Further Verification Required cases.

This package does not define legal policy, replace Legal/Compliance judgement, or authorise storage of sensitive documents in Salesforce.
