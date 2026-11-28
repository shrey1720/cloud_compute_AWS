# Cloud Networking and VPC — Simple Study Notes

## 1. Big Picture

Cloud networking creates private, software-controlled networks around cloud servers. In AWS, a Virtual Private Cloud (VPC) decides which instances can reach each other, the internet, on-premises systems, other VPCs, and AWS services. This file explains VPC addressing, route tables, internet access, firewalls, connectivity, DNS, caching, endpoints, and networking cost.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| VPC | A private virtual network in a cloud Region | One company's fenced office network |
| Network virtualization | Creating isolated virtual networks on shared physical networks | Several separate apartment networks in one building |
| SDN | Software that controls network forwarding and policy | A program controlling all doors and paths |
| CIDR | A compact notation that describes a block of IP addresses | A list of addresses written as `10.0.0.0/16` |
| Prefix length | Number of bits defining a CIDR network | `/24` leaves 8 bits for host addresses |
| Subnet | A smaller address section inside a VPC | One floor in a building |
| Route table | Rules that choose where packets should go | A city's signpost map |
| Longest-prefix-match | Choose the route whose network prefix is most specific | A street sign for a specific block beats a sign for the whole city |
| Public subnet | A subnet whose route table sends `0.0.0.0/0` to an Internet Gateway | A floor whose hall leads to the public entrance |
| Private subnet | A subnet without a direct inbound internet route | An internal office floor |
| Internet Gateway (IGW) | VPC component for bidirectional internet communication | A guarded public entrance |
| NAT Gateway | Outbound-only internet access for private instances | A delivery desk that sends outgoing mail but blocks unsolicited visitors |
| Security Group | Stateful firewall at instance or ENI level | A doorman for one room |
| Network ACL (NACL) | Stateless ordered firewall at subnet level | A gate for the whole floor |
| Stateful | Automatically understands return traffic belongs to an allowed connection | A doorman remembers an outgoing visitor and lets the reply enter |
| Stateless | Checks each packet alone with no remembered connection | A gate checks every entry and exit separately |
| VPC Peering | Direct private connection between exactly two VPCs | A private road between two buildings |
| Transit Gateway | Central hub for many VPC and on-premises connections | A railway interchange |
| Transit | Traffic passed from one attached network through a hub to another | A train changing lines at a station |
| VPN | Encrypted tunnel over the internet | A secure pipe through public roads |
| Direct Connect | Dedicated private fiber to AWS | Your own reserved highway to AWS |
| Route 53 | AWS DNS and domain routing service | A phonebook that also chooses a regional office |
| CloudFront | AWS global edge caching CDN | A nearby copy of a library book |
| Edge location | A CloudFront server near many users | A local library branch |
| VPC Endpoint | Private route to an AWS service | A service entrance that bypasses the public road |
| Gateway Endpoint | Route-table endpoint for S3 or DynamoDB | A direct internal service lane |
| Interface Endpoint | ENI-based PrivateLink endpoint for many AWS services | A private counter installed inside the subnet |

## 3. Topic-by-Topic Explanation

## 1. Positioning: Why Networking Sits Between Compute and Everything Else

**In one line:** A VPC controls where EC2 instances can send traffic and who can reach them.

**Explanation:** EC2 instances use ENIs and Security Groups. A VPC is the larger software-defined network that contains those ENIs. It provides IP addressing, subnets, routes, filtering, and connections to the internet or other networks.

```mermaid
flowchart LR
    P[Physical network fabric] --> S[Software-defined network]
    S --> V[VPCs]
    V --> N[Subnets and route tables]
    N --> E[ENIs and instances]
```

**Analogy / real-life example:** A hypervisor divides a physical CPU among VMs. A VPC divides a physical network among isolated virtual networks.

**Remember:** A VPC sits around EC2 networking and decides reachability.

## 2. VPC Fundamentals

### 2.1 CIDR Blocks and Address Planning

