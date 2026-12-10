# Northstar Workflow — SOC 2 & ISO/IEC 27001:2022 Gap Analysis

> **Simulated portfolio project.** Northstar Workflow is a fictional company. All controls, statuses, and findings below are invented for demonstration. Framework references are paraphrased summaries for mapping purposes only; they are not quotations of the AICPA Trust Services Criteria or the ISO/IEC 27001:2022 standard, and this document is not an audit opinion or certification assessment.

### 1. Purpose

This gap analysis compares Northstar Workflow's simulated current controls against a selected set of SOC 2 Trust Services Criteria (Security category, Common Criteria) and ISO/IEC 27001:2022 Annex A controls. The goal is to show leadership where Northstar stands before engaging a CPA firm for a SOC 2 readiness review, and to connect each gap to the risks in the risk register (`02_risk_assessment_and_register.md`).

### 2. Approach

The analysis covers the same six areas as the risk assessment. For each control area, the expected practice was summarized in plain language, mapped to the most relevant SOC 2 criterion and ISO Annex A control, compared against the simulated current state, and given a status. The mapping is intentionally selective: it focuses on the controls most likely to be raised in customer security questionnaires and an early SOC 2 readiness review, not on full coverage of either framework.

#### 2.1 Status Definitions

| Status | Meaning |
|---|---|
| **In place** | Control is designed, operating, and evidence can be produced on request. |
| **Partial** | Some elements exist, but the control is informal, inconsistent, or lacks evidence. |
| **Not in place** | No meaningful control exists today. |

### 3. Gap Analysis Matrix

#### 3.1 Access Management

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Access provisioning with approval | CC6.2 | 5.15, 5.18 | Requests sent by email; no approval record kept. | Partial | R-02 |
| Timely removal of access at termination | CC6.2, CC6.3 | 5.18, 6.5 | HR emails IT; no checklist or confirmation of removal. | Partial | R-01 |
| Periodic user access reviews | CC6.2, CC6.3 | 5.18 | No reviews performed or documented. | Not in place | R-02 |
| Privileged access restricted and individually assigned | CC6.1 | 8.2 | Shared admin account on hosting console. | Not in place | R-03 |
| Multi-factor authentication | CC6.1 | 8.5 | MFA enforced on company email; not on shared admin account. | Partial | R-03 |

#### 3.2 Vendor Security

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Vendor inventory and risk tiering | CC9.2 | 5.19 | No central list of vendors or data they access. | Not in place | R-04 |
| Security review before onboarding | CC9.2 | 5.19, 5.20 | Informal review before purchase; not documented consistently. | Partial | R-04 |
| Security terms in vendor contracts | CC9.2 | 5.20 | Relies on vendors' standard terms; not reviewed for security. | Partial | R-04 |
| Ongoing vendor monitoring and reassessment | CC9.2 | 5.22 | No reassessment schedule; SOC reports not collected annually. | Not in place | R-04 |

#### 3.3 Vulnerability Management

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Vulnerability identification (scanning) | CC7.1 | 8.8 | Cloud and scanning tools generate alerts. | In place | R-05 |
| Tracking with owners and severity-based timelines | CC7.1 | 8.8 | No central tracker; no defined remediation timelines. | Not in place | R-05 |
| Remediation verification and reporting | CC7.1, CC4.1 | 8.8 | No confirmation that fixes are applied; no reporting to leadership. | Not in place | R-05 |

#### 3.4 Incident Response

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Documented incident response plan and roles | CC7.4 | 5.24 | No written plan; roles undefined. | Not in place | R-06 |
| Event reporting, triage, and severity levels | CC7.3 | 5.25, 6.8 | Employees report to IT informally; no severity criteria. | Partial | R-06 |
| Response, escalation, and customer notification | CC7.4 | 5.26 | No escalation path or notification procedure. | Not in place | R-06 |
| Post-incident review and lessons learned | CC7.5 | 5.27 | Not performed. | Not in place | R-06 |

