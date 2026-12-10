# SaaS Security Risk & Compliance Readiness Project

**A simulated GRC portfolio project by Sean Pollard**

> **Disclaimer:** This is a fictional, simulated project created for portfolio and learning purposes. "Northstar Workflow" and "Fernhill Payments" are invented companies. No real organization, employer, or customer data is represented. Framework references are paraphrased mappings, not reproductions of the AICPA Trust Services Criteria or ISO/IEC 27001:2022.

### Overview

This project walks through a security risk and compliance readiness assessment for Northstar Workflow, a fictional small B2B SaaS company that is fielding customer security questionnaires and preparing for a potential SOC 2 engagement. It shows the full governance, risk, and compliance (GRC) workflow: scoping, risk assessment, framework gap analysis, policy writing, vendor risk management, remediation planning, and executive reporting.

### Scenario

Northstar is a remote-first company running its platform on a third-party cloud provider, with outside vendors for payment processing and customer support. Its security practices grew informally: access is requested by email, offboarding has no checklist, vulnerability alerts are not tracked to closure, there is no incident response plan, and audit evidence is scattered. Leadership asked for an assessment of where the company stands and a practical plan to become audit-ready.

### Repository Contents

| File | What It Contains |
|---|---|
| [`01_project_scope.md`](01_project_scope.md) | Fictional company profile, objectives, scope, and assumed current state |
| [`02_risk_assessment_and_register.md`](02_risk_assessment_and_register.md) | 3×3 likelihood × impact methodology and a register of 8 rated risks |
| [`03_gap_analysis_soc2_iso27001.md`](03_gap_analysis_soc2_iso27001.md) | 23 control areas mapped to SOC 2 Common Criteria and ISO/IEC 27001:2022 Annex A |
| [`04_access_control_policy.md`](04_access_control_policy.md) | Sample access control policy written to close the access gaps |
| [`05_vendor_security_assessment.md`](05_vendor_security_assessment.md) | Vendor tiering method and a scored assessment of a fictional payment processor |
| [`06_remediation_tracker.md`](06_remediation_tracker.md) | 27 prioritized actions across three phases, with owners, targets, and status |
| [`07_leadership_summary.md`](07_leadership_summary.md) | One-page executive summary with decisions requested from leadership |

### Key Results (Simulated)

| Measure | Result |
|---|---|
| Risks identified | 8 (4 High, 4 Medium) |
| Control areas assessed | 23 (1 in place, 9 partial, 13 not in place) |
| Vendor assessed | Payment processor rated Adequate (2.4 / 3), approved with conditions |
| Remediation actions | 27, phased over 180 days |

### Skills Demonstrated

**Risk Management:** risk identification, qualitative likelihood × impact scoring, treatment decisions, residual risk projection.

**Compliance & Frameworks:** SOC 2 Trust Services Criteria (Security), ISO/IEC 27001:2022 Annex A control mapping, audit readiness and evidence planning.

**Policy & Governance:** access control policy writing, least privilege, MFA, privileged access, periodic access reviews, exception handling.

**Third-Party Risk Management:** vendor tiering, SOC 2 report review including complementary user entity controls (CUECs), contract security terms, fourth-party risk.

**Program Management & Communication:** phased remediation planning, ownership and escalation, executive-level reporting.

### How the Documents Connect

Each document builds on the previous one and uses shared IDs so findings can be traced end to end. Risks (R-01 to R-08) in the risk register drive the gap analysis, the policy and vendor assessment address specific gaps and produce findings (F-01 to F-05), and every risk and finding becomes a remediation action (A-01 to A-27) in the tracker. The leadership summary rolls everything up for decision-makers.

### Limitations

This project is based on simulated interviews and assumptions, not testing of real systems. It covers a selected subset of SOC 2 and ISO/IEC 27001:2022 controls and is not an audit opinion, certification assessment, or legal advice.

### About the Author

Sean Pollard is a security compliance professional with CompTIA Security+ and CySA+ certifications, an MBA, and experience in IT risk, access control, and audit evidence support. He is pursuing remote GRC and security compliance roles.
