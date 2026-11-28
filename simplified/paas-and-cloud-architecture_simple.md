# Age Verification on AWS — PaaS and Cloud Architecture

## 1. Big Picture

This file explains an AWS architecture for age verification. Customers can register for the first time or verify an existing identity. AWS Amplify, AppSync, Step Functions, Lambda, S3, DynamoDB, Rekognition, and a third-party KYC platform form a mostly PaaS/serverless system. The document also compares PaaS with IaaS and SaaS and explains why managed services reduce operational work.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| PaaS | Platform as a Service; AWS manages the platform while the customer builds application logic | Renting a kitchen instead of buying and maintaining it |
| IaaS | Infrastructure as a Service; customer provisions and manages servers or VMs | Renting an empty room and installing all equipment |
| SaaS | Ready-to-use software or API provided as a finished service | Ordering a finished meal |
| FaaS | Function as a Service; customer supplies a function that runs for an invocation | Calling a worker only when a task arrives |
| AWS Amplify | Managed front-end hosting and application build/deploy platform | A managed website deployment service |
| AWS AppSync | Managed GraphQL API service | A controlled API gateway that understands GraphQL |
| GraphQL | Query language/API style for requesting exact data | Ordering only the parts of a form you need |
| AWS Step Functions | Managed workflow state-machine orchestration | A flowchart that AWS executes |
| Express state machine | A faster, short-lived Step Functions workflow | A fast assembly line for one request |
| AWS Lambda | Managed function runner | Runs the submitted code only when invoked |
| KYC | Know Your Customer; identity verification process | Checking that a person is who they claim to be |
| ID forms | ID image plus face/selfie image | A passport photo and live selfie |
| KYC Partner | Third-party external identity certification platform | An outside document examiner |
| Amazon S3 | Object storage for files | A large key-addressed file warehouse |
| Amazon DynamoDB | Managed NoSQL database | A fast managed table of key-based records |
| Amazon Rekognition | AWS face/image recognition service | An image recognition desk |
| SearchFacesByImage | Rekognition API that searches a face against a collection | Comparing a visitor photo with a verified guest list |
| Collection | Rekognition set of indexed verified face images | A database of known face fingerprints |
| Manual approver | A person who handles verification exceptions | A security officer reviewing unclear documents |
| Undifferentiated heavy lifting | Common infrastructure work that does not differentiate a business | Rebuilding a standard kitchen rather than designing a unique dish |

## 3. Topic-by-Topic Explanation

### Page/Section: Age Verification Architecture Workflow

**In one line:** A customer registers or returns, AWS routes the work, identity checks run, and verified data is stored.

**Explanation:** The architecture has a new-user workflow and an existing-user workflow.

#### Step 1: Customer Access

**In one line:** The customer opens the Amplify front end.

The front end lets a customer register for first-time verification or verify as an existing customer.

**Analogy / real-life example:** This is the entrance counter for a building.

**Remember:** Amplify serves the user interface and app hosting path.

#### Step 2: Request to AppSync

**In one line:** Amplify sends the request to AWS AppSync.

AppSync provides GraphQL API endpoints.

**Analogy / real-life example:** The entrance desk sends the form to the correct processing desk.

**Remember:** AppSync is the API layer.

#### Step 3: AppSync to Step Functions

**In one line:** AppSync invokes the relevant Express Step Functions state machine.

A service integration starts either:

- The new-user workflow, or
- The existing-user workflow.

**Analogy / real-life example:** The processing desk chooses the correct assembly-line plan.

**Remember:** Step Functions orchestrates the steps and exceptions.

#### Step 4: New Customer Upload

**In one line:** A first-time user uploads an ID and selfie through the device camera.

The submitted ID forms include:

- A copy of an ID such as a driver's license or passport.
- A self image of the person.

**Analogy / real-life example:** The customer provides an identity card and a recent photograph.

**Remember:** The new-user path first collects ID forms.

#### Step 5: KYC and Storage

**In one line:** Lambda sends ID forms to the KYC partner, which verifies identity and image match.

