# Containers, Orchestration and Serverless — Simple Study Notes

## 1. Big Picture

This file explains three ways to run applications: virtual machines, containers, and serverless functions. Containers share a host kernel and start quickly. Kubernetes maintains and controls many containers. AWS Lambda runs short functions with no visible server. The important question is where isolation happens, how fast startup is, how billing works, and how much infrastructure is managed.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| OS-level virtualization | Applications share one host OS kernel but have separated views and resource limits | Separate apartments sharing one building's plumbing |
| Namespace | Linux feature that hides host or sibling resources from a process | A stage with separate curtains for each actor |
| cgroup | Linux feature that limits CPU, memory, disk, or network use | A budget assigned to one department |
| Container | A running process made isolated and resource-bounded | A packed, repeatable application unit |
| Docker image | Read-only layers containing an application and dependencies | A frozen, reusable lunch box |
| Union filesystem | One visible filesystem assembled from many read-only layers | Several transparent sheets viewed together |
| Copy-on-write | Change a private copy instead of modifying a shared original | Marking a photocopy instead of the master file |
| Docker bridge | Virtual network for containers on one host | A private hallway between containers |
| Overlay network | Network spanning containers on multiple hosts | One building network across several locations |
| Pod | Smallest Kubernetes deployable unit, usually one or more linked containers | A bundle of teammates in one room |
| ReplicaSet | Keeps a set number of matching pods running | A manager ensures enough identical stations are open |
| Deployment | Updates and manages ReplicaSets | A plan for replacing old pods with new pods |
| Service | Stable Kubernetes network endpoint to changing pods | A single reception desk forwarding to changing staff |
| Namespace | Kubernetes logical project/environment partition | Different floors or departments in a cluster |
| ConfigMap | Non-secret pod configuration | A settings poster |
| Secret | Sensitive pod configuration | A locked credentials drawer |
| Reconciliation | Compare desired and actual state, then repair gaps | A thermostat adjusts heat toward a target |
| EKS | AWS managed Kubernetes control plane | AWS runs Kubernetes management pieces |
| Fargate | Serverless container compute | AWS supplies pod compute with no visible servers |
| Lambda | AWS function service for event-driven or short jobs | Send in one task and AWS runs it |
| Cold start | New Lambda environment must be initialized | A new store opens and prepares before serving |
| Warm start | Lambda reuses an initialized environment | A store remains open for the next customer |
| Firecracker | Lightweight microVM for secure serverless isolation | A tiny isolated room that boots quickly |
| RDS Proxy | Pooling layer that shares database connections | A receptionist reduces the number of direct calls to a database |

## 3. Topic-by-Topic Explanation

## 1. Positioning: From Hardware Virtualization to OS-Level Virtualization

**In one line:** VMs isolate through hardware and kernels; containers isolate processes through one shared kernel.

**Explanation:** A hypervisor gives each guest a virtual machine and often a separate kernel. Containers use namespaces and cgroups to make regular host processes look isolated and limit their resources.

**Analogy / real-life example:** A VM is a separate house with its own plumbing. A container is an apartment that shares building plumbing but has separate doors and usage limits.

**Remember:** Containers and VMs solve different isolation and density problems.

## 2. Containers vs Virtual Machines

| Property | VM | Container |
|---|---|---|
| Isolation | Hardware-assisted hypervisor | Kernel namespaces/cgroups |
| Kernel | Each VM has one | All containers share host kernel |
| Isolation strength | Strong hardware boundary | Weaker shared-kernel boundary |
| Startup | Seconds to minutes | Milliseconds to low seconds |
| Image | GB includes guest OS | MB to low GB |
| Density | Lower | Higher |
| Resource control | Instance allocation | Fine-grained container limits |
| Portability | AMI is host/architecture-specific | Image runs with compatible runtime/kernel |

**Analogy / real-life example:** VM = separate office building. Container = isolated desk in a shared office.

**Remember:** Container is a regular host process, not a lightweight VM.

### 2.1 Linux Primitives

**In one line:** Namespaces isolate what a process sees; cgroups limit what it consumes.

| Namespace | Isolation |
|---|---|
| PID | Container process view of process IDs |
| NET | Network interfaces and routing |
| MNT | Mount points and filesystem view |
| UTS | Hostname and domain |
| IPC | Shared memory and semaphores |
| USER | Container IDs mapped to host IDs |

**cgroups** enforce CPU, memory, disk I/O, and network limits.

