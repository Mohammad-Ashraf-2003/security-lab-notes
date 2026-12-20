# Lab 03: AWS IAM Privilege Escalation, Attack and Detect (CTFA, Aurora Retail)

Source lab:https://ctfa.io/paths/cloud-security-aws-and-azure/lab/1.

> Lab exercise on a fictional AWS environment (a simulated AWS control plane over HTTP), written as a mini audit for practice. Not a real AWS engagement. Self-study. Sections 2 to 5 are based on the lab scenario. Sections 1, 6 and 7 (risk assessment, remediation plan, follow-up) were prepared by me from the lab findings; owners and dates are assumed and nothing was remediated.

## Executive summary

A CI/CD identity in the lab environment had the `iam:AttachUserPolicy` permission without restriction. This allows the identity to attach an administrative policy to itself and then reach S3 data it was denied at the start. The weakness is rated **High (score 25 out of 25)**. The main fix is least privilege for CI identities, a permissions boundary and a context-aware detection rule. CloudTrail logged the activity, but logging alone did not prevent the escalation, and a broad detection rule produced false positives.

## 1. Risk assessment (prepared from the lab scenario)

**Risk statement**

Because the CI identity has excessive IAM permissions, including the ability to attach managed policies without sufficient restrictions, there is a risk that the identity could obtain administrative privileges and access restricted S3 objects. This could result in unauthorized disclosure of production configuration data, compromise of cloud resources, and loss of confidentiality.

- **Scope:** AWS IAM, S3 and CloudTrail in the simulated Aurora Retail environment.
- **Assets:** IAM identities, managed policies, restricted S3 objects.
- **Property affected:** Confidentiality and integrity.
- **Existing controls:** Initial IAM permissions, S3 access restrictions, CloudTrail logging.
- **Missing controls:** Restrictions on policy attachment, prevention of self-escalation, permissions boundaries, contextual detection of suspicious IAM changes.

**Rating method:** Likelihood x Impact on a 5x5 scale, adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology. Thresholds (15-25 High, 8-14 Medium, 1-7 Low) are assumed for this report and would be aligned with the organization's approved risk matrix in a real assessment.

| Stage | Likelihood | Impact | Score | Rating | Basis |
|---|---|---|---|---|---|
| Inherent risk | 5 | 5 | 25 | High | Unrestricted policy attachment can enable privilege escalation and access to sensitive data |
| Current risk | 5 | 5 | 25 | High | The CI identity has the dangerous permission and no sufficient restriction is described |
| Target residual risk (not yet achieved) | 1 | 5 | 5 | Low | Policy restrictions, least privilege, permissions boundary and monitoring in place |

**Rationale**

- **Likelihood 5:** the CI identity has `iam:AttachUserPolicy`, an excessive permission for an identity that does not need unrestricted IAM policy management.
- **Impact 5:** administrative access could expose sensitive S3 objects and affect other cloud resources.
- **Target likelihood 1:** removing the permission and restricting administrative policy changes closes the attack path.
- **Impact stays 5:** the sensitivity of the production data does not change after remediation.

**Treatment:** Treat (remove the misconfiguration and add preventive and detective controls).

**Ownership (assumed)**

- **Risk owner:** Cloud Security Manager.
- **Control owners:** AWS Platform Engineering (IAM configuration), Security Operations (CloudTrail monitoring and detection), DevOps Team (CI identity permissions).

## 2. Control testing

| # | Control tested | Test | Result |
|---|---|---|---|
| 1 | IAM authentication | Identify the CI identity from the lab-provided synthetic credential | Defined in the lab |
| 2 | Effective permissions | Review the identity's permissions through the lab's whoami endpoint | `iam:AttachUserPolicy` and `s3:PutObject` present |
| 3 | S3 access restriction | Check access to the restricted S3 object | Access denied (HTTP 403) as expected |
| 4 | IAM policy restrictions | Review the managed policies available to attach | `AdministratorAccess` available |
| 5 | Privilege escalation prevention | Review whether policy attachment is restricted | Not effective in the lab scenario |
| 6 | Administrative access | Assess the impact of administrative permissions | Escalation path identified |
| 7 | CloudTrail logging | Review IAM policy attachment events | Relevant events recorded |
| 8 | Detection accuracy | Evaluate a rule that matches every `AttachUserPolicy` event | Not effective: legitimate administrator activity is also flagged |
| 9 | Contextual detection | Require self-attachment and an administrative policy | Expected to give a clean detection |

