# MindDon — Simulated UAT Defect Log

> All defects below are synthetic examples only. They do not describe observed defects in a real Salesforce or FreshPortal environment.

| Defect ID | Related test | Severity | Example deviation | Proposed owner | Simulated disposition |
|---|---|---|---|---|---|
| SIM-DEF-001 | P02-UAT-008 | High | Qualification control permits progression with an assessment criterion not passed. | Salesforce configuration lead | Fix proposed; retest required |
| SIM-DEF-002 | P02-UAT-012 | High | Rejection status changes before CEO decision is recorded. | Salesforce configuration lead | Fix proposed; retest required |
| SIM-DEF-003 | P03-UAT-011 | Critical | Restricted party screening outcome is not enforced as a stop condition. | Compliance / solution lead | Release blocker; retest required |
| SIM-DEF-004 | P03-UAT-018 | High | Duplicate customer check does not reliably prevent duplicate FreshPortal creation. | Integration lead | Fix proposed; retest required |
| SIM-DEF-005 | P03-UAT-025 | High | Sensitive evidence visibility is broader than the proposed role model. | Security lead | Fix proposed; retest required |
| SIM-DEF-006 | P04-UAT-009 | High | Quote proceeds despite a conflict with approved customer payment terms. | Sales / Finance solution lead | Fix proposed; retest required |
| SIM-DEF-007 | P04-UAT-016 | High | Finance three-way check does not retain a complete exception decision trail. | Finance / solution lead | Fix proposed; retest required |
| SIM-DEF-008 | P05-UAT-005 | Critical | Sourcing gate permits progression while LC status is discrepant. | ERP / integration lead | Release blocker; retest required |
| SIM-DEF-009 | P05-UAT-012 | Critical | Batch status changes to Quality Released without both required approvals. | QA / Production solution lead | Release blocker; retest required |
| SIM-DEF-010 | P05-UAT-019 | High | Delivery is treated as complete without distributor acceptance evidence. | Export / solution lead | Fix proposed; retest required |

## Defect lifecycle

1. Record reproducible steps, expected result, actual result, test ID and evidence reference.
2. Assess severity, business impact, workaround and affected requirements.
3. Assign a named resolver and target resolution.
4. Record fix/build reference and deploy to the test environment.
5. Retest the original failed scenario and preserve both execution records.
6. Run regression tests for affected process controls.
7. Close only when evidence supports the corrected outcome and the relevant owner accepts it.

The dispositions above are illustrative workflow states, not evidence that fixes were implemented or retests passed.