**In one line:** A VPC CIDR reserves an address range, and subnets divide that range.

**Explanation:** AWS supports VPC IPv4 CIDR sizes from `/16` to `/28`. `/16` provides 65,536 addresses. `/28` provides 16. Subnets are portions of that range and must stay in exactly one Availability Zone.

**AWS usable-address formula:**
$$\text{Usable Host Addresses}=2^{(32-\text{prefix length})}-5$$

AWS reserves five addresses in every subnet:

| Address | Purpose |
|---|---|
| Network address, subnet base | Identifies the network |
| `.1` | VPC router or default gateway |
| `.2` | AWS DNS resolver |
| `.3` | Reserved for future AWS use |
| Last address, `.255` in a /24 | Reserved broadcast address |

**Worked example:** `/24` has `256` total addresses.

1. `32 - 24 = 8`.
2. `2^8 = 256`.
3. Subtract AWS's five reserved addresses: `256 - 5 = 251`.
4. **Final answer:** 251 usable addresses.

**Analogy / real-life example:** The block is a street. Five address spaces are reserved for the street sign, gate, postal desk, future use, and final marker.

**Remember:** AWS subnets reserve five addresses, not only the network and broadcast addresses.

### 2.2 Public vs Private Subnets

**In one line:** A subnet becomes public or private through its route table.

**Public subnet condition:**
$$\text{Public}\iff\text{Route table has }0.0.0.0/0\rightarrow igw$$

**Explanation:** Public is not a permanent creation checkbox. If the route table includes a default route to an Internet Gateway, instances with public IP addresses can communicate bidirectionally. If that route is removed, the subnet is effectively private. Adding an Internet Gateway to a VPC alone does not make a subnet public.

**Analogy / real-life example:** The public entrance sign is the route to the Internet Gateway. Remove the sign and the outside road does not lead into that floor.

**Remember:** Public means route-to-IGW; private means no direct public route.

## 3. Route Tables — The VPC Forwarding Plane

**In one line:** Route tables choose packet paths using destination CIDRs and longest-prefix-match.

| Destination | Target | Meaning |
|---|---|---|
| VPC CIDR | `local` | Routing inside the VPC |
| `0.0.0.0/0` | IGW | Default internet route |
| `0.0.0.0/0` | NAT Gateway | Outbound-only internet route |
| Peer VPC CIDR | Peering connection | Private route to another VPC |
| On-premises CIDR | Transit Gateway or VGW | Route to hybrid network |

**Longest-prefix-match:** A `/24` route is more specific than `0.0.0.0/0`. A packet to `10.0.5.17` matches `10.0.5.0/24` instead of the internet route.

**Worked example:** Route table contains:

- `0.0.0.0/0 -> igw`
- `10.0.5.0/24 -> pcx`

Destination `10.0.5.17`:

1. It matches both routes.
2. `/24` is longer and more specific than `/0`.
3. **Final answer:** Send it over VPC peering, not to the Internet Gateway.

**Analogy / real-life example:** More specific street signs should be followed before a general city-exit sign.

**Remember:** Every subnet has one associated route table, and longest-prefix-match decides routing.

## 4. Internet Gateway vs NAT Gateway

**In one line:** IGW enables direct public communication; NAT Gateway enables private instances to send outbound traffic only.

| Property | IGW | NAT Gateway |
|---|---|---|
| Direction | Bidirectional | Outbound-only |
| Public IP | Instance needs public IPv4 or Elastic IP | NAT Gateway holds public IP |
| Placement | Attached to VPC | Inside a public subnet |
| Typical use | Public web and bastion | Private application/database updates |
| Availability | AWS-managed regional/highly available | AZ-scoped; deploy one per AZ |
| Cost | No hourly charge; transfer charges apply | Hourly plus per-GB processing |
| Alternative | None | Legacy NAT Instance |

**Worked path:** A private instance wants to download a package:

1. Private instance sends packet to the NAT Gateway.
2. Private route table sends `0.0.0.0/0` to NAT.
3. NAT is in a public subnet.
4. NAT subnet route sends `0.0.0.0/0` to IGW.
5. NAT replaces the private source IP with its public Elastic IP.
6. Replies return through NAT.

**Analogy / real-life example:** IGW is a public entrance. NAT Gateway is a mail clerk that sends outgoing mail but does not let unknown internet visitors walk in.

**Remember:** A NAT Gateway requires a public subnet route to IGW, but the private instances behind it remain private.

## 5. Security Groups vs Network ACLs

**In one line:** Security Groups are stateful instance doors; NACLs are stateless subnet gates.

| Property | Security Group | NACL |
|---|---|---|
| Level | ENI/instance | Subnet |
| State | Stateful | Stateless |
| Rule type | Allow only | Allow and deny |
| Evaluation | Any matching allow permits traffic | Numeric first match wins |
| Default behavior | Deny inbound and allow outbound in default setup | Allow traffic in default setup |

### 5.1 Why NACL Statelessness Matters

**In one line:** Every packet, including the return packet, needs an explicit NACL rule.

**Example:** A private instance starts an HTTPS request:

- Outbound NACL: allow TCP 443 to internet.
- Inbound NACL: allow TCP ephemeral source port range, commonly `1024–65535`.

The server replies from port 443 to the instance's chosen ephemeral port. The NACL does not remember the original outbound request, so the return packet must match the inbound rule.

**Analogy / real-life example:** A stateful doorman remembers the guest's invitation. A stateless gate guard asks a separate question for every outgoing and incoming person.

**Remember:** Forgetting the ephemeral inbound range is a common private-subnet connectivity failure.

### 5.2 Rule Number Evaluation

**In one line:** NACL rules use ascending number order and stop at the first match.

Rules are conventionally numbered `100`, `200`, `300`, etc. A deny rule placed lower than an allow rule wins. Security Groups instead test all rules and allow if any rule matches.

**Analogy / real-life example:** NACLs are a script with “stop after the first matching instruction.” Security Groups are a checklist where any allow is enough.

**Remember:** Lower NACL rule number means earlier evaluation.

## 6. Inter-VPC and Hybrid Connectivity

### 6.1 VPC Peering vs Transit Gateway

| Property | VPC Peering | Transit Gateway |
|---|---|---|
| Topology | One direct connection between two VPCs | Central hub to many VPCs |
| Transitivity | No | Yes subject to TGW route policy |
| n-VPC formula | `n(n-1)/2` | `n` attachments |
| Bandwidth | Scales with ENI throughput; no aggregate limit stated | Per-attachment limit |
| Cross-region | Supported | Supported |
| Use | Two to three VPCs | Enterprise-scale multi-VPC |

**Peering formula:**
$$\text{Peering connections}=\binom n2=\frac{n(n-1)}2$$

**Worked example:** 5 VPCs need full mesh:

1. `n(n-1)/2 = 5×4/2`.
2. `20/2 = 10`.
3. **Final answer:** 10 peering connections are needed.

With Transit Gateway:

1. Each VPC needs one attachment.
2. **Final answer:** 5 attachments are needed.

**Analogy / real-life example:** Peering creates individual roads from every building to every other building. Transit Gateway is a central station with one connection to each building.

**Remember:** Peering is non-transitive. Transit Gateway is transitive but governed by route tables.

### 6.2 Hybrid Connectivity

| Property | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Medium | IPsec tunnel over public internet | Dedicated fiber |
| Bandwidth | Internet/IPsec limited; up to about 1.25 Gbps per tunnel in source | 1, 10, 100, or 400 Gbps |
| Latency | Variable | Consistent |
| Setup | Minutes to hours | Weeks |
| Encryption | Native IPsec | Not encrypted by default |
| Cost | Lower fixed cost, transfer charges | Higher fixed port cost, lower GB cost |

