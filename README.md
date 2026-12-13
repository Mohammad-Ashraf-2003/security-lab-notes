# Security Lab Notes

Notes from hands-on security labs I completed while preparing for IT Audit / GRC / security roles.
Each note is written in audit-finding style: what control failed, what the risk is, and what evidence would show the control works.

**Note:** These are self-study lab exercises on fictional applications, not professional engagements. No credentials, flags, or real client data are included.

## About me
Cyber Security graduate (Hashemite University, 2025), IT Audit Trainee, Amman, Jordan.
Interests: IT audit, GRC, access control, ISO/IEC 27001.

## Labs

| # | Lab | Topic | References |
|---|-----|-------|------------|
| 01 | [HTTP Session Anatomy](labs/01-http-session-anatomy.md) | Session integrity, access control | OWASP A01, A07; ISO 27001 A.5.15, A.8.3, A.8.5 |
| 02 | [IDOR on Patient Charts](labs/02-idor-patient-charts.md) | API object-level authorization | OWASP A01, API1; ISO 27001 A.8.3, A.8.28 |

## Format
Each note includes: Criteria, Condition, Evidence, Root cause, Risk, Recommendation, and what I learned.
Findings are mapped to ISO/IEC 27001:2022 Annex A, OWASP, and COBIT 2019 where relevant.

## Platform
[CTFA](https://ctfa.io/)
