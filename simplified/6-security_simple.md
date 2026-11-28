# Cloud Security, IAM, Infrastructure as Code and CI/CD — Simple Study Notes

## 1. Big Picture

Cloud security connects identity, permissions, encryption, infrastructure configuration, and software deployment. AWS owns security of the cloud; customers configure security in the cloud. IAM controls API access. KMS protects data. IaC creates infrastructure from versioned configuration. CI/CD delivers code safely in stages.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| Shared Responsibility | AWS and customer divide security work | AWS secures the building; tenant secures room contents |
| IAM | AWS identity and authorization system | A system issuing badges and defining door access |
| Principal | Identity or account receiving or making a request | A person or AWS service |
| Effect | Policy says Allow or Deny | A guard opens or blocks a door |
| Action | AWS API operation | `s3:GetObject` or `ec2:RunInstances` |
| Resource | AWS object being accessed | A specific bucket or EC2 instance |
| Condition | Extra rule for allowing access | Access only from an office IP |
| IAM User | Identity with long-term credentials | A named employee key |
| IAM Group | Collection of users sharing policy assignment | A department roster |
| IAM Role | Identity assumed temporarily for a task | A loaned visitor badge |
| STS | AWS service issuing temporary credentials | Badge-issuing desk |
| Explicit Deny | A direct rule forbidding access | A red stop sign |
| Permissions boundary | Maximum possible permissions for a role or user | A clearance ceiling |
| SCP | Organization-wide permission ceiling | A company policy for every branch |
| Encryption at rest | Data is protected while stored | A locked file cabinet |
| Encryption in transit | Data is protected while moving | A sealed delivery truck |
| KMS | AWS key creation and management service | A secure key-control vault |
| CMK | KMS master key used to wrap data keys | A master key that never leaves the vault |
| DEK | Key used to encrypt bulk data | A fast one-time storage key |
| Envelope encryption | Data is encrypted by DEK; DEK is encrypted by CMK | A document in a locked box; the box key is itself locked |
| TLS | Protocol protecting traffic in transit | HTTPS secure telephone line |
| IaC | Infrastructure declared in versioned files | A building plan used by a machine |
| Declarative | Describe final state; tool calculates operations | Place an order and let the system arrange it |
| Imperative | List exact setup steps | Follow a numbered recipe |
| Terraform state | Mapping from configuration to real resources | Inventory linking plan numbers to real rooms |
| Configuration drift | Real resource differs from declared configuration | Someone physically moves furniture outside the plan |
| CI/CD | Continuous integration and delivery/deployment pipeline | Automated source, test, and release conveyor |
| Blue/green | Keep old and new environments side by side | Open a new store while the old store remains |
| Canary | Send a small sample of traffic to a new version | Test a new recipe with a few customers |
| Blast radius | Size of impact from a bad change | How many departments an outage affects |

## 3. Topic-by-Topic Explanation

## 1. Positioning

**In one line:** Security and safe delivery apply across every AWS service.

**Explanation:** IAM controls every API action. Security Groups and NACLs control network traffic. Encryption protects data. KMS and instance roles manage keys and credentials. IaC and CI/CD make infrastructure and applications repeatable and reviewable.

**Analogy / real-life example:** A cloud system is a secured city: IAM controls badges, firewalls control roads, encryption protects packages, IaC draws plans, and CI/CD is the controlled construction schedule.

**Remember:** Security is not one service; it is a set of policies and boundaries.

## 2. The Shared Responsibility Model

**In one line:** AWS secures the cloud; the customer secures what is put in the cloud.

| Responsibility | Owner |
|---|---|
| Data centers and physical hardware | AWS |
| Hypervisor, host infrastructure, patching | AWS |
| Managed service internals | AWS |
| Physical and underlying network | AWS |
| EC2 guest OS patching/configuration | Customer |
| Customer data encryption | Customer |
| IAM rules | Customer |
| Security Groups/NACLs | Customer |
| Application security and dependencies | Customer |

**Worked service comparison:**

- EC2 IaaS gives the customer more management: OS, runtime, app, IAM, network, data.
- Lambda/DynamoDB managed services let AWS manage more infrastructure and runtime internals.
- The customer still remains responsible for data, IAM, application behavior, and configuration.

**Analogy / real-life example:** A landlord protects the building, while a tenant locks the apartment and protects personal documents.

**Remember:** More managed services shift responsibility toward AWS but do not remove customer responsibility.

## 3. IAM