For successful verification:

1. ID forms go to Amazon S3.
2. Metadata goes to Amazon DynamoDB.
3. Validated self images are indexed in Amazon Rekognition.

**Analogy / real-life example:** Approved documents go to the archive, record cards go to the index, and approved faces join a known-face list.

**Remember:** S3 stores files, DynamoDB stores metadata, and Rekognition stores/references searchable face indexes.

#### Step 6: Manual Exception Review

**In one line:** Unclear or failed checks go to a queue for manual approval.

AppSync routes exceptions. A manual approver uses the Amplify admin UI to inspect or complete verification.

**Analogy / real-life example:** A supervisor handles unclear files instead of the automated system guessing.

**Remember:** Human review is part of the exception path.

#### Step 7: Existing Customer Face Check

**In one line:** Existing customers submit a current selfie for face matching.

The device camera captures a facial image. Rekognition compares it against verified customers using `SearchFacesByImage`.

**Analogy / real-life example:** The visitor presents a current face while security compares it with the verified guest photo list.

**Remember:** Rekognition performs future identity matching for existing customers.

#### Step 8: Existing or New Result

**In one line:** A face match verifies the customer; no match sends them to the new-user workflow.

- Match found: verification succeeds.
- No match: the customer is sent through new-user verification.

**Analogy / real-life example:** A known key opens the door; an unknown key starts identity registration.

**Remember:** The existing-user workflow is a recognition check, not only a database check.

### Page/Section: Service Model Classification

**In one line:** The architecture is mainly PaaS/serverless, with touches of SaaS.

| AWS Service | Category | Reason |
|---|---|---|
| AWS Amplify | PaaS | Managed front-end hosting, build, and deployment; no server or OS management |
| AWS AppSync | PaaS | Managed GraphQL API; AWS handles provisioning, scaling, and patching |
| AWS Step Functions | PaaS/serverless | Customer defines state machines; AWS runs orchestration |
| AWS Lambda | PaaS/FaaS | Customer supplies function code; AWS manages runtime and scaling |
| Amazon S3 | PaaS managed storage | AWS provides object storage without disk/VM management |
| Amazon DynamoDB | PaaS/DBaaS | AWS manages the database platform and internals |
| Amazon Rekognition | SaaS-leaning | Consumer uses a complete image/face API without training or hosting models |
| KYC Partner | SaaS | Third-party finished verification service accessed externally |

**Overall classification:**

- **Not IaaS:** no EC2, virtual machine, or raw compute/network resources are managed in this flow.
- **Primarily PaaS:** AWS manages platform components and the customer supplies app logic/configuration.
- **Touches SaaS:** Rekognition and the KYC partner are ready-consumed capabilities.

**Analogy / real-life example:** PaaS is a managed building kitchen. SaaS is a ready-made catering service.

**Remember:** This design consumes platforms and ready-made services rather than raw servers.

### Page/Section: Why Use PaaS Instead of Building It Yourself?

**In one line:** Managed services reduce development, expertise, scaling, maintenance, and hardware cost.

| Concern | Build on IaaS | Use AWS PaaS |
|---|---|---|
| Development time | Weeks or months | Minutes to integrate API |
| Expertise | Needs ML and distributed systems knowledge | AWS engineers already provide expertise |
| Scaling | Customer builds load balancers and sharding | AWS scales automatically |
| Maintenance | Customer patches OS, libraries, and vulnerabilities | AWS maintains and patches transparently |
| Reliability | Customer designs redundancy | AWS provides managed reliability/SLA |
| Cost model | Fixed servers run continuously | Pay per use |

**Explanation:** A team could build a GraphQL server, face matcher, and orchestrator on a VM. It would require substantial work and expertise. AWS already supplies those components. The team can focus on verification and compliance logic, which is differentiated, instead of rebuilding commodity infrastructure.

**Analogy / real-life example:** A restaurant does not need to manufacture every plate and appliance. It can rent a managed kitchen and focus on the unique menu.

**Remember:** PaaS follows the “undifferentiated heavy lifting” principle.

