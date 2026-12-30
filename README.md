# AI Risk Registry

[![License: MIT](https://img.shields.io/badge/License-MIT-155142.svg)](LICENSE)

### Governance · risk assessment · treatment tracking · executive reporting

A portfolio demonstration of a lightweight AI governance risk system of record, designed for a fictional generative AI customer-support agent. The goal is to turn a risk assessment into accountable mitigation and review actions without requiring a dedicated GRC platform.

**Example dashboard:** 12 active risks · 13.9/25 average risk score · 4 critical · 6 high · 2 moderate.

## Visual Previews

### Executive Dashboard & 5x5 Risk Heatmap
![AI Risk Registry Executive Dashboard and 5x5 Risk Heatmap](docs/screenshots/dashboard.svg)

### Linked 12-Role RACI Accountability Matrix
![Linked 12-Role RACI Accountability Matrix](docs/screenshots/raci-matrix.svg)

<details>
<summary><strong>Preview: One-Page Case Study PDF</strong></summary>
<br/>
<img src="docs/screenshots/case-study.png" alt="AI Risk Registry One-Page Case Study PDF preview" width="100%" />
</details>

## Deliverables

| File | Purpose |
| --- | --- |
| [Excel risk registry](AI%20Risk%20Registry%20-%20Portfolio%20Edition.xlsx) | Editable risk register, live dashboard, beginner guide, review log and linked RACI matrix |
| [One-page case study](AI%20Risk%20Registry%20-%20Portfolio%20Case%20Study.pdf) | Portfolio overview of the problem, design, method, and results |

## Workflow

1. **Identify:** assign a stable risk ID, describe the risk and its consequences, and rate likelihood and impact from 1 to 5.
2. **Assess:** multiply likelihood × impact to calculate a current risk score from 1 to 25.
3. **Treat:** assign an accountable owner, specify a mitigation plan, and set a review date.
4. **Monitor:** use the dashboard's 5×5 heatmap, score distribution, and ranked priority queue to focus attention; investigate overdue and incomplete records.
5. **Review:** record assessment changes and supporting evidence in the review log. Record acceptance or closure evidence rather than assuming risk has disappeared.

### Risk scoring

| Score | Priority |
| --- | --- |
| 1–4 | Low |
| 5–9 | Moderate |
| 10–15 | High |
| 16–25 | Critical |

The active-risk average excludes closed and invalid/unscored entries. Accepted risks remain in view. Scores reflect recorded assessments, not independently validated residual risk. Sample records are synthetic; the workbook is not a compliance certification or automated audit trail.

## Getting started

Open the workbook in Excel and read **Start Here**. Edit the sample records or replace them with your own authorized records. Keep the headings and formula columns intact, use the drop-downs, record supporting evidence, and refresh review dates routinely. The template has 250 preformatted risk rows.

## RACI accountability matrix

The fifth worksheet, **RACI Matrix**, connects the existing risks to twelve stakeholder roles by stable Risk ID. The sample contains all twelve risk records with proposed assignments:

- **R (Responsible):** performs the mitigation or control work.
- **A (Accountable):** owns the decision and approves the treatment; exactly one per risk, matching the registry's assigned owner.
- **C (Consulted):** supplies specialist or dependent-team input.
- **I (Informed):** receives status updates and decisions.

Select a Risk ID, assign letters from the dropdown, and check the coverage metrics. The worksheet pulls the risk name, current score, owner and status from the register, even when rows are reordered. It flags missing/duplicate IDs, absent or multiple accountable roles, missing responsible roles, invalid letters and accountable-owner mismatches. A green Ready result means the assignment structure is valid, not that the risk has been accepted or treated.

The example has 12 ready assignments and no unassigned registry risks. Replace the proposed roles with your actual operating model and record approvals in the review log. The [RACI assignments CSV](examples/raci_assignments.csv) is a static snapshot of the demo matrix for downstream processing.

## Governance references

The design is informed by the NIST AI Risk Management Framework and the Generative AI Profile, not a claim of full conformance:

- [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1)
- [NIST AI 600-1, Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

## Scope and limitations

Authored portfolio template. All sample systems, risk assessments and stakeholder roles are fictional. No actual control effectiveness, approval, audit results or certification is claimed.

## Generate a portable heatmap

The [sample active-risk CSV](examples/active_risks.csv) is an export of the twelve fictional risk records, ready for the companion [AI Risk Matrix Generator](https://github.com/Joieux/ai-risk-matrix-portfolio). To export new records, copy the active, validly rated rows to a separate CSV with headings `risk_id,title,likelihood,impact,owner` (optional context columns can follow). Keep IDs unique and exclude closed risks for a like-for-like dashboard comparison. The CSV is a snapshot, not a live sync; refresh it after edits.

## Related projects

- [AI release policy gate](https://github.com/Joieux/ai-policy-as-code-portfolio)
- [Continuous AI control monitoring](https://github.com/Joieux/ai-compliance-as-code)
- [Evidence-to-remediation workflow](https://github.com/Joieux/ai-grc-remediation-engine)
- [AI risk registry and RACI matrix](https://github.com/Joieux/ai-risk-registry)
- [AI risk assessment matrix generator](https://github.com/Joieux/ai-risk-matrix-portfolio)