**In one line:** IAM decides whether a principal may perform an action on a resource under optional conditions.

### 3.1 Policy Structure

**Policy statement structure:**
$$(Effect,Principal,Action,Resource,Condition)$$

| Element | Meaning | Example |
|---|---|---|
| Effect | Allow or Deny | Allow |
| Principal | Who it applies to | Role ARN |
| Action | API operation | `s3:GetObject` |
| Resource | Exact target | `arn:aws:s3:::bucket/*` |
| Condition | Additional constraint | Source IP or MFA |

**Worked example:** Allow S3 GetObject on one bucket only from a VPC IP and require MFA.

1. Effect = Allow.
2. Action = `s3:GetObject`.
3. Resource = that bucket objects.
4. Conditions = approved IP and MFA.
5. **Final answer:** only matching requests can read those objects.

**Remember:** An identity policy usually has no principal because the attached identity is implicit.

### 3.2 Users, Groups, Roles

| Identity | Long-term credentials? | Use |
|---|---|---|
| IAM User | Yes | Human or long-lived app; federated SSO preferred for humans |
| IAM Group | No | Applies same policies to a collection of users |
| IAM Role | No | Issues temporary STS credentials to services, federated users, or cross-account access |

**Analogy / real-life example:** A user has a permanent key; a role is a time-limited visitor badge.

**Remember:** Roles are preferable for EC2, Lambda, and cross-account access because credentials rotate and expire.

### 3.3 Policy Evaluation Logic

**In one line:** Explicit Deny wins; otherwise a matching Allow works; with no match, access is denied.

$$FinalDecision=
\begin{cases}
Deny&\text{if any explicit Deny}\\
Allow&\text{if an Allow exists and no Deny}\\
Deny&\text{if no statement matches}
\end{cases}$$

**Worked example:** Identity policy allows `s3:*`; bucket policy denies `DeleteObject`.

1. Explicit Allow matches.
2. Explicit Deny also matches DeleteObject.
3. **Final answer:** DeleteObject is denied.

**Similar practice:** A user has no allow but an SCP allows it. **Answer:** implicit default deny remains if no applicable identity/resource allow grants the action.

**Remember:** Explicit Deny has highest practical priority.

### 3.4 Policy Types

| Policy | Attached to | Scope |
|---|---|---|
| Identity | User, group, role | What identity can do |
| Resource | Bucket, Lambda, etc. | Who can access resource |
| Permissions boundary | User or role | Maximum possible permissions |
| SCP | Organization unit/account | Organization-wide ceiling |

**Analogy / real-life example:** An allow is a permission slip. A boundary or SCP is the highest clearance level the slip cannot exceed.

**Remember:** Boundaries and SCPs do not themselves grant access.

## 4. Encryption

**In one line:** Encrypt stored data and network traffic using managed keys and TLS.

### 4.1 Envelope Encryption via AWS KMS

**In one line:** KMS wraps a fast, bulk-data key instead of directly encrypting large data.

1. KMS creates or provides a plaintext Data Encryption Key (DEK).
2. The application encrypts bulk data locally with the DEK.
3. KMS encrypts the DEK with a Customer Master Key (CMK).
4. The encrypted DEK is stored beside the encrypted data.
5. Decryption calls KMS to unwrap the DEK.
6. The application decrypts data locally with the plaintext DEK.

**Analogy / real-life example:** Put documents in a locked box. The box key is itself stored in a bank vault. One vault visit gives a temporary box key for many documents.

**Remember:** Envelope encryption limits slow KMS API calls while keeping the CMK secure.

### 4.2 Encryption in Transit

| Point | Behavior |
|---|---|
| Load balancer | TLS ends at LB; backend traffic may be plaintext or re-encrypted |
| EC2/application | TLS ends at instance/container for true end-to-end path |
| CloudFront | HTTPS can be configured viewer-to-edge and edge-to-origin separately |

**Worked example:** ALB TLS endpoint plus plaintext private backend:

- Public traffic is encrypted.
- Backend traffic inside trusted private networking is not encrypted.
- End-to-end TLS would encrypt both public and backend hops.

**Remember:** Identify every TLS termination point when designing a compliance path.

## 5. Infrastructure as Code

**In one line:** IaC declares infrastructure in version-controlled files instead of manual steps.

### 5.1 Declarative vs Imperative

| Paradigm | Meaning | Tool type |
|---|---|---|
| Imperative | Give exact ordered commands | CLI scripts, SDK scripts |
| Declarative | Describe final state and let tool plan operations | Terraform, CloudFormation |

