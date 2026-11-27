# Control Testing Workpaper
* **Control ID:** AC-01
* **Control Name:** Quarterly Access Reviews
* **Test Period:** Q4 2026
* **Tester:** [Your Name]
* **Test Date:** [YYYY-MM-DD]

## 1. Test Objective
Verify that user access to production systems was reviewed and approved by authorized personnel during the review period.

## 2. Population & Sample Selection
* **Total Population:** [e.g., 45 active users]
* **Sample Size:** [e.g., 10 users / Full population]
* **Evidence Reviewed:** `02-Evidence/AC-01-Access-Reviews/Access-Review-Evidence-Template.csv`

## 3. Test Steps Executed
1. Obtained the system user roster as of the review date.
2. Compared active users against the signed-off access review sheet.
3. Verified that revoked users had access removed within SLA (24 hours).

## 4. Test Conclusion
* **Design Effectiveness:** Effective
* **Operating Effectiveness:** Effective / Exception Noted (See Finding ID: [FND-001])