**Example:** `--memory=512m` asks cgroups to limit one container to 512 MB.

**Analogy / real-life example:** Namespaces give each worker a private work view. Cgroups give each worker a resource budget.

**Remember:** Container isolation is simulated at OS process level, not hardware VM level.

### 2.2 Security Posture

**In one line:** Sharing a kernel creates a larger shared attack surface.

The host kernel is in every container's TCB. A kernel vulnerability can affect many containers. AWS Fargate and Lambda therefore place containers or functions inside Firecracker microVM boundaries for stronger multi-tenant isolation.

**Analogy / real-life example:** Apartment doors cannot replace building-level fire resistance. Cloud providers also add a stronger outer boundary.

**Remember:** Container isolation is convenient but not as strong as hardware VM isolation.

## 3. Docker

**In one line:** Docker packages application layers into an image and runs a writable container layer from it.

### 3.1 Image Layers and Union Filesystem

**Explanation:** A Dockerfile instruction creates a read-only layer. UnionFS presents all layers as one visible filesystem. Docker adds a writable container layer on top.

- **Layer caching:** unchanged instructions reuse old layers.
- **Copy-on-write:** modify a lower file by copying it into the writable layer first.
- Multiple containers can share the same read-only image layers.

**Example:** Dockerfile dependencies should be copied and installed before frequently changing application code, so dependency layers remain cached.

**Analogy / real-life example:** A shared master textbook remains unchanged while each student writes in a separate worksheet.

**Remember:** Docker is efficient because images are reused by layers and containers change only a thin top layer.

### 3.2 Container Networking Modes

| Mode | Behavior |
|---|---|
| Bridge | Each container receives private IP on a host bridge; host port mapping is required externally |
| Host | Container shares host network namespace; no port mapping, but conflicts are possible |
| None | Container has no network |
| Overlay | Containers on different hosts communicate as one network |

**Worked example:** `-p 8080:80` maps host port 8080 to container port 80 in bridge mode.

**Remember:** Bridge isolates network spaces; Host removes network isolation.

## 4. Kubernetes

**In one line:** Kubernetes keeps containers healthy and at a declared desired state across a cluster.

### 4.1 Core Objects

| Object | Definition | Key property |
|---|---|---|
| Pod | One or more linked containers | Ephemeral; containers share network/storage |
| ReplicaSet | Maintains pod replica count | Replaces missing pods |
| Deployment | Manages ReplicaSets and updates | Supports rolling updates and rollbacks |
| Service | Stable endpoint to changing pods | Load-balances and provides fixed DNS/IP |
| Namespace | Logical cluster partition | Organizes teams/environments |
| ConfigMap | Non-sensitive configuration | Injected at runtime |
| Secret | Sensitive configuration | Requires separate access controls |

**Analogy / real-life example:** Pods are work teams, ReplicaSets ensure staffing count, Deployment changes the version, and a Service is the stable reception desk.

**Remember:** Pods are disposable and should not be treated as permanent servers.

### 4.2 Reconciliation Control Loop

**In one line:** Controllers repeatedly compare desired state with actual state and fix differences.

$$ControllerAction=f(DesiredState-ObservedState)$$

**Example:** Desired replicas = 3. Observed replicas = 1. The controller creates 2 pods.

**Analogy / real-life example:** A thermostat measures actual temperature, compares it to the target, and activates heating or cooling.

**Remember:** Kubernetes is an infrastructure reconciliation system.

### 4.3 Managed Kubernetes on AWS

| EKS option | Worker nodes | Isolation |
|---|---|---|
| EC2 node groups | Customer-managed EC2 hosts | Shared host kernel plus EC2 VM boundary |
| Fargate | AWS provisions per-pod compute | Each pod uses Firecracker microVM isolation |

**Remember:** EKS manages control plane operations; the worker compute model still varies.

## 5. Serverless Compute

**In one line:** Lambda runs a function only when invoked and bills for actual execution.

### 5.1 Execution Model

**In one line:** Customer supplies code and handler; AWS supplies ephemeral execution environments.

**Lambda cost:**
$$Cost=(Invocations\times PricePerInvocation)+(GBSeconds\times PricePerGBSecond)$$

$$GBSeconds=MemoryAllocated(GB)\times Duration(seconds)$$

**Worked example:** 1 million invocations; 128 MB = 0.125 GB; 200 ms = 0.2 seconds.

