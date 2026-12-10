# Northstar Workflow — Remediation Tracker

> **Simulated portfolio project.** Northstar Workflow is a fictional company. All actions, owners, dates, and statuses below are invented for demonstration. This tracker consolidates every action from `02_risk_assessment_and_register.md`, `03_gap_analysis_soc2_iso27001.md`, `04_access_control_policy.md`, and `05_vendor_security_assessment.md` into one prioritized plan.

### 1. Purpose

The risk register, gap analysis, policy, and vendor assessment each produced recommended actions. This tracker pulls them into a single list so leadership can see what is being fixed, who owns it, when it is due, and how it reduces risk ahead of a SOC 2 readiness review. It is the working document the Security & Compliance Lead updates at each weekly compliance check-in.

### 2. How the Tracker Works

#### 2.1 Prioritization

Actions are grouped into three phases. **Phase 1 (Days 0–30)** builds the foundation that makes every other control auditable and starts the highest-rated risks. **Phase 2 (Days 31–90)** closes the remaining High risks and the most visible Medium risks. **Phase 3 (Days 91–180)** completes the Medium risks, runs the first full control cycle, and prepares for a readiness review. Day 0 is the date leadership approves this plan.

#### 2.2 Status Definitions

| Status | Meaning |
|---|---|
| Not started | Work has not begun. |
| In progress | Work has begun; owner has confirmed the target date. |
| Complete | Action finished **and** evidence is stored in the evidence repository. |
| Blocked | Cannot proceed; blocker noted and escalated. |
| Risk accepted | Owner and approver formally accepted the risk instead of remediating. |

An action is not marked Complete until its evidence is filed. This mirrors how an auditor works: an undocumented control is treated as a control that did not happen.

#### 2.3 Snapshot Date

Statuses below reflect a simulated snapshot at **Day 45** of the plan, to show the tracker in active use.

### 3. Remediation Actions

#### 3.1 Phase 1 — Foundation and Urgent Fixes (Days 0–30)

| ID | Action | Source | Owner | Target | Status |
|---|---|---|---|---|---|
| A-01 | Approve core policies (Information Security, Acceptable Use, Access Control) | R-07, R-08, Policy NW-POL-004 | Security & Compliance Lead | Day 21 | Complete |
| A-02 | Build control inventory with a named owner for each control | R-08 | Security & Compliance Lead | Day 21 | Complete |
| A-03 | Set up central evidence repository and evidence calendar | R-08 | Security & Compliance Lead | Day 30 | Complete |
| A-04 | Stand up central vulnerability tracker; define severity-based remediation timelines | R-05 | Engineering Lead | Day 14 | Complete |
| A-05 | Triage and assign owners to all open Critical and High vulnerabilities | R-05 | Engineering Lead | Day 30 | Complete |
| A-06 | Create Offboarding Checklist (NW-FRM-010); route departures through HR ticket | R-01, Policy §4.5 | IT Operations Lead | Day 14 | Complete |
| A-07 | One-time sweep: disable accounts of anyone no longer employed | R-01 | IT Operations Lead | Day 14 | Complete |
| A-08 | Retire shared hosting admin account; issue named admin accounts with MFA | R-03, Policy §4.7 | IT Operations Lead | Day 30 | Complete |
| A-09 | Enforce MFA on all Fernhill billing dashboard users | F-02 | IT Operations Lead | Day 30 | Complete |

#### 3.2 Phase 2 — Close High Risks (Days 31–90)

| ID | Action | Source | Owner | Target | Status |
|---|---|---|---|---|---|
| A-10 | Write and approve Incident Response Plan (NW-PLN-001) with roles, severity levels, escalation, customer notification | R-06 | Security & Compliance Lead | Day 45 | In progress |
| A-11 | Run first incident response tabletop exercise; record lessons learned | R-06 | Security & Compliance Lead | Day 75 | Not started |
| A-12 | Review cyber insurance coverage for incident response costs | R-06 | Finance Lead | Day 60 | In progress |
| A-13 | Move all access requests to ticketed approval workflow | R-02, Policy §4.3 | IT Operations Lead | Day 45 | Complete |
| A-14 | Set up break-glass account procedure with logging and rotation | R-03, Policy §4.7 | IT Operations Lead | Day 45 | In progress |
| A-15 | Begin weekly vulnerability review; report open items and timeline breaches to leadership monthly | R-05 | Engineering Lead | Day 60 | In progress |
| A-16 | Build vendor inventory and tier all vendors | R-04 | Finance Lead with Security & Compliance Lead | Day 60 | In progress |
| A-17 | Obtain Fernhill SOC 2 bridge letter | F-03 | Security & Compliance Lead | Day 45 | Blocked — vendor has not responded; escalated to Fernhill account manager |
| A-18 | Collect signed policy acknowledgments from all personnel | R-07 | Head of People | Day 60 | In progress |