**Analogy / real-life example:** Imperative is a recipe with every cooking step. Declarative is an order for the final dish.

**Remember:** Declarative tools reconcile desired and actual state.

### 5.2 Terraform State

**In one line:** State links Terraform configuration to real-world resource IDs.

On apply:

1. Terraform refreshes real resources.
2. It compares desired `.tf` configuration with actual state.
3. It builds a dependency graph.
4. It creates, updates, or destroys only necessary resources.

Remote state plus locking prevents concurrent applies and records shared infrastructure. Configuration drift occurs when someone changes a real resource outside Terraform.

**Worked example:** Configuration wants 3 EC2 instances. State and reality show 2.

1. Desired = 3.
2. Actual = 2.
3. Terraform gap = 1.
4. **Final answer:** Terraform creates one instance.

**Analogy / real-life example:** State is an inventory that maps a plan room number to the real room.

**Remember:** Never lose or share Terraform state insecurely.

### 5.3 CloudFormation vs Terraform

| Property | CloudFormation | Terraform |
|---|---|---|
| Providers | AWS only | Multi-cloud |
| State | AWS-managed | Customer-managed |
| Language | JSON/YAML | HCL |
| Drift | Native drift detection | Refreshed plan diff |
| Failure rollback | Automatic stack rollback | Partial state possible; manual corrective apply |

**Remember:** CloudFormation hides state; Terraform exposes state management and cross-cloud support.

## 6. CI/CD Pipelines

**In one line:** CI/CD automates source, build, test, and deployment so changes reach production safely.

### 6.1 Pipeline Stages

| Stage | Purpose | Typical AWS tool |
|---|---|---|
| Source | Trigger on commit | CodeCommit/GitHub |
| Build | Compile, test, produce artifact | CodeBuild |
| Test | Validate in staging | CodeBuild/CodeDeploy |
| Deploy | Promote production | CodeDeploy, Terraform, CloudFormation |

**Analogy / real-life example:** Source = order submitted, Build = parts made, Test = inspection, Deploy = opening on the floor.

**Remember:** Later stages should fail before changing production.

### 6.2 Deployment Strategies

| Strategy | Mechanism | Rollback | Cost |
|---|---|---|---|
| Rolling | Replace old instances/pods batch by batch | Slow; reverse batches | Lowest |
| Blue/Green | Run green beside blue, then cut traffic | Fastest | Highest duplicate cost |
| Canary | Send small percentage to new version, then increase | Fast; limited exposure | Moderate |

**Canary formula:**
$$P(new)=\frac{w_{new}}{w_{old}+w_{new}}$$

**Worked example:** old weight 90, new weight 10:

1. Total = `90+10=100`.
2. New probability = `10/100=10%`.
3. **Final answer:** 10% receives the new version.

**Analogy / real-life example:** Rolling is changing a team one shift at a time. Blue/green opens a second store. Canary gives a small group the new menu first.

**Remember:** Canary and blue/green reduce blast radius and rollback delay.

### 6.3 Rollback and Blast Radius

**In one line:** Reduce affected users and restore quickly if deployment fails.

Progressive canary exposure and fast traffic cutback minimize blast radius. Rolling minimizes resource cost. Blue/green costs more but offers instant traffic rollback.

**Remember:** Strong deployment design limits both failure impact and recovery time.

## 7. Suggested Numerical / Formula-Based Problem Bank

1. **IAM:** Evaluate identity, bucket, boundary, and SCP Allow/Deny combinations.
2. **Roles:** Compare temporary credential TTL against long-term key rotation time.
3. **Canary:** Calculate traffic affected at 5%, 25%, 50%, and 100%.
4. **Blue/green:** Calculate duplicate capacity cost for a deployment window.
5. **Envelope KMS:** Compare one KMS-unwrapped DEK with KMS calls per chunk.

### 7.1 Worked Practice

**Canary:** 10,000 users, 5% canary, expected new-version error rate 2%.

1. Canary users = `10,000 × 0.05 = 500`.
2. Expected errors = `500 × 0.02 = 10`.
3. **Final answer:** about 10 users are expected to see errors before rollback or increase.

**Credential TTL:** Role max TTL 1 hour; access key leak is valid for 1,000 hours until revoked.

1. Ratio = `1,000 / 1 = 1,000`.
2. **Final answer:** the role can reduce the maximum credential window to 1/1000 of this example.