1. GB-seconds per invocation = `0.125 × 0.2 = 0.025`.
2. Monthly GB-seconds = `1,000,000 × 0.025 = 25,000`.
3. Add invocation charge and GB-second charge using AWS rates.
4. **Final answer:** compute usage is 25,000 GB-seconds; final cost depends on invocation and per-GB-second prices.

**Similar practice:** 100,000 invocations, 256 MB, 1 second. **Answer:** `0.25 × 1 × 100,000 = 25,000 GB-seconds`.

**Analogy / real-life example:** Lambda is a pay-per-task on-demand worker. EC2 is a rented office kept open for all hours.

**Remember:** Lambda is useful for variable and low-average-utilization workloads.

### 5.2 Cold Starts and Firecracker

**In one line:** Cold starts initialize a new environment; warm starts reuse it.

A cold start includes code download, runtime setup, module initialization, and handler preparation. A warm start skips setup and reaches the handler quickly.

Lambda runs in Firecracker microVMs. Firecracker is a minimal KVM-derived VMM that boots in millisecond-scale time and has low overhead. It gives Lambda hardware-enforced isolation without full EC2 startup cost.

**Analogy / real-life example:** A cold start prepares a closed kitchen before the first order. A warm start uses an already prepared kitchen.

**Remember:** Firecracker resolves the container security concern with a tiny hardware-virtualized boundary.

### 5.3 Lambda vs Containers vs EC2

| Property | EC2 | Containers | Fargate | Lambda |
|---|---|---|---|---|
| Isolation | Hardware VM | Shared kernel | MicroVM per pod/task | MicroVM per environment |
| Unit | Whole instance | Container | Task/pod | Invocation |
| Startup | OS boot: minutes | Milliseconds to seconds | Seconds | Warm ms; cold variable |
| Billing | Per-second running | Per-second plus EC2 | Per-task compute | Per invocation and GB-second |
| Duration | Unbounded | Unbounded | Unbounded | Maximum 15 minutes |
| State | State can persist | Pod lifetime | Task/ephemeral | Externalize state |
| Best fit | Stateful, OS/GPU control | Portable microservices | Containers without node management | Short event-driven jobs |

**Worked choice:**

- Long database server: EC2 or managed database.
- Portable web microservices: containers.
- Container without server management: Fargate.
- Small event handler: Lambda.

**Remember:** Choose based on duration, state, isolation, control, and event pattern.

## 6. Event-Driven Architecture Around Lambda

**In one line:** AWS services invoke Lambda through synchronous, asynchronous, or polling patterns.

| Source | Pattern |
|---|---|
| API Gateway | Synchronous HTTP invocation |
| S3 events | Asynchronous |
| DynamoDB Streams/Kinesis | Lambda polls stream and receives batches |
| SQS | Lambda polls queue and deletes after success |
| EventBridge | Asynchronous events or schedules |

**Concurrency formula:**
$$PotentialDBConnections=ConcurrentExecutions\times ConnectionsPerExecution$$

**Worked example:** 500 concurrent Lambda functions, each opening 2 database connections:

1. `500 × 2 = 1,000`.
2. **Final answer:** up to 1,000 potential RDS connections.

RDS Proxy pools connections and reduces direct database pressure.

**Analogy / real-life example:** A queue is a front desk holding jobs. Lambda workers take batches. RDS Proxy is a pool of controlled lines to the database.

**Remember:** Scalable functions can overload a database unless connection use is controlled.

## 7. Suggested Numerical / Formula-Based Problem Bank

1. **Container density:** Compare host capacity for VM versus container instances.
2. **Kubernetes reconciliation:** Estimate pod creation time.
3. **Lambda cost:** Calculate invocations plus GB-seconds.
4. **Lambda vs EC2 crossover:** Compare request cost with steady server cost.
5. **Lambda/database concurrency:** Find when RDS connection limits are reached.

### 7.1 Worked Practice

**Kubernetes:** Desired 12 pods, actual 7, create 1 pod/second.

1. Missing pods = `12 - 7 = 5`.
2. Time = `5 / 1 = 5` seconds.
3. **Final answer:** 5 seconds under a simple fixed creation rate.

**EC2/VM crossover:** Lambda costs `$0.20` per million GB-seconds plus EC2 equivalent `$100/month`.

This requires exact AWS and workload rates. The method is to calculate Lambda monthly GB-seconds and compare its monthly charge with `$100`.

**Database concurrency:** RDS limit 400, Lambda 1 connection/execution.

1. Max safe execution = `400 / 1 = 400`.
2. **Final answer:** 400 concurrent executions may fill all connections.