**Analogy / real-life example:** VPN is a secure vehicle on public roads. Direct Connect is a reserved private road.

**Remember:** For compliance encryption over Direct Connect, use VPN or an equivalent encryption layer.

## 7. DNS and Content Delivery

### 7.1 Route 53 Routing Policies

| Policy | Behavior | Use |
|---|---|---|
| Simple | One resource record | Single endpoint |
| Weighted | Split traffic by weight | Canary/blue-green |
| Latency | Route to lowest-latency region | Global responsiveness |
| Failover | Primary unless unhealthy | Active-passive |
| Geolocation | Route by query origin geography | Local content or regulations |
| Geoproximity | Geography plus configurable bias | Traffic shifting |
| Multi-value | Return up to 8 healthy records | DNS distribution |

**Weighted formula:**
$$P(record_i)=\frac{w_i}{\sum w_j}$$

**Worked example:** weights 10 and 90:

1. Total = `10 + 90 = 100`.
2. Record A probability = `10/100 = 0.10`.
3. Record B probability = `90/100 = 0.90`.
4. **Final answer:** A receives 10%; B receives 90%.

**Analogy / real-life example:** Weighted DNS is a traffic splitter that sends 10 cars to one road and 90 to another.

**Remember:** Weights are relative proportions.

### 7.2 CloudFront Edge Caching

**In one line:** CloudFront caches content at edge locations near users.

**Cache hit ratio:**
$$\text{Cache Hit Ratio}=\frac{\text{Requests served from edge cache}}{\text{Total requests}}$$

**Requests reaching origin:**
$$\text{Requests reaching origin}=\text{Total requests}\times(1-\text{Cache hit ratio})$$

**Worked example:** 1 million monthly requests and a 80% hit ratio:

1. Remaining fraction = `1 - 0.80 = 0.20`.
2. Origin requests = `1,000,000 × 0.20 = 200,000`.
3. **Final answer:** 200,000 requests reach origin.

**Analogy / real-life example:** A local branch library can satisfy 80 readers immediately while only 20 need to request the book from the central library.

**Remember:** A higher cache hit ratio lowers latency and origin load.

## 8. VPC Endpoints

**In one line:** VPC endpoints let private subnets reach AWS services without the public internet path.

| Endpoint | Mechanism | Supported services | Cost |
|---|---|---|---|
| Gateway Endpoint | Route-table target for service prefix | S3 and DynamoDB | No endpoint hourly/per-GB charge |
| Interface Endpoint | ENI/private IP with AWS PrivateLink | Most AWS services and third-party services | Hourly plus per-GB processing |

**Analogy / real-life example:** Instead of taking every truck out onto the public road to visit an AWS warehouse, a private internal service lane goes directly there.

**Remember:** PrivateLink endpoints and Gateway Endpoints reduce NAT processing and public-network exposure.

## 9. Network Performance and Bandwidth

### 9.1 Instance Network Bandwidth

**In one line:** Bandwidth allocation scales with instance size and family.

Nitro-based instances use ENA enhanced networking. A larger instance can receive more dedicated or burstable network bandwidth than a small instance. The largest supported sizes may reach the family's total cap.

**Analogy / real-life example:** A larger moving truck may receive a wider lane allocation, but a shared highway still has a family or Region ceiling.

**Remember:** Compare per-instance, burst, and dedicated bandwidth limits for the exact instance type.

### 9.2 Cross-AZ and Data Transfer Cost

| Path | Latency | Cost |
|---|---|---|
| Same AZ | Lowest | Free |
| Cross-AZ in Region | Usually low, but not zero | Charged per GB each direction |
| Cross-Region | Tens to hundreds of milliseconds | Higher per GB |
| Public internet | Variable | Egress charge |

**Analogy / real-life example:** Sending files across rooms is cheap; sending them to another campus costs more.