### Page/Section: How an App Uses PaaS

**In one line:** Applications use PaaS by configuration and API/SDK calls rather than infrastructure operations.

#### AWS Amplify

**Mechanism:** Write front-end code, run `amplify push`, and Amplify provisions backend resources such as Cognito auth, API endpoints, and hosting.

**Why it is PaaS:** The customer writes application code but does not install or scale web servers.

#### AWS AppSync

**Mechanism:** Define a GraphQL schema. AppSync creates the API server.

**Original example concept:**

```graphql
# A GraphQL operation named verifyCustomer
# requests customer verification using id and idImage
```

The document shows this SDK-style call:

```javascript
const result = await API.graphql(
  graphqlOperation(verifyCustomer, { id, idImage })
);
```

**Why it is PaaS:** The application does not write or scale its GraphQL server.

#### AWS Step Functions

**Mechanism:** Define a JSON/Amazon States Language state machine declaratively.

**Original simplified state-machine example:**

```json
{
  "StartAt": "VerifyCustomer",
  "States": {
    "VerifyCustomer": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...",
      "Next": "CheckResult"
    }
  }
}
```

**Why it is PaaS:** AWS manages workflow execution, state, retries, and scaling.

#### AWS Lambda

**Mechanism:** Write only the function body and handler entry point.

**Original concept:**

```python
def lambda_handler(event, context):
    # Application's verification logic
    return verify_id(event["idImage"])
```

**Why it is PaaS/FaaS:** AWS provisions runtime and scales invocation environments.

#### Amazon Rekognition

**Mechanism:** Call the Rekognition SDK with a collection and image.

**Original SDK concept:**

```python
response = rekognition_client.search_faces_by_image(
    CollectionId="verified-customers",
    Image={"S3Object": {"Bucket": "id-bucket", "Name": "selfie.jpg"}}
)
```

**Why it is SaaS-like/PaaS:** No model training or server hosting is required.

**Analogy / real-life example:** A PaaS application gives AWS a small instruction card. AWS executes the servers, scaling, and storage without exposing the machines.

**Remember:** PaaS uses APIs/SDKs/configuration, not direct infrastructure provisioning.

### Page/Section: PaaS vs IaaS Comparison

**In one line:** In IaaS, Step 5 would include EC2, GPU setup, libraries, matching code, uptime, and scaling.

**IaaS example:** Launch EC2 GPU instances, install OpenCV/dlib or another face library, write a matching algorithm, and manage scaling and uptime.

**PaaS example:** Call Rekognition's API and let AWS host and scale face matching.

**Analogy / real-life example:** IaaS gives an engine parts box. PaaS gives a ready motor that starts on a switch.

**Remember:** PaaS removes low-level infrastructure and maintenance.

## 4. Formulas, Rules & Theorems

### PaaS Classification Rule

**Rule:** PaaS applies when AWS manages the platform/runtime and the customer supplies application code or configuration.

**Use:** Classify Amplify, AppSync, Step Functions, Lambda, S3, and DynamoDB.

**Example:** An Amplify application does not install a web server. It supplies front-end code and configuration, so it is PaaS.

### SaaS Classification Rule

**Rule:** SaaS-like services provide a finished capability accessed mainly through an API, with no platform implementation or model management by the customer.

**Use:** Classify Rekognition and the third-party KYC service.

**Example:** SearchFacesByImage is called without training or hosting a face model, so it is SaaS-leaning.

### PaaS vs IaaS Cost Rule

**Rule:** IaaS tends to have fixed server cost and engineering maintenance. PaaS tends to scale and charge by use.

**Use:** Compare custom EC2 face matching with a managed Rekognition call.

**Example:** An EC2 GPU instance may run even when idle. Lambda/Rekognition charges more directly reflect use.

There are no numerical formulas in the original PDF.

## 5. Diagrams & Figures

### Figure: Reference Architecture Diagram

This figure appears on page 5. The extracted text did not contain the diagram labels, so the following Mermaid recreates the readable structure shown in the image.

