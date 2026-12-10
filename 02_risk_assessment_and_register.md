# Northstar Workflow — Risk Assessment Methodology & Risk Register

> **Simulated portfolio project.** Northstar Workflow is a fictional company. All systems, people, gaps, and ratings below are invented for demonstration purposes and do not describe any real organization or employer.

### 1. Purpose

This document records how security and compliance risks were identified and rated for Northstar Workflow, a small remote-first B2B SaaS company preparing for customer security questionnaires and a potential SOC 2 engagement. It covers the six in-scope assessment areas: access management, vendor security, vulnerability management, incident response, policies and awareness, and audit readiness. The register is meant to drive prioritization, not to serve as a certification or legal determination.

### 2. Risk Rating Methodology

Northstar uses a simple qualitative 3×3 method suited to a small company without a dedicated risk team. Each risk is scored on likelihood and impact from 1 to 3, and the two scores are multiplied to produce a risk score from 1 to 9.

#### 2.1 Likelihood Scale

| Score | Level | Definition |
|---:|---|---|
| 1 | Unlikely | Would require several controls to fail at once; not expected within the next 12 months. |
| 2 | Possible | Could reasonably occur within 12 months given current gaps. |
| 3 | Likely | Expected to occur within 12 months, or evidence suggests it is already happening. |

#### 2.2 Impact Scale

| Score | Level | Definition |
|---:|---|---|
| 1 | Low | Minor internal disruption; no customer data exposed; no contractual effect. |
| 2 | Moderate | Limited exposure of internal data, short service disruption, or delayed customer deals. |
| 3 | High | Customer data exposed, significant outage, contractual or regulatory consequences, or a failed audit. |

#### 2.3 Risk Matrix

| Likelihood ↓ / Impact → | 1 – Low | 2 – Moderate | 3 – High |
|---|---|---|---|
| **3 – Likely** | 3 Medium | 6 High | 9 High |
| **2 – Possible** | 2 Low | 4 Medium | 6 High |
| **1 – Unlikely** | 1 Low | 2 Low | 3 Medium |

A score of 1–2 is **Low** (monitor; may be accepted by the owner). A score of 3–4 is **Medium** (remediate within the next two quarters). A score of 6–9 is **High** (remediate within 90 days with leadership visibility).

#### 2.4 Treatment Options

Each risk receives one treatment decision. **Mitigate** means adding or improving controls to reduce likelihood or impact. **Transfer** means shifting part of the financial impact to another party, for example through insurance or contract terms. **Avoid** means stopping the activity that creates the risk. **Accept** means the owner formally acknowledges the risk without further action, which is permitted only for Low risks unless leadership signs off.

### 3. Assumed Current State (Simulated)

The ratings below rest on these simulated conditions. Access is requested by email, and there is no documented periodic access review. HR notifies IT when an employee leaves, but there is no offboarding checklist or confirmation step. MFA is enforced for company email, but a shared administrator account on the cloud hosting console is not consistently covered. Vendors are reviewed before purchase, but there is no inventory or reassessment schedule. Vulnerability alerts arrive from cloud and scanning tools, but there is no central tracker or remediation timeline. Employees report incidents to IT, but there is no written incident response plan or escalation path. Security policies exist in draft form, have not been formally approved, and security awareness training happened once at onboarding. Evidence of controls is scattered across email, chat, and individual drives.

### 4. Risk Register

#### 4.1 Risk Identification

