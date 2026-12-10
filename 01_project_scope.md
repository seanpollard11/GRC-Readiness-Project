# Northstar Workflow — Project Overview & Scope

> **Simulated portfolio project.** Northstar Workflow is a fictional company created for this portfolio. All people, systems, vendors, and conditions described here are invented and do not represent any real organization or employer.

### 1. Company Profile (Fictional)

Northstar Workflow is a small business-to-business software-as-a-service (SaaS) company that sells a cloud-based workflow and document management platform to mid-sized businesses. Its employees work remotely, and its application runs on a third-party cloud hosting provider. Northstar relies on outside vendors for key functions, including customer support tooling and payment processing for customer subscriptions.

| Attribute | Detail |
|---|---|
| Business model | B2B SaaS, subscription billing |
| Product | Cloud workflow and document management platform |
| Workforce | Fully remote employees and some contractors |
| Hosting | Third-party cloud provider |
| Key vendors | Payment processor, customer support platform, collaboration tools |
| Data handled | Customer business documents, user account data, billing contacts |
| Industry context | Not healthcare; no HIPAA scope assumed |

### 2. Business Drivers

Northstar's enterprise prospects increasingly send security questionnaires before signing contracts and ask whether Northstar has a SOC 2 report. Leadership wants to understand how ready the company is, which gaps matter most, and what it would take to reach a SOC 2 readiness assessment. Because some prospects are international, leadership also wants to know how its controls line up with ISO/IEC 27001:2022.

### 3. Project Objectives

The project has four objectives. First, identify and rate the main security and compliance risks. Second, compare current practices to selected SOC 2 Trust Services Criteria and ISO/IEC 27001:2022 Annex A controls. Third, produce practical artifacts that close key gaps, including a policy and a vendor assessment. Fourth, deliver a prioritized remediation plan and a leadership-ready summary.

### 4. In Scope

| Area | What Was Assessed |
|---|---|
| Access management | Provisioning, approvals, offboarding, MFA, privileged access, access reviews |
| Vendor security | Vendor inventory, tiering, due diligence, contracts, ongoing monitoring |
| Vulnerability management | Identification, tracking, remediation timelines, reporting |
| Incident response | Plan, roles, triage, escalation, customer notification, lessons learned |
| Policies & awareness | Policy approval, employee acknowledgment, security training |
| Audit readiness | Risk assessment, control ownership, evidence collection, internal review |

### 5. Out of Scope

This project does not include technical testing of real systems (such as penetration testing or configuration scanning), a SOC 2 examination or ISO certification audit, or legal or regulatory determinations. It covers a selected subset of SOC 2 Security (Common Criteria) and ISO/IEC 27001:2022 Annex A controls, not every requirement of either framework.

### 6. Assumed Current State (Simulated)

The assessment rests on these simulated conditions, gathered through fictional stakeholder interviews:

| Area | Simulated Condition |
|---|---|
| Access management | Access requested by email with no approval record; no periodic access reviews; HR notifies IT of departures but there is no offboarding checklist; a shared admin account on the hosting console lacks consistent MFA. |
| Vendor security | Vendors reviewed informally before purchase; no inventory or reassessment schedule. |
| Vulnerability management | Scanning tools generate alerts, but there is no central tracker or remediation timeline. |
| Incident response | Employees report incidents to IT informally; no written plan or escalation path. |
| Policies & awareness | Policies exist in draft and are not approved; security training happens only at onboarding. |
| Audit readiness | Evidence scattered across email, chat, and personal drives; no named control owners. |

### 7. Method

The project followed a standard governance, risk, and compliance (GRC) workflow: define scope, document the current state, assess and rate risks, map gaps to frameworks, write policy and vendor artifacts to address priority gaps, build a remediation plan, and summarize results for leadership. Each document in this repository builds on the one before it and cross-references risk IDs (R-01 to R-08), vendor findings (F-01 to F-05), and remediation actions (A-01 to A-27).

### 8. Stakeholders (Fictional Roles)

| Role | Involvement |
|---|---|
| Chief Executive Officer | Project sponsor; approves policies and the remediation plan |
| Security & Compliance Lead | Project lead; owns risk register, gap analysis, and tracker |
| IT Operations Lead | Owns access management and identity controls |
| Engineering Lead | Owns vulnerability management |
| Finance Lead | Owns vendor relationships and contracts |
| Head of People | Owns onboarding, offboarding notices, and training |
