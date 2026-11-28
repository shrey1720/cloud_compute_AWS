# Cloud Storage and Database Services — Simple Study Notes

## 1. Big Picture

Cloud storage and databases solve different data problems. The engineer chooses block, file, or object storage and relational, NoSQL, or caching based on access pattern, scale, consistency, cost, and durability. This file explains Amazon S3, RDS, DynamoDB, and ElastiCache.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| Block storage | Data is read and changed in fixed-size disk blocks | Writing inside sectors of a hard disk |
| File storage | Data has file and folder names | A shared office file folder |
| Object storage | Data is stored as objects with IDs and metadata | A labeled box that HTTP can fetch |
| EBS | AWS network-attached block disk | A virtual hard disk for EC2 |
| EFS | Shared POSIX file system across instances | A shared network drive |
| FSx | Managed file systems for supported protocols | A managed Windows or Lustre file server |
| S3 | AWS object storage | A huge box warehouse addressed by object keys |
| Object key | Unique name used to retrieve an object | A shelf label |
| Durability | Chance data is not lost | A safe designed not to lose a book |
| Availability | Chance the service responds successfully | A warehouse open when customers arrive |
| Storage class | S3 price tier based on access and archive needs | Express shelf, storage cabinet, or deep vault |
| Lifecycle policy | Rule that moves or deletes objects over time | Sending old papers to an archive automatically |
| Strong consistency | A read sees the latest successful write | A bank balance shows the newest deposit |
| RDS | Managed relational SQL database | AWS patches and operates a SQL database |
| Multi-AZ | Synchronous standby in a second AZ | A ready backup office in another building |
| RPO | Maximum accepted data loss measured in time | Rebuild no more than 5 minutes of lost work |
| Read Replica | Asynchronous database copy for reads | A copy of a catalog used for quick lookups |
| Replica lag | Delay before a replica has the latest write | A copy desk receives a memo a few seconds late |
| DynamoDB | AWS managed key-value/document NoSQL database | A giant, horizontally scaled address book |
| CAP theorem | Distributed system cannot fully guarantee C, A, and P together | A system chooses consistency or availability during a network split |
| Partition key | DynamoDB key whose hash chooses a physical partition | A surname used to assign records to a storage section |
| Hot partition | A partition receiving too much of the traffic | One library desk receives every visitor |
| RCU | DynamoDB Read Capacity Unit | Charging unit for reads |
| WCU | DynamoDB Write Capacity Unit | Charging unit for writes |
| ElastiCache | Managed in-memory cache | A fast temporary counter next to a warehouse |
| Cache hit | Requested value is found in cache | The answer is on the desk |
| Cache miss | Cache lacks value and database must answer | The worker goes to the archive |
| Redis | ElastiCache engine with rich data structures | A powerful in-memory toolbox |
| Memcached | Simple in-memory key-value cache | A basic fast key-value drawer |

## 3. Topic-by-Topic Explanation

## 1. Positioning

**In one line:** Storage choices depend on access pattern and consistency, not only on size.

**Explanation:** Block storage is one attachable disk abstraction. File storage is a shared hierarchy. Object storage stores immutable keys and values. Databases add querying and consistency rules. The main differences are random versus sequential access, read versus write load, key lookup versus SQL join, and strong versus eventual consistency.

**Analogy / real-life example:** A work desk (block), shared filing cabinet (file), and warehouse box-number system (object) are different ways to store work.

**Remember:** First identify the required data model and access pattern.

## 2. The Three Storage Abstractions

| Property | Block | File | Object |
|---|---|---|---|
| Unit | Fixed-size block | File/folder | Object plus metadata |
| AWS example | EBS | EFS/FSx | S3 |
| Attachment | One instance; some io volumes support multi-attach | Many instances | HTTP(S) API |
| Updates | Change specific blocks | Partial file writes, append, locking | Whole-object replace |
| Latency | Low and consistent | Low-to-moderate | Higher per request but parallel |
| Scale | Provisioned volume limit | AWS-managed petabyte scale | Effectively unbounded |
| Use | Databases, boot disks | Shared repositories, build caches | Backups, logs, data lakes |

