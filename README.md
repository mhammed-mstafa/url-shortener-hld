# Design a URL Shortener (HLD)

> **System Design** · High-Level Design

## Part 1: Requirements

### Functional Requirements

1. **Create short link:** a long URL in, a short URL out (e.g. `sho.rt/aZ3k9Qx`).
2. **Redirect:** opening the short URL redirects to the original URL.
3. **Custom alias:** the user can choose their own code if it is free.
4. **Link expiry:** optional expiry date (default 5 years). Expired links return `410`.
5. **Basic analytics:** count clicks per link.
6. **Validation:** invalid URL gives `400`, unknown code gives `404`.

### Non-Functional Requirements

| # | Requirement             | Target                                    |
|---|-------------------------|-------------------------------------------|
| 1 | Redirect latency        | p99 < 100 ms                              |
| 2 | Availability (redirect) | 99.9% (about 8.8 hours downtime per year) |
| 3 | Scale                   | 100M new URLs/month, 100:1 read:write     |
| 4 | Durability              | No lost links: data stored on 3 replicas  |
| 5 | Uniqueness              | 0 collisions (one code = one URL)         |
| 6 | Code length             | At most 7 characters                      |
| 7 | Abuse protection        | Max 100 creates/hour per IP               |

### Out of Scope for v1

| Feature                                  | Why                                                                                           |
|------------------------------------------|-----------------------------------------------------------------------------------------------|
| User accounts and dashboards             | Adds login and a user database; the core service works without it                            |
| Advanced analytics (country, device)     | Needs a full event pipeline (e.g. Kafka + warehouse); v1 only counts clicks                   |
| QR codes, custom domains                 | Extra features that can be added later                                                        |
| Editing a link after creation            | Complicates caching and can be abused                                                         |

---

## Part 2: Capacity Estimation

> **Assumptions:** 100M new URLs/month, 100:1 read:write, 500 bytes per record, 5 years, 1 month = 2.6M seconds.

### Requests per second

```
Write = 100M / 2.6M seconds = ~40 per second
Read  = 40 x 100            = ~4,000 per second
Peak (3x): ~120 writes/s, ~12,000 reads/s
```

### Storage (5 years)

```
Total URLs = 100M x 12 months x 5 years = 6 billion
Storage    = 6 billion x 500 bytes      = 3 TB
With 3 replicas                         = ~9 TB
```

### Bandwidth

Assume ~500 bytes per request and per response.

```
In  = 40 x 500 B    = 20 KB/s (writes), reads add small requests; total under 1 MB/s
Out = 4,000 x 500 B = 2 MB/s (~16 Mbps)
```

### Code length

```
62^7 = ~3.5 trillion codes, far more than 6 billion needed -> 7 characters
```

### Cache size

```
Reads per day = 4,000 x 86,400 = ~340M
Cache the hottest 20%: 0.2 x 340M x 500 B = ~34 GB
```

### What this tells us

- Very read-heavy, so we need a cache.
- 3 TB fits comfortably on a single modern node, so **data size alone does not force partitioning**. We replicate for **availability and durability**, not for size.
- Peak load (~120 writes/s, ~12,000 reads/s, mostly served by the cache) is far below what one database node and one Redis node can handle, so v1 stays simple.
- Bandwidth is small, so the focus is request rate and latency.

---

## Part 3: High Level Design

### Diagram

```mermaid
flowchart LR
    Clients([Clients]) --> LB

    subgraph LB["Load Balancer (active + standby)"]
        LB1[LB A]
        LB2[LB B]
    end

    LB -->|POST /urls| Shorten[Shorten API]
    LB -->|GET /code| Redirect[Redirect Service]

    Shorten -->|lease block| IDS

    subgraph IDS["ID Range Service (3-node cluster)"]
        I1[Node 1]
        I2[Node 2]
        I3[Node 3]
    end

    Shorten -->|put| DBP

    subgraph DB["URL Database (3 replicas)"]
        DBP[(Primary)]
        DBR1[(Replica 1)]
        DBR2[(Replica 2)]
    end

    DBP -.->|replicate| DBR1
    DBP -.->|replicate| DBR2

    Redirect -->|get| Cache[(Redis Cache)]
    Redirect -.->|on miss| DBR1
    Redirect -->|INCR click counter| Counters[(Redis Counters)]
    Counters -->|pull every minute| Worker[Analytics Worker]
    Worker -->|batch write| Clicks[(Clicks table)]

    classDef entry fill:#e8eef8,stroke:#526b98,color:#17243b
    classDef service fill:#e6fbf7,stroke:#2bb5a0,color:#123a34
    classDef store fill:#f1f5f9,stroke:#64748b,color:#243247
    classDef async fill:#fff4df,stroke:#c58b35,color:#593d15
    class Clients,LB1,LB2 entry
    class Shorten,Redirect,I1,I2,I3 service
    class DBP,DBR1,DBR2,Cache,Counters,Clicks store
    class Worker async
```

