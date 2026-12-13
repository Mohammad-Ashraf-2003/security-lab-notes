# Lab 02: IDOR on Patient Charts (CTFA, CareLink Health)
Lab 02: 
Source lab: [CTFA - Intro to Pentesting, Lab 7](https://ctfa.io/paths/ctfa-intro-pentest/lab/7)

> Lab exercise on a fictional application, written in audit-finding format for practice. Not a real engagement. Self-study.

## Finding: Missing object-level authorization allows access to other patients' records

- **Area:** Access Control / API Security
- **Rating:** High
- **Rating rationale:** Likelihood is high (any authenticated patient can change the account identifier in an API request). Impact is high (unauthorized exposure of sensitive healthcare information).
- **Affected endpoint:** `GET /api/accounts/{id}/statements`

## Criteria (expected control)

The application should enforce object-level authorization on every request, so authenticated users can only access records that belong to their own account.

References:
- ISO/IEC 27001:2022 Annex A: A.5.15 (Access control), A.5.18 (Access rights), A.8.3 (Information access restriction), A.8.26 (Application security requirements), A.8.28 (Secure coding), A.8.29 (Security testing in development and acceptance), A.5.34 (Privacy and protection of PII)
- COBIT 2019: DSS05.04 (Manage user identity and logical access), APO13 (Managed security)
- OWASP Top 10 A01:2021 – Broken Access Control
- OWASP API Security Top 10 – API1:2023 Broken Object Level Authorization
- CWE-639 – Authorization Bypass Through User-Controlled Key

## Condition (what was found)

The patient portal used sequential account identifiers in its API paths.

The HTML route enforced ownership: access to another account's chart returned HTTP 403. The API statements route did not: it checked that the user was logged in, but not that the requested account belonged to that user. An authenticated user could therefore retrieve another patient's statements by changing the identifier.

## Evidence

- Logged in with the provided test patient account.
- Identified the API endpoint that returns patient statements.
- Confirmed the API returned the user's own records.
- Reviewed the application code: the API route checked authentication but not account ownership.
- Confirmed that unauthorized HTML chart access returned HTTP 403, and administrative API access returned HTTP 403.
- Confirmed that changing the account identifier returned another account's records in the isolated lab environment.

Credentials, flag and exact requests are intentionally omitted.

## Root cause

Authorization was enforced inconsistently. The HTML route validated ownership, but the API route used the user-controlled identifier to fetch records without an ownership check.

## Risk

An authenticated patient could read another patient's medical information, including laboratory results. Potential impact: unauthorized disclosure of health data, privacy violation, regulatory and compliance exposure, and loss of trust.

## Recommendation

1. Enforce server-side object-level authorization on every API endpoint, verifying that the requested record belongs to the authenticated user.
2. Apply the same authorization logic to HTML routes and API routes (shared policy, not per-route checks).
3. Use deny-by-default access control.
4. Do not rely on identifier secrecy (sequential or random IDs such as UUIDs) as an access control.
5. Add automated tests for horizontal privilege escalation and IDOR to the development and release process.
6. Log and alert on repeated attempts to access records outside the user's own account.

## Management response

N/A (lab exercise)

## What I learned

- Authentication and authorization are different controls. Login can work correctly and access control can still be broken.
- Hiding a record in the user interface is not a security control; the API must enforce the same rules as the front end.
- Inconsistent authorization across endpoints is itself a finding: comparing the HTML route (403) with the API route (200) is what exposed it.


> This report documents a fictional, authorized training exercise. No real patient data or production systems were involved.