| ID | Area | Risk Scenario | Gap Identified |
|---|---|---|---|
| R-01 | Access management | A departed employee keeps access to the application, cloud console, or shared drives. | No offboarding checklist or access-removal confirmation. |
| R-02 | Access management | Employees accumulate access beyond what their role requires. | Email-based requests with no approval record; no periodic access review. |
| R-03 | Access management | A shared admin account on the hosting console is compromised. | Shared credential; MFA not enforced on that account. |
| R-04 | Vendor security | A vendor handling customer or payment data suffers a breach or weakens its controls unnoticed. | No vendor inventory, risk tiering, or reassessment schedule. |
| R-05 | Vulnerability management | A critical vulnerability in production stays unpatched and is exploited. | No central tracker, severity-based timelines, or owner assignment. |
| R-06 | Incident response | A security incident is detected late or handled inconsistently, missing customer notification commitments. | No written IR plan, roles, severity levels, or escalation path. |
| R-07 | Policies & awareness | An employee falls for a phishing attempt or mishandles customer data. | Policies unapproved and unacknowledged; no recurring training. |
| R-08 | Audit readiness | Northstar cannot produce evidence for customer questionnaires or a SOC 2 auditor. | Evidence scattered; no control owners or evidence calendar. |

#### 4.2 Risk Rating and Treatment

| ID | Likelihood | Impact | Score | Rating | Treatment |
|---|---:|---:|---:|---|---|
| R-05 | 3 | 3 | 9 | **High** | Mitigate |
| R-01 | 2 | 3 | 6 | **High** | Mitigate |
| R-06 | 2 | 3 | 6 | **High** | Mitigate; transfer residual cost via cyber insurance review |
| R-08 | 3 | 2 | 6 | **High** | Mitigate |
| R-02 | 2 | 2 | 4 | Medium | Mitigate |
| R-04 | 2 | 2 | 4 | Medium | Mitigate |
| R-07 | 2 | 2 | 4 | Medium | Mitigate |
| R-03 | 1 | 3 | 3 | Medium | Mitigate |

Rows are ordered by score so the highest-priority risks appear first.

#### 4.3 Recommended Actions, Owners, and Evidence

| ID | Recommended Action | Proposed Owner | Evidence of Completion |
|---|---|---|---|
| R-05 | Stand up a central vulnerability tracker; set remediation timelines by severity; assign owners and review open items weekly. | Engineering Lead | Tracker export, SLA definition, weekly review notes |
| R-01 | Create an offboarding checklist triggered by HR with IT confirmation of access removal within one business day. | IT Operations Lead | Completed checklists, tickets, system access logs |
| R-06 | Write and approve an IR plan with roles, severity levels, escalation contacts, and customer notification steps; run one tabletop exercise. | Security & Compliance Lead | Approved plan, tabletop summary, contact list |
| R-08 | Build a control inventory with named owners and an evidence calendar; centralize evidence in one repository. | Security & Compliance Lead | Control inventory, evidence calendar, repository index |
| R-02 | Move access requests to a ticketed approval workflow; run quarterly access reviews for critical systems. | IT Operations Lead | Approved tickets, signed quarterly review records |
| R-04 | Build a vendor inventory, tier vendors by data access, and set annual reassessment for high-tier vendors. | Finance / Procurement with Security & Compliance Lead | Vendor inventory, tiering criteria, completed reassessments |
| R-07 | Approve core security policies, collect employee acknowledgments, and launch annual training plus phishing simulations. | Head of People with Security & Compliance Lead | Approved policies, acknowledgment records, training completion report |
| R-03 | Replace the shared admin account with named admin accounts, enforce MFA, and restrict a break-glass account with monitoring. | IT Operations Lead | Admin account list, MFA configuration screenshot, break-glass procedure |

### 5. Summary and Prioritization

The simulated assessment identified eight risks: four rated High and four rated Medium. The highest priority is unmanaged vulnerability remediation (R-05), because it combines a high chance of occurrence with direct exposure of customer data. Offboarding (R-01), incident response (R-06), and audit evidence (R-08) follow closely, and together they are the gaps most likely to surface in a customer security questionnaire or an early SOC 2 readiness review. The Medium risks are addressed in the second phase of the remediation roadmap, with R-02 and R-03 sequenced alongside R-01 since they share an owner and tooling.

### 6. Review Cadence

The Security & Compliance Lead reviews this register quarterly and after any significant incident, new critical vendor, or major system change. Each risk owner updates status and evidence at that review, and residual risk is re-scored once actions are complete.