**Analogy / real-life example:** Block storage is a single hard disk. File storage is a shared office directory. Object storage is a numbered warehouse with HTTP ordering.

**Remember:** Raw disk, shared POSIX, or immutable HTTP objects usually point to EBS, EFS/FSx, or S3.

## 3. Amazon S3

**In one line:** S3 stores immutable objects in a nearly unlimited, highly durable service.

### 3.1 Durability and Availability

**In one line:** Durability means not losing objects; availability means being able to respond.

S3 Standard offers:

- Durability: 99.999999999%, called 11 nines.
- Availability: 99.99%.

S3 synchronously replicates writes across at least three AZs before acknowledging success. A transient outage can make durable data unavailable, while loss probability is separate.

**Expected annual loss for S3:**
$$P(loss)=1-0.99999999999=10^{-11}$$

For `N = 10^7` objects:

1. `N × P(loss) = 10^7 × 10^-11`.
2. Result = `10^-4` objects per year.
3. **Final answer:** about one object every 10,000 years for this example.

**Analogy / real-life example:** Durability is “the museum does not lose the painting.” Availability is “the door is open today.”

**Remember:** 11 nines is loss protection, not instant availability under every outage.

### 3.2 Storage Classes

| Class | Availability | Minimum duration | Retrieval | Cost profile |
|---|---|---|---|---|
| Standard | 99.99% | None | Immediate | Highest storage |
| Intelligent-Tiering | 99.9% | None | Immediate | Moves objects between tiers automatically |
| Standard-IA | 99.9% | 30 days | Immediate | Lower storage, retrieval fee |
| One Zone-IA | 99.5% | 30 days | Immediate | Cheapest IA but only one AZ |
| Glacier Instant Retrieval | 99.9% | 90 days | Immediate | Low archive storage |
| Glacier Flexible | 99.99% | 90 days | Minutes to hours | Very low |
| Glacier Deep Archive | 99.99% | 180 days | Hours, up to 12h | Lowest |

**Lifecycle cost formula:**
$$TotalCost=\sum(StorageTierSize\times TierPrice\times Duration)+EarlyDeletionPenalties$$

**Worked example:** A 100 GB archive remains:

- Standard for 30 days.
- Standard-IA for 60 days.
- Glacier Flexible from day 90.

AWS charge depends on exact per-GB rates and retrieval/deletion fees. The principle is to move it to cheaper tiers once frequent access ends.

**Analogy / real-life example:** Keep a desk file nearby for a month, then a cabinet, then a basement archive.

**Remember:** Fast retrieval costs more storage or retrieval; deep archive costs least but waits longest.

### 3.3 Consistency Model

**In one line:** Modern S3 has strong read-after-write consistency for standard operations.

After a successful PUT or DELETE, a later GET or LIST reflects the result. Older “eventually consistent S3” statements are outdated for standard S3 operations.

**Analogy / real-life example:** Write a sign and immediately any observer sees the new sign.

**Remember:** S3 is strongly consistent for standard PUT/DELETE/GET/LIST behavior.

## 4. Relational Databases — Amazon RDS

**In one line:** RDS manages SQL databases and offers separate mechanisms for availability and read scale.

### 4.1 Multi-AZ Deployment

**In one line:** RDS Multi-AZ uses a synchronous standby for automatic failover.

Every write goes to both primary and standby before success is acknowledged. This gives RPO = 0 on failover: the standby should contain committed writes. Failover time is commonly 60–120 seconds. The standby is passive and not used for live reads.

**Analogy / real-life example:** Every invoice is signed in two city offices. If one office closes, the other already has a complete copy.

**Remember:** Multi-AZ trades added write latency for strong availability.

### 4.2 Read Replicas

**In one line:** Read Replicas are asynchronous copies used to scale reads.

$$ReplicaLag=t_{read on replica}-t_{write on primary}$$

The replica may show stale data until replication catches up.

