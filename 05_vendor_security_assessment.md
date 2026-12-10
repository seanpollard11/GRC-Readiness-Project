# Northstar Workflow — Vendor Security Assessment

> **Simulated portfolio project.** Northstar Workflow and the vendor assessed here, "Fernhill Payments," are fictional companies. Any resemblance to a real company is unintended. All questionnaire responses, report details, scores, and findings are invented for demonstration. Framework references are paraphrased mappings, not quotations. This document addresses risk R-04 in `02_risk_assessment_and_register.md` and the vendor security gaps in `03_gap_analysis_soc2_iso27001.md`.

### 1. Purpose

This document defines how Northstar Workflow tiers and assesses third-party vendors, then applies that method to one vendor: Fernhill Payments, the processor that handles Northstar's customer subscription billing. It shows how Northstar decides how much scrutiny a vendor needs, what evidence it reviews, how it scores the result, and how it records the decision and follow-up actions.

### 2. Vendor Tiering Method

Every vendor is placed in a tier before onboarding and again at each reassessment. The tier sets how deep the review goes and how often it repeats.

#### 2.1 Tiering Criteria

| Question | If "Yes" |
|---|---|
| Does the vendor store, process, or transmit customer data or payment data? | Tier 1 candidate |
| Would a vendor outage stop Northstar from delivering its service or collecting revenue? | Tier 1 candidate |
| Does the vendor have access to Northstar's production systems or source code? | Tier 1 candidate |
| Does the vendor access internal Northstar data only (employee, financial, business)? | Tier 2 |
| Does the vendor access no Northstar data and have no system access? | Tier 3 |

A vendor that meets any Tier 1 criterion is Tier 1. Otherwise it is Tier 2 if it touches internal data, and Tier 3 if it touches none.

#### 2.2 Tier Requirements

| Tier | Review Depth | Required Evidence | Reassessment |
|---|---|---|---|
| **Tier 1 — Critical** | Full assessment and scorecard | Independent audit report (SOC 2 Type II or ISO 27001 certificate), security questionnaire, contract security review | Annually |
| **Tier 2 — Moderate** | Standard questionnaire | Questionnaire; audit report if available | Every 2 years |
| **Tier 3 — Low** | Basic check | Confirmation of no data or system access | At contract renewal |

### 3. Vendor Profile — Fernhill Payments (Simulated)

| Field | Detail |
|---|---|
| Service | Subscription billing and card payment processing for Northstar customers |
| Data involved | Customer billing contacts, payment card data (held by vendor, tokenized to Northstar), invoices |
| Business criticality | High — an outage stops new sign-ups and renewals |
| System access | API integration with the Northstar application; no access to Northstar production servers |
| Business owner | Finance Lead |
| Assessment type | Initial formal assessment of an existing vendor (no prior documented review) |
| Assessed by | Security & Compliance Lead |
| **Assigned tier** | **Tier 1 — Critical** (handles payment and customer data; outage affects revenue) |

### 4. Evidence Reviewed

The assessment relied on the following simulated evidence.

| Evidence | Status | Notes |
|---|---|---|
| SOC 2 Type II report (12-month period) | Received | Report period ended 7 months ago; unqualified opinion |
| Bridge letter covering the gap since report end | Requested | Not yet received |
| PCI DSS Attestation of Compliance | Received | Current, Level 1 service provider |
| Northstar security questionnaire (40 questions) | Received | Completed by vendor's security team |
| Master services agreement and data processing terms | Reviewed | Reviewed by Security & Compliance Lead with Finance Lead |
| Public status page and incident history | Reviewed | Two minor service disruptions in past 12 months |

#### 4.1 SOC 2 Report Review Notes

The auditor issued an unqualified (clean) opinion. One exception was noted: in a sample of terminated employees, one account was removed later than the vendor's own stated timeline. The vendor's management response says the process was automated during the period. The report lists **Complementary User Entity Controls (CUECs)**, which are controls Fernhill expects its customers to operate. The most relevant to Northstar are protecting API keys, restricting who can access the vendor's billing dashboard, enabling MFA for dashboard users, and reviewing dashboard user access periodically. Northstar currently does not operate two of these consistently (see Finding F-02).