**Remember:** Multi-AZ high availability can increase cross-AZ traffic cost.

## 10. Suggested Numerical / Formula-Based Problem Bank

The original suggests these exercises:

1. **CIDR planning:** Determine a prefix length and host count for subnets.
2. **NAT cost:** Compare hourly and per-GB NAT charge with endpoint traffic.
3. **Peering vs TGW:** Compare combinatorial peering and linear TGW attachments.
4. **VPN vs Direct Connect:** Find the monthly volume where Direct Connect becomes cheaper.
5. **CloudFront:** Compute origin cost and ASG capacity reduction.

### 10.1 Worked Practice

**CIDR:** A `/28` subnet has `2^(32-28)-5 = 16-5 = 11` usable addresses.

**NAT:** NAT cost = `$0.045/hour × 730 + $0.045/GB × 500 GB`.

1. Hourly: `$32.85`.
2. Data processing: `$22.50`.
3. **Final answer:** `$55.35/month`.

**Direct Connect breakeven:** VPN cost = `$50 + $0.09×GB`; Direct Connect cost = `$200 + $0.02×GB`.

1. Set costs equal: `50 + 0.09x = 200 + 0.02x`.
2. `0.07x = 150`.
3. `x = 2,142.857` GB/month.
4. **Final answer:** Direct Connect is cheaper above about 2,143 GB/month.

## 4. Formulas, Rules & Theorems

### AWS Subnet Usable Address Formula

**Formula:**
$$Usable=2^{(32-prefix)}-5$$

**Use:** Calculate usable VPC subnet addresses while accounting for AWS's five reservations.

**Example:** `/26`:

1. `32-26=6`.
2. `2^6=64`.
3. `64-5=59`.
4. **Final answer:** 59 usable addresses.

### Public Subnet Rule

**Exact rule:** Public if the associated route table contains `0.0.0.0/0 -> igw`.

**Use:** Decide whether a subnet has a direct public default route.  
**Example:** A route table for subnet A contains the IGW default route, so subnet A is public.

### Longest-Prefix-Match

**Rule:** When several routes match, choose the longest CIDR prefix.

**Example:** Destination `10.0.5.17` matches `/16` and `/24`; choose `/24`.

### Peering Connection Count

**Formula:**
$$N=\frac{n(n-1)}2$$

**Use:** Determine a fully-meshed VPC Peering count.  
**Example:** 8 VPCs need `8×7/2=28` peerings.

### Weighted DNS Probability

**Formula:**
$$P_i=\frac{w_i}{\sum w_j}$$

**Example:** weights 20 and 80 give 20% and 80%.

### Cache Hit and Origin Requests

**Formulas:**
$$Hit=\frac{EdgeRequests}{TotalRequests}$$
$$Origin=Total\times(1-Hit)$$

**Example:** 90% hit, 500,000 requests means `500,000×0.10=50,000` origin requests.

## 5. Diagrams & Figures

### Figure 1: VPC Position

```mermaid
flowchart TD
    I[Internet or on-premises network] <--> IGW[Internet/VPN/DX Gateway]
    IGW <--> RT[Route Table]
    RT <--> SUB[Subnet]
    SUB <--> ENI[ENI and Security Group]
    ENI <--> VM[EC2 Instance]
```

**How to read:** Start outside or inside. Follow route-table and subnet decisions to the instance.

### Figure 2: NAT Flow

```mermaid
flowchart LR
    P[Private instance] --> NAT[NAT Gateway in public subnet]
    NAT --> IGW[Internet Gateway]
    IGW --> WEB[Internet service]
    WEB --> IGW
    IGW --> NAT
    NAT --> P
```

**How to read:** Private instances originate traffic. NAT holds the public address and forwards replies.

### Figure 3: Peering vs Transit Gateway