## 3. Audit evidence

| ID | Evidence |
|---|---|
| EV-03-01 | The CI identity is `dev-ci` |
| EV-03-02 | Initial permissions include `iam:AttachUserPolicy` and `s3:PutObject` |
| EV-03-03 | Initial permissions do not include `s3:GetObject` or administrative access |
| EV-03-04 | A restricted production configuration object exists in S3; the initial access attempt is denied (HTTP 403) |
| EV-03-05 | `AdministratorAccess` is among the available managed policies |
| EV-03-06 | CloudTrail contains both a suspicious self-directed policy attachment and a legitimate administrator policy attachment |
| EV-03-07 | A rule matching every `AttachUserPolicy` event generates false positives |
| EV-03-08 | A refined rule requiring self-attachment and an administrative policy separates the two cases |

Credentials, resource secrets and the flag are intentionally omitted.

**Evidence limitation:** these items come from the lab configuration and expected results. I am not claiming independently verified exploitation results in this note.

## 4. Control gap

| Expected control | Actual control | Gap |
|---|---|---|
| Least privilege for CI identities | CI identity can attach policies | Excessive IAM permissions |
| Restrict administrative policy attachment | Administrative managed policies are available | Insufficient policy restrictions |
| Prevent self-privilege escalation | Self-attachment is possible in the scenario | Missing preventive control |
| Restrict S3 access | Initial access is denied | Boundary can be bypassed through escalation |
| Detect suspicious IAM changes | CloudTrail records IAM events | Logging alone does not prevent escalation |
| Accurate security alerts | Initial rule flags all policy attachments | False positives on legitimate admin activity |

## 5. Audit finding

**Finding: Excessive IAM permissions enable privilege escalation**

- **Area:** Cloud security / Identity and access management
- **Rating:** High (Likelihood 5 x Impact 5 = 25)
- **Affected identity:** `dev-ci`
- **Affected permission:** `iam:AttachUserPolicy`
- **Evidence:** EV-03-01 to EV-03-08

**Criteria**

IAM identities should follow least privilege. Administrative permissions and policy management must be limited to authorized identities and legitimate business needs.

References:

- NIST SP 800-53: AC-2 (Account management), AC-6 (Least privilege)
- ISO/IEC 27001:2022: A.5.15 (Access control), A.5.18 (Access rights), A.8.2 (Privileged access rights), A.8.15 (Logging)
- MITRE ATT&CK: T1098.003 (Additional cloud roles)

**Condition**

The CI identity has `iam:AttachUserPolicy` although it does not need unrestricted IAM policy management. In the lab scenario this permission can be used to attach an administrative policy to the same identity. An identity that initially cannot read restricted S3 data could therefore obtain broader permissions and bypass the original access restriction.

**Root cause**

*Technical:*

- Excessive IAM permissions on the CI identity.
- Insufficient restrictions on managed policy attachment.
- No preventive control against self-directed privilege escalation.
- No effective permissions boundary.

*Process and governance (hypotheses to confirm in a real audit; the lab does not provide evidence for them):*

- No mandatory review of permissions assigned to CI/CD identities.
- Weak separation between development and administrative responsibilities.
- No formal approval process for attaching privileged policies.
- Inadequate periodic access reviews.
- Detection rules not designed to distinguish legitimate IAM changes from escalation.

**Risk**

- Unauthorized access to sensitive production configuration.
- Privilege escalation and possible compromise of other cloud resources.
- Violation of least privilege requirements.
- Regulatory and reputational impact.

**Recommendation**