*Write path on top (Shorten API), read path below (Redirect Service). Dashed arrows: replication and cache-miss lookups. Click counting is asynchronous: the redirect only increments a counter in Redis, and a worker writes the totals to the database in batches.*

### Flow 1: Create short URL

```mermaid
flowchart LR
    A([Client]) --> B[Load Balancer] --> C[Shorten API]
    C --> D[Get next ID from block,<br/>scramble, convert to Base62]
    D --> E[(Save in Database)]
    E --> F([Return short URL])
```

1. The client sends the long URL to the load balancer, which forwards it to the Shorten API.
2. The Shorten API validates the URL.
3. It takes the next ID from its reserved range, scrambles it (see Decision 1), and converts it to a Base62 code. If the user gave a custom alias, it saves that instead with a conditional insert and returns `409` if taken.
4. It saves `code -> long URL` in the database.
5. It returns the short URL.

### Flow 2: Redirect

```mermaid
flowchart LR
    A([Client]) --> B[Load Balancer] --> C[Redirect Service]
    C --> D{In cache?}
    D -- Yes --> F([302 Redirect])
    D -- No --> E[(Database replica)]
    E --> G[Save in cache] --> F
```

1. The client opens the short URL; the load balancer sends it to the Redirect Service.
2. The Redirect Service checks the Redis cache.
3. If found, it redirects immediately.
4. If not, it reads a database replica, saves the result in the cache, then redirects.
5. It increments the click counter in Redis (`HINCRBY`). This takes microseconds, and if it fails the redirect still succeeds.
6. Unknown code returns `404`; expired returns `410`.

### Component Roles

| Component                 | Role                                                                                                             |
|---------------------------|------------------------------------------------------------------------------------------------------------------|
| **Load Balancer (x2)**    | Single entry point; spreads requests across servers and removes unhealthy ones. Active + standby with failover.  |
| **Shorten API**           | Creates short links (validates the URL, generates the code, saves it). Low traffic, so a small group of servers. |
| **Redirect Service**      | Looks up the code and redirects. Gets about 100x more traffic, so it scales separately with more servers.       |
| **Redis Cache**           | Keeps popular links in memory so most redirects skip the database.                                               |
| **URL Database**          | Stores `code -> long URL`, 3 replicas across zones.                                                              |
| **ID Range Service**      | 3-node cluster that gives each Shorten API server a block of unique IDs (e.g. 1,000) so codes never collide.     |
| **Redis Counters**        | Hold pending click counts per code between worker runs.                                                          |
| **Analytics Worker**      | Every minute, pulls the counters and writes them to the Clicks table in one batch.                               |

### Data Model

```
urls
  code        CHAR(7)    PRIMARY KEY
  long_url    TEXT       NOT NULL
  created_at  TIMESTAMP
  expires_at  TIMESTAMP

clicks                       -- separate table, so click writes never touch the redirect lookup
  code        CHAR(7)    PRIMARY KEY
  total       BIGINT
```

---

## Part 4: Key Decisions

### 1. Generating short codes

| Option             | Pros                         | Cons                                           |
|--------------------|------------------------------|------------------------------------------------|
| Hash the URL       | No coordination              | Collisions; needs a DB check on every create   |
| Global counter     | No collisions, short codes   | Bottleneck, single point of failure, guessable |
| Pre-generated keys | No collisions, not guessable | Extra service to run                           |

> **Decision:** counter with ID ranges + a reversible shuffle + Base62. Each server gets a block of IDs and encodes them locally, so there are no collisions and no DB check.

**Reversible shuffle (why and how):** a plain counter gives 1, 2, 3, ..., so anyone can guess the next link. Before encoding, we pass the ID through a function that mixes it into a random-looking number in the same range. The function must be **bijective**: every input maps to exactly one output and every output comes from exactly one input, so **two IDs can never produce the same code**, and the original ID can be recovered if needed.

