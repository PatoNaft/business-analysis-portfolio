# MindDon — Post-UAT Approach and Defect Management

**Project:** MINDDON-CRM-001  
**Phase:** 4 — Post-UAT and business readiness  
**Version:** 1.0  
**Status:** Simulated portfolio artefact  
**Snapshot:** 13 December 2026

> **Simulation disclosure:** All defect dispositions, retest outcomes, dates, owners, evidence references and readiness judgements in Phase 4 are synthetic examples. No Salesforce org, FreshPortal sandbox or production environment was accessed. No actual fixes, retests, approvals or deployment have occurred.

## 1. Purpose

Define the controls that follow an initial UAT cycle: defect triage, fix verification, retesting, regression, residual-risk review and business readiness assessment. The Business Analyst maintains traceability and reporting; technical teams own fixes; business owners determine whether outcomes meet business needs and whether residual risks can be accepted.

## 2. Starting position

The Phase 3 simulated snapshot contained 116 planned scenarios: 94 Pass, 10 Fail and 12 Blocked. The defect log contained 10 illustrative defects: three Critical and seven High. Phase 4 models a follow-up cycle without overwriting the original execution history.

## 3. Defect lifecycle and governance

1. **Log:** retain the original test ID, requirement, steps, expected and actual result, evidence, environment/build and reporter.
2. **Triage:** assess severity, business impact, affected process, data/security/control implications, workaround and priority.
3. **Assign:** identify a resolver, accountable owner, target build and target date.
4. **Fix:** technical owner records the change and release/build reference.
5. **Retest:** original tester or designated business representative repeats the failed scenario using controlled data.
6. **Regression:** assess and test related requirements, workflows, permissions, integrations and downstream processes.
7. **Close:** close only when the retest passes, evidence is retained and the appropriate owner confirms the outcome.
8. **Residual risk:** unresolved defects require a documented workaround, impact, owner, target date and explicit acceptance by an authorised decision-maker. Critical control defects should normally block release.

## 4. Severity and release treatment

| Severity | Treatment |
|---|---|
| Critical | Blocks go-live unless the issue is resolved and verified. No informal waiver. |
| High | Normally blocks go-live where core process, financial, privacy, security or audit controls are affected; formal risk decision required. |
| Medium | May be accepted only with a documented workaround, accountable owner and target date. |
| Low | May be deferred through controlled backlog and release approval. |

Severity is not the same as priority. The business impact and affected control determine severity; delivery urgency and dependencies inform priority.

## 5. Retest and regression evidence

A retest record should preserve:
- Original defect and failed test references.
- Fix/build identifier and deployment date to test environment.
- Retest tester, role, date and test data reference.
- Actual result and evidence identifier.
- Pass/Fail/Blocked outcome.
- Regression scope, results and residual issues.
- Defect closure decision and approver.

Never replace the original failed outcome with a later pass. Retain both to preserve the audit trail.

## 6. Simulated Phase 4 outcome model

The companion register models:
- Seven High defects resolved and retested successfully.
- Three Critical defects remain unresolved and remain release blockers.
- Ten previously Blocked scenarios subsequently pass after illustrative prerequisites are assumed available.
- Two scenarios remain Blocked.
- Final scenario position: 111 Pass, 3 Fail and 2 Blocked (116 total).
- A separate 20-case regression sample: 18 Pass, 2 Fail, with failures linked to unresolved critical controls.

These are synthetic scenario outcomes, not real execution evidence or a claim that fixes have been implemented.

## 7. Governance and decision rights

| Role | Accountability |
|---|---|
| Business Owner / Process Owner | Confirms business outcome and accepts or rejects residual business risk. |
| UAT Lead | Coordinates retest, regression, reporting and exit criteria. |
| Business Analyst | Maintains traceability, facilitates retest, records evidence and prepares impact analysis. |
| Technical / Integration Lead | Owns technical diagnosis, fix, build and technical verification. |
| Security / Compliance / Finance / Operations | Validates their specialist controls and advises on residual risk. |
| Sponsor / authorised governance forum | Makes formal release decision within delegated authority. |

The proposed roles are illustrative and must be confirmed for a real project.

## 8. Exit criteria

Post-UAT can be recommended complete only when:
- All failed scenarios have a verified resolution or an explicitly approved disposition.
- Critical defects are resolved and retested successfully.
- Regression tests pass for affected processes and controls.
- Remaining blocked tests have been completed or formally excluded with rationale.
- Requirements traceability and evidence are reviewed.
- Operational procedures, support ownership and training are ready.
- Business owners provide documented acceptance.

A post-UAT report is not a deployment approval. Deployment remains a separate decision gate.
