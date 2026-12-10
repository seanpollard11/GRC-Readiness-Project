# Northstar Workflow — Security & Compliance Readiness: Leadership Summary

> **Simulated portfolio project.** Northstar Workflow is a fictional company. All findings, figures, and dates are invented for demonstration and summarize documents 02–06 in this repository.

**To:** Chief Executive Officer and Leadership Team
**From:** Security & Compliance Lead
**Status as of:** Day 45 of the approved remediation plan

### Bottom Line

Northstar is not yet ready for a SOC 2 audit, but it is on a realistic path to a readiness assessment within about six months. The first 30 days of work are complete, so we now have approved policies, named owners for every control, a single place to keep evidence, and fixes for our most urgent access and vulnerability issues. The biggest remaining exposure is that we have no approved incident response plan yet; that plan is due now and is the item leadership should watch.

### Why This Matters

Enterprise customers increasingly send security questionnaires before signing and ask whether we have a SOC 2 report. Today we can answer many of those questions only informally, which slows deals and weakens our position. Closing these gaps lowers the chance of a security incident and turns security into something we can prove, not just describe.

### What We Found

| Area | Result |
|---|---|
| Risks identified | 8 total: 4 High, 4 Medium |
| Controls compared to SOC 2 and ISO 27001 | 23 reviewed: 1 in place, 9 partial, 13 not in place |
| Payment vendor (Fernhill) | Adequate (2.4 of 3); approved with conditions |
| Remediation actions | 27 total; 10 complete, 6 in progress, 9 not started, 1 blocked, 1 risk accepted |

Most gaps are process and documentation gaps, not technology gaps. We had working tools, but no consistent way to show that access was approved and removed on time, that vulnerabilities were fixed, or that vendors were reviewed. The vendor review also found that two of the gaps were on our side: we were not running controls our payment vendor's audit report expects customers to run. Both have since been fixed.

### Top Risks and Where They Stand

| Risk | Rating Before | Status at Day 45 |
|---|---|---|
| Vulnerabilities found but not tracked to a fix | High | Tracker live and urgent items assigned; weekly review starting |
| Former employees keeping access | High | Offboarding checklist in use; old accounts removed |
| No incident response plan | High | Plan in draft, due now; practice exercise by Day 75 |
| No organized audit evidence | High | Evidence repository and control owners in place |

### What We Need from Leadership

1. **Approve the Incident Response Plan** when it is presented, so the practice exercise can go ahead by Day 75.
2. **Help unblock the vendor bridge letter** by having Finance raise it with Fernhill's account manager, since our request has gone unanswered.
3. **Confirm budget direction for a SOC 2 readiness assessment** with a CPA firm, so a firm can be chosen by Day 180.
4. **Support the time required from managers** for quarterly access reviews and from all staff for security training, starting in Phase 3.

### Next 90 Days

Over the next 90 days we will finish closing the High risks, complete the vendor inventory, collect policy acknowledgments, run the first quarterly access review, and launch security awareness training. We will then run our own internal check against the gap analysis, re-score the risks, and bring a recommendation on timing for the SOC 2 readiness assessment. Leadership will receive a one-page status update each month, and any item more than 14 days late will be raised at the next leadership meeting.

*Supporting detail: `02_risk_assessment_and_register.md`, `03_gap_analysis_soc2_iso27001.md`, `04_access_control_policy.md`, `05_vendor_security_assessment.md`, `06_remediation_tracker.md`.*
