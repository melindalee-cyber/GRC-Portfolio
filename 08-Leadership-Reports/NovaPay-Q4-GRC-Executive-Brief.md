# Q4 2026 GRC Readiness & Control Testing Brief — NovaPay
* **Date:** November 26, 2026
* **Audience:** CISO, VP of Engineering, Audit Committee

## Executive Summary
During Q4 internal readiness testing for **SOC 2 Control AC-01 (Access Reviews)**, GRC identified **1 Medium-severity control exception (`FND-2026-01`)** involving a terminated engineer whose AWS Production access remained active for 19 days past offboarding.

## Risk & Impact Assessment
* **Security Impact:** Low — AWS CloudTrail logs confirmed zero login attempts or API calls occurred after the employee's termination date.
* **Audit Impact:** Medium — Because the quarterly access review successfully caught and remediated the account internally before the external SOC 2 audit window closes, we can document this as a self-identified exception with compensating detective controls.

## Next Steps & Accountability
* **Owner:** IT Infrastructure Lead
* **Target Remediation Date:** December 18, 2026
* **Verification:** GRC will perform a 100% re-test of December terminations in January 2027 to formally close `FND-2026-01`.