### 5. Security Scorecard

Each domain is scored from 1 to 3 based on the evidence: **3 = Strong** (control documented, independently tested, no material issues), **2 = Adequate** (control exists with minor gaps or limited evidence), **1 = Weak** (control missing or significant issues). The overall score is the average.

| Domain | Score | Basis |
|---|---:|---|
| Security governance and policies | 3 | Policies approved annually; dedicated security team; SOC 2 tested |
| Access control and authentication | 2 | MFA enforced internally; one SOC 2 termination exception |
| Data protection and encryption | 3 | Encryption in transit and at rest; card data tokenized; PCI DSS AOC current |
| Vulnerability and change management | 3 | Regular scanning and annual penetration test; change control tested in SOC 2 |
| Incident response and breach notification | 2 | IR program tested; contract notification window is "without undue delay" with no defined hours |
| Business continuity and availability | 2 | Multi-region hosting; recovery objectives stated but not contractually committed |
| Subservice organizations (fourth parties) | 2 | Relies on a major cloud provider (carved out of SOC 2 scope); provider's own reports available |
| Audit evidence currency | 2 | SOC 2 report 7 months past period end; bridge letter pending |
| **Overall (average)** | **2.4** | **Adequate** |

An overall score of 2.5 or higher is Strong, 1.8 to 2.4 is Adequate, and below 1.8 is Weak. Tier 1 vendors rated Weak cannot be approved without leadership sign-off.

### 6. Findings

| ID | Finding | Owner | Action | Rating |
|---|---|---|---|---|
| F-01 | Contract does not set a specific breach notification window. | Finance Lead | Negotiate an amendment requiring notice within a defined number of hours (target: 72 or fewer) at next renewal. | Medium |
| F-02 | Northstar does not consistently operate two CUECs: MFA on billing dashboard users and periodic dashboard access reviews. | IT Operations Lead | Enforce MFA on all dashboard users; add the dashboard to quarterly access reviews under Access Control Policy §4.9. | Medium |
| F-03 | SOC 2 report period ended 7 months ago; no bridge letter yet. | Security & Compliance Lead | Obtain bridge letter; calendar the next report request for its expected release. | Low |
| F-04 | SOC 2 termination exception at the vendor. | Security & Compliance Lead | Confirm the automated fix in the next SOC 2 report; no Northstar action needed now. | Low |
| F-05 | Recovery objectives are stated but not contractual. | Finance Lead | Request an uptime commitment in the next contract renewal; accept until then. | Low |

Finding F-02 is the most important result: it is a gap on **Northstar's side**, not the vendor's. A vendor's clean audit report only protects Northstar if Northstar operates the controls the vendor relies on its customers to perform.

### 7. Assessment Decision

| Field | Decision |
|---|---|
| Overall rating | Adequate (2.4) |
| Residual risk | Medium, reducing to Low once F-01 and F-02 are closed |
| Decision | **Approved with conditions** — continue the relationship; close F-02 within 30 days and F-01 at contract renewal |
| Risk acceptance | Finance Lead accepts F-05 until renewal |
| Next reassessment | 12 months from approval, or sooner after a vendor breach, major service change, or qualified audit opinion |

### 8. Framework and Risk Mapping

| Activity | Risk Addressed | SOC 2 (paraphrased) | ISO/IEC 27001:2022 Annex A |
|---|---|---|---|
| Vendor tiering and inventory | R-04 | CC9.2 | 5.19 |
| Contract security terms review | R-04 | CC9.2 | 5.20 |
| Fourth-party (subservice) review | R-04 | CC9.2 | 5.21 |
| Annual reassessment and monitoring | R-04 | CC9.2 | 5.22 |
| Operating vendor CUECs | R-02, R-03 | CC6.1, CC6.2 | 5.18, 8.5 |

### 9. Sign-Off

| Role | Name | Date |
|---|---|---|
| Assessor — Security & Compliance Lead | (Simulated) | |
| Business owner — Finance Lead | (Simulated) | |
