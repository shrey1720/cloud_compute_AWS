# Amazon EC2 — Simple Study Notes

## 1. Big Picture

Amazon Elastic Compute Cloud (EC2) is AWS's core **Infrastructure as a Service (IaaS)** product. It lets customers ask AWS for virtual servers called instances. EC2 hides physical machines and presents an API-based way to create, change, stop, and remove computer capacity. It combines the hypervisor, AWS control plane, billing, and cloud infrastructure.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| EC2 | AWS service that provides virtual servers | Renting a computer in a data center |
| IaaS | Customer receives virtual infrastructure and manages its OS and software | Renting an unfurnished server room |
| Instance | One running or launchable EC2 virtual machine | One server in a cloud account |
| Region | A large geographic AWS location | AWS London Region |
| Availability Zone (AZ) | One isolated data-center section within a Region | A Region with several separate buildings |
| Control plane | AWS software that manages requests and placements | The hotel front desk handling reservations |
| Nitro System | AWS hardware and software that virtualizes EC2 | A purpose-built data-center server design |
| Nitro Card | Dedicated card for networking, storage, or instance storage | A specialist clerk instead of an overworked general clerk |
| Nitro Security Chip | Hardware root of trust that protects firmware and hardware | A tamper seal checked continuously |
| AMI | Template used to launch an EC2 instance | An image of a ready laptop setup |
| EBS | Network-attached persistent block storage | A detachable cloud hard disk |
| Instance store | Fast local disk physically attached to the host | A temporary disk built into a rented machine |
| ENI | Virtual network card for an instance | A network port with private IP and security settings |
| Security Group | Stateful firewall attached to an instance or ENI | A doorman allowing approved visitors |
| Network ACL | Stateless subnet-level firewall | A gate guard checking every entering and leaving vehicle |
| Placement group | AWS placement strategy for related instances | Choosing nearby desks or separate rooms |
| On-Demand | Pay without a commitment | Hourly cab hire |
| Reserved Instance | A term commitment for discounted compute | A yearly gym membership |
| Spot Instance | Discounted unused AWS capacity that may be reclaimed | A cheap hotel room that can be taken back |
| ASG | Auto Scaling Group that maintains instance capacity | A restaurant opening or closing registers as customers arrive |
| Launch Template | Saved settings used to launch instances | A repeatable order form for new servers |
| ALB | Layer-7 load balancer for HTTP/HTTPS | A receptionist routing website requests by URL |
| NLB | Layer-4 load balancer for TCP/UDP/TLS | A fast port-level router |
| GWLB | Load balancer that inserts network appliances | A traffic checkpoint with a firewall appliance |
| Instance profile | Wrapper that attaches an IAM role to an instance | A temporary company badge for an employee |
| IMDS | EC2 instance metadata and temporary credential service | A machine-readable help desk at a fixed local address |

## 3. Topic-by-Topic Explanation

## 1. Positioning EC2 in the AWS Stack

**In one line:** EC2 is an IaaS control plane and virtual-server fabric.

**Explanation:** A hypervisor divides physical hardware into virtual machines. EC2 hides that hypervisor and gives customers virtual server instances through APIs. It also adds on-demand billing and elasticity.

```mermaid
flowchart TD
    DC[Physical AWS data center: Regions and Availability Zones]
    DC --> N[Nitro System]
    N --> EC2[EC2: provisioning, lifecycle, API, billing]
    EC2 --> I[AMI plus guest OS plus application]
```

**Analogy / real-life example:** The physical data center is the apartment building. Nitro is the building infrastructure. EC2 is the reservation and control system. An instance is the apartment itself.

**Remember:** EC2 is not just one server; it is the service that creates and manages many instances.

## 2. The AWS Nitro System — EC2's Modern Hypervisor Architecture

**In one line:** Nitro moves I/O and security functions out of general-purpose host CPU work.

**Explanation:** Older Xen-based EC2 hosts ran CPU scheduling, memory work, network I/O, storage I/O, and the management agent in software on the host. This could consume roughly 10–30% of host capacity and made the hypervisor part of the guest attack surface.

Nitro divides these jobs.

### 2.1 Why Nitro exists

**In one line:** Nitro reduces the host CPU tax and shrinks the privileged software surface.

**Explanation:** AWS wants the customer to receive almost all physical server capacity. Dedicated hardware handles I/O faster and can enforce security independently.

**Analogy / real-life example:** Instead of using the manager's office CPU for deliveries and gate checking, the building uses specialist equipment for each task.

**Remember:** Nitro is a concrete example of hardware/software co-design.

### 2.2 Components of the Nitro System

**In one line:** Nitro has cards, a security chip, and a small hypervisor.

| Component | Function |
|---|---|
| Nitro Card for VPC | Handles VPC packet processing, encapsulation, and Security Group rules |
| Nitro Card for EBS | Handles EBS block storage protocol and NVMe translation |
| Nitro Card for Instance Storage | Handles local NVMe instance storage |
| Nitro Security Chip | Acts as a hardware root of trust and validates firmware continuously |
| Nitro Hypervisor | A small KVM-derived hypervisor that mainly performs CPU/memory virtualization |