## 4. Formulas, Rules & Theorems

### Lambda Billing

**Formula:**
$$Cost=(Invocations\times PricePerInvocation)+(GBSeconds\times PricePerGBSecond)$$

**Symbols:**

- Invocations = number of function calls.
- GB-seconds = memory in GB × duration in seconds.

**Use:** Estimate serverless cost.  
**Example:** 10,000 invocations at 0.5 GB for 2 seconds = `10,000 × 0.5 × 2 = 10,000 GB-seconds`.

### Lambda/DB Concurrency

**Formula:**
$$Connections=ConcurrentExecutions\times ConnectionsPerExecution$$

**Use:** Prevent RDS connection exhaustion.  
**Example:** 300 executions × 2 connections = 600 potential connections.

### Kubernetes Reconciliation

**Formula:**
$$ControllerGap=DesiredState-ObservedState$$

**Use:** Determine pods or objects to create.  
**Example:** Desired 5, observed 2, gap 3; controller creates 3.

### Container Density

**Rule:** Available host resource divided by per-container resource allocation is an upper estimate.

**Example:** 16 GB host, 512 MB per container → `16,000 MB / 512 MB ≈ 31` containers before overhead.

## 5. Diagrams & Figures

### Figure 1: VM vs Container Isolation

```mermaid
flowchart TD
    VMH[Hypervisor] --> VM1[VM with guest kernel]
    VMH --> VM2[VM with guest kernel]
    KH[Shared host kernel] --> C1[Container process]
    KH --> C2[Container process]
```

**How to read:** VM branch has separate kernels. Container branch shares one kernel and uses namespaces/cgroups.

### Figure 2: Docker Image Layers

```mermaid
flowchart TD
    L1[Base OS layer] --> L2[Runtime layer]
    L2 --> L3[Dependency layer]
    L3 --> L4[Application layer]
    L4 --> W[Writable container layer]
```

**How to read:** Follow from base to application, then the container's writable changes.

### Figure 3: Kubernetes Reconciliation

```mermaid
flowchart LR
    D[Desired state] --> C[Controller]
    O[Observed state] --> C
    C --> A[Create, update, or delete objects]
    A --> O
```

**How to read:** The controller repeatedly closes the gap between desired and observed.

### Figure 4: Lambda Event Path

```mermaid
flowchart LR
    E[Event source] -->|API, S3, SQS, streams| L[Lambda microVM]
    L --> D[External state: S3, DynamoDB, RDS]
```

**How to read:** The trigger sends an event. Lambda processes it and stores long-lived state outside the execution environment.

## 6. Solved Examples & Sums

### Solved Example 1: Lambda cost

**Question:** 500,000 invocations, 1 GB memory, 300 ms average duration.

1. Duration in seconds = `300 / 1,000 = 0.3`.
2. GB-seconds per invocation = `1 × 0.3 = 0.3`.
3. Total = `500,000 × 0.3 = 150,000` GB-seconds.
4. **Final answer:** 150,000 GB-seconds plus invocation count.

**Similar practice:** 200,000 invocations, 0.5 GB, 1 second. **Answer:** `200,000×0.5×1=100,000` GB-seconds.

### Solved Example 2: Lambda DB connections

**Question:** 1,000 concurrent functions use 0.5 connection on average.

1. Total connections = `1,000 × 0.5 = 500`.
2. **Final answer:** 500 database connections.

**Similar practice:** 200 executions × 3 connections. **Answer:** 600.

### Solved Example 3: Kubernetes reconciliation

**Question:** Deployment wants 20 pods and sees 14.

1. Gap = `20 - 14 = 6`.
2. At 2 pods/second, time = `6/2=3` seconds.
3. **Final answer:** 3 seconds in this simplified model.

**Similar practice:** 15 desired, 10 observed, 1 pod/second. **Answer:** 5 seconds.

### Solved Example 4: Container density

**Question:** Host has 32 GB. Containers need 2 GB each.

1. Base estimate = `32 / 2 = 16`.
2. **Final answer:** at most 16 containers before adding kernel/runtime overhead.

**Similar practice:** 8 GB host and 256 MB containers. **Answer:** `8,000 / 256 ≈31` containers, approximately.

## 7. Quick Revision Sheet