Tiny example (range 0-9, multiply by 3 mod 10, valid because 3 and 10 share no factors):

| ID | 1 | 2 | 3 | 4 | 5 |
|----|---|---|---|---|---|
| Output | 3 | 6 | 9 | 2 | 5 |

All outputs are different. In the real system the range is 62^7: we multiply by a large odd number that is not a multiple of 31 (so it shares no factor with 62^7) and take the result mod 62^7. Plain multiplication keeps a constant gap between consecutive codes, so a stronger option is a **Feistel network** or XOR with a secret key; the same bijective property applies.

**Trade-off:** if a server crashes, the rest of its block is lost, which is fine because we have trillions of codes.

### 2. SQL or NoSQL, and replication vs partitioning

> **Decision:** NoSQL key-value store (e.g. DynamoDB or Cassandra), 3 replicas across zones.

**Why:** every lookup is by key, there are no joins, and the store handles replication easily.

**Replication vs partitioning:**
- **Replication (3 copies)** gives **availability and durability**: if a node or zone fails, another copy serves traffic and no links are lost. This is required in v1.
- **Partitioning** is **not needed for size**: 3 TB fits on one node. It would help only with throughput or operational limits (very long backup/restore times, write load). At ~120 writes/s peak we are far from that, so in v1 we do not design sharding ourselves. Managed stores like DynamoDB partition by key internally; if we outgrow one node, we shard by hash of `code`.

**Trade-off:** weaker for complex queries (e.g. "all links of user X"). A replicated SQL database would also work at this size.

### 3. Caching

**Where:** Redis between the Redirect Service and the database (check cache first, fill it on a miss).

**Eviction:** **LRU** with a TTL (e.g. 24 hours). A small set of links gets most clicks, and LRU keeps exactly those in memory.

**Trade-off:** a deleted or expired link may stay in cache until the TTL ends, so the TTL must not exceed the link's expiry. We use `302` (not `301`) so browsers do not cache the redirect; this costs more traffic but keeps analytics and expiry accurate.

### 4. Click analytics: Redis counters instead of Kafka

> **Decision:** on every redirect, `HINCRBY clicks:pending <code> 1` in Redis. A worker runs every minute and writes the totals to the database in a batch.

**Why not Kafka in v1:** Kafka is a full system to run and monitor (brokers, partitions, consumers, lag). Our load is ~4,000 reads/s (~12,000 at peak), which a single Redis handles easily, and v1 only needs a click **count**, not individual events. Redis is already in the stack, so there is nothing new to operate.

**How the worker avoids hot rows:** it does not update the database once per click. Each run:

1. `RENAME clicks:pending clicks:processing` (atomic; new clicks go to a fresh `clicks:pending`).
2. Read all entries from `clicks:processing`.
3. Write them in one batch: `total = total + N` per code, so a viral link is written **once per minute**, not thousands of times per second.
4. Delete `clicks:processing`. If the worker crashes, the next run finishes the leftover `clicks:processing` first.

The `clicks` table is separate from `urls`, so these writes never affect redirect lookups.

**Trade-offs:**
- If Redis fails before a flush, up to about one minute of clicks can be lost. We accept this because counts are approximate analytics, and Redis runs with a replica and persistence to reduce the risk.
- A crash between the batch write and step 4 can double-count one batch; also acceptable for v1 counts.
- Numbers lag by up to a minute.

**When Kafka becomes justified (v2):** once we need per-click events (country, device, referrer), replay, or multiple consumers, we need a durable event log, and Kafka is worth the cost.

### 5. Single points of failure

| Component          | Risk                              | Fix                                                                                                  |
|--------------------|-----------------------------------|------------------------------------------------------------------------------------------------------|
| **Load Balancer**  | Every request goes through it     | Two load balancers (active-passive) with automatic failover, or a managed multi-zone load balancer.  |
| **ID Range Service** | No new IDs if it is down        | 3-node cluster; servers keep working on their current block if it is briefly down.                   |
| **Database**       | Data loss or downtime             | 3 replicas across zones with automatic failover; reads served from replicas.                         |
| **Redis**          | Cache or counters lost            | Primary + replica. A cache loss only slows reads (the database serves them); counter loss costs at most about one minute of clicks. |
| **Services**       | One server crashes                | Run several instances of each behind the load balancer.                                              |