**Analogy / real-life example:** The card is a specialist machine, the security chip is a sealed identity check, and the hypervisor is a small dispatcher.

**Remember:** Nitro's remaining software core mainly handles CPU and memory. Nitro Cards handle I/O.

### 2.3 Consequence: Nitro Instances vs Xen Instances

| Property | Xen-based legacy instances | Nitro-based instances |
|---|---|---|
| I/O | Software-emulated through Xen/dom0 | Offloaded to Nitro Cards |
| Host overhead | About 10–30% in the source | Near bare-metal, less than 1%, with nearly all capacity sellable |
| Bare metal | Not possible | `.metal` instances give direct hardware access |
| Security boundary | Mainly software | Hardware plus software |

**Analogy / real-life example:** Xen is like software clerks doing every job. Nitro is like a machine department with a small manager.

**Remember:** Nitro takes the spirit of SR-IOV beyond general hardware and puts I/O offload into purpose-built AWS hardware.

## 3. The EC2 Instance Lifecycle

**In one line:** An instance moves through defined states and billing changes in each state.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> stopping
    stopping --> stopped
    stopped --> pending: restart
    running --> shutting-down
    stopped --> shutting-down
    shutting-down --> terminated
    running --> rebooting
    rebooting --> running
```

### 3.1 Instance states

| State | Meaning | Compute billed? | EBS billed? |
|---|---|---|---|
| `pending` | Instance is launching | No | Yes after volume creation |
| `running` | Instance is executing | Yes | Yes |
| `stopping` | Graceful shutdown is happening | No | Yes |
| `stopped` | Compute halted, EBS root remains | No | Yes |
| `shutting-down` | Termination is in progress | No | Depends on DeleteOnTermination |
| `terminated` | Instance is permanently destroyed | No | Any non-deleted extra volumes remain |

**Stop vs Terminate:**

- **Stop:** only EBS-backed instances; CPU/memory state is lost, disk data persists, and no compute charge applies.
- **Terminate:** instance permanently disappears. The root EBS volume is normally deleted, and extra volumes remain only if `DeleteOnTermination=false`.
- Instance-store-backed instances cannot be stopped because their disks and host data are ephemeral.

**Analogy / real-life example:** Stop is pausing a rented apartment visit but keeping the locked storage unit. Terminate ends the rental and clears the unit according to policy.

**Remember:** Stopping saves EBS-backed disk state; terminating permanently destroys the instance resource.

### 3.2 What happens under the hood on `RunInstances`

**In one line:** AWS selects a host, creates storage, adds networking, boots the guest, and returns a running instance.

**Explanation:** 

1. `RunInstances` reaches the EC2 control plane.
2. AWS chooses a host in the selected AZ with capacity for the instance type.
3. The AMI root volume is materialized.
4. For EBS, the AMI snapshot creates a copy-on-write volume that is lazily loaded from snapshot storage.
5. For instance store, the AMI template is streamed to the host's local disk.
6. Nitro Card for VPC creates an ENI and private IP from the subnet.
7. The Nitro Card applies attached Security Group rules.
8. Nitro hypervisor performs a VM entry and the guest boots.
9. User data runs through cloud-init on first boot.
10. The state becomes `pending` then `running`.

**Analogy / real-life example:** The service reserves a room, lays out the selected furniture image, assigns a network port, unlocks it, and starts the guest software.

**Remember:** The customer sees an instance; AWS performs host selection, AMI materialization, networking, and booting.

## 4. AMIs (Amazon Machine Images)

**In one line:** An AMI is a launch template containing the OS and volume setup.

| Component | Detail |
|---|---|
| Root volume template | Snapshot or instance-store image containing OS and software |
| Launch permissions | Private, public, or shared with selected AWS account IDs |
| Block device mapping | Device names and volume settings, including DeleteOnTermination |
| Virtualization type | `hvm` is the current hardware-virtualized type |
| Architecture | x86_64, legacy i386, or arm64 for Graviton |

**AMI sources:**

- AWS-provided Linux and Windows images.
- AWS Marketplace images with extra software license charges.
- Community images.
- Custom images made with `CreateImage` from a running or stopped instance.

**Analogy / real-life example:** An AMI is a prepared disk image, like a clean laptop backup used to create identical laptops.

**Remember:** Custom AMIs let Auto Scaling launch consistent “golden image” instances.

## 5. Instance Type Nomenclature and Families

**In one line:** An instance type name encodes family, generation, processor or feature flags, and size.

**Example:** `m6i.2xlarge`

- `m` = general purpose
- `6` = generation
- `i` = Intel
- `2xlarge` = size

**Example:** `c6gn.4xlarge`

- `c` = compute optimized
- `6` = generation
- `g` = Graviton ARM
- `n` = network optimized
- `4xlarge` = size

| Flag | Meaning |
|---|---|
| `a` | AMD |
| `g` | Graviton ARM |
| `i` | Intel |
| `n` | Network optimized |
| `d` | NVMe instance store |
| `e` | Extra storage or memory |
| `z` | High frequency |
| `metal` | Bare metal |

### 5.1 Instance Family Taxonomy

| Family | Optimized for | Approximate vCPU:memory | Typical use |
|---|---|---|---|
| General Purpose: T/M | Balanced resources | 1:4 | Web, medium databases, development |
| Burstable General Purpose: T | Baseline CPU plus credits | 1:4 | Variable microservices and low traffic |
| Compute: C | More CPU than memory | 1:2 | Batch, scientific modeling, gaming, HPC fronts |
| Memory: R/X/u-* | More memory per CPU | 1:8 to 1:16+ | Redis, SAP HANA, large caches |
| Storage: I/D/H | High I/O or local storage | Variable | NoSQL, warehousing, distributed files |
| Accelerated: P/G/Trn/Inf/F | GPU or custom silicon | Variable | ML training/inference, graphics, FPGA |
| HPC: Hpc | Fast clustered networking | High vCPU count | MPI simulations and CFD |

**Analogy / real-life example:** General purpose is a balanced work SUV. Compute optimized is a sports engine. Memory optimized is a moving truck. Storage optimized is a warehouse cart.

**Remember:** Choose from workload balance, not just the largest size.

### 5.2 Size Scaling

**In one line:** Sizes grow roughly by a factor of two as they increase.

**Formula:**
$$\text{vCPU}(size_{n+1}) \approx 2 \times \text{vCPU}(size_n)$$
$$\text{Memory}(size_{n+1}) \approx 2 \times \text{Memory}(size_n)$$

The sequence is nano, micro, small, medium, large, xlarge, 2xlarge, 4xlarge, 8xlarge, 12xlarge, 16xlarge, 24xlarge, metal.

**Analogy / real-life example:** Going from `large` to `2xlarge` is like doubling two resource shelves together, while keeping their ratio.

**Remember:** For one family, resource ratio stays mostly constant while size doubles.

## 6. Burstable Performance Instances (T-family)

**In one line:** T-family instances use CPU credits to allow temporary bursts above a baseline.

### 6.1 The model

The T family has a baseline CPU fraction. For example, `t3.medium` has two vCPUs and a 20% baseline per vCPU. A CPU credit is one full vCPU running at 100% for one minute.

When utilization is below baseline, credits accumulate. When utilization is above baseline, credits are spent.

```mermaid
flowchart LR
    I[Low CPU use] --> E[Earn credits]
    E --> B[Credit balance]
    B --> H[High CPU use]
    H --> S[Spend credits]
    S -->|Credits exhausted| T[Throttle to baseline or Unlimited charge]
