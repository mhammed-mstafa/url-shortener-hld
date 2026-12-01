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

| # | Requirement | Target |
|:--|:--|:--|
| 1 | Redirect latency | p99 < 100 ms |
| 2 | Availability (redirect) | 99.9% (about 8.8 hours downtime per year) |
| 3 | Scale | 100M new URLs/month, 100:1 read:write |
| 4 | Durability | No lost links: data stored on 3 replicas |
| 5 | Uniqueness | 0 collisions (one code = one URL) |
| 6 | Code length | At most 7 characters |
| 7 | Abuse protection | Max 100 creates/hour per IP |

### Out of Scope for v1

| Feature | Why |
|:--|:--|
| User accounts and dashboards | Adds login and a user database; the core service works without it |
| Advanced analytics (country, device) | Needs a separate analytics pipeline; v1 only counts clicks |
| QR codes, custom domains | Extra features that can be added later |
| Editing a link after creation | Complicates caching and can be abused |

---

## Part 2: Capacity Estimation

> **Assumptions:** 100M new URLs/month, 100:1 read:write, 500 bytes per record, 5 years, 1 month = 2.6M seconds.

### Requests per second

```text
Write = 100M / 2.6M seconds = ~40 per second
Read  = 40 x 100            = ~4,000 per second
Peak (3x): ~120 writes/s, ~12,000 reads/s
```

### Storage (5 years)

```text
Total URLs = 100M x 12 months x 5 years = 6 billion
Storage    = 6 billion x 500 bytes      = 3 TB
With 3 replicas                         = ~9 TB
```

### Bandwidth

Assume ~500 bytes per request and per response.

```text
In  = 40 x 500 B    = 20 KB/s (writes) + reads' small requests, under 1 MB/s total
Out = 4,000 x 500 B = 2 MB/s (~16 Mbps)
```

### Code length

```text
62^7 = ~3.5 trillion codes, far more than 6 billion needed -> 7 characters
```

### Cache size

```text
Reads per day = 4,000 x 86,400 = ~340M
Cache the hottest 20%: 0.2 x 340M x 500 B = ~34 GB
```

### What this tells us

- Very read-heavy, so we need a cache.
- Storage is moderate (3 TB), so we need replication and partitioning, but no exotic setup.
- Bandwidth is small, so the focus is request rate and latency.

---

## Part 3: High Level Design

### Diagram

```mermaid
flowchart LR
    Clients([Clients]) --> LB[Load Balancer]
    LB -->|POST /urls| Shorten[Shorten API]
    LB -->|GET /code| Redirect[Redirect Service]
    Shorten -->|lease block| IDS[ID Range Service]
    Shorten -->|put| DB[(URL Database)]
    Redirect -->|get| Cache[(Redis Cache)]
    Redirect -.->|on miss| DB
    Redirect -->|async| Queue[[Click Events - Kafka]]
    Queue --> Analytics[Analytics Worker]

    classDef entry fill:#e8eef8,stroke:#526b98,color:#17243b
    classDef service fill:#e6fbf7,stroke:#2bb5a0,color:#123a34
    classDef store fill:#f1f5f9,stroke:#64748b,color:#243247
    classDef async fill:#fff4df,stroke:#c58b35,color:#593d15
    class Clients,LB entry
    class Shorten,Redirect,IDS service
    class DB,Cache store
    class Queue,Analytics async
```

*Write path on top (Shorten API), read path below (Redirect Service). The dashed arrow represents a database lookup on a cache miss; the async label identifies background click processing.*

### Flow 1: Create short URL

```mermaid
flowchart LR
    A([Client]) --> B[Load Balancer] --> C[Shorten API]
    C --> D[Get next ID<br/>and convert to Base62]
    D --> E[(Save in Database)]
    E --> F([Return short URL])
    classDef entry fill:#e8eef8,stroke:#526b98,color:#17243b
    classDef service fill:#e6fbf7,stroke:#2bb5a0,color:#123a34
    classDef store fill:#f1f5f9,stroke:#64748b,color:#243247
    class A,B entry
    class C,D,F service
    class E store
```