```mermaid
flowchart TD
    A[VPC A] <-->|Peering| B[VPC B]
    A <-->|Peering| C[VPC C]
    B <-->|Peering| C

    T[Transit Gateway] <--> TA[VPC A]
    T <--> TB[VPC B]
    T <--> TC[VPC C]
```

**How to read:** Peering forms direct separate roads. Transit Gateway has a central hub.

### Figure 4: Security Filtering

```mermaid
flowchart LR
    IN[Packet] --> NACL[NACL at subnet]
    NACL --> SG[Security Group at ENI]
    SG --> VM[Instance]
```

**How to read:** An inbound packet passes the subnet gate before the instance door.

## 6. Solved Examples & Sums

### Solved Example 1: Subnet Capacity

**Question:** How many usable hosts are in a `/20` AWS subnet?

1. Prefix gap = `32 - 20 = 12`.
2. Total addresses = `2^12 = 4,096`.
3. Usable = `4,096 - 5 = 4,091`.
4. **Final answer:** 4,091 usable addresses.

**Similar practice:** `/27` **Answer:** `2^(32-27)-5 = 32-5 = 27`.

### Solved Example 2: Route Selection

**Question:** A route table has `/16` to peering and `/24` to Internet Gateway for overlapping addresses. Destination `10.0.5.17`: choose the route.

1. Destination matches both.
2. `/24` is more specific than `/16`.
3. **Final answer:** Route to the Internet Gateway target.

**Similar practice:** Same destination with `/24` peering and `0.0.0.0/0` IGW. **Answer:** `/24` peering.

### Solved Example 3: VPC Peering Count

**Question:** How many peerings for a full mesh of 10 VPCs?

1. `10 × (10-1) / 2`.
2. `10 × 9 / 2 = 45`.
3. **Final answer:** 45 peerings.

**Similar practice:** 4 VPCs. **Answer:** `4×3/2=6`.

### Solved Example 4: CloudFront Offload

**Question:** 2 million requests, 70% cache hit, 5 ms compute cost per origin request at `$0.0001`?

1. Origin fraction = `1 - 0.70 = 0.30`.
2. Origin requests = `2,000,000 × 0.30 = 600,000`.
3. Origin cost = `600,000 × 0.0001 = $60`.
4. **Final answer:** Origin compute cost is `$60` under the stated rate.

**Similar practice:** 1 million requests, 85% hit, cost `$0.0002` per origin request. **Answer:** `150,000 × 0.0002 = $30`.

## 7. Quick Revision Sheet

- VPC is a software-defined private network.
- AWS reserves five addresses per subnet.
- `/24` has 251 usable AWS addresses.
- Public/Private status comes from route tables.
- Route choice uses longest-prefix-match.
- IGW is bidirectional; NAT Gateway is outbound-only.
- NAT Gateway must be in a public subnet.
- Security Groups are stateful and allow-only.
- NACLs are stateless and first-match numeric rules.
- NACL HTTPS return traffic needs ephemeral inbound ports.
- Peering uses `n(n-1)/2` connections and is non-transitive.
- Transit Gateway uses `n` attachments and is transitive by policy.
- VPN is fast to provision and encrypted over internet.
- Direct Connect is private fiber and needs separate encryption if required.
- Route 53 weighted traffic fraction = weight / total weight.
- CloudFront origin requests = total × (1 - cache hit ratio).
- Gateway endpoints support S3 and DynamoDB.
- Interface endpoints use ENIs and PrivateLink.
- ENA provides enhanced networking.
- Cross-AZ traffic is charged; same-AZ traffic is free in the source material.

## 8. Self-Test Questions

