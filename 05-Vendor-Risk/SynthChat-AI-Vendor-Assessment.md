# Third-Party Vendor Risk Assessment: SynthChat AI
* **Assessed By:** GRC Analyst (NovaPay Technologies)
* **Assessment Date:** November 27, 2026
* **Business Owner:** Head of Customer Support
* **Proposed Service:** AI-powered customer support ticket summarization & auto-drafting
* **Data Shared:** Customer names, email addresses, support ticket transcripts (Confidential / PII)
* **Inherent Risk Tier:** **High**

## 1. Security & Compliance Documentation Reviewed
* **SOC 2 Type II Report:** Reviewed (Audit Period: Jan 1, 2026 – Sept 30, 2026; CPA Firm: Deloitte). Unqualified ("Clean") opinion covering Security and Confidentiality.
* **Penetration Test Summary:** Reviewed Oct 2026 third-party pen test; 0 Critical/High open findings.
* **Data Processing Addendum (DPA):** Reviewed by Legal; includes GDPR Standard Contractual Clauses and 72-hour breach notification SLA.

## 2. Key Risks & Gaps Identified
1. **AI Model Training Clause (High Risk):** Default Terms of Service allow SynthChat AI to use customer ticket data to train future foundation models unless enterprise customers explicitly opt out via contract addendum.
2. **Subprocessor Transparency (Medium Risk):** SOC 2 report notes reliance on a third-party vector database subprocessor (`VectorStore Cloud`) that currently holds SOC 2 Type I only (not Type II).

## 3. Risk Decision & Required Conditions
* **Recommendation:** **Conditionally Approved** (Do not onboard until conditions below are signed).
* **Mandatory Conditions Before Go-Live:**
  1. Execute **Zero-Data-Retention / No-AI-Training Addendum** prohibiting NovaPay data from model training.
  2. Configure SSO (Okta SAML 2.0) and enforce Role-Based Access Control (RBAC) so only Tier-2 support leads can view PII tickets.
  3. Re-assess `VectorStore Cloud` subprocessor SOC 2 Type II report in **Q3 2027**.