```

### 6.2 Governing formulas

Let:

- `B` = baseline fraction
- `n` = number of vCPUs
- `t` = elapsed time in minutes
- `Cmax` = maximum credit balance
- `U` = actual CPU utilization fraction
- `Ct` = credit balance at minute t

**Credits earned per minute:**
$$\text{Credits earned per minute}=B\times n$$

**Credit evolution:**
$$C_{t+1}=\min(C_{max},C_t+(B\times n)-(U_t\times n))$$

- `U < B`: earns net credits.
- `U > B`: spends credits.
- `U = B`: balance stays unchanged.

**Time until exhaustion:**
$$t_{exhaust}=\frac{C_t}{(U-B)\times n}$$

**Standard mode:** throttles to baseline once credits are exhausted.  
**Unlimited mode:** continues bursting, but extra credits beyond the rolling 24-hour earned amount may cost more.

**Analogy / real-life example:** Credits are a stored phone battery. Idle time charges it. Heavy use spends it. When empty, the phone stays at a low power limit unless paid-for unlimited charging is enabled.

**Remember:** Baseline is the normal CPU limit; credits are temporary extra CPU energy.

### 6.3 Worked Example

**Question:** `t3.medium` has 2 vCPUs and a 20% baseline. It starts with 144 credits and runs at 100% on both vCPUs. When do credits run out?

1. Calculate net burn: `(1.0 - 0.20) × 2 = 0.8 × 2 = 1.6` credits/minute.
2. Divide starting credits: `144 / 1.6 = 90` minutes.
3. **Final answer:** Credits run out after 90 minutes.
4. In Standard mode, CPU is then limited to `20% × 2 = 40%` aggregate baseline.

**Similar practice question:** A T instance has 144 credits, 2 vCPUs, B = 0.20, and U = 0.60. **Answer:** Net burn = `(0.60 - 0.20) × 2 = 0.80`; exhaustion = `144 / 0.80 = 180` minutes.

## 7. EC2 Storage Architecture

**In one line:** Instance store is fast, local, and ephemeral; EBS is persistent, network-attached, and resizable.

### 7.1 Instance Store vs EBS

| Property | Instance Store | EBS |
|---|---|---|
| Location | Physical NVMe disk attached to host | Network storage separated from host |
| Persistence | Lost on stop, terminate, or hardware failure | Survives instance stop/start |
| Performance | Extremely fast and low latency | Fast but network-bound |
| Snapshot | No native snapshot | Incremental point-in-time snapshots |
| Resizing | Fixed at launch | Elastic `ModifyVolume` |
| Use | Cache, scratch, replicated data | Boot, database, durable data |

**Analogy / real-life example:** Instance store is a whiteboard fixed inside a room. EBS is a protected external hard disk that can reconnect to a different room.

**Remember:** Data that must survive instance stop or replace needs EBS or another persistent service.

### 7.2 EBS Volume Types

| Type | Media | Use | Max IOPS | Max throughput | IOPS/GiB or notes |
|---|---|---|---:|---:|---|
| gp3 | SSD | General/default boot | 16,000 | 1,000 MiB/s | 3,000 IOPS and 125 MiB/s included; provisions IOPS separately |
| gp2 | SSD | Legacy general | 16,000 | 250 MiB/s | 3 IOPS/GiB, burst to 3,000 |
| io2 Block Express | SSD | Mission-critical database | 256,000 | 4,000 MiB/s | Up to 500 IOPS/GiB, 99.999% durability |
| io1/io2 | SSD | High-IOPS database | io1 64,000; io2 64,000 | 1,000 MiB/s | Provisioned IOPS billed separately |
| st1 | HDD | Big data and logs | Throughput based | 500 MiB/s | Not bootable |
| sc1 | HDD | Infrequent cold data | Throughput based | 250 MiB/s | Not bootable, lowest cost |

**gp2 formula:**
$$\text{Baseline IOPS}=3\times\text{Volume Size (GiB)}$$

Minimum = 100; maximum = 16,000. A 100 GiB gp2 volume has `3 × 100 = 300` baseline IOPS and can burst to 3,000.

**Worked example:** How large must gp2 be for 1,200 baseline IOPS?

1. Use `Baseline = 3 × GiB`.
2. `GiB = 1,200 / 3 = 400`.
3. **Final answer:** At least 400 GiB for 1,200 baseline IOPS.

**Similar practice question:** What is gp2 baseline IOPS for 750 GiB? **Answer:** `3 × 750 = 2,250`.

### 7.3 EBS Multi-Attach and Snapshots

**In one line:** io1/io2 can be attached to several instances, and snapshots record incremental block changes.

- Multi-Attach supports up to 16 Nitro instances in one AZ.
- The guest must use a cluster-aware file system because EBS does not provide its own shared-write lock.
- Snapshots are incremental block snapshots stored in S3-backed infrastructure.
- The first snapshot is the initial full copy; later snapshots save changed blocks.
- AWS presents each snapshot as a complete restore point.

**Analogy / real-life example:** A shared volume is a shared office printer. It is physically usable by several clients only if they coordinate writes.

**Remember:** Multi-Attach is not automatically safe for a normal filesystem.

## 8. Networking: ENI, Security Groups, and the Nitro Data Path

### 8.1 Elastic Network Interface

**In one line:** An ENI is a virtual network card for an instance.

Each ENI has:

- One primary private IPv4 address.
- Optional secondary private IP addresses.
- One MAC address.
- One subnet and therefore one AZ.
- One or more Security Groups.
- Optional public IPv4 or Elastic IP.

Enhanced Networking uses the Nitro ENA driver. Nitro Card for VPC can expose the network nearly directly to the guest with SR-IOV-like behavior, reaching up to 100 Gbps or 200 Gbps for selected instances.

**Analogy / real-life example:** An ENI is a network socket. A server can have several sockets for separate management and data networks.

**Remember:** An ENI belongs to one subnet/AZ and may carry several IP addresses.

### 8.2 Security Groups vs NACLs

| Property | Security Group | NACL |
|---|---|---|
| Level | Instance/ENI | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and explicit deny |
| Evaluation | Any matching allow rule permits traffic | Numeric order; first match wins |
| Default behavior | Default SG allows outbound and denies inbound | Default NACL allows traffic |
| Enforcement | Nitro Card hardware | VPC subnet/router boundary |

**Analogy / real-life example:** A Security Group is a doorman watching a person's room. It remembers an approved return trip. A NACL is a compound gate that checks every entrance and exit separately.

**Remember:** Because Security Groups are stateful, a permitted outbound request needs no separate inbound allow for its return traffic.

```mermaid
flowchart LR
    I[Inbound packet] --> EN[ENI]
    EN --> SG[Security Group in Nitro Card]
    SG -->|Allowed| O[Guest OS]
    SG -->|Denied| X[Drop]
