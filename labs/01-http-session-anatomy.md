# Lab 01: HTTP Session Anatomy (CTFA, LumenCart)
Source lab: [CTFA - Intro Pentest, Lab 2](https://ctfa.io/paths/ctfa-intro-pentest/lab/2)
> Lab exercise on a fictional application, written in audit-finding format for practice. Not a real engagement. Self-study.

## Finding: Unsigned session cookie allows identity tampering

**Area:** Identity & Access Management
**Rating:** High
**Rating rationale:** Likelihood is high (any logged-in user can modify the cookie without special tools). Impact is high (access to staff functions).

## Criteria (expected control)
Session tokens should be unpredictable or integrity-protected, and the server should enforce role-based authorization on every request.

References: ISO/IEC 27001:2022 A.5.15, A.5.16, A.5.18, A.8.3, A.8.5, A.8.26; OWASP Top 10 A01:2021, A07:2021.

## Condition (what was found)
The `nb_session` cookie held a Base64-encoded numeric user ID with no signature. Changing the value to another user's ID was accepted by the server.

## Evidence
- The login response set `nb_session` with a Base64 value, without the HttpOnly or Secure attributes.
- Decoding the value returned the user's numeric ID.
- A modified cookie returned HTTP 200 and displayed the staff interface.

Commands, credentials and flag are intentionally omitted.

## Root cause
Identity was trusted from client-side data. There was no server-side session store or signature validation, and authorization was not enforced on the server.

## Risk
A customer could impersonate a staff user and access restricted data and functions.

## Recommendation
1. Use server-side sessions or cryptographically signed tokens.
2. Validate session integrity and the user's role on every request.
3. Set the HttpOnly, Secure and SameSite attributes, and add session expiry and rotation.

## Management response
N/A (lab exercise)

## What I learned
- Base64 is encoding, not protection.
- Authentication is not the same as authorization.
