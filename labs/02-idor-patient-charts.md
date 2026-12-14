# Lab 02: IDOR on Patient Charts (CTFA, CareLink Health)

Source lab: [CTFA - Intro to Pentesting, Lab 7](https://ctfa.io/paths/ctfa-intro-pentest/lab/7)

> Lab exercise on a fictional application, written as a mini audit for practice. Not a real engagement. Self-study. Sections 1, 6 and 7 are written exercises that were not part of the lab.

## 1. Risk assessment (written exercise, not part of the lab)

- **Scope:** patient portal (HTML routes and API), access control over patient records.
- **Risk statement:** an authenticated patient may be able to read another patient's medical records.
- **Rating method:** Likelihood × Impact on a 5×5 scale, adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology. Thresholds (15-25 High, 8-14 Medium, 1-7 Low) are my own for these notes; a real engagement would use the organization's approved risk matrix.
- **Initial assessment (before testing):** Likelihood 3, Impact 5 → 15 (High). The control was unknown and the data is health data.
- **Updated after testing:** Likelihood 5 (any logged-in patient, one changed value, no special tools), Impact 5 (health data, confidential lab results) → **25 (High)**.

## 2. Control testing

| # | Control tested | Test | Result |
|---|---|---|---|
| 1 | Authentication | Login with the provided test patient account | Effective |
| 2 | Own-record access via API | Request own statements endpoint | Works as expected |
| 3 | Ownership check on HTML route | Request another patient's chart page | Effective (HTTP 403) |
| 4 | Ownership check on API route | Request another patient's statements through the API with the same session | **Not effective** (HTTP 200, other patient's data returned) |
| 5 | Administrative access restriction | Request the admin API as a patient | Effective (HTTP 403) |
| 6 | Code review of the API route | Read the statements handler | Authentication checked, ownership not checked |

## 3. Audit evidence

- The account list API returned only the patient's own chart; identifiers were sequential.
- `GET /api/accounts/{id}/statements` returned HTTP 200 for the patient's own chart and for the adjacent chart.
- The HTML route for the adjacent chart returned HTTP 403.
- The admin API returned HTTP 403.
- Code review: the handler required a session but did not compare the requested chart to the caller.

Credentials, flag, patient names and exact requests are intentionally omitted.

## 4. Control gap

| Expected control | Actual control | Gap |
|---|---|---|
| Object-level authorization on every route that returns patient records | Ownership enforced on the HTML route only | The API route has no ownership check |

## 5. Audit finding

**Finding: Missing object-level authorization allows access to other patients' records**

- **Area:** Access Control / API Security
- **Rating:** High (Likelihood 5 × Impact 5 = 25)
- **Affected endpoint:** `GET /api/accounts/{id}/statements`

**Criteria**
The application should enforce object-level authorization on every request, so authenticated users can only access records that belong to their own account.

References:
- ISO/IEC 27001:2022 Annex A: A.5.15 (Access control), A.5.18 (Access rights), A.8.3 (Information access restriction), A.8.26 (Application security requirements), A.8.28 (Secure coding), A.8.29 (Security testing in development and acceptance), A.5.34 (Privacy and protection of PII)
- COBIT 2019: DSS05.04 (Manage user identity and logical access), APO13 (Managed security)
- OWASP Top 10 A01:2021 – Broken Access Control
- OWASP API Security Top 10 – API1:2023 Broken Object Level Authorization
- CWE-639 – Authorization Bypass Through User-Controlled Key

**Condition**
The HTML route enforced ownership (HTTP 403), but the API route did not (HTTP 200). An authenticated patient could retrieve another patient's statements, including a confidential lab entry, by changing the chart identifier.

**Root cause**
Authorization was enforced inconsistently. The API used the user-controlled identifier to fetch records without verifying ownership.

**Risk**
Unauthorized disclosure of health data, privacy violation, regulatory and compliance exposure, and loss of trust.

**Recommendation**
1. Enforce server-side object-level authorization on every API endpoint, verifying that the requested record belongs to the authenticated user.
2. Use one shared authorization policy for HTML and API routes.
3. Use deny-by-default access control.
4. Do not rely on identifier secrecy (sequential or random IDs such as UUIDs) as an access control.
5. Add automated tests for horizontal privilege escalation and IDOR to the development and release process.
6. Log and alert on repeated attempts to access records outside the user's own account.

## 6. Remediation plan (written exercise, not part of the lab)

> The lab did not include remediation. Owners and dates are assumed.

| # | Action | Owner (assumed) | Priority | Target |
|---|---|---|---|---|
| 1 | Add an ownership check to the statements API | Development team | High | 14 days |
| 2 | Move authorization into one shared policy used by all routes | Development lead | High | 30 days |
| 3 | Add IDOR tests to the release pipeline | QA / Development | Medium | 60 days |
| 4 | Add logging and alerting for cross-account access attempts | Security / Operations | Medium | 60 days |

## 7. Follow-up (written exercise, not part of the lab)

> The lab did not include a follow-up. This describes how closure would be verified.

- **Re-test:** the same request for another patient's chart must return HTTP 403 on the API.
- **Closure evidence:** code change reference, automated test result, sample log entries showing blocked attempts.
- **Review of other endpoints:** confirm other record-returning routes apply the same check.
- **Status:** Open (not remediated; lab exercise)

## What I learned

- Authentication and authorization are different controls. Login can work correctly and access control can still be broken.
- Hiding a record in the user interface is not a security control; the API must enforce the same rules as the front end.
- Inconsistent authorization across endpoints is itself a finding: comparing the HTML route (403) with the API route (200) is what exposed it.

> This report documents a fictional, authorized training exercise. No real patient data or production systems were involved.