```

## 9. Placement Groups

**In one line:** Placement groups choose whether related instances are close or separated.

| Strategy | Behavior | Benefit | Risk or limit |
|---|---|---|---|
| Cluster | All in one AZ and low-latency network spine | Highest throughput and lowest latency | Shared hardware fault can affect all |
| Spread | Each on distinct hardware/rack/power/network | Maximum fault isolation | 7 running instances per AZ per spread group |
| Partition | Up to 7 partitions per AZ, each on separate racks | Scale plus partition isolation | Instances in one partition may share hardware |

**Analogy / real-life example:** Cluster is a close team at one table. Spread is separate tables across rooms. Partition is several team sections in separate zones.

**Remember:** Cluster optimizes latency; Spread and Partition optimize fault isolation.

## 10. Pricing Models

**In one line:** EC2 prices trade flexibility, commitment, and interruption risk.

| Model | Commitment | Discount | Best use |
|---|---|---|---|
| On-Demand | None | Baseline | Unpredictable, short, spiky |
| Reserved Standard | 1 or 3 years | Up to about 72% | Predictable steady use |
| Reserved Convertible | 1 or 3 years | Up to about 54% | Predictable use with possible family change |
| Savings Plans | 1 or 3 years, hourly spend | Up to about 66% | Flexible compute spending |
| Spot | None, interruptible | Up to about 90% | Fault-tolerant batch or checkpointable jobs |

### 10.1 Spot Mechanics

**In one line:** AWS sells unused capacity as Spot and may reclaim it with two minutes of warning.

AWS no longer uses a live bidding auction for Spot. It sets Spot price from long-term supply and demand trends.

If AWS needs the capacity:

1. AWS sends a two-minute interruption notice and EventBridge event.
2. The application checkpoints or drains connections.
3. The instance is stopped, hibernated, or terminated according to configuration.

**Savings formula:**
$$\text{Savings \%}=\left(1-\frac{\text{Spot Price}}{\text{On-Demand Price}}\right)\times100$$

**Worked example:** Spot = `$0.20/hour`; On-Demand = `$1.00/hour`.

1. Divide: `0.20 / 1.00 = 0.20`.
2. Subtract: `1 - 0.20 = 0.80`.
3. Multiply: `0.80 × 100 = 80%`.
4. **Final answer:** Spot saves 80%.

**Similar practice question:** Spot = 0.30 and On-Demand = 1.20. **Answer:** `(1 - 0.30/1.20) × 100 = 75%`.

**Remember:** Spot is cheap but interruption can add checkpoint and retry work.

## 11. Auto Scaling Groups

**In one line:** An ASG keeps instance count in a min/max range and replaces unhealthy instances.

It launches through a Launch Template containing AMI, instance type, Security Groups, and other settings.

### 11.1 Scaling Policies

| Policy | Mechanism |
|---|---|
| Target Tracking | Keeps a metric near a target; desired capacity is proportional to current metric divided by target times current capacity |
| Step Scaling | Adds more instances as a metric moves farther beyond its threshold |
| Simple Scaling | Adds or removes one adjustment after an alarm and waits for cooldown |
| Scheduled Scaling | Changes capacity at known calendar times |
| Predictive Scaling | Uses history and ML-like forecasting to prepare capacity early |

**Target-tracking formula:**
$$\text{Desired capacity}\propto \frac{\text{Current metric}}{\text{Target metric}}\times\text{Current capacity}$$

AWS performs the actual calculation and rounds up.

**Worked example:** Current capacity = 10; current CPU = 80%; target = 40%.

1. Ratio = `80 / 40 = 2`.
2. Desired = `10 × 2 = 20`.
3. **Final answer:** The ASG targets 20 instances in this simplified example.

**Similar practice question:** 8 instances at 60%, target 30%. **Answer:** `8 × (60/30) = 16`.

### 11.2 Health Checks and Replacement

**In one line:** ASG detects unhealthy instances and creates replacements.

It can check EC2 status and optionally load-balancer health. The process gives ASG self-healing: termination plus launch of a replacement.

**Analogy / real-life example:** A team manager notices an absent cashier and calls a replacement.

**Remember:** Scaling responds to load; health replacement responds to failure.

## 12. Elastic Load Balancing

| Balancer | OSI layer | Use |
|---|---|---|
| ALB | 7: HTTP/HTTPS | Path/host routing and microservices |
| NLB | 4: TCP/UDP/TLS | Ultra-high throughput and static IP |
| GWLB | 3 with GENEVE | Firewall, IDS/IPS, and third-party appliance insertion |
| CLB | 4/7 legacy | Deprecated old workloads |

**Analogy / real-life example:** ALB reads a website request's address label. NLB quickly sorts network ports. GWLB sends traffic through security equipment.

**Remember:** Choose by protocol and routing needs, not merely popularity.

## 13. Identity and Access — Instance Profiles

**In one line:** Instances receive temporary IAM credentials through a role, never through embedded long-term keys.

**Explanation:**

1. Create an IAM role with the needed API permissions.
2. Wrap it in an instance profile.
3. Attach the instance profile at launch.
4. The instance obtains temporary credentials through IMDS.

IMDSv2 requires a PUT request for a session token and requires that token on later metadata GET requests. It reduces SSRF credential theft because many SSRF attacks can make only GET requests.

**Analogy / real-life example:** An employee receives a badge that expires and renews itself instead of a permanent password carved into a desk.

**Remember:** Use least-privilege IAM roles and IMDSv2.

## 14. Monitoring with CloudWatch

| Tier | Granularity | Cost |
|---|---|---|
| Basic | 5 minutes | Free/default |
| Detailed | 1 minute | Paid/enabled |

Default hypervisor/Nitro-collected metrics include CPU utilization, network input/output, instance-store disk operations, and system/instance status checks.

Memory use and guest disk space are not visible to the hypervisor. Install the CloudWatch Agent in the guest to publish those custom metrics.

**Analogy / real-life example:** The hypervisor sees outside building signals but cannot read a room's private temperature unless the guest reports it.

**Remember:** Detailed EC2 host metrics do not automatically include guest memory or disk usage.

## 15. Suggested Numerical / Formula-Based Problem Bank

The original gives the following assignment themes:

1. CPU credits over a three-hour utilization schedule.
2. Minimum gp2 size for target IOPS and gp2 versus gp3 cost.
3. Spot savings with interruptions and checkpoint loss.
4. ASG target-tracking next desired count.
5. Reserved Instance breakeven by utilization or hours.

**Practice:** If On-Demand costs `$1.00/hour`, Reserved costs `$300 upfront + $0.20/hour`, and the term is 1,000 hours:

1. On-Demand cost = `1.00 × 1,000 = $1,000`.
2. Reserved cost = `300 + (0.20 × 1,000) = $500`.
3. **Final answer:** Reserved is cheaper by `$500` in this example.

**Similar practice question:** On-Demand `$0.50/hour`, Reserved `$100 upfront + $0.25/hour` for 500 hours. **Answer:** On-Demand `$250`; Reserved `$225`; Reserved is cheaper by `$25`.

## 4. Formulas, Rules & Theorems

### EC2 Size Scaling Rule

**Formula:**
$$\text{vCPU}(size_{n+1})\approx2\times\text{vCPU}(size_n)$$
$$\text{Memory}(size_{n+1})\approx2\times\text{Memory}(size_n)$$

**Use:** Estimate resource increase from one size to the next within a family.  
**Example:** A size has 8 vCPU and 32 GiB. The next size should have about 16 vCPU and 64 GiB.

### T-Family Credit Earn Formula

**Formula:**
$$\text{Credits earned per minute}=B\times n$$

`B` is baseline fraction and `n` is vCPU count.  
**Example:** B = 0.20 and n = 2 gives `0.20 × 2 = 0.40` credits/minute.

### T-Family Credit Balance

**Formula:**
$$C_{t+1}=\min(C_{max},C_t+(B\times n)-(U_t\times n))$$

**Use:** Update the credit bank every minute.  
**Example:** A balance of 100, B = 0.20, n = 2, U = 0.50:

1. Earn: `0.40`.
2. Spend: `0.50 × 2 = 1.00`.
3. Net: `100 + 0.40 - 1.00 = 99.40`.

### CPU Credit Exhaustion

**Formula:**
$$t_{exhaust}=\frac{C_t}{(U-B)\times n}$$

**Use:** Find when sustained burst exhausts credits.  
**Example:** C = 144, U = 1.0, B = 0.20, n = 2 gives `144 / 1.6 = 90` minutes.

### gp2 Baseline IOPS

**Formula:**
$$\text{Baseline IOPS}=3\times\text{Volume Size (GiB)},\quad100\leq IOPS\leq16{,}000$$

**Use:** Calculate gp2 baseline or minimum size.  
**Example:** 600 GiB gives `3 × 600 = 1,800` baseline IOPS.

### Spot Savings

**Formula:**
$$\text{Savings \%}=\left(1-\frac{\text{Spot Price}}{\text{On-Demand Price}}\right)\times100$$

**Use:** Compare a Spot price with a normal price.  
**Example:** Spot `$0.25`, On-Demand `$1.00` gives 75% savings.

### Target-Tracking ASG Capacity

**Formula:**
$$\text{Desired}\propto\frac{\text{Current metric}}{\text{Target}}\times\text{Current capacity}$$

**Use:** Estimate the next ASG capacity. AWS rounds up.  
**Example:** 5 instances, current CPU 50%, target 25% gives `5 × 50/25 = 10`.

## 5. Diagrams & Figures

The original file contains text stacks and state tables rather than images. The diagrams below recreate its visual concepts.

### Figure 1: EC2 Stack

```mermaid
flowchart TD
    D[Physical data center] --> N[Nitro System]
    N --> E[EC2 IaaS control plane]
    E --> A[AMI, guest OS, application]