| Property | Multi-AZ | Read Replica |
|---|---|---|
| Replication | Synchronous | Asynchronous |
| Purpose | Availability | Read scaling |
| Serves reads | No | Yes |
| Consistency | Strong | Eventual subject to lag |
| Region | Same region/cross-AZ | Cross-region possible |
| Failover | Automatic | Manual promotion |

**Worked example:** A write occurs at 12:00:00, and a replica receives it at 12:00:03. A read at that moment may have 3 seconds of lag.

**Similar practice:** Write at 10:00:00, replica copy at 10:00:01.5. **Answer:** lag = 1.5 seconds.

**Analogy / real-life example:** A live office has a backup vault and separate reading copies. The vault is immediate. The reading copies may trail slightly.

**Remember:** Use both when possible: Multi-AZ for failover, replicas for read scale.

### 4.3 Vertical vs Horizontal Scaling

| Dimension | Mechanism | Limit |
|---|---|---|
| Vertical | Bigger RDS instance class | Largest available instance |
| Horizontal reads | Add Read Replicas | Up to 15 in many engines |
| Horizontal writes | Not supported natively | Standard RDS has one primary writer |

**Read capacity approximation:**
$$PrimaryCapacity\times(1+NumberOfReplicas)$$

**Worked example:** Primary supports 10,000 reads/sec and 3 replicas support aggregate use:

1. Approximate factor = `1 + 3 = 4`.
2. Capacity = `10,000 × 4 = 40,000` reads/sec, subject to replication and limits.
3. **Final answer:** about 40,000 reads/sec.

**Remember:** RDS can scale reads horizontally but write scaling remains a key ceiling.

## 5. NoSQL — DynamoDB and CAP

**In one line:** DynamoDB is a horizontally partitioned key-value/document store with tunable consistency.

### 5.1 CAP Theorem

**In one line:** Under a network partition, a distributed system chooses consistency or availability.

CAP means:

- **Consistency:** every read sees the newest completed write or an error.
- **Availability:** every request gets a non-error response.
- **Partition tolerance:** operation continues during network split.

Network partitions are unavoidable at scale, so the practical choice is CP or AP. DynamoDB lets an application choose per read:

| Read | Consistency | Latency | Throughput |
|---|---|---|---|
| Eventually consistent | May be stale, typically converges quickly | Lowest | 1 RCU per 4 KB; twice throughput of strong reads |
| Strongly consistent | Always latest successful write | Higher | 1 RCU per 4 KB; lower throughput per RCU |

**Analogy / real-life example:** An urgent reading can wait for the newest ledger (strong), or quickly read the latest locally available copy (eventual).

**Remember:** DynamoDB consistency is selected per request.

### 5.2 Partition Keys and Data Distribution

**In one line:** DynamoDB hashes a partition key to place data, so key choice controls even traffic distribution.

The hash of the partition key chooses the storage partition. A key like `status = active` can send most traffic to one partition. That creates a hot partition.

**Effective throughput formula:**
$$Effective=min(TotalProvisioned,N_{partitions}\times PerPartitionLimit)$$

**Worked example:** Table has 100,000 RCU and 100 partitions; each partition limit is 1,000 RCU.

1. Partition total limit = `100 × 1,000 = 100,000`.
2. Effective throughput = `min(100,000,100,000)=100,000`.
3. If 80% of traffic goes to one partition, that partition needs 80,000 RCU but may allow only 1,000. It throttles even with spare aggregate capacity.

**Analogy / real-life example:** One librarian's desk cannot handle all visitors even when ten other desks have no lines.

**Remember:** Partition key high cardinality and even traffic distribution are essential.

### 5.3 RDS vs DynamoDB

| Criterion | RDS | DynamoDB |
|---|---|---|
| Schema | Fixed SQL schema | Only key structure fixed |
| Query | Joins, aggregates, ad hoc SQL | Query patterns planned ahead |
| Consistency | Strong ACID default | Tunable per read |
| Scaling | Vertical writes, read replicas | Horizontal reads and writes |
| Operations | Managed instance | Serverless or provisioned, no instance |
| Best fit | Complex relationships and reporting | High-scale key-value, sessions, telemetry |