#### 3.5 Policies & Awareness

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Approved information security policies | CC5.3 | 5.1 | Policies exist in draft; not approved by leadership. | Partial | R-07 |
| Employee policy acknowledgment | CC2.2, CC5.3 | 5.1, 6.2 | No acknowledgment records. | Not in place | R-07 |
| Recurring security awareness training | CC1.4, CC2.2 | 6.3 | Training given once at onboarding only. | Partial | R-07 |

#### 3.6 Audit Readiness

| Control Area | SOC 2 | ISO Annex A | Simulated Current State | Status | Risk |
|---|---|---|---|---|---|
| Formal risk assessment process | CC3.1, CC3.2 | 5.7 (supporting), Clause 6.1* | First risk assessment completed as part of this project. | Partial | R-08 |
| Control inventory with named owners | CC5.3 | 5.2 | No owners assigned; responsibilities informal. | Not in place | R-08 |
| Centralized evidence collection | CC4.1 | 5.37 | Evidence scattered across email, chat, and personal drives. | Not in place | R-08 |
| Periodic internal review of controls | CC4.1 | 5.35, 5.36 | No internal reviews performed. | Not in place | R-08 |

*\*Risk assessment in ISO/IEC 27001 is primarily a management-system clause requirement rather than an Annex A control; it is listed here for completeness.*

### 4. Results Summary

Across 23 control areas reviewed, the simulated results are as follows.

| Area | In place | Partial | Not in place | Total |
|---|---:|---:|---:|---:|
| Access management | 0 | 3 | 2 | 5 |
| Vendor security | 0 | 2 | 2 | 4 |
| Vulnerability management | 1 | 0 | 2 | 3 |
| Incident response | 0 | 1 | 3 | 4 |
| Policies & awareness | 0 | 2 | 1 | 3 |
| Audit readiness | 0 | 1 | 3 | 4 |
| **Total** | **1** | **9** | **13** | **23** |

Northstar is early in its readiness journey: most controls are either informal or absent. That pattern is typical for a small SaaS company that has grown without a dedicated security function, and most gaps are documentation and process gaps rather than technology gaps. Vulnerability management and incident response show the widest gaps relative to their risk ratings, and audit readiness gaps will block a SOC 2 engagement regardless of how strong other controls become.

### 5. Key Findings

**Finding 1 — Vulnerabilities are found but not managed.** Scanning works, but without a tracker, owners, and timelines there is no way to show an auditor or customer that critical issues are fixed promptly. This maps to the highest-rated risk (R-05).

**Finding 2 — Access lifecycle lacks evidence.** Access is granted and removed, but nothing proves it was approved, removed on time, or reviewed. Access control is one of the most heavily tested areas in a SOC 2 examination, so this gap carries outsized audit impact (R-01, R-02, R-03).

**Finding 3 — No incident response capability on paper.** Without a plan, roles, and escalation path, Northstar cannot answer common questionnaire items about incident handling or meet customer notification commitments (R-06).

**Finding 4 — Third-party risk is invisible.** Without an inventory, Northstar cannot say which vendors touch customer or payment data, which is a common question from enterprise customers (R-04).

**Finding 5 — The foundation for an audit is missing.** Unapproved policies, no control owners, and scattered evidence mean that even working controls cannot be demonstrated (R-07, R-08).

### 6. Recommended Sequencing

Remediation should start with the foundation, because it makes every other control auditable: approve core policies, assign control owners, and set up a single evidence repository. In parallel, close the High-rated operational gaps in vulnerability tracking, offboarding, and incident response. Vendor management, access reviews, privileged access cleanup, and recurring training follow in the second phase. Detailed actions, owners, and target dates will be captured in the remediation tracker.

### 7. Limitations

This analysis is based on simulated interviews and assumptions, not testing of real systems. It covers a selected subset of SOC 2 Common Criteria and ISO/IEC 27001:2022 Annex A controls; it does not address other SOC 2 categories (Availability, Confidentiality, Processing Integrity, Privacy) or the full ISO management-system clauses. A CPA firm or accredited certification body would make the final determination in a real engagement.