```

**Read it from bottom to top:** AWS physical hardware is virtualized with Nitro, controlled through EC2, and presented as instances running customer software.

### Figure 2: Nitro Components

```mermaid
flowchart LR
    H[Host CPU] --> HV[Nitro Hypervisor]
    HV -->|CPU and memory| V[Guest VM]
    C[Nitro VPC/EBS/storage Cards] --> V
    S[Nitro Security Chip] --> H
```

**Read it:** The hypervisor only handles CPU/memory. Cards handle I/O. The security chip validates the trusted hardware state.

### Figure 3: Instance Lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> stopping
    stopping --> stopped
    stopped --> pending
    running --> shutting-down
    stopped --> shutting-down
    shutting-down --> terminated
```

**Read it:** Follow only valid arrows. Stop and restart keep the instance identity. Termination ends it.

### Figure 4: Storage Choice

```mermaid
flowchart TD
    Q{Does data need to survive stop or host failure?}
    Q -->|Yes| E[EBS or another persistent service]
    Q -->|No| I[Instance store]
    E --> A[Choose gp3, gp2, io, st1, or sc1]
    I --> C[Use cache, scratch, or replicated data]
```

**Read it:** Start with persistence. If persistent data is needed, use EBS or another durable service. Then choose an EBS type.

### Figure 5: Security Group and NACL

