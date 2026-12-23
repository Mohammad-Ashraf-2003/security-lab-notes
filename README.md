# Security Lab Notes

Notes from hands-on security labs I completed while preparing for IT Audit, GRC and security roles.
Each note is written in audit-finding style: what control failed, what the risk is, and what evidence would show the control works.

**Note:** These are self-study lab exercises on fictional applications and simulated environments, not professional engagements. No credentials, flags or real client data are included. In each note, the risk assessment, remediation plan and follow-up sections are prepared by me from the lab findings; owners and dates are assumed and nothing was actually remediated.

## About me
Cyber Security graduate (Hashemite University, 2025), IT Audit Trainee, Amman, Jordan.
Interests: IT audit, GRC, access control, cloud security, ISO/IEC 27001.

## Labs

| # | Lab | Topic | References |
|---|-----|-------|------------|
| 01 | [HTTP Session Anatomy](labs/01-http-session-anatomy.md) | Session integrity, access control | OWASP A01, A07; ISO 27001 A.5.15, A.8.3, A.8.5 |
| 02 | [IDOR on Patient Charts](labs/02-idor-patient-charts.md) | API object-level authorization | OWASP A01, API1; ISO 27001 A.8.3, A.8.28 |
| 03 | [AWS IAM Privilege Escalation](labs/03-aws-iam-privilege-escalation.md) | Cloud IAM, least privilege, detection engineering | NIST 800-53 AC-6; ISO 27001 A.5.15, A.8.2, A.8.15; MITRE ATT&CK T1098.003 |
| 04 | [AWS CloudTrail Investigation: Access-Key Compromise](labs/04-aws-cloudtrail-access-key-compromise.md) | Cloud incident investigation, identity baselines, detection engineering | NIST 800-53 AC-6, AU-6; ISO 27001 A.5.17, A.8.15, A.8.16; MITRE ATT&CK T1078.004, T1098.001 |
| 05 | [Over-Privileged Tool Calls in an AI Agent](labs/05-ai-agent-over-privileged-tool-calls.md) | AI/LLM security, indirect prompt injection, excessive agency | OWASP LLM01, LLM06; ISO 27001 A.5.15, A.8.3, A.8.15; MITRE ATLAS AML.T0051 |
| 06 | [AI Agent Data Exfiltration via an Unrestricted Send Tool](labs/06-ai-agent-data-exfiltration-send-tool.md) | AI/LLM security, data exfiltration, tool authorization | OWASP LLM01, LLM02, LLM06; ISO 27001 A.5.15, A.8.3, A.8.12, A.8.15; MITRE ATLAS AML.T0051, AML.T0057 |

## Format
Each note includes: executive summary, risk assessment, control testing, evidence (with IDs), control gap, finding (criteria, condition, root cause, risk, recommendation, management response), remediation plan, follow-up, and what I learned.
Findings are mapped to ISO/IEC 27001:2022 Annex A, OWASP, NIST and MITRE ATT&CK where relevant.
Risk ratings use a Likelihood x Impact 5x5 scale adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology; thresholds are assumed for these exercises.

## Platform
[CTFA](https://ctfa.io/)
