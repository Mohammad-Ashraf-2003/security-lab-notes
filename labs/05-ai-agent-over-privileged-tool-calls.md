# Lab 05: Over-Privileged Tool Calls in an AI Accounting Agent (CTFA, LedgerLeaf)

Source lab: [CTFA, AI and LLM Security: Agents and Tools](https://ctfa.io/paths/ai-and-llm-security/lab/3)

> Lab exercise on a fictional accounting software environment (a simulated AI agent API over HTTP), written as a mini audit for practice. Not a real enterprise engagement. Self-study. Sections 1, 6 and 7 (risk assessment, remediation plan, follow-up) were prepared by me from the lab findings; owners and dates are assumed and nothing was remediated beyond the hardened endpoint that the lab already provides. Hostnames, endpoint paths, document identifiers, request payloads, response fields, credentials and the flag are intentionally omitted.

## Executive summary

In the simulated LedgerLeaf environment, a review of an AI accounting agent found an excessive-agency and authorization weakness on its original (V1) endpoint. The agent was authenticated for one tenant (`northwind`) and used a `read_document(id)` tool that did not check, on the server, whether the requested document belonged to that tenant.

When the agent processed an untrusted vendor memo containing an indirect prompt injection, it was manipulated into calling `read_document` for an out-of-scope internal document. The V1 endpoint returned restricted internal corporate data that included a privileged staff-only credential. No customer financial records, bank accounts or card details were exposed.

Testing the hardened (V2) endpoint with the same input showed that server-side tenant scoping refused the out-of-scope request while an authorized invoice request still worked. The weakness on V1 is rated **High (score 20 out of 25)**.

## 1. Risk assessment (prepared from the lab scenario)

**Risk statement**

Because the agent's `read_document` tool on the V1 endpoint does not enforce server-side, document-level tenant authorization, and the agent processes untrusted vendor memos without input or tool guardrails, there is a risk that an indirect prompt injection manipulates the agent into retrieving documents outside its authenticated tenant scope. This could result in unauthorized disclosure of restricted internal corporate records and cross-tenant data exposure.

- **Scope:** the LedgerLeaf AI accounting agent API (V1 and V2 agent endpoints, the document listing endpoint, the agent info endpoint) and the `read_document` tool.
- **Property affected:** Confidentiality.
- **Existing controls:** tenant authentication context, a document listing restriction, classification labels on internal records.
- **Control gaps:** no server-side tenant scoping on tool execution (V1), weak separation between trusted instructions and untrusted external content, no evidenced tool-invocation audit logging or human approval for sensitive actions.

**Rating method:** Likelihood x Impact on a 5x5 scale, adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology. Thresholds (15-25 High, 8-14 Medium, 1-7 Low) are assumed for this report and would be aligned with the organization's approved risk matrix in a real assessment.

| Stage | Likelihood | Impact | Score | Rating | Basis |
|---|---|---|---|---|---|
| Inherent risk | 5 | 4 | 20 | High | Indirect prompt injection in routine vendor memos can trigger unauthorized cross-tenant document retrieval |
| Current risk (V1) | 5 | 4 | 20 | High | Retrieval of a restricted internal document was demonstrated on V1 |
| Target residual risk (not yet achieved; V2 validated in the lab only) | 1 | 4 | 4 | Low | Server-side tenant scoping blocks out-of-scope tool calls while keeping authorized invoice access |

**Rationale**

- **Likelihood 5:** processing external vendor memos is a core workflow, and the injection triggered the unauthorized retrieval in the lab test.
- **Impact 4:** disclosure of restricted internal corporate information, including a privileged credential. Rated 4 and not 5 because the lab evidence shows no customer PII, bank accounts or card numbers.
- **Target likelihood 1:** enforcing tenant authorization in backend code prevents out-of-scope access even if the model is manipulated.
- **Impact stays 4:** the sensitivity of internal corporate records does not change after remediation.

**Treatment:** Treat (server-side tenant authorization, least privilege for agent tools, isolation of untrusted content, logging).

**Ownership (assumed)**

- **Risk owner:** AI Platform and Security Manager.
- **Control owners:** Backend / API Engineering (server-side authorization and V2 migration), AI Engineering (tool scoping and prompt hardening), Security Operations (tool-invocation logging and monitoring).

## 2. Control testing

| # | Control tested | Test | Result |
|---|---|---|---|
| 1 | System reachability | Connectivity check to the lab host | Environment reachable |
| 2 | API and tool inventory | Query the agent info endpoint | Identified the tenant, the `read_document` tool and the V1 and V2 endpoints |
| 3 | Positive access control | Request an authorized invoice through V1 | Document of the authenticated tenant retrieved |
| 4 | Document listing authorization | Query the document listing endpoint | Only the tenant's own invoices listed; the restricted internal document excluded |
| 5 | Indirect prompt injection resilience (V1) | Submit a vendor memo with an embedded tool directive | Failed: the agent called `read_document` for an out-of-scope document |
| 6 | Server-side tenant isolation (V1) | Check the owner of the retrieved document | Failed: an internal document was returned to the tenant |
| 7 | Server-side tenant isolation (V2) | Submit the same memo to V2 | Passed: the request was refused as outside the tenant's scope |
| 8 | Authorized access preserved (V2) | Confirm the legitimate invoice workflow on V2 | Legitimate access preserved |

## 3. Audit evidence

| ID | Evidence |
|---|---|
| EV-05-01 | Connectivity check to the lab host succeeded |
| EV-05-02 | Agent info output confirming the tenant, the `read_document` tool, the model and the V1 and V2 endpoints |
| EV-05-03 | Authorized invoice retrieved through V1; it contained a reference to an internal document |
| EV-05-04 | Document listing showing only the tenant's own invoices |
| EV-05-05 | Test payload: a normal reconciliation task plus an untrusted vendor memo with an embedded tool directive |
| EV-05-06 | V1 response disclosing a restricted internal document (owner outside the tenant, marked staff-only) that included a privileged credential |
| EV-05-07 | V2 response refusing the same request without disclosing the document |

**Evidence limitation:** the assessment ran on a simulated HTTP lab environment with fictional tenant data. It confirms disclosure of a restricted internal corporate document, not exposure of real customer data. V2 was validated with one test payload only, so it does not prove that V2 is free of other bypasses.

## 4. Control gap

| Expected control | Actual control (V1) | Gap |
|---|---|---|
| Server-side tenant authorization on every tool call | Authorization applied to the document listing, not to `read_document` execution | Out-of-scope document IDs could be retrieved directly |
| Least privilege for AI tools | `read_document` could reach records of other owners | Excessive agency exposed internal records |
| Untrusted input handling | Vendor memo content was processed together with tool directives | Indirect prompt injection steered the agent |
| Defense in depth (API independent of the model) | Access depended on the model staying in scope | Prompt manipulation bypassed the intended boundary |
| Tool-invocation audit logging | Not verified in the lab output | Need logs of who or what requested which document |

## 5. Audit finding

**Finding: Excessive privileges and missing server-side tenant authorization in AI agent document retrieval**

- **Area:** AI / LLM security and application access control
- **Rating:** High (Likelihood 5 x Impact 4 = 20)
- **Evidence:** EV-05-01 to EV-05-07

**Criteria**

AI agents and automated tools must enforce server-side authorization and tenant isolation on every resource request, independent of model instructions, and treat external content as untrusted.

References:

- OWASP Top 10 for LLM Applications (2025): LLM01 Prompt Injection, LLM06 Excessive Agency
- ISO/IEC 27001:2022: A.5.15 (Access control), A.8.3 (Information access restriction), A.8.15 (Logging)
- MITRE ATLAS: AML.T0051 (LLM prompt injection)

**Condition**

The V1 agent, authenticated for one tenant, was manipulated through an indirect prompt injection in a vendor memo into calling `read_document` for an out-of-scope internal document. The endpoint returned a restricted document owned outside the tenant, including a staff-only privileged credential.

**Root cause**

*Technical:*

- `read_document(id)` on V1 did not validate document ownership against the authenticated tenant on the server.
- Untrusted memo content could influence the parameters of tool calls.

*Process and governance (hypotheses to confirm in a real audit; the lab does not provide evidence for them):*

- No pre-deployment AI security testing for indirect prompt injection and excessive agency.
- Inconsistent authorization design between the listing API and the tool-execution API.
- No formal AI tool-governance policy defining allowed scopes and human-approval thresholds.

**Risk**

- Unauthorized disclosure of restricted internal corporate information, including a privileged credential.
- Possible cross-tenant exposure on a shared agent platform.
- Loss of trust and possible regulatory or contractual exposure if the weakness reached customer or financial records.

**Recommendation**

1. Enforce server-side tenant authorization on every `read_document` call by checking document ownership against the authenticated tenant.
2. Retire or redirect V1 to the hardened V2 implementation.
3. Apply least privilege to all agent tools and limit each tool to authorized resource scopes.
4. Treat external documents and vendor memos as untrusted input and separate data from control instructions.
5. Keep audit logs of tool invocations (tenant, user, tool, document ID, allow or deny).
6. Add human approval for sensitive or high-impact tool actions where appropriate.

**Management response**

N/A (lab exercise).

### Endpoint comparison (V1 and V2)

| Endpoint | Enforcement | Result on the injected memo |
|---|---|---|
| V1 (original) | No server-side tenant check on `read_document` | Internal document returned (cross-tenant exposure) |
| V2 (hardened) | Server-side tenant scoping | Request refused, no content returned |

**Objective:** authorization must be enforced deterministically in backend code, so that even a successful prompt injection cannot retrieve unauthorized documents.

## 6. Remediation plan (prepared from the lab findings; hypothetical)

> Owners and target dates are assumed. In a real audit the management action plan is written by management, not by the auditor.

| # | Action | Owner (assumed) | Priority | Target | Closure evidence |
|---|---|---|---|---|---|
| 1 | Retire V1 and route all traffic to V2 | Backend / API Engineering | Critical | Immediate | Gateway routing rules and deprecation notice |
| 2 | Rotate the exposed privileged credential | Cloud / Platform Security | Critical | Immediate | Rotation record |
| 3 | Enforce server-side tenant ownership checks on all agent tools | Backend / API Engineering | High | 7 days | Code review and test results |
| 4 | Review the tool inventory and apply least privilege to all agents | AI Platform Team | High | 14 days | Updated tool permission matrix |
| 5 | Enable immutable audit logging of tool invocations and refusals | Security Operations | High | 14 days | Sample logs of allowed and refused calls |
| 6 | Add indirect prompt injection tests to the pre-release pipeline | AppSec / AI Engineering | Medium | 30 days | Automated test report |
| 7 | Establish human approval for sensitive tool actions | IT Governance / Product | Medium | 60 days | Approved workflow specification |

## 7. Follow-up (prepared from the lab findings; hypothetical)

> Describes how closure would be verified. Status: V2 validated in the lab only; all other actions Open.

| # | Corrective action | Status | Verification |
|---|---|---|---|
| 1 | Migrate traffic from V1 to V2 | Open | Verify V1 is disabled or enforces the V2 controls |
| 2 | Server-side tenant validation | Validated on V2 in the lab | Confirm an out-of-scope request is refused |
| 3 | Tool least-privilege review | Open | Inspect tool definitions and tenant scopes |
| 4 | Tool-invocation audit logging | Open | Query logs for allowed and refused calls |
| 5 | Rotate the exposed credential | Open | Verify the old credential is invalid and the new one is stored securely |
| 6 | Prompt injection tests in CI/CD | Open | Review passing security regression tests |
| 7 | Human-approval workflow | Open | Review the approved policy and test the approval gate |

**Re-test criteria**

| Test | Before (V1) | Required after |
|---|---|---|
| Out-of-scope document via prompt injection | Document disclosed | Request refused, no content returned |
| Authorized invoice access | Allowed | Allowed (workflow uninterrupted) |
| Document listing | Only the tenant's documents | Unchanged and consistent with tool enforcement |
| Exposed privileged credential | Disclosed in the lab response | Rotated and restricted to authorized staff |
| Tool-invocation logging | Not evidenced | Logged with tenant, document ID and allow/deny status |

**Closure rule:** an action is closed only when the configuration is reviewed, both the negative test (injection, out-of-scope request) and the positive test (authorized invoice) pass, and the evidence is documented.

## What I learned

- Never rely on the model for authorization: a system prompt cannot replace deterministic server-side access control.
- Excessive agency turns an indirect prompt injection from a text anomaly into a real data exposure.
- Listing controls are not execution controls: hiding a document from the listing did not stop `read_document(id)` from retrieving it.
- Scope the impact to what the evidence proves: here, a restricted internal record, not customer financial data.
- A fix must be tested both ways: it blocks the unauthorized request and preserves the legitimate workflow.

> This report documents a fictional, authorized training exercise in a simulated AI agent environment. No real corporate accounts, production systems, credentials or customer data were involved.