**Analogy / real-life example:** RDS is a relational library catalog with relationships. DynamoDB is many fast, independent index drawers.

**Remember:** DynamoDB performs well when access patterns are known and keys distribute traffic.

## 6. Caching — ElastiCache

**In one line:** Cache popular database reads between the application and the main database.

**Cache-aside pattern:**

1. Application asks cache for key `k`.
2. On hit, return cache value.
3. On miss, query database.
4. Store database result in cache.
5. Return the result.

**Average latency formula:**
$$AverageLatency=(HitRatio\times CacheLatency)+((1-HitRatio)\times DatabaseLatency)$$

**Worked example:** Cache hit ratio = 90%, cache latency = 1 ms, database latency = 50 ms.

1. Hit part = `0.90 × 1 = 0.90` ms.
2. Miss part = `0.10 × 50 = 5` ms.
3. Average = `0.90 + 5 = 5.90` ms.

**Similar practice:** 80% hit, 2 ms cache, 40 ms database. **Answer:** `0.80×2 + 0.20×40 = 9.6 ms`.

| Engine | Structures | Persistence | HA | Use |
|---|---|---|---|---|
| Redis | Strings, hashes, lists, sets, sorted sets, streams | Optional snapshots/AOF | Multi-AZ, automatic failover, replicas | Leaderboards, sessions, pub/sub, rate limiting |
| Memcached | Simple key-value | None | Client-side sharding | Simple high-throughput cache |

**Analogy / real-life example:** Redis is a rich smart desk. Memcached is a plain fast drawer.

**Remember:** Caching improves reads, but stale or inconsistent cache values must be managed.

## 7. Suggested Numerical / Formula-Based Problem Bank

The original suggests:

1. S3 durability and object-loss expectation.
2. Lifecycle cost and IA/Glacier breakeven.
3. RDS Read Replica count and replica lag.
4. DynamoDB hot partition capacity.
5. Cache hit ratio and target average latency.

### 7.1 Worked Practice

**Replica capacity:** Primary has 20,000 reads/sec and 2 replicas:

1. Factor = `1 + 2 = 3`.
2. Capacity = `20,000 × 3 = 60,000` reads/sec, before bandwidth limits.

**Cache SLA:** Cache 2 ms, database 100 ms, target 12 ms.

1. Formula: `2h + 100(1-h) = 12`.
2. `2h + 100 - 100h = 12`.
3. `100 - 98h = 12`.
4. `h = 88/98 = 0.898`.
5. **Final answer:** hit ratio must be about 89.8%.

## 4. Formulas, Rules & Theorems

### S3 Expected Loss

**Formula:**
$$P(loss)=1-Durability$$
$$E(loss)=N\times P(loss)$$

**Use:** Estimate annual object loss risk.  
**Example:** 11 nines, `N=10^7` gives `10^-4` objects/year.

### S3 Lifecycle Cost

**Formula:**
$$Total=\sum(Size\times Price\times Duration)+EarlyDeletionPenalty$$

**Use:** Compare lifecycle storage tiers and retrieval penalties.  
**Example:** 100 GB for 3 months in a low-cost tier is 300 GB-months plus the applicable tier and deletion rules.

### Replica Lag

**Formula:**
$$Lag=t_{replica read}-t_{corresponding primary write}$$

**Use:** Measure replication delay.  
**Example:** Replica timestamp 12:00:05, write timestamp 12:00:02 gives 3 seconds lag.

### DynamoDB Effective Throughput

**Formula:**
$$Effective=min(TotalProvisioned,N_{partitions}\times PerPartitionLimit)$$

**Use:** Understand hot-partition throughput limits.  
**Example:** 40 partitions × 1,000 RCU = 40,000 effective partition-sum RCU.

### Cache Average Latency

**Formula:**
$$L_{avg}=H\times L_{cache}+(1-H)\times L_{database}$$

**Use:** Calculate average latency from hit ratio.  
**Example:** H = 0.95, cache 1 ms, database 80 ms gives `0.95×1+0.05×80=4.95 ms`.

## 5. Diagrams & Figures