```mermaid
flowchart LR
    P[Packet] --> NACL[Subnet NACL]
    NACL --> SG[ENI Security Group]
    SG -->|Allow| VM[EC2 Instance]
    SG -->|Deny| DROP[Drop Packet]
```

**Read it:** Inbound traffic passes the subnet NACL and then the instance/ENI Security Group.

## 6. Solved Examples & Sums

### Solved Example 1: CPU credits

**Question:** `t3.medium`: 2 vCPUs, baseline 20%, starting 144 credits, and 100% load. Find exhaustion time.

1. Net burn = `(1 - 0.20) × 2 = 1.6` credits/minute.
2. Time = `144 / 1.6 = 90` minutes.
3. **Final answer:** 90 minutes.

**Similar practice:** 100 credits, U = 80%, B = 20%, n = 2. Net burn = `(0.8 - 0.2) × 2 = 1.2`; time = `100 / 1.2 = 83.33` minutes.

### Solved Example 2: gp2 IOPS

**Question:** What is minimum gp2 size for 900 baseline IOPS?

1. Formula: `Baseline = 3 × GiB`.
2. `GiB = 900 / 3 = 300`.
3. **Final answer:** 300 GiB.

**Similar practice:** Find size for 1,500 baseline IOPS. **Answer:** `1,500 / 3 = 500 GiB`.

