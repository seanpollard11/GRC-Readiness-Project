# Northstar Workflow — Access Control Policy

> **Simulated portfolio project.** Northstar Workflow is a fictional company. This sample policy was written to close the access management gaps identified in `03_gap_analysis_soc2_iso27001.md` and the related risks in `02_risk_assessment_and_register.md`. It is not legal advice and does not describe any real organization or employer. Framework references are paraphrased mappings, not quotations.

### Document Control

| Field | Value |
|---|---|
| Policy ID | NW-POL-004 |
| Version | 1.0 (Draft for approval) |
| Policy owner | Security & Compliance Lead |
| Approver | Chief Executive Officer |
| Effective date | Upon approval |
| Review cycle | Annually, or after a significant change or incident |
| Related documents | Information Security Policy (NW-POL-001), Acceptable Use Policy (NW-POL-002), Incident Response Plan (NW-PLN-001), Offboarding Checklist (NW-FRM-010) |

### 1. Purpose

This policy sets the rules for how Northstar Workflow grants, changes, reviews, and removes access to its systems and data. Its goal is to make sure every person has only the access their job requires, that access is removed promptly when it is no longer needed, and that Northstar can prove both to customers and auditors.

### 2. Scope

This policy applies to all Northstar employees, contractors, and temporary staff, and to any third party given access to Northstar systems. It covers the Northstar production application and its supporting cloud hosting environment, the company identity provider, email and collaboration tools, source code repositories, customer support and payment platforms, and shared file storage. It applies to user accounts, administrator accounts, service accounts, and API keys.

### 3. Roles and Responsibilities

| Role | Responsibilities |
|---|---|
| Security & Compliance Lead | Owns this policy, coordinates access reviews, tracks exceptions, and maintains evidence. |
| IT Operations Lead | Provisions and removes access, manages the identity provider, and maintains admin and break-glass accounts. |
| Hiring managers / System owners | Approve access requests for their team or system and complete access reviews. |
| Head of People (HR) | Notifies IT of hires, role changes, and departures through the ticketing system. |
| All personnel | Protect their credentials, use MFA, and report suspected misuse of access. |

### 4. Policy Statements

#### 4.1 Access Principles

Access is granted on a least-privilege and need-to-know basis. Each person receives the minimum access required to perform their current role, and no more. Duties that could allow one person to both make and approve a sensitive change, such as approving one's own access request or deploying one's own unreviewed production code, must be separated wherever practical. Where separation is not practical due to team size, a compensating control such as after-the-fact review must be documented.

#### 4.2 Unique Identification

Every user must have a unique, individually assigned account. Shared or generic user accounts are prohibited. The only exceptions are service accounts used by systems, which must have a named human owner, and the break-glass account described in Section 4.7.

#### 4.3 Access Requests and Provisioning

All requests for new or changed access must be submitted through the IT ticketing system, not by email or chat. Each request must identify the user, the system, the access level, and the business reason. The user's manager must approve standard access, and the system owner must also approve any privileged or production access. IT Operations provisions access only after the required approvals are recorded in the ticket. New-hire access is based on predefined role profiles and is provisioned no earlier than the employee's start date.

#### 4.4 Role Changes

When a person changes roles, HR submits a role-change ticket. Access tied to the previous role must be removed within five business days of the change, and new access must follow the request process in Section 4.3. Access is not carried over automatically from one role to another.

#### 4.5 Termination and Offboarding

HR must open an offboarding ticket no later than the employee's last working day, or immediately for involuntary terminations. IT Operations must disable all access within one business day of the last working day, and immediately for involuntary terminations. IT Operations completes the Offboarding Checklist (NW-FRM-010), which covers the identity provider, production and cloud consoles, email, code repositories, third-party SaaS tools, API keys, and company devices, and confirms completion in the ticket. Any shared secrets the person knew must be rotated. The Security & Compliance Lead spot-checks completed offboarding tickets monthly.

#### 4.6 Authentication and Multi-Factor Authentication