#### 3.3 Phase 3 — Medium Risks and First Control Cycle (Days 91–180)

| ID | Action | Source | Owner | Target | Status |
|---|---|---|---|---|---|
| A-19 | Complete first quarterly access review of critical systems, including Fernhill dashboard | R-02, F-02, Policy §4.9 | IT Operations Lead | Day 100 | Not started |
| A-20 | Complete assessments for remaining Tier 1 vendors | R-04 | Security & Compliance Lead | Day 120 | Not started |
| A-21 | Launch annual security awareness training and quarterly phishing simulations | R-07 | Head of People | Day 120 | Not started |
| A-22 | Inventory service accounts and API keys; assign owners; set rotation dates | Policy §4.8 | Engineering Lead | Day 120 | Not started |
| A-23 | Run first internal control review against the gap analysis; re-score risks | R-08 | Security & Compliance Lead | Day 150 | Not started |
| A-24 | Select CPA firm and schedule SOC 2 readiness assessment | R-08 | Chief Executive Officer | Day 180 | Not started |

#### 3.4 Deferred and Accepted Items

| ID | Action | Source | Owner | Target | Status |
|---|---|---|---|---|---|
| A-25 | Negotiate defined breach-notification window (≤72 hours) in Fernhill contract | F-01 | Finance Lead | Contract renewal | Not started |
| A-26 | Request uptime commitment in Fernhill contract | F-05 | Finance Lead | Contract renewal | Risk accepted until renewal |
| A-27 | Confirm Fernhill's termination exception is resolved in next SOC 2 report | F-04 | Security & Compliance Lead | Next report release | Not started |

### 4. Progress Summary (Day 45 Snapshot)

| Phase | Actions | Complete | In progress | Not started | Blocked / Accepted |
|---|---:|---:|---:|---:|---:|
| Phase 1 (Days 0–30) | 9 | 9 | 0 | 0 | 0 |
| Phase 2 (Days 31–90) | 9 | 1 | 6 | 1 | 1 |
| Phase 3 (Days 91–180) | 6 | 0 | 0 | 6 | 0 |
| Deferred / Accepted | 3 | 0 | 0 | 2 | 1 |
| **Total** | **27** | **10** | **6** | **9** | **2** |

Phase 1 is complete, so Northstar now has approved policies, named control owners, an evidence repository, and working fixes for offboarding, shared admin access, and vulnerability tracking. Phase 2 is on track except for the Fernhill bridge letter, which is blocked on the vendor and has been escalated. The Incident Response Plan (A-10) is due at the snapshot date and is the item to watch, because it supports the tabletop exercise and closes one of the four High risks.

### 5. Risk Reduction View

This table shows how each risk is expected to move once its actions are complete. Residual scores are projected, not measured, and will be re-scored at the internal control review (A-23).

| Risk | Inherent Score | Key Actions | Projected Residual | Status |
|---|---:|---|---:|---|
| R-05 Unmanaged vulnerabilities | 9 High | A-04, A-05, A-15 | 3 Medium | Partly reduced |
| R-01 Departed employee retains access | 6 High | A-06, A-07 | 3 Medium | Reduced |
| R-06 No incident response plan | 6 High | A-10, A-11, A-12 | 3 Medium | Open |
| R-08 No audit evidence | 6 High | A-01, A-02, A-03, A-23, A-24 | 2 Low | Partly reduced |
| R-02 Excess access | 4 Medium | A-13, A-19 | 2 Low | Partly reduced |
| R-04 Vendor risk unmonitored | 4 Medium | A-16, A-20, A-25 | 2 Low | Open |
| R-07 Phishing / data mishandling | 4 Medium | A-01, A-18, A-21 | 2 Low | Open |
| R-03 Shared admin account | 3 Medium | A-08, A-14 | 1 Low | Reduced |

Residual scores assume that impact stays the same and that the controls mainly lower likelihood, which is the usual effect of process controls. For example, R-01 moves from Likelihood 2 × Impact 3 = 6 to Likelihood 1 × Impact 3 = 3.

### 6. Governance

The Security & Compliance Lead updates this tracker weekly and reviews it with action owners at a 30-minute compliance check-in. A one-page status summary goes to the Chief Executive Officer monthly. Any action more than 14 days past its target date, or any Blocked item, is escalated at the next leadership meeting. Target dates may change only with the owner's reason recorded and the Security & Compliance Lead's agreement.