```mermaid
flowchart TD
    C[Customer] --> AC[Amplify Customer App]
    AC --> AS1[AppSync]
    AS1 --> SFN[Step Functions: New User Workflow]

    SFN -->|Start| V[Verify Customer]
    V -->|Customer Verified| DM[DynamoDB Metadata]
    V -->|Customer Verified| S3[Amazon S3 ID Forms]
    V -->|Self Image Verified| RK1[Rekognition Verified Self Image Collection]
    V -->|Exception| EX[Exception]
    EX --> MAN[Response Pending / Manual Approval]
    MAN --> AP[Manual Approver]
    AP --> UI[Amplify Admin UI]
    UI --> AS1

    EC[Existing Customer] --> AC
    AC --> AS2[AppSync Existing Workflow]
    AS2 --> SF2[Step Functions: Existing User Workflow]
    SF2 --> FE[Find Face Match]
    FE -->|Match| OK[Customer Verified]
    FE -->|No Match| NEW[Route to New User Workflow]
    NEW --> SFN

    SFN --> KYC[KYC Partner Platform]
    KYC --> DM
    KYC --> S3
    KYC --> RK1
```

**How to read:**

1. The Customer enters through the Amplify customer app.
2. Amplify routes requests to AppSync.
3. AppSync starts a Step Functions workflow.
4. New users submit ID and selfie information.
5. KYC Partner certification may verify or raise an exception.
6. Successful information is sent to S3, DynamoDB, and Rekognition.
7. Existing users submit a selfie that Rekognition searches for in its collection.
8. A match verifies; no match sends the customer to the new-user workflow.
9. Exceptions go through AppSync to the Amplify Admin UI for a manual approver.

## 6. Solved Examples & Sums

The PDF contains no solved numerical sums or formulas. It contains architecture decision examples and code snippets.

### Solved Example 1: Classify the Architecture

**Question:** Decide whether this age-verification architecture is IaaS, PaaS, SaaS, or a mix.

1. It uses no customer-managed EC2 or raw VM for the main flow.
2. Amplify, AppSync, Step Functions, Lambda, S3, and DynamoDB manage platforms.
3. Rekognition and the KYC partner are complete external capabilities.
4. **Final answer:** The architecture is predominantly PaaS/serverless, with SaaS-like components.

**Similar practice:** A system uses EC2, installs a database manually, and patches the OS. **Answer:** It is mainly IaaS.

### Solved Example 2: Decide PaaS or IaaS for Face Matching

**Question:** Should the team build or consume Rekognition face matching?

1. Custom IaaS requires GPU instances and a face matching model.
2. That adds OS, library, uptime, scaling, and security work.
3. Rekognition provides a face API.
4. **Final answer:** Rekognition PaaS/SaaS is easier for a team not specializing in ML.

**Similar practice:** A team owns a unique ML patent. **Answer:** It may still justify custom IaaS/model hosting, but it must pay higher operational costs.

### Solved Example 3: Trace an Existing Customer

**Question:** A current customer gives a selfie. What sequence occurs?

1. Amplify sends the request to AppSync.
2. AppSync starts the existing-user Step Functions workflow.
3. Rekognition uses `SearchFacesByImage`.
4. Match succeeds and the customer is verified.
5. No match sends the customer to new-user verification.
6. **Final answer:** Match = verified; no match = new-user workflow.

**Similar practice:** An existing customer has a corrupted selfie. **Answer:** Route it to exception review or resubmit, consistent with the manual/new-user safety path. The PDF does not specify this exact corrupted-image result, so it should be treated as design guidance rather than a stated fact.

## 7. Quick Revision Sheet

- Architecture: Amplify front end → AppSync GraphQL → Step Functions workflow.
- New user: upload ID and selfie → KYC partner verification.
- Verified: ID forms to S3, metadata to DynamoDB, face index to Rekognition.
- Exception: AppSync → Amplify Admin UI → manual approver.
- Existing user: capture selfie → Rekognition `SearchFacesByImage`.
- Match: verify existing customer.
- No match: route to new-user workflow.
- Mostly PaaS/serverless and partly SaaS.
- Not IaaS because it does not manage EC2/VM infrastructure.
- PaaS uses API/SDK/configuration instead of infrastructure operations.
- PaaS reduces development, expertise, scaling, maintenance, and fixed server cost.
- Rekognition and KYC are complete services with no custom model/building.

