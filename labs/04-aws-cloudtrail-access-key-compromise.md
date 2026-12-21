# Lab 04: AWS CloudTrail Investigation, Access-Key Compromise (CTFA, Aurora Retail)

Source lab: [CTFA, Cloud Security: AWS and Azure](https://ctfa.io/paths/cloud-security-aws-and-azure/lab/4)

> Lab exercise on a fictional AWS environment (a simulated AWS control plane over HTTP), written as a mini audit for practice. Not a real AWS engagement. Self-study. Sections 1, 6 and 7 (risk assessment, remediation plan, follow-up) were prepared by me from the lab findings; owners and dates are assumed and nothing was remediated. Identities, IP addresses, timestamps, resource names, detection settings and the flag are intentionally omitted.

## Executive summary

In the simulated Aurora Retail environment, a CloudTrail investigation identified an IAM access-key compromise affecting a data-engineering identity. The key was used from an unfamiliar source IP and an unfamiliar region, outside the identity's established baseline. The activity followed a typical sequence: identity discovery, S3 and IAM enumeration, access to a sensitive production configuration object, and creation of an additional access key for persistence.

A second identity also appeared from a new source, but its only activity was a read-only instance listing, so it was classified as an anomaly to investigate, not a confirmed compromise.

A detection rule that required both a sensitive action and a new source produced a clean result in the lab dataset, while rules using either condition alone carried false-positive risk. The weakness is rated **High (score 25 out of 25)**.

## 1. Risk assessment (prepared from the lab scenario)

**Risk statement**

Because an IAM access key belonging to a data-engineering identity could be used from an unfamiliar source and region, there is a risk that compromised credentials are used to access sensitive cloud resources, enumerate AWS services and create additional credentials for continued access. This could result in unauthorized disclosure of production configuration data, persistence in the cloud environment, and compromise of additional AWS resources.

- **Scope:** AWS IAM, S3 and CloudTrail in the simulated Aurora Retail environment.
- **Property affected:** Confidentiality and integrity.
- **Existing controls:** Identity baselines, IAM permissions, S3 access controls, CloudTrail logging.
- **Control gaps:** Credential misuse detection, contextual anomaly monitoring, credential lifecycle protection.

**Rating method:** Likelihood x Impact on a 5x5 scale, adapted from NIST SP 800-30 Rev. 1 and the OWASP Risk Rating Methodology. Thresholds (15-25 High, 8-14 Medium, 1-7 Low) are assumed for this report and would be aligned with the organization's approved risk matrix in a real assessment.

| Stage | Likelihood | Impact | Score | Rating | Basis |
|---|---|---|---|---|---|
| Inherent risk | 5 | 5 | 25 | High | Compromised cloud credentials can enable unauthorized access and creation of more credentials |
| Current risk | 5 | 5 | 25 | High | The key was used from an unfamiliar source to reach sensitive resources |
| Target residual risk (not yet achieved) | 1 | 5 | 5 | Low | Credential rotation, least privilege, access restrictions and contextual monitoring |

**Rationale**

- **Likelihood 5:** the credentials were used outside the identity's source and region baseline, followed by suspicious activity.
- **Impact 5:** production secrets and new credentials could expose sensitive resources and allow continued access.
- **Target likelihood 1:** revocation, stronger credential controls and preventive restrictions substantially reduce recurrence.
- **Impact stays 5:** the sensitivity of the production data does not change after remediation.

**Treatment:** Treat (contain the credentials, strengthen IAM controls, deploy contextual detection).

**Ownership (assumed)**

- **Risk owner:** Cloud Security Manager.
- **Control owners:** AWS Platform Engineering (IAM and credential lifecycle), Security Operations (CloudTrail monitoring and detection), DevOps Team (identity permissions and CI/CD security).

## 2. Control testing

| # | Control tested | Test | Result |
|---|---|---|---|
| 1 | Identity baseline | Review known sources and regions for IAM identities | Baselines available |
| 2 | CloudTrail logging | Retrieve and review AWS activity records | Events available |
| 3 | Source validation | Compare observed source IPs against identity baselines | New sources identified |
| 4 | Region validation | Compare event regions against known regions | Unfamiliar region identified |
| 5 | Sensitive activity monitoring | Review S3 and IAM operations | Sensitive activity identified |
| 6 | Credential lifecycle monitoring | Review `CreateAccessKey` activity | Additional key creation observed |
| 7 | Anomaly triage | Investigate the second identity's activity | Anomaly identified, compromise not established |
| 8 | Broad detection | Rule on a sensitive action only | False-positive risk |
| 9 | Source-based detection | Rule on a new source only | False-positive risk |
| 10 | Contextual detection | Rule on a sensitive action AND a new source | Clean result in the lab dataset |

## 3. Audit evidence

| ID | Evidence |
|---|---|
| EV-04-01 | Identity baseline for the data-engineering identity: one known source IP and one known region |
| EV-04-02 | CloudTrail events showing the same identity operating from an unfamiliar source IP and region |
| EV-04-03 | First anomalous event: `GetCallerIdentity` (identity discovery) |
| EV-04-04 | Subsequent `ListBuckets` and `ListUsers` activity (enumeration) |
| EV-04-05 | `GetObject` on a sensitive production configuration object |
| EV-04-06 | `CreateAccessKey` event by the same identity |
| EV-04-07 | A second identity from another new source performing only `DescribeInstances` |
| EV-04-08 | Detection tests showing false-positive risk when either condition is used alone |
| EV-04-09 | Combined-condition detection returning a clean result in the lab dataset |

**Evidence limitation:** the investigation was performed on simulated CloudTrail events and identity baselines supplied by the lab. The findings do not establish the real-world identity of whoever operated the external IP, or how the key was originally compromised.

## 4. Control gap

| Expected control | Actual control | Gap |
|---|---|---|
| Identity-specific source monitoring | Known sources and regions were available | Use from an unknown source was not prevented |
| Credential protection | An IAM access key existed and was used | Credential compromise was possible |
| Sensitive data protection | S3 access controls existed | The compromised identity reached a sensitive object |
| Credential lifecycle monitoring | CloudTrail recorded `CreateAccessKey` | Needs effective alerting and response |
| CloudTrail monitoring | Events were recorded | Logging alone does not prevent misuse |
| Accurate alerts | Single-condition rules were too broad | False positives would burden the SOC |
| Contextual detection | Combined conditions tested well | Needs operational deployment and ongoing validation |

## 5. Audit finding

**Finding: Insufficient credential protection and contextual monitoring allowed misuse of an IAM access key**

- **Area:** Cloud security / Identity and access management
- **Rating:** High (Likelihood 5 x Impact 5 = 25)
- **Evidence:** EV-04-01 to EV-04-09

**Criteria**

Cloud identities and access keys should be protected through least privilege, secure credential lifecycle management, continuous monitoring and timely incident response.

References:

- NIST SP 800-53: AC-6 (Least privilege), AU-6 (Audit record review, analysis and reporting)
- ISO/IEC 27001:2022: A.5.17 (Authentication information), A.8.15 (Logging), A.8.16 (Monitoring activities)
- MITRE ATT&CK: T1078.004 (Valid accounts: cloud accounts), T1098.001 (Additional cloud credentials)

**Condition**

An access key of a data-engineering identity was used from a source and region outside its baseline. The activity included identity discovery (`GetCallerIdentity`), S3 and IAM enumeration (`ListBuckets`, `ListUsers`), access to a sensitive production configuration object (`GetObject`) and creation of an additional key (`CreateAccessKey`). A second identity showed a new source, but the evidence did not establish a compromise.

**Root cause**

*Technical observations:*

- A long-lived access key could be used from an unfamiliar source and region without being blocked.
- Sensitive S3 data was reachable with the compromised identity.
- Creation of an additional key was possible and was not prevented.
- Context (identity baseline plus sensitive action) was needed to separate suspicious activity from legitimate anomalies.

*Process and governance (hypotheses to confirm in a real audit; the lab does not provide evidence for them):*

- Insufficient access-key rotation and lifecycle reviews.
- Weak monitoring of credential exposure.
- Weak controls around creation of privileged credentials.
- No periodic review of IAM identities and access patterns.

**Risk**

- Unauthorized disclosure of production configuration and secrets.
- Continued access through additional credentials.
- Possible access to other cloud resources.
- Higher incident response cost.
- Compliance and audit gaps in identity monitoring and credential management.

**Recommendation**

1. Immediately revoke the compromised key and investigate every key created by the identity.
2. Rotate affected credentials and verify that no unauthorized credentials remain.
3. Replace long-lived access keys with temporary credentials where practical.
4. Apply least privilege to IAM identities and restrict sensitive S3 access.
5. Monitor `CreateAccessKey` and sensitive object access in CloudTrail.
6. Build per-identity source and region baselines and alert on sensitive actions from outside them.
7. Review IAM and S3 permissions periodically.

**Management response**

N/A (lab exercise).

### Detection engineering

Three approaches were tested:

| Detection logic | Result |
|---|---|
| Sensitive action only | False-positive risk |
| New source only | False-positive risk |
| Sensitive action AND new source | Clean in the lab dataset |

**Objective:** alert when an identity performs a sensitive action from a source that is not in its own established baseline. In the simulated dataset this isolated the affected identity without flagging the benign look-alike activity.

## 6. Remediation plan (prepared from the lab findings; hypothetical)

> Owners and target dates are assumed. Nothing in this plan was implemented. In a real audit the management action plan is written by management, not by the auditor.

| # | Action | Owner (assumed) | Priority | Target | Closure evidence |
|---|---|---|---|---|---|
| 1 | Revoke the compromised key and investigate additional keys | AWS Platform Team | Critical | Immediate | IAM credential review |
| 2 | Rotate affected credentials and validate access | DevOps / Cloud Security | High | 7 days | Rotation records |
| 3 | Replace long-lived keys with temporary credentials | AWS Architecture | High | 30 days | IAM and workload configuration |
| 4 | Review IAM and S3 permissions of affected identities | Cloud Security | High | 14 days | Permission review |
| 5 | Implement contextual CloudTrail detection | Security Operations | High | 14 days | Detection test results |
| 6 | Review all IAM access keys and their owners | AWS Platform Team | High | 30 days | Credential inventory |
| 7 | Establish periodic identity baseline reviews | IT Governance | Medium | 60 days | Approved review records |
| 8 | Document access-key incident response procedures | Security Operations | Medium | 60 days | Approved procedure |

## 7. Follow-up (prepared from the lab findings; hypothetical)

> Describes how closure would be verified. Status: Open (not implemented).

| # | Corrective action | Status | Verification |
|---|---|---|---|
| 1 | Revoke compromised key | Open | Verify key status and ownership |
| 2 | Investigate additional keys | Open | Review credential inventory |
| 3 | Rotate affected credentials | Open | Review rotation evidence |
| 4 | Implement temporary credentials | Open | Review workload authentication |
| 5 | Review IAM and S3 permissions | Open | Verify effective permissions |
| 6 | Implement contextual detection | Open | Test malicious and benign events |
| 7 | Establish baseline reviews | Open | Inspect review documentation |
| 8 | Document incident response procedure | Open | Review approved procedure |

**Re-test criteria**

| Test | Before | Required after |
|---|---|---|
| Compromised access key | Used from an unfamiliar source | Revoked |
| Additional credentials | Creation observed | Unauthorized credentials removed |
| Sensitive S3 access | Access occurred | Restricted to authorized identities |
| Baseline monitoring | New sources found during investigation | Continuous monitoring enabled |
| Broad detection | False-positive risk | Contextual conditions applied |
| Sensitive action from a new source | Identified in simulation | Alert generated |
| Benign remote activity | New source observed | Not automatically treated as a compromise |
| CloudTrail logging | Events recorded | Events retained, reviewed and monitored |

**Closure rule:** an action is closed only when the configuration is reviewed, the re-test passes and the evidence is documented. Detection changes must be tested against both malicious and legitimate activity.

## What I learned

- Identity baselines show what normal access looks like for each IAM identity.
- A new IP or region is an anomaly, not proof of compromise; context decides.
- `GetCallerIdentity`, `ListBuckets` and `ListUsers` in sequence are reconnaissance indicators, and `CreateAccessKey` is a key credential-lifecycle event to monitor.
- CloudTrail gives visibility but does not prevent attacks.
- Detection engineering balances catching real activity and reducing false positives; combining conditions works better than broad single-condition rules.
- Defense in depth: credential protection, least privilege, S3 permissions, logging and incident response together.

> This report documents a fictional, authorized training exercise in a simulated AWS environment. No real AWS accounts, production systems, credentials or customer data were involved.