1. **Easy:** What is a VPC? **Answer:** A private software-defined network in AWS.
2. **Easy:** How many addresses does AWS reserve in a subnet? **Answer:** Five.
3. **Easy:** What makes a subnet public? **Answer:** A route table default route to an Internet Gateway.
4. **Medium:** Why is NAT Gateway outbound-only? **Answer:** Internet hosts cannot start a connection to private instances; the NAT tracks and forwards replies.
5. **Medium:** How does longest-prefix-match work? **Answer:** The most specific matching CIDR wins.
6. **Medium:** Why does stateless NACL HTTPS need an ephemeral-port rule? **Answer:** It checks return packets separately and does not remember the original request.
7. **Medium:** How many peerings connect 6 VPCs fully? **Answer:** `6×5/2=15`.
8. **Hard:** Why use Transit Gateway at enterprise scale? **Answer:** It gives hub-and-spoke linear attachment scaling and transit routing.
9. **Hard:** What is a cache hit ratio? **Answer:** The percentage of requests served by edge cache.
10. **Hard:** Which endpoint is used for private S3 and DynamoDB access? **Answer:** Gateway Endpoint.
11. **Hard:** What is the cost tradeoff of Cross-AZ networking? **Answer:** It improves availability but adds data-transfer cost and possible latency.
12. **Hard:** Why might Direct Connect need a VPN? **Answer:** Direct Connect is not encrypted by default.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| VPC network virtualization and SDN positioning | Section 1 | ✅ |
| VPC relationship to EC2/ENI/Security Groups | Section 1; Figure 1 | ✅ |
| CIDR `/16` to `/28` and subnet AZ confinement | Section 2.1 | ✅ |
| AWS usable-host formula | Section 2.1; Formula Rules | ✅ |
| Five AWS reserved subnet addresses | Section 2.1 table | ✅ |
| `/24` 251-usable-address worked example | Section 2.1 | ✅ |
| Public/private subnet derived route-table criterion | Section 2.2 | ✅ |
| Route table and `local` route | Section 3 | ✅ |
| Default routes to IGW and NAT | Section 3 | ✅ |
| Peer and Transit Gateway route targets | Section 3 | ✅ |
| Longest-prefix-match | Section 3; Formula Rules | ✅ |
| Internet Gateway vs NAT Gateway comparison | Section 4 | ✅ |
| NAT HA/AZ and cost | Section 4 | ✅ |
| NAT Instance alternative | Section 4 | ✅ |
| 3-tier VPC defense-in-depth pattern | Section 4 | ✅ |
| Security Group vs NACL comparison | Section 5 | ✅ |
| NACL stateless HTTPS ephemeral-port example | Section 5.1 | ✅ |
| NACL ascending rule and first-match behavior | Section 5.2 | ✅ |
| VPC Peering topology/transitivity | Section 6.1 | ✅ |
| Peering full-mesh formula | Section 6.1; Formula Rules | ✅ |
| Transit Gateway topology/scaling | Section 6.1 | ✅ |
| Hybrid VPN vs Direct Connect comparison | Section 6.2 | ✅ |
| Direct Connect encryption limitation | Section 6.2 | ✅ |
| VPN/Direct Connect breakeven concept | Section 10 | ✅ |
| Route 53 routing policy types | Section 7.1 | ✅ |
| Weighted routing formula and 10/90 example | Section 7.1 | ✅ |
| CloudFront edge caching | Section 7.2 | ✅ |
| Cache hit ratio and origin load formulas | Section 7.2; Formula Rules | ✅ |
| ASG cross-document origin-load connection | Section 7.2 | ✅ |
| Gateway VPC Endpoint for S3/DynamoDB | Section 8 | ✅ |
| Interface Endpoint/PrivateLink | Section 8 | ✅ |
| VPC endpoint vs NAT cost theme | Section 8 | ✅ |
| Instance ENA bandwidth allocation | Section 9.1 | ✅ |
| Network bandwidth baseline/burst parallel | Section 9.1 | ✅ |
| Same-AZ, Cross-AZ, Cross-Region, Internet cost/latency | Section 9.2 | ✅ |
| Five suggested numerical problem areas | Section 10 | ✅ |
| Cloud networking concept summary | Quick Revision Sheet | ✅ |
