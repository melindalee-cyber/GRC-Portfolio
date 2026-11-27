# Security Governance, Risk & Compliance (GRC) Portfolio

Welcome to my GRC portfolio repository. I built this workspace to practice and demonstrate real-world IT audit, SOC 2 readiness, and third-party vendor risk workflows using realistic enterprise scenarios.

## Repository Structure
* **`00-Reference-Frameworks/`** — Cross-mapped audit checklists covering SOC 2, ISO 27001, NIST CSF 2.0, HIPAA, and PCI DSS.
* **`01-Control-Register/`** — Master internal control catalog mapped to SOC 2 Trust Services Criteria and ISO 27001 controls.
* **`02-Evidence/`** — Sampled audit evidence including HR termination rosters and AWS Production IAM user exports.
* **`03-Control-Testing/`** — Audit testing workpapers documenting population sampling, reconciliation steps, and operating effectiveness conclusions.
* **`04-Findings/`** — Plan of Action & Milestones (POA&M) tracker logging root causes, remediation owners, and target due dates.
* **`05-Vendor-Risk/`** — Third-party risk register and vendor assessment memo evaluating SOC 2 Type II reports, DPAs, and AI data-handling clauses.
* **`06-Customer-Questionnaires/`** — Standardized security FAQ response bank for customer due diligence reviews.
* **`07-Policies/`** — Baseline Information Security Policy documentation.
* **`08-Leadership-Reports/`** — Executive briefing summaries translating technical control gaps into business risk metrics.

## Featured Projects
1. **SOC 2 Access Control & Offboarding Audit (`02-Evidence/` → `04-Findings/`):** Reconciled Q4 HR termination logs against AWS Production user accounts, identified a 19-day offboarding SLA exception, verified zero unauthorized activity via CloudTrail logs, and logged remediation steps in a POA&M tracker.
2. **Third-Party AI Vendor Risk Assessment (`05-Vendor-Risk/`):** Evaluated a prospective AI support vendor's SOC 2 Type II report, pen test summary, and Data Processing Addendum; flagged default AI model-training terms and issued a conditional approval requiring SSO and a zero-data-retention addendum.