### Figure 1: Storage Abstraction Choice

```mermaid
flowchart TD
    Q{What interface do you need?}
    Q -->|Raw disk blocks| B[Block: EBS]
    Q -->|Shared files and folders| F[File: EFS or FSx]
    Q -->|Immutable HTTP objects| O[Object: S3]
```

**How to read:** Choose based on interface and update style, not simply data size.

### Figure 2: RDS Multi-AZ and Read Replicas

```mermaid
flowchart LR
    APP[Application] --> P[Primary RDS]
    P -->|Synchronous| S[Multi-AZ standby]
    P -->|Asynchronous| R1[Read replica]
    P -->|Asynchronous| R2[Read replica]
```

**How to read:** The standby provides failover. Replicas serve read traffic and can lag.

### Figure 3: DynamoDB Partitioning

```mermaid
flowchart TD
    K[Partition key] --> H[Hash]
    H --> P1[Partition 1]
    H --> P2[Partition 2]
    H --> P3[Partition 3]
```

**How to read:** Partition key hash decides a physical partition. Even key distribution prevents hot spots.

### Figure 4: Cache-Aside Pattern

```mermaid
flowchart LR
    A[Application] --> C{Cache contains key?}
    C -->|Hit| R1[Return cache value]
    C -->|Miss| D[Query database]
    D --> W[Write value to cache]
    W --> R2[Return database value]
```

**How to read:** Follow the Hit or Miss branch.

## 6. Solved Examples & Sums

### Solved Example 1: S3 object loss

**Question:** A company stores 100 million objects at 11-nines durability. Find expected loss per year.

1. Loss probability = `10^-11`.
2. `N = 10^8`.
3. Expected loss = `10^8 × 10^-11 = 10^-3`.
4. **Final answer:** 0.001 object/year, or one every 1,000 years.

**Similar practice:** 10 million objects. **Answer:** `10^7×10^-11=10^-4`, or one every 10,000 years.

### Solved Example 2: Read replica capacity

**Question:** Primary supports 25,000 reads/sec. Three replicas are added. Estimate capacity.

1. Factor = `1 + 3 = 4`.
2. Capacity = `25,000 × 4 = 100,000`.
3. **Final answer:** about 100,000 reads/sec, subject to real replica limits.

**Similar practice:** Primary 12,000, two replicas. **Answer:** `12,000×3=36,000`.

### Solved Example 3: Hot partition

**Question:** A DynamoDB table has 10 partitions and 10,000 RCU. 50% of traffic goes to one key.

1. A single partition may receive `10,000 × 0.50 = 5,000 RCU demand`.
2. If each partition limit is 1,000 RCU, limit is breached.
3. **Final answer:** one partition can throttle even though aggregate provisioned RCU is 10,000.

**Similar practice:** 100 partitions, 100,000 RCU, 20% traffic on one key. **Answer:** 20,000 RCU demand to that partition versus 1,000-per-partition limit, so hot partition risk remains.

### Solved Example 4: Cache latency

**Question:** Cache latency 3 ms, database 60 ms, hit ratio 75%. Find average latency.

1. Hit term = `0.75 × 3 = 2.25`.
2. Miss term = `0.25 × 60 = 15`.
3. Sum = `2.25 + 15 = 17.25` ms.
4. **Final answer:** 17.25 ms.

**Similar practice:** 90% hit, 2 ms cache, 50 ms database. **Answer:** `1.8+5=6.8 ms`.

## 7. Quick Revision Sheet

- Block storage = raw disk; File = shared POSIX tree; Object = immutable HTTP keys.
- EBS = block, EFS/FSx = file, S3 = object.
- S3 Standard has 11-nines durability and 99.99% availability.
- S3 is strongly read-after-write consistent.
- Standard → IA → Glacier → Deep Archive lowers cost and retrieval speed.
- RDS Multi-AZ uses synchronous standby and RPO 0.
- Read Replicas are asynchronous and scale reads.
- RDS writes do not scale horizontally in a standard deployment.
- CAP: partition tolerance is required; choose consistency or availability.
- DynamoDB strong and eventual reads are tunable.
- A poor DynamoDB partition key creates hot partitions.
- RDS fits relational joins and SQL; DynamoDB fits planned key-value patterns.
- ElastiCache cache-aside improves read latency.
- Redis is rich and optionally persistent; Memcached is simple and nonpersistent.