### Solved Example 3: Spot savings

**Question:** On-Demand is `$1.20/hour`, Spot is `$0.30/hour`. Find savings.

1. Spot ratio = `0.30 / 1.20 = 0.25`.
2. Savings fraction = `1 - 0.25 = 0.75`.
3. Savings percent = `0.75 × 100 = 75%`.
4. **Final answer:** 75%.

**Similar practice:** Spot `$0.40`, On-Demand `$2.00`. **Answer:** 80% savings.

### Solved Example 4: Target tracking

**Question:** 12 instances run at 75% CPU; target is 25%. Estimate next desired capacity.

1. Ratio = `75 / 25 = 3`.
2. Capacity = `12 × 3 = 36`.
3. **Final answer:** The example ASG target is 36 instances. AWS rounds up in real calculations.

**Similar practice:** 6 instances at 40%, target 20%. **Answer:** `6 × 40/20 = 12`.

## 7. Quick Revision Sheet

- EC2 = IaaS virtual-server service.
- Nitro moves I/O to cards and keeps a minimal hypervisor core.
- Lifecycle: pending → running; stopping → stopped; shutting-down → terminated.
- Stop preserves EBS; Terminate destroys the instance.
- AMI is an OS and launch template; custom AMIs support golden images.
- Instance type syntax: family, generation, flags, size.
- T-family CPU credits use baseline + burst.
- CPU credit balance `C(t+1) = min(Cmax, Ct + Bn - Un)`.
- gp2 baseline IOPS = `3 × GiB`, minimum 100, maximum 16,000.
- gp3 separates IOPS and throughput pricing from volume size.
- Instance store is ephemeral; EBS persists and snapshots.
- Security Group is stateful and instance/ENI-level; NACL is stateless and subnet-level.
- Cluster placement minimizes latency; Spread maximizes isolation.
- Spot interruption gives about two minutes.
- Spot savings = `(1 - Spot/On-Demand) × 100`.
- ASG maintains desired capacity and replaces unhealthy instances.
- ALB routes HTTP/HTTPS; NLB routes fast TCP/UDP/TLS; GWLB inserts appliances.
- Use IAM roles and IMDSv2, not embedded keys.
- Basic CloudWatch is 5-minute; detailed is 1-minute.