**KMS:** 1 GB in 1 MB chunks. Naive KMS call is 1 ms per chunk. Envelope encryption unwrap is 1 ms plus local encryption.

1. 1 GB = 1,024 chunks.
2. Naive time = `1,024 ms ≈1.024 s` plus local work.
3. Envelope time = `1 ms` unwrapping plus local data encryption.
4. **Final answer:** envelope encryption avoids one network call per chunk.

## 4. Formulas, Rules & Theorems

### IAM Policy Statement

**Conceptual formula:**
$$(Effect,Principal,Action,Resource,Condition)$$

**Use:** Define who can do what under what conditions.  
**Example:** Effect Allow, Principal role ARN, Action GetObject, Resource bucket ARN, Condition source IP.

### IAM Decision Rule

**Exact precedence rule:**

1. Explicit Deny wins.
2. Matching explicit Allow wins if no Deny.
3. No matching Allow means implicit Deny.

**Example:** If both Allow and Deny apply to DeleteObject, result is Deny.

### Canary Weight Formula

**Formula:**
$$P(new)=\frac{w_{new}}{w_{old}+w_{new}}$$

**Example:** weights 25 and 75 give `25/100=25%`.

### Credential Exposure Ratio

**Formula:**
$$ExposureRatio=\frac{LongLivedTTL}{RoleTTL}$$

**Example:** 720 hours / 1 hour = 720.

## 5. Diagrams & Figures

### Figure 1: Shared Responsibility

```mermaid
flowchart TD
    AWS[AWS responsibility: facilities, physical network, hypervisor, managed internals]
    C[Customer responsibility: IAM, encryption, OS/app/data, SG/NACL]
    AWS --- C
```

**How to read:** Above the line, AWS more manages. Below the line, customer more configures.

### Figure 2: IAM Evaluation

```mermaid
flowchart TD
    A[API request] --> D{Any explicit Deny?}
    D -->|Yes| X[Deny]
    D -->|No| AL{Any explicit Allow?}
    AL -->|Yes| Y[Allow]
    AL -->|No| Z[Implicit Deny]
```

**How to read:** Start with the request and apply deny, allow, then default-deny rules.

### Figure 3: Envelope Encryption

```mermaid
flowchart LR
    D[Bulk data] -->|Encrypted locally| ED[Encrypted data]
    DEK[Plaintext DEK] -->|Encrypts| D
    KMS[KMS CMK] -->|Wraps or unwraps| DEK
    ED --> Store[Store with encrypted DEK]
```

**How to read:** A DEK encrypts bulk data. A CMK encrypts the DEK.

### Figure 4: IaC Desired-State Loop

```mermaid
flowchart LR
    CONF[Desired configuration] --> PLAN[Terraform plan or CloudFormation change]
    REAL[Actual infrastructure] --> PLAN
    PLAN --> APPLY[Create, update, or delete]
    APPLY --> REAL
```

**How to read:** Compare desired and actual, plan changes, apply only needed operations.

### Figure 5: CI/CD and Canary

```mermaid
flowchart LR
    S[Source] --> B[Build]
    B --> T[Test]
    T --> C[Canary]
    C --> P[Promote to production]
    C -->|Error| R[Rollback]
```

**How to read:** A bad canary stops promotion and rolls back rather than exposing everyone.

## 6. Solved Examples & Sums

### Solved Example 1: IAM explicit deny

**Question:** Identity allows `s3:*`; permissions boundary allows `GetObject`; SCP denies `GetObject`; bucket also denies it.

1. `GetObject` has an explicit Allow from identity/boundary.
2. SCP has an explicit Deny.
3. Bucket policy has another explicit Deny.
4. **Final answer:** Deny.

**Similar practice:** Identity allows Read, no boundary, no SCP, no resource deny. **Answer:** Allow.

### Solved Example 2: Canary

**Question:** 50,000 users, 10% canary, 1% observed errors.

1. Canary users = `50,000 × 0.10 = 5,000`.
2. Expected errors = `5,000 × 0.01 = 50`.
3. **Final answer:** 50 canary users are expected to fail.

**Similar practice:** 20,000 users, 25% canary, 2% errors. **Answer:** `5,000×0.02=100`.

### Solved Example 3: Blue/green cost

**Question:** Blue costs `$100/hour`; deployment creates green for 3 hours.

1. Total new environment cost = `100 × 3 = $300`.
2. **Final answer:** approximately `$300` temporary duplicate cost.