1. Remove unnecessary `iam:AttachUserPolicy` permissions from CI identities.
2. Restrict managed policy attachment to approved administrative roles.
3. Implement IAM permissions boundaries.
4. Apply least privilege to all CI/CD identities and separate them from administrative identities.
5. Monitor administrative IAM policy changes in CloudTrail and alert on self-directed administrative attachments.
6. Run periodic IAM access reviews.

**Management response**

N/A (lab exercise).

### Detection engineering

The first rule matched every `AttachUserPolicy` event, which is too broad. A better rule uses two conditions together: the policy is attached to the same identity that performed the action, and the attached policy grants administrative privileges.

| Scenario | Expected detection |
|---|---|
| CI identity attaches an administrative policy to itself | Alert |
| Administrator attaches a read-only policy to a new employee | No alert |
| User attaches a non-administrative policy to another user | No alert under this rule (covered by other IAM monitoring where appropriate) |

## 6. Remediation plan (prepared from the lab findings; hypothetical)

> Owners and target dates are assumed. Nothing in this plan was implemented. In a real audit the management action plan is written by management, not by the auditor.

| # | Action | Owner (assumed) | Priority | Target | Closure evidence |
|---|---|---|---|---|---|
| 1 | Remove unnecessary `iam:AttachUserPolicy` from the CI identity | AWS Platform Team | High | 7 days | IAM policy review |
| 2 | Restrict administrative policy attachment to approved roles | Cloud Security | High | 14 days | Updated IAM policies |
| 3 | Implement IAM permissions boundaries | AWS Architecture | High | 30 days | Boundary configuration |
| 4 | Review all CI/CD identities for excessive permissions | DevOps / Security | High | 30 days | IAM access review |
| 5 | Add CloudTrail detection for self-escalation | Security Operations | High | 14 days | Detection test results |
| 6 | Introduce periodic privileged access reviews | IT Governance | Medium | 60 days | Approved review record |
| 7 | Document IAM policy change approval requirements | Cloud Governance | Medium | 60 days | Approved procedure |

## 7. Follow-up (prepared from the lab findings; hypothetical)

> Describes how closure would be verified. Status: Open (not implemented).

| # | Corrective action | Status | Verification |
|---|---|---|---|
| 1 | Remove excessive IAM permissions | Open | Review effective permissions |
| 2 | Restrict administrative policy attachment | Open | Review IAM policy configuration |
| 3 | Apply permissions boundaries | Open | Verify boundary enforcement |
| 4 | Review CI/CD identities | Open | Review all relevant identities |
| 5 | Implement CloudTrail detection | Open | Test with suspicious and legitimate events |
| 6 | Introduce periodic access reviews | Open | Review audit documentation |
| 7 | Establish IAM change approval process | Open | Inspect approved change records |

**Re-test criteria**

| Test | Before | Required after |
|---|---|---|
| CI identity permissions | Excessive | Least privilege |
| Self-directed administrative policy attachment | Possible in the scenario | Prevented |
| Restricted S3 access | Denied (403) | Denied (403) for unauthorized identities |
| Legitimate administrator activity | May generate false positives | No false positive from this rule |
| Suspicious self-escalation | Needs contextual detection | Alert generated |
| CloudTrail logging | Events recorded | Events recorded and monitored |

**Closure rule:** an action is closed only when the configuration is reviewed, the re-test passes and the evidence is documented. Detection changes must be tested against both malicious and legitimate IAM activity.

## What I learned

- Excessive permissions can be the vulnerability itself: nobody "hacks" the system, the system gave a normal account more power than it needed.
- `iam:AttachUserPolicy` without restriction is a privilege escalation path, and `AdministratorAccess` should not be reachable by ordinary development identities.
- S3 restrictions depend on the effective permissions of the requesting identity.
- CloudTrail gives visibility but does not prevent attacks.
- Good detection needs context (who did it, to whom, and which permission was granted); broad rules create false positives and weaken monitoring.
- Defense in depth: least privilege, permissions boundaries and monitoring together.

> This report documents a fictional, authorized training exercise in a simulated AWS environment. No real AWS accounts, production resources or customer data were involved.