- VM isolation uses hardware; container isolation uses namespaces/cgroups.
- Namespaces hide resources; cgroups limit resources.
- Containers share host kernel and start quickly.
- Docker images are layered and use copy-on-write.
- Bridge networking needs port mapping; Host shares host network.
- Pod is Kubernetes' smallest deployable unit.
- ReplicaSet maintains count; Deployment updates ReplicaSets.
- Service provides stable endpoint to changing pod IPs.
- Kubernetes reconciliation compares desired to observed state.
- EKS control plane is managed; EC2 or Fargate worker options differ.
- Lambda bills by invocations and GB-seconds.
- Cold start initializes; warm start reuses environment.
- Firecracker is a small hardware VM for serverless security.
- Lambda max execution duration is 15 minutes.
- API Gateway is synchronous; S3/EventBridge can be asynchronous.
- Streams and SQS use polling.
- Lambda concurrency can overload RDS without a proxy.

## 8. Self-Test Questions

1. **Easy:** What is a container? **Answer:** An isolated, resource-limited host process view.
2. **Easy:** What do namespaces isolate? **Answer:** Process visibility and resources.
3. **Easy:** What do cgroups limit? **Answer:** CPU, memory, I/O, and network consumption.
4. **Easy:** What is a Pod? **Answer:** Kubernetes' smallest deployable unit.
5. **Medium:** Why are containers faster than VMs to start? **Answer:** They do not boot a guest OS kernel.
6. **Medium:** What is copy-on-write in Docker? **Answer:** A container copies and changes a lower image file rather than modifying the original.
7. **Medium:** What is reconciliation? **Answer:** Controllers compare desired and observed state and take corrective action.
8. **Hard:** Why does Fargate use Firecracker microVMs? **Answer:** To add hardware isolation around container workloads.
9. **Hard:** What is Lambda cold start? **Answer:** Initial setup of a new execution environment.
10. **Hard:** How is Lambda billed? **Answer:** Invocation count plus memory × execution duration GB-seconds.
11. **Hard:** How can Lambda overload RDS? **Answer:** Each concurrent execution may open database connections.
12. **Hard:** Why use RDS Proxy? **Answer:** It pools and reuses database connections for bursty applications.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| Hardware virtualization versus OS-level virtualization | Section 1 | ✅ |
| VM/container formal comparison | Section 2 table | ✅ |
| Linux namespaces: PID, NET, MNT, UTS, IPC, USER | Section 2.1 table | ✅ |
| cgroups resource limiting | Section 2.1 | ✅ |
| Container as regular host process | Section 2.1 | ✅ |
| Container shared-kernel security/TCB concern | Section 2.2 | ✅ |
| Docker image read-only layers | Section 3.1 | ✅ |
| Union filesystem and OverlayFS | Section 3.1 | ✅ |
| Layer caching and Dockerfile ordering | Section 3.1 | ✅ |
| Copy-on-write image/container behavior | Section 3.1 | ✅ |
| Docker bridge, host, none, overlay modes | Section 3.2 table | ✅ |
| Kubernetes object hierarchy | Section 4.1 | ✅ |
| Pod shared network/storage and ephemeral nature | Section 4.1 | ✅ |
| ReplicaSet and Deployment | Section 4.1 | ✅ |
| Service stable endpoint | Section 4.1 | ✅ |
| Kubernetes Namespace, ConfigMap, Secret | Section 4.1 | ✅ |
| Desired/observed reconciliation loop | Section 4.2 | ✅ |
| Kubernetes control loop as generalized ASG | Section 4.2 | ✅ |
| EKS EC2 node groups | Section 4.3 | ✅ |
| EKS Fargate and per-pod microVM | Section 4.3 | ✅ |
| Lambda provisioning and execution model | Section 5.1 | ✅ |
| Lambda billing formula and GB-seconds | Section 5.1; Formula Rules | ✅ |
| Lambda versus EC2 economics | Section 5.1 | ✅ |
| Lambda cold and warm starts | Section 5.2 | ✅ |
| Firecracker microVM and millisecond boot | Section 5.2 | ✅ |
| Lambda vs Containers vs EC2 full decision | Section 5.3 table | ✅ |
| 15-minute Lambda limit | Section 5.3 | ✅ |
| Event trigger table | Section 6 | ✅ |
| Lambda concurrency formula | Section 6; Formula Rules | ✅ |
| RDS Proxy connection pooling | Section 6 | ✅ |
| Container density, reconciliation, cost, crossover problems | Section 7 | ✅ |
| Lambda/database concurrency exhaustion problem | Section 7 | ✅ |
| Container and serverless concept summary | Quick Revision Sheet | ✅ |