1. The client sends the long URL to the load balancer, which forwards it to the Shorten API.
2. The Shorten API validates the URL.
3. It takes the next ID from its reserved range and converts it to a Base62 code. (If the user gave a custom alias, it saves that instead and returns `409` if taken.)
4. It saves `code -> long URL` in the database.
5. It returns the short URL.

### Flow 2: Redirect

```mermaid
flowchart LR
    A([Client]) --> B[Load Balancer] --> C[Redirect Service]
    C --> D{In cache?}
    D -- Yes --> F([302 Redirect])
    D -- No --> E[(Database)]
    E --> G[Save in cache] --> F
    classDef entry fill:#e8eef8,stroke:#526b98,color:#17243b
    classDef service fill:#e6fbf7,stroke:#2bb5a0,color:#123a34
    classDef store fill:#f1f5f9,stroke:#64748b,color:#243247
    classDef decision fill:#fff4df,stroke:#c58b35,color:#593d15
    class A,B entry
    class C,F,G service
    class E store
    class D decision
```

1. The client opens the short URL; the load balancer sends it to the Redirect Service.
2. The Redirect Service checks Redis.
3. If found, it redirects immediately.
4. If not, it reads the database, saves the result in Redis, then redirects.
5. A click event is sent to the queue in the background (it never slows the redirect).
6. Unknown code returns `404`; expired returns `410`.

### Component Roles

| Component | Role |
|:--|:--|
| **Load Balancer** | single entry point; spreads requests across servers and removes unhealthy ones. |
| **Shorten API** | creates short links (validates the URL, generates the code, saves it). Low traffic, so a small group of servers. |
| **Redirect Service** | looks up the code and redirects. Gets about 100x more traffic, so it scales separately with more servers. |
| **Redis Cache** | keeps popular links in memory so most redirects skip the database. |
| **Database** | stores `code -> long URL`, replicated 3 times. |
| **ID Range Service** | gives each Shorten API server a block of unique IDs (e.g. 1,000) so codes never collide. |
| **Queue + Analytics Worker** | count clicks in the background so analytics never slows redirects. |

---

## Part 4: Key Decisions

### 1. Generating short codes

| Option | Pros | Cons |
|:--|:--|:--|
| Hash the URL | No coordination | Collisions; needs a DB check on every create |
| Global counter | No collisions, short codes | Bottleneck, single point of failure, guessable |
| Pre-generated keys | No collisions, not guessable | Extra service to run |

> **Decision:** counter with ID ranges + Base62. Each server gets a block of IDs and encodes them locally, so there are no collisions and no DB check.

**Trade-off:** sequential codes are guessable. Fix: scramble the ID with a reversible shuffle before encoding. If a server crashes, the rest of its block is lost, which is fine because we have trillions of codes.

### 2. SQL or NoSQL

> **Decision:** NoSQL key-value store (e.g. DynamoDB or Cassandra).

**Why:** every lookup is by key, there are no joins, and 6 billion records need easy scaling and replication.

**Trade-off:** weaker for complex queries (e.g. "all links of user X"). A sharded SQL database would also work at this size.

### 3. Caching

**Where:** Redis between the Redirect Service and the database (check cache first, fill it on a miss).

**Eviction:** **LRU** with a TTL (e.g. 24 hours). A small set of links gets most clicks, and LRU keeps exactly those in memory.

**Trade-off:** a deleted or expired link may stay in cache until the TTL ends, so the TTL must not exceed the link's expiry. We use `302` (not `301`) so browsers do not cache the redirect; this costs more traffic but keeps analytics and expiry accurate.

### 4. Single point of failure

The **Load Balancer**, because every request goes through it. Fix: run two (active-passive, or a managed multi-zone load balancer) with automatic failover. Same idea for the others: the ID Range Service runs as a 3-node cluster (and servers keep working on their current block if it is briefly down), and the database is replicated 3 times across zones.
