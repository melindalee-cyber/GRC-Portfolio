# Control Testing Workpaper: Quarterly Production Access Review
* **Client / Case Study:** NovaPay Technologies (Mock SOC 2 Type II Readiness)
* **Control ID:** AC-01
* **Trust Services Criteria:** SOC 2 CC6.1 / CC6.2 (Logical Access & User Termination)
* **Test Period:** Q4 2026 (October 1, 2026 – November 25, 2026)
* **Prepared By:** GRC Analyst
* **Workpaper Date:** November 25, 2026

## 1. Control Objective
Ensure that logical access to AWS Production is restricted to authorized personnel, reviewed quarterly by system owners, and revoked within **24 hours** of employee termination.

## 2. Population & Evidence Examined
* **Population:** 5 active/recently offboarded AWS Production IAM accounts (100% population tested).
* **Evidence Files:**
  * `02-Evidence/AC-01-Access-Reviews/NovaPay-AWS-Prod-Access-Review-Q4-2026.csv`
  * `02-Evidence/AC-01-Access-Reviews/NovaPay-HR-Terminations-Q4-2026.csv`

## 3. Audit Test Procedures & Results
1. **Manager Sign-Off Verification:** Confirmed VP of Engineering (David Kim) reviewed all 5 AWS Production accounts on November 20, 2026. (**Pass**)
2. **HR Termination Cross-Check:** Reconciled AWS user roster against Q4 HR termination logs (`HR-8821`, `HR-8904`, `HR-8955`):
   * `mvance@novapay.io` (Terminated Oct 12, 2026): Access revoked same day. (**Pass**)
   * `loconnor@novapay.io` (Terminated Nov 14, 2026): Confirmed no AWS Production access existed. (**Pass**)
   * `ppatel@novapay.io` (Terminated Nov 1, 2026): Account remained active with `Developer Write` privileges until discovered during the Q4 access review on Nov 20, 2026 (19-day SLA breach). (**Exception Noted**)
3. **CloudTrail Activity Check:** Verified via AWS CloudTrail logs that `ppatel@novapay.io` had zero login or API activity after November 1, 2026 (no unauthorized data exposure).

## 4. Test Conclusion
* **Design Effectiveness:** Effective (quarterly review caught the orphaned account).
* **Operating Effectiveness:** **Exception Noted** — Timely offboarding control failed for 1 of 2 terminated AWS users. Logged as **Finding FND-2026-01** in `04-Findings/`.