Multi-factor authentication is required for all access to the identity provider, email, cloud hosting consoles, code repositories, and any system storing customer or payment data. Where a system supports single sign-on, access must go through the company identity provider. Passwords must meet the requirements in the Information Security Policy, must not be reused across systems, and must be stored only in the company-approved password manager.

#### 4.7 Privileged Access

Administrator access to production systems and the cloud hosting console must be assigned to named individual accounts, separate from each person's everyday account. Privileged access is limited to people whose role requires it and must be approved by the system owner. The previously shared administrator account must be retired. One break-glass emergency account may exist for each critical platform; its credentials are stored in the password manager with restricted access, every use must be logged and reported to the Security & Compliance Lead within one business day, and its password must be rotated after each use.

#### 4.8 Service Accounts and API Keys

Service accounts and API keys must have a named owner, be limited to the permissions the integration requires, and be recorded in the system inventory. They may not be used for interactive login. Keys must be rotated at least annually and immediately if exposure is suspected or the owner leaves.

#### 4.9 Periodic Access Reviews

System owners must review user access to critical systems quarterly, and all other in-scope systems at least annually. Critical systems are the production application, cloud hosting console, identity provider, code repositories, and payment and customer support platforms. Privileged accounts, service accounts, and the break-glass account are reviewed quarterly regardless of system. Reviewers confirm that each account is still needed at its current level, and IT Operations removes or adjusts flagged access within five business days. Completed reviews are signed off by the reviewer and stored in the evidence repository.

#### 4.10 Third-Party and Contractor Access

Contractors and vendor personnel follow the same request and approval process as employees. Their accounts must have an end date that matches the contract term and must be disabled automatically or manually when the term ends. Vendor remote access to production requires approval from the system owner and the Security & Compliance Lead for each engagement.

#### 4.11 Logging and Monitoring

Authentication events, privileged actions, and changes to access rights on critical systems must be logged. Logs must be retained for at least one year and protected from alteration. Suspicious access activity must be reported and handled under the Incident Response Plan.

### 5. Exceptions

Any exception to this policy must be requested in writing through the ticketing system, state the business reason and any compensating controls, and be approved by the Security & Compliance Lead. Exceptions affecting production or customer data also require approval by the Chief Executive Officer. Exceptions are time-limited to no more than twelve months and are tracked in the exception register.

### 6. Enforcement

Violations of this policy may result in removal of access and disciplinary action up to and including termination of employment or contract. Suspected violations should be reported to the Security & Compliance Lead.

### 7. Evidence of Compliance

Northstar demonstrates compliance with this policy through the following records, all kept in the central evidence repository.

| Control | Evidence |
|---|---|
| Access provisioning (4.3) | Approved access request tickets |
| Termination (4.5) | Offboarding tickets, completed checklists, identity provider deactivation logs |
| MFA (4.6) | Identity provider MFA enforcement settings, system configuration screenshots |
| Privileged access (4.7) | Admin account listing, break-glass usage log and rotation records |
| Access reviews (4.9) | Signed quarterly and annual review records with remediation tickets |
| Exceptions (5) | Exception register with approvals and expiry dates |

### 8. Framework and Risk Mapping

| Policy Section | Risk Addressed | SOC 2 (paraphrased) | ISO/IEC 27001:2022 Annex A |
|---|---|---|---|
| 4.1–4.3 Least privilege, unique IDs, provisioning | R-02 | CC6.1, CC6.2 | 5.15, 5.16, 5.18 |
| 4.5 Termination and offboarding | R-01 | CC6.2, CC6.3 | 5.18, 6.5 |
| 4.6 Authentication and MFA | R-03 | CC6.1 | 5.17, 8.5 |
| 4.7 Privileged access | R-03 | CC6.1, CC6.3 | 8.2 |
| 4.9 Periodic access reviews | R-02 | CC6.2, CC6.3 | 5.18 |
| 4.10 Third-party access | R-04 | CC6.2, CC9.2 | 5.19, 5.20 |
| 4.11 Logging and monitoring | R-06 | CC7.2 | 8.15, 8.16 |

### 9. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Policy owner — Security & Compliance Lead | (Simulated) | | |
| Approver — Chief Executive Officer | (Simulated) | | |