## 8. Self-Test Questions

1. **Easy:** What AWS service is block storage? **Answer:** EBS.
2. **Easy:** What AWS service is shared file storage? **Answer:** EFS or FSx.
3. **Easy:** What is object storage? **Answer:** Immutable data addressed by key and HTTP API.
4. **Medium:** Difference between durability and availability? **Answer:** Durability is not lost; availability is successfully served.
5. **Medium:** What is RDS RPO = 0 in Multi-AZ? **Answer:** No committed data should be lost in the modeled failover.
6. **Medium:** Why can Read Replicas return stale data? **Answer:** They replicate asynchronously.
7. **Medium:** What is a DynamoDB partition key used for? **Answer:** Hashing and distributing items across physical partitions.
8. **Hard:** Why can a DynamoDB table throttle with spare aggregate capacity? **Answer:** One hot partition exceeds its per-partition limit.
9. **Hard:** Which ElastiCache engine supports lists and sorted sets? **Answer:** Redis.
10. **Hard:** What is cache hit ratio? **Answer:** The fraction of requests found in cache.
11. **Hard:** How does lifecycle policy reduce cost? **Answer:** It moves objects to cheaper tiers as access decreases.
12. **Hard:** Why is DynamoDB not ideal for arbitrary joins? **Answer:** Its query model is planned around partition/sort keys and does not provide relational joins.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| Storage/database decision engineering problem | Section 1 | ✅ |
| Block, file, and object comparison | Section 2 table | ✅ |
| EBS, EFS/FSx, and S3 mapping | Section 2 | ✅ |
| Whole-object S3 replace behavior | Section 2; S3 section | ✅ |
| Storage abstraction workload heuristic | Section 2 | ✅ |
| S3 durability and availability difference | Section 3.1 | ✅ |
| 11-nines durability and cross-AZ replication | Section 3.1 | ✅ |
| S3 expected object-loss calculation | Section 3.1; Formula Rules | ✅ |
| S3 storage class table | Section 3.2 | ✅ |
| Standard-IA, One Zone-IA retrieval and duration | Section 3.2 | ✅ |
| Glacier tiers and retrieval | Section 3.2 | ✅ |
| Lifecycle cost formula and tier crossover | Section 3.2 | ✅ |
| Strong read-after-write S3 consistency | Section 3.3 | ✅ |
| RDS Multi-AZ sync standby and RPO=0 | Section 4.1 | ✅ |
| Multi-AZ 60–120 second failover | Section 4.1 | ✅ |
| Read Replica asynchronous replication | Section 4.2 | ✅ |
| Replica lag formula | Section 4.2; Formula Rules | ✅ |
| Multi-AZ vs Read Replica table | Section 4.2 | ✅ |
| Combined Multi-AZ and replica architecture | Section 4.2 | ✅ |
| RDS vertical and horizontal scaling | Section 4.3 | ✅ |
| RDS write scaling ceiling | Section 4.3 | ✅ |
| CAP formal guarantees | Section 5.1 | ✅ |
| DynamoDB eventual versus strong reads | Section 5.1 | ✅ |
| DynamoDB RCU throughput differences | Section 5.1 | ✅ |
| DynamoDB partition key and hash distribution | Section 5.2 | ✅ |
| Hot partition and poor key example | Section 5.2 | ✅ |
| Effective throughput formula | Section 5.2; Formula Rules | ✅ |
| RDS vs DynamoDB decision table | Section 5.3 | ✅ |
| ElastiCache cache-aside pattern | Section 6 | ✅ |
| Cache average latency formula | Section 6; Formula Rules | ✅ |
| Redis and Memcached comparison | Section 6 table | ✅ |
| Five numerical problem areas | Section 7 | ✅ |
| Storage and database concept summary | Quick Revision Sheet | ✅ |