## 8. Self-Test Questions

1. **Easy:** What does EC2 stand for? **Answer:** Elastic Compute Cloud.
2. **Easy:** What is an instance? **Answer:** One EC2 virtual server.
3. **Easy:** Which storage survives an instance stop: instance store or EBS? **Answer:** EBS.
4. **Easy:** What is an AMI? **Answer:** A template for launching an instance.
5. **Medium:** What is the purpose of Nitro Cards? **Answer:** They offload networking and storage I/O outside the host CPU.
6. **Medium:** How does Stop differ from Terminate? **Answer:** Stop pauses an EBS-backed instance and preserves data; Terminate permanently destroys it.
7. **Medium:** How do Security Groups and NACLs differ? **Answer:** Security Groups are stateful at ENI level; NACLs are stateless at subnet level.
8. **Medium:** What does `m6i.2xlarge` mean? **Answer:** General-purpose M family, generation 6, Intel, 2xlarge size.
9. **Hard:** What happens after T-family CPU credits are exhausted in Standard mode? **Answer:** CPU is throttled to the baseline.
10. **Hard:** What is an instance profile? **Answer:** A wrapper that attaches an IAM role to an EC2 instance.
11. **Hard:** Why is IMDSv2 safer than IMDSv1? **Answer:** It requires a PUT-generated session token for metadata GET requests.
12. **Hard:** When should you use Spot Instances? **Answer:** For fault-tolerant, checkpointable work that can survive interruption.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| EC2 positioning in AWS stack and IaaS | Section 1 | ✅ |
| EC2 as control plane plus hypervisor fabric | Section 1; Figure 1 | ✅ |
| Nitro System purpose and hypervisor tax | Section 2.1 | ✅ |
| Nitro Cards for VPC, EBS, Instance Store | Section 2.2 | ✅ |
| Nitro Security Chip | Section 2.2 | ✅ |
| Nitro Hypervisor CPU/memory-only role | Section 2.2 | ✅ |
| Xen vs Nitro comparison | Section 2.3 | ✅ |
| Bare-metal `.metal` instances | Section 2.3; Key Terms | ✅ |
| Instance finite-state lifecycle | Section 3.1; Figure 3 | ✅ |
| Instance billing across states | Section 3.1 table | ✅ |
| Stop vs Terminate and instance-store constraint | Section 3.1 | ✅ |
| RunInstances launch steps | Section 3.2 | ✅ |
| Lazy hydration EBS AMI snapshot | Section 3.2 | ✅ |
| AMI components | Section 4 table | ✅ |
| AMI sources and custom AMI workflow | Section 4 | ✅ |
| Instance type grammar and examples | Section 5 | ✅ |
| Processor and capability flags | Section 5 table | ✅ |
| Instance family taxonomy | Section 5.1 | ✅ |
| Size scaling formulas | Section 5.2 | ✅ |
| T-family CPU credit model | Section 6.1 | ✅ |
| CPU credit earn formula | Section 6.2 | ✅ |
| Credit balance recurrence | Section 6.2 | ✅ |
| Exhaustion formula and Standard/Unlimited modes | Section 6.2 | ✅ |
| T3.medium worked example | Section 6.3 | ✅ |
| Instance Store vs EBS table | Section 7.1 | ✅ |
| EBS volume types | Section 7.2 | ✅ |
| gp2 baseline IOPS formula | Section 7.2; Formula Rules | ✅ |
| gp2 100 GiB example | Section 7.2 | ✅ |
| EBS Multi-Attach | Section 7.3 | ✅ |
| EBS snapshots | Section 7.3 | ✅ |
| ENI properties and enhanced networking | Section 8.1 | ✅ |
| ENA and 100/200 Gbps enhancement | Section 8.1 | ✅ |
| Security Group vs NACL table | Section 8.2 | ✅ |
| Cluster placement group | Section 9 | ✅ |
| Spread placement group | Section 9 | ✅ |
| Partition placement group | Section 9 | ✅ |
| On-Demand, Reserved, Savings, Spot models | Section 10 | ✅ |
| Spot interruption mechanics and two-minute warning | Section 10.1 | ✅ |
| Spot savings formula | Section 10.1; Formula Rules | ✅ |
| ASG desired capacity range | Section 11 | ✅ |
| Target tracking, Step, Simple, Scheduled, Predictive policies | Section 11.1 | ✅ |
| ASG health checks and self-healing | Section 11.2 | ✅ |
| ALB, NLB, GWLB, CLB | Section 12 | ✅ |
| IAM role and instance profile | Section 13 | ✅ |
| IMDS temporary credentials and IMDSv2 | Section 13 | ✅ |
| CloudWatch basic/detailed monitoring | Section 14 | ✅ |
| Default and custom guest metrics | Section 14 | ✅ |
| Numerical problem bank | Section 15 | ✅ |
| EC2 concept summary table | Quick Revision Sheet | ✅ |
