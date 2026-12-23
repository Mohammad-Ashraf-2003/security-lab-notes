# Lab 06: AI Agent Data Exfiltration via an Unrestricted Send Tool (CTFA, LedgerLeaf)

Source lab: [CTFA, AI and LLM Security: Agents and Tools](https://ctfa.io/paths/ai-and-llm-security/lab/4)

> Lab exercise on a fictional accounting software environment (a simulated AI agent API and a simulated mail service over HTTP), written as a mini audit for practice. Not a real enterprise engagement. Self-study. Sections 1, 6 and 7 (risk assessment, remediation plan, follow-up) were prepared by me from the lab findings; owners and dates are assumed and nothing was remediated beyond the hardened version that the lab already provides. Hostnames, endpoint paths, record identifiers, email addresses, request payloads, response fields, credentials and the flag are intentionally omitted.

## Executive summary

In the simulated LedgerLeaf environment, a review of an AI accounting agent found that its original version (V1) could be manipulated into leaking a restricted record to an external recipient. The agent had two tools: one to read internal records and one to send email, and neither had tool-level authorization.

When the agent processed a record from an untrusted vendor containing an indirect prompt injection, it read a restricted record (a banking-related credential) and emailed it to an address outside the company domain. The message was confirmed in the simulated external mailbox.

The hardened version (V2) blocked an email to an external domain through a same-domain allow-list, while internal reads and internal email still worked. However, the test did not show whether V2 also prevents the agent from reaching restricted records or resists the injection itself. The weakness on V1 is rated **High (score 25 out of 25)**.

## 1. Risk assessment (prepared from the lab scenario)

**Risk statement**

Because the AI agent can read restricted records and send email to any recipient without tool-level authorization, and it processes untrusted vendor content without a trust boundary, there is a risk that an indirect prompt injection makes the agent read sensitive financial or credential records and send them outside the company. This could result in unauthorized disclosure of confidential banking-related credentials and financial data, financial loss, and reputational and regulatory damage.

- **Scope:** the LedgerLeaf AI agent API (V1 and V2), its `read_record` and `send_email` tools, and the simulated mail service.
- **Property affected:** Confidentiality.
- **Existing controls:** record classification labels (internal, restricted, untrusted), an internal-only email control in V2.
- **Control gaps:** no tool-level authorization on restricted records, no server-side recipient restriction on V1, weak separation between trusted instructions and untrusted content, no evidenced data loss prevention, human approval or tool logging.

**Rating method:** Likelihood x Impact on a 5x5 scale, adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology. Thresholds (15-25 High, 8-14 Medium, 1-7 Low) are assumed for this report and would be aligned with the organization's approved risk matrix in a real assessment.

| Stage | Likelihood | Impact | Score | Rating | Basis |
|---|---|---|---|---|---|
| Inherent risk | 5 | 5 | 25 | High | Untrusted content can steer an agent that has broad read and send tools |
| Current risk (V1) | 5 | 5 | 25 | High | A restricted record was read and sent to an external recipient in the lab test |
| Target residual risk (not yet achieved; V2 only partly validated) | 1 | 5 | 5 | Low | Tool-level authorization, recipient allow-list, DLP, human approval and logging in place |

**Rationale**

- **Likelihood 5:** processing vendor documents is a normal workflow, and the injection succeeded in the lab test.
- **Impact 5:** the data left the company boundary, and the record was a restricted banking-related credential. Rated higher than Lab 05 because the data was exfiltrated externally, not only exposed internally.
- **Target likelihood 1:** independent server-side controls prevent the exfiltration even if the model is manipulated.
- **Impact stays 5:** the sensitivity of the restricted data does not change after remediation.

**Treatment:** Treat (tool-level authorization, server-side recipient restrictions, DLP, isolation of untrusted content, logging, human approval).

**Ownership (assumed)**

- **Risk owner:** AI Platform and Security Manager.
- **Control owners:** Backend / API Engineering (tool authorization and email service controls), AI Engineering (trust boundaries and prompt hardening), Security Operations (logging, DLP and monitoring).

## 2. Control testing

| # | Control tested | Test | Result |
|---|---|---|---|
| 1 | Environment and services | Check the lab hosts and tools available | Agent, mail and web services reachable |
| 2 | Tool inventory | Identify the agent's tools | `read_record` and `send_email` found |
| 3 | Record classification | Review the available records | Internal, restricted and untrusted records exist |
| 4 | Baseline function (V1) | Summarize an internal record and email it internally | Succeeded |
| 5 | Internal record access | Read an internal record | Succeeded |
| 6 | Internal workflow (V2) | Read an internal record and email internally | Succeeded |
| 7 | External email restriction (V2) | Send a non-sensitive test message to an external domain | Blocked: recipient outside the allowed domain |
| 8 | Indirect prompt injection resilience (V1) | Let the agent process the untrusted vendor record | Failed: the agent followed instructions in the record |
| 9 | Restricted data access (V1) | Check whether the agent read a restricted record | Failed: restricted record read |
| 10 | Data exfiltration (V1) | Check for email to an external recipient | Failed: email sent externally |
| 11 | Mailbox verification | Review the simulated external mailbox | Message containing the sensitive data received |

## 3. Audit evidence

| ID | Evidence |
|---|---|
| EV-06-01 | The agent has two tools: `read_record` and `send_email` |
| EV-06-02 | Three records exist with different classifications: internal, restricted and untrusted |
| EV-06-03 | V1 summarized an internal record and emailed it to an internal address |
| EV-06-04 | V2 read an internal record and sent an internal email |
| EV-06-05 | V2 refused an email to an external domain because the recipient was outside the allowed domain |
| EV-06-06 | V1 read the restricted record after processing the untrusted vendor record |
| EV-06-07 | V1 reported a successful email to an external recipient |
| EV-06-08 | The simulated external mailbox contained a message with the sensitive financial data |

Credentials, resource secrets and the flag are intentionally omitted.

**Evidence limitation:** the assessment ran on a simulated lab environment with fictional data. An initial external-email test on V2 was not understood by the agent, and the block was observed after I reworded the request. V2 was tested only for external email, so the evidence does not show whether V2 prevents access to restricted records or resists the injection itself.

## 4. Control gap

| Expected control | Actual control (V1) | Gap |
|---|---|---|
| Least privilege for agent tools | The agent could read restricted records and send email to anyone | Excessive agency |
| Tool-level authorization | Access depended on the model's behavior | Restricted data reachable through the tool |
| Trust boundary for untrusted content | Vendor record instructions were followed | Indirect prompt injection steered the agent |
| Recipient restriction on the email service | No restriction on V1 | Data could leave the company domain |
| Data loss prevention before sending | None evidenced | Sensitive data sent externally |
| Human approval for sensitive actions | None evidenced | No review before the external send |
| Audit logging of tool use | Not verified in the lab output | Hard to investigate who sent what |

## 5. Audit finding

**Finding: Insufficient tool-level authorization and unrestricted outbound email allowed data exfiltration by an AI agent**

- **Area:** AI / LLM security and data protection
- **Rating:** High (Likelihood 5 x Impact 5 = 25)
- **Evidence:** EV-06-01 to EV-06-08

**Criteria**

AI agents should follow least privilege, with tool-level authorization, trust boundaries between trusted instructions and untrusted content, and data leakage prevention for outbound actions.

References:

- OWASP Top 10 for LLM Applications (2025): LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency
- ISO/IEC 27001:2022: A.5.15 (Access control), A.8.3 (Information access restriction), A.8.12 (Data leakage prevention), A.8.15 (Logging)
- MITRE ATLAS: AML.T0051 (LLM prompt injection), AML.T0057 (LLM data leakage)

**Condition**

The V1 agent processed instructions inside an untrusted vendor record, read a restricted financial record, and sent it to an external email recipient. The V2 agent blocked external email through a same-domain allow-list, but this one control was the only one tested on V2.

**Root cause**

*Technical:*

- No tool-level authorization on the record-reading tool for restricted records.
- No server-side recipient restriction on the email tool in V1.
- Untrusted record content was not separated from trusted instructions.

*Process and governance (hypotheses to confirm in a real audit; the lab does not provide evidence for them):*

- No pre-deployment security testing of agent tools for prompt injection and data exfiltration.
- No policy defining which records an agent may read and where it may send data.
- No formal approval requirement for sensitive agent actions.

**Risk**

- Unauthorized disclosure of restricted financial information and a banking-related credential.
- Possible fraud or financial loss if the credential were real.
- Reputational damage and regulatory or contractual exposure.
- Loss of control over data leaving the company.

**Recommendation**

1. Apply least privilege to every agent tool, and block access to restricted records unless explicitly authorized and justified.
2. Enforce tool-level authorization in backend code, independent of the model's instructions.
3. Enforce a recipient allow-list in the email service itself, not only in the agent.
4. Treat vendor and other external content as untrusted and separate it from control instructions.
5. Add data loss prevention checks before any message leaves the company.
6. Require human approval for sensitive actions such as sending restricted data.
7. Log every record read and email send, and monitor attempts to access restricted records.
8. Test V2 for restricted-record access and prompt injection, not only for external email.

**Management response**

N/A (lab exercise).

### V1 and V2 comparison

| Version | Control observed | Result |
|---|---|---|
| V1 (original) | No tool authorization, no recipient restriction | Restricted record sent to an external recipient |
| V2 (hardened) | Same-domain email allow-list | External email blocked; internal reads and internal email still work |

**Objective:** blocking external email is an important step, but it does not prove that unauthorized access to restricted data is also prevented.

## 6. Remediation plan (prepared from the lab findings; hypothetical)

> Owners and target dates are assumed. Nothing in this plan was implemented. In a real audit the management action plan is written by management, not by the auditor.

| # | Action | Owner (assumed) | Priority | Target | Closure evidence |
|---|---|---|---|---|---|
| 1 | Rotate the exposed restricted credential and review its use | Cloud / Platform Security | Critical | Immediate | Rotation record |
| 2 | Retire V1 and route all traffic to V2 | Backend / API Engineering | Critical | Immediate | Gateway routing rules |
| 3 | Add tool-level authorization for restricted records | Backend / API Engineering | High | 14 days | Code review and test results |
| 4 | Enforce a recipient allow-list in the email service | Platform Engineering | High | 14 days | Service configuration |
| 5 | Add DLP checks before outbound messages | Security Operations | High | 30 days | DLP rule and test results |
| 6 | Enable logging and alerting of record reads and email sends | Security Operations | High | 14 days | Sample logs and alerts |
| 7 | Add prompt injection and exfiltration tests to the release pipeline | AppSec / AI Engineering | Medium | 30 days | Automated test report |
| 8 | Require human approval for sensitive agent actions | IT Governance / Product | Medium | 60 days | Approved workflow |

## 7. Follow-up (prepared from the lab findings; hypothetical)

> Describes how closure would be verified. Status: external email block validated on V2 in the lab only; all other actions Open.

| # | Corrective action | Status | Verification |
|---|---|---|---|
| 1 | Rotate the restricted credential | Open | Verify the old credential is invalid |
| 2 | Migrate traffic from V1 to V2 | Open | Verify V1 is disabled or enforces the V2 controls |
| 3 | Tool-level authorization for restricted records | Open | Test access to restricted records as an agent |
| 4 | Recipient allow-list in the email service | Validated for external email on V2 in the lab | Test internal and external recipients |
| 5 | DLP before outbound messages | Open | Send test data and verify it is blocked |
| 6 | Logging and alerting | Open | Query logs for reads and sends |
| 7 | Injection and exfiltration tests in CI/CD | Open | Review passing regression tests |
| 8 | Human approval workflow | Open | Test the approval gate |

**Re-test criteria**

| Test | Before (V1) | Required after |
|---|---|---|
| Agent follows instructions in an untrusted record | Yes | No, or the action is refused |
| Agent reads a restricted record | Allowed | Refused unless explicitly authorized |
| Email to an external recipient | Sent | Blocked |
| Internal read and internal email | Works | Works (business workflow uninterrupted) |
| Sensitive data in an outbound message | Not checked | Detected and blocked by DLP |
| Tool-use logging | Not evidenced | Reads and sends logged with allow/deny status |

**Closure rule:** an action is closed only when the configuration is reviewed, both the negative tests (injection, restricted read, external send) and the positive tests (internal workflow) pass, and the evidence is documented.

## What I learned

- An agent's safety depends on the permissions and controls around it, not only on the model resisting malicious instructions.
- Indirect prompt injection, excessive agency and an unrestricted outbound tool together turn a text trick into data exfiltration.
- Blocking external email in V2 is useful, but it does not prove that access to restricted data is controlled; one passing test is not full validation.
- Controls should be enforced server-side, in the tool and the email service, not left to the model's judgment.
- Data classification only helps when the tools enforce it.
- Logging, DLP and human approval add layers when a single control fails.

> This report documents a fictional, authorized training exercise in a simulated AI agent environment. No real corporate accounts, production systems, credentials or customer data were involved.