## 8. Self-Test Questions

1. **Easy:** What is AWS Amplify used for? **Answer:** Managed front-end hosting and build/deploy support.
2. **Easy:** What service receives GraphQL requests in this architecture? **Answer:** AWS AppSync.
3. **Easy:** What orchestrates the new and existing workflows? **Answer:** AWS Step Functions.
4. **Medium:** Where do verified ID files go? **Answer:** Amazon S3.
5. **Medium:** Where does verification metadata go? **Answer:** Amazon DynamoDB.
6. **Medium:** What Rekognition action searches an existing face? **Answer:** `SearchFacesByImage`.
7. **Medium:** What happens if Rekognition finds no face match? **Answer:** The customer goes to the new-user workflow.
8. **Hard:** Where do verification exceptions go? **Answer:** A queue/AppSync and then the Amplify admin UI for manual approval.
9. **Hard:** Why is this mainly PaaS rather than IaaS? **Answer:** AWS manages the platform/runtime and no raw EC2/VM provisioning appears.
10. **Hard:** Why are Rekognition and the KYC partner SaaS-like? **Answer:** They provide complete ready-to-consume capabilities through APIs.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| Age verification architecture title | Big Picture; Section 3 | ✅ |
| Step 1: customer front-end access | Step 1 explanation | ✅ |
| Step 2: AppSync routing | Step 2 explanation | ✅ |
| Step 3: AppSync Express Step Functions integration | Step 3 explanation | ✅ |
| Step 4: first-time ID/selfie upload | Step 4 explanation | ✅ |
| Step 5: Lambda to KYC partner | Step 5 explanation | ✅ |
| Step 5: successful S3 ID-form storage | Step 5 explanation | ✅ |
| Step 5: DynamoDB metadata storage | Step 5 explanation | ✅ |
| Step 5: Rekognition face collection indexing | Step 5 explanation | ✅ |
| Step 6: exception queue and manual review | Step 6 explanation | ✅ |
| Step 7: existing customer selfie and face search | Step 7 explanation | ✅ |
| Step 8: match and no-match branches | Step 8 explanation | ✅ |
| Service classification table | Service Model Classification | ✅ |
| Amplify PaaS classification | Classification table | ✅ |
| AppSync PaaS classification | Classification table | ✅ |
| Step Functions PaaS classification | Classification table | ✅ |
| Lambda PaaS/FaaS classification | Classification table | ✅ |
| S3 PaaS storage classification | Classification table | ✅ |
| DynamoDB PaaS/DBaaS classification | Classification table | ✅ |
| Rekognition SaaS-leaning classification | Classification table | ✅ |
| KYC Partner SaaS classification | Classification table | ✅ |
| Not IaaS conclusion | Overall classification | ✅ |
| PaaS build-vs-buy table | Why PaaS section | ✅ |
| Development time, expertise, scaling, maintenance, reliability, cost | Why PaaS table | ✅ |
| Undifferentiated heavy lifting principle | Why PaaS section | ✅ |
| Amplify API/provisioning usage | How Apps Use PaaS | ✅ |
| AppSync GraphQL schema and SDK call example | How Apps Use PaaS | ✅ |
| Step Functions JSON/Amazon States example | How Apps Use PaaS | ✅ |
| Lambda Python handler example | How Apps Use PaaS | ✅ |
| Rekognition SDK face search example | How Apps Use PaaS | ✅ |
| PaaS API/SDK/configuration pattern | How Apps Use PaaS | ✅ |
| IaaS face-recognition alternative | PaaS vs IaaS comparison | ✅ |
| Reference architecture diagram | Figure 5: Reference Architecture recreated | ✅ |