**Similar practice:** `$250/hour`, 2 hours. **Answer:** `$500`.

### Solved Example 4: Role credential exposure

**Question:** Role TTL = 12 hours; IAM key remains valid 365 days.

1. Long-lived = `365 × 24 = 8,760` hours.
2. Ratio = `8,760 / 12 = 730`.
3. **Final answer:** maximum role exposure is 730 times shorter in this example.

**Similar practice:** Role 1 hour, key 720 hours. **Answer:** 720x shorter.

## 7. Quick Revision Sheet

- AWS secures cloud infrastructure; customer secures in-cloud configuration and data.
- IAM policy elements: Effect, Principal, Action, Resource, Condition.
- Explicit Deny always wins.
- Roles issue temporary credentials; Users can have long-term credentials.
- Boundaries and SCPs set ceilings.
- Envelope encryption uses CMK-wrapped DEKs.
- TLS protects traffic at a termination point.
- Declarative IaC describes final state.
- Terraform state maps configuration to real resources.
- Remote state and locking prevent concurrent corruption.
- CloudFormation supports automatic rollback; Terraform needs corrective apply.
- CI/CD stages: Source, Build, Test, Deploy.
- Rolling has lowest duplicate cost.
- Blue/green has fastest rollback.
- Canary limits exposure first.
- Blast radius means impact size.

## 8. Self-Test Questions

1. **Easy:** What is AWS's “security of the cloud” responsibility? **Answer:** Physical, network, hypervisor, host, and managed internals.
2. **Easy:** What are IAM policy parts? **Answer:** Effect, Principal, Action, Resource, Condition.
3. **Easy:** Which IAM identity type uses temporary credentials? **Answer:** Role.
4. **Medium:** What wins if Allow and explicit Deny conflict? **Answer:** Explicit Deny.
5. **Medium:** What is a permissions boundary? **Answer:** Maximum possible permissions ceiling.
6. **Medium:** What is the difference between CMK and DEK? **Answer:** CMK wraps keys; DEK encrypts bulk data.
7. **Medium:** What is Terraform state? **Answer:** Mapping configuration to real resources.
8. **Hard:** Why should Terraform state be remotely locked? **Answer:** Prevent concurrent applies and corruption.
9. **Hard:** Which deployment strategy has fastest rollback? **Answer:** Blue/green.
10. **Hard:** What is a canary? **Answer:** A small initial traffic group exposed to a new version.
11. **Hard:** What is configuration drift? **Answer:** Real infrastructure differs from declared configuration.
12. **Hard:** Why can a TLS load balancer still leave backend plaintext? **Answer:** It terminates TLS and may forward plaintext privately unless re-encryption is configured.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| Security/delivery cross-cutting positioning | Section 1 | ✅ |
| Shared Responsibility AWS vs customer table | Section 2 | ✅ |
| Responsibility shifts for IaaS and serverless | Section 2 | ✅ |
| IAM policy four/five-part structure | Section 3.1 | ✅ |
| Effect, Principal, Action, Resource, Condition | Section 3.1 table | ✅ |
| IAM Users, Groups, Roles | Section 3.2 | ✅ |
| Role temporary credentials and STS | Section 3.2 | ✅ |
| IAM explicit Deny/Allow/default-Deny evaluation | Section 3.3 | ✅ |
| Identity/resource/boundary/SCP policy types | Section 3.4 | ✅ |
| Envelope encryption and KMS | Section 4.1 | ✅ |
| DEK and CMK role | Section 4.1 | ✅ |
| Why envelope encryption scales | Section 4.1 | ✅ |
| TLS termination locations | Section 4.2 | ✅ |
| Declarative vs imperative IaC | Section 5.1 | ✅ |
| Desired/actual reconciliation | Section 5.1 | ✅ |
| Terraform state refresh/diff/graph workflow | Section 5.2 | ✅ |
| State loss, drift, and remote locking | Section 5.2 | ✅ |
| CloudFormation vs Terraform table | Section 5.3 | ✅ |
| CI/CD Source, Build, Test, Deploy stages | Section 6.1 | ✅ |
| Rolling deployment | Section 6.2 | ✅ |
| Blue/green deployment | Section 6.2 | ✅ |
| Canary deployment and traffic formula | Section 6.2 | ✅ |
| Rollback and blast radius | Section 6.3 | ✅ |
| IAM, credential, canary, blue/green, KMS problems | Section 7 | ✅ |
| Cross-cutting security concept summary | Quick Revision Sheet | ✅ |
