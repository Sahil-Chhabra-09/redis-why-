# Redis System Design

## Table of Contents

1. [Overview](#overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Core Components](#core-components)
4. [Data Structures](#data-structures)
5. [Persistence Mechanisms](#persistence-mechanisms)
6. [Replication](#replication)
7. [Clustering](#clustering)
8. [Pub/Sub System](#pubsub-system)
9. [Performance Characteristics](#performance-characteristics)
10. [Design Decisions](#design-decisions)

---

## Overview

Redis (Remote Dictionary Server) is an in-memory data structure store designed for high performance, low latency, and flexibility. It serves as a database, cache, and message broker.

### Key Characteristics

- **In-Memory Storage**: All data stored in RAM for sub-millisecond latency
- **Single-Threaded Event Loop**: Eliminates locking overhead, ensures atomicity
- **Rich Data Structures**: Beyond simple key-value pairs
- **Optional Persistence**: RDB snapshots and AOF logging
- **Horizontal Scalability**: Clustering support
- **High Availability**: Replication and Sentinel

---

## High-Level Architecture

```mermaid
graph TB
    Client1[Client 1] --> Redis[Redis Server]
    Client2[Client 2] --> Redis
    Client3[Client 3] --> Redis

    Redis --> Memory[(In-Memory<br/>Data Store)]
    Redis --> Persistence[Persistence Layer]

    Persistence --> RDB[RDB<br/>Snapshots]
    Persistence --> AOF[AOF<br/>Append-Only File]

    Redis --> Replica1[Replica 1]
    Redis --> Replica2[Replica 2]

    Redis --> Disk[(Disk Storage)]

    style Redis fill:#e1f5ff
    style Memory fill:#fff4e1
    style Persistence fill:#f0f0f0
```

### Architecture Layers

1. **Client Interface Layer**: Handles client connections and protocol parsing
2. **Command Processing Layer**: Executes Redis commands
3. **Data Storage Layer**: In-memory data structures
4. **Persistence Layer**: RDB and AOF mechanisms
5. **Replication Layer**: Master-replica synchronization
6. **Network Layer**: TCP/IP communication

---

## Core Components

### 1. Event Loop (Single-Threaded)

```mermaid
graph LR
    A[Client Request] --> B[Event Loop]
    B --> C{Command Type}
    C -->|Read| D[Execute Read]
    C -->|Write| E[Execute Write]
    D --> F[Response]
    E --> F
    F --> G[Send to Client]

    H[File Events<br/>AOF/RDB] --> B
    I[Time Events<br/>Expiration] --> B

    style B fill:#e1f5ff
    style C fill:#fff4e1
```

**Key Design Decision**: Single-threaded event loop

- **Pros**: No locking, no race conditions, predictable performance
- **Cons**: CPU-bound operations can block
- **Solution**: Use multiple Redis instances for CPU scaling

### 2. Memory Management

```mermaid
graph TB
    A[Memory Allocator] --> B[jemalloc<br/>Default]
    A --> C[libc malloc]

    B --> D[Memory Pool]
    D --> E[Data Structures]
    D --> F[Overhead]

    G[Eviction Policies] --> H[LRU]
    G --> I[LFU]
    G --> J[Random]
    G --> K[TTL]

    style A fill:#e1f5ff
    style D fill:#fff4e1
```

**Memory Components**:

- **jemalloc**: Default allocator, reduces fragmentation
- **Eviction Policies**: When memory limit reached
  - `allkeys-lru`: Evict least recently used
  - `allkeys-lfu`: Evict least frequently used
  - `volatile-ttl`: Evict by expiration time
  - `noeviction`: Return errors when memory full

### 3. Command Processing Pipeline

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Network Layer
    participant P as Protocol Parser
    participant E as Event Loop
    participant D as Data Store
    participant R as Response Handler

    C->>N: Send Command
    N->>P: Parse RESP Protocol
    P->>E: Queue Command
    E->>D: Execute Command
    D->>D: Update Data Structure
    D->>R: Return Result
    R->>E: Format Response
    E->>N: Send Response
    N->>C: Deliver Response
```

---

## Data Structures

Redis supports multiple data structures, each optimized for specific use cases.

### Internal Structure

```mermaid
graph TB
    A[RedisObject] --> B[Type]
    A --> C[Encoding]
    A --> D[LRU/LFU Info]
    A --> E[Refcount]
    A --> F[Ptr to Data]

    B --> G[String]
    B --> H[List]
    B --> I[Set]
    B --> J[Sorted Set]
    B --> K[Hash]
    B --> L[Stream]

    style A fill:#e1f5ff
    style F fill:#fff4e1
```

### Data Structure Selection

| Data Structure | Internal Encoding  | Use Case                |
| -------------- | ------------------ | ----------------------- |
| String         | RAW, INT, EMBSTR   | Simple values, counters |
| List           | QuickList, ZipList | Queues, timelines       |
| Set            | IntSet, HashTable  | Unique items, tags      |
| Sorted Set     | SkipList, ZipList  | Leaderboards, rankings  |
| Hash           | ZipList, HashTable | Objects, user profiles  |
| Stream         | Radix Tree         | Event logs, messaging   |

### Memory Optimization

```mermaid
graph LR
    A[Small Data] --> B[ZipList<br/>Compressed]
    B --> C[Memory Efficient]

    D[Large Data] --> E[HashTable<br/>SkipList]
    E --> F[Fast Operations]

    G[Auto Conversion] --> H{Size Threshold}
    H -->|Small| B
    H -->|Large| E

    style B fill:#e1f5ff
    style E fill:#fff4e1
```

**Encoding Optimization**:

- Small collections use compressed encodings (ZipList, IntSet)
- Automatically converts to full structures when size exceeds threshold
- Balances memory usage vs. performance

---

## Persistence Mechanisms

Redis offers two persistence options to ensure data durability.

### 1. RDB (Redis Database Backup)

```mermaid
graph TB
    A[Trigger Event] --> B{Save Condition}
    B -->|Time-based| C[BGSAVE]
    B -->|Manual| D[SAVE]

    C --> E[Fork Process]
    E --> F[Child Process]
    F --> G[Serialize Data]
    G --> H[Write to RDB File]

    I[Parent Process] --> J[Continue Serving]

    style C fill:#e1f5ff
    style F fill:#fff4e1
```

**RDB Characteristics**:

- **Point-in-time snapshots**: Complete dataset at specific moment
- **Fork-based**: Uses copy-on-write, minimal impact on performance
- **Compressed**: Binary format, space-efficient
- **Fast recovery**: Quick to load on restart

**Configuration**:

```bash
save 900 1      # Save if 1+ key changed in 900 seconds
save 300 10     # Save if 10+ keys changed in 300 seconds
save 60 10000   # Save if 10000+ keys changed in 60 seconds
```

### 2. AOF (Append-Only File)

```mermaid
graph LR
    A[Write Command] --> B[Execute in Memory]
    B --> C[Append to AOF Buffer]
    C --> D{fsync Policy}

    D -->|always| E[Sync Every Write]
    D -->|everysec| F[Sync Every Second]
    D -->|no| G[OS Decides]

    E --> H[AOF File]
    F --> H
    G --> H

    H --> I[Replay on Restart]

    style C fill:#e1f5ff
    style H fill:#fff4e1
```

**AOF Characteristics**:

- **Append-only log**: Every write operation logged
- **Replay capability**: Reconstructs dataset by replaying commands
- **Durability options**:
  - `always`: Maximum durability, slower
  - `everysec`: Balanced (default)
  - `no`: Fastest, less durable

**AOF Rewrite**:

```mermaid
graph TB
    A[AOF File Grows] --> B[BGREWRITEAOF]
    B --> C[Fork Process]
    C --> D[Create New AOF]
    D --> E[Write Current Dataset]
    E --> F[Replace Old AOF]

    G[Background Process] --> H[Continue Logging]

    style B fill:#e1f5ff
    style D fill:#fff4e1
```

### Persistence Comparison

| Feature            | RDB                | AOF                |
| ------------------ | ------------------ | ------------------ |
| Durability         | Point-in-time      | Every operation    |
| File Size          | Smaller            | Larger             |
| Recovery Speed     | Fast               | Slower             |
| Performance Impact | Low (fork)         | Medium (fsync)     |
| Data Loss Risk     | Last save interval | Minimal (everysec) |

**Best Practice**: Use both RDB + AOF for maximum durability

---

## Replication

Redis replication provides data redundancy and read scalability.

### Master-Replica Architecture

```mermaid
graph TB
    Master[Master Node] -->|Replication Stream| Replica1[Replica 1]
    Master -->|Replication Stream| Replica2[Replica 2]
    Master -->|Replication Stream| Replica3[Replica 3]

    Client1[Client] -->|Read/Write| Master
    Client2[Client] -->|Read Only| Replica1
    Client3[Client] -->|Read Only| Replica2

    Master --> Memory[(In-Memory<br/>Data)]
    Replica1 --> Memory1[(Replicated<br/>Data)]
    Replica2 --> Memory2[(Replicated<br/>Data)]

    style Master fill:#e1f5ff
    style Replica1 fill:#fff4e1
    style Replica2 fill:#fff4e1
    style Replica3 fill:#fff4e1
```

### Replication Process

```mermaid
sequenceDiagram
    participant R as Replica
    participant M as Master

    R->>M: SYNC Command
    M->>M: BGSAVE (if needed)
    M->>R: Send RDB Snapshot
    R->>R: Load RDB
    M->>R: Stream Write Commands
    R->>R: Apply Commands
    R->>M: Acknowledge Offset

    Note over M,R: Continuous replication
    M->>R: Propagate Writes
    R->>R: Execute Commands
```

**Replication Features**:

- **Asynchronous**: Replicas don't block master
- **Partial resync**: Reconnects resume from offset
- **Read scaling**: Distribute reads across replicas
- **Automatic failover**: With Sentinel

### Replication Flow

1. **Initial Sync**:

   - Replica sends `PSYNC` command
   - Master creates RDB snapshot (if needed)
   - Master streams RDB to replica
   - Replica loads RDB into memory
   - Master streams buffered commands

2. **Continuous Replication**:
   - Master executes write commands
   - Commands propagated to replicas
   - Replicas execute commands asynchronously
   - Replicas acknowledge replication offset

---

## Clustering

Redis Cluster provides automatic sharding and high availability.

### Cluster Architecture

```mermaid
graph TB
    Client[Client] --> Cluster[Redis Cluster]

    Cluster --> Node1[Node 1<br/>Slots: 0-5460]
    Cluster --> Node2[Node 2<br/>Slots: 5461-10922]
    Cluster --> Node3[Node 3<br/>Slots: 10923-16383]

    Node1 --> Replica1[Replica 1]
    Node2 --> Replica2[Replica 2]
    Node3 --> Replica3[Replica 3]

    Node1 --> Data1[(Shard 1)]
    Node2 --> Data2[(Shard 2)]
    Node3 --> Data3[(Shard 3)]

    style Cluster fill:#e1f5ff
    style Node1 fill:#fff4e1
    style Node2 fill:#fff4e1
    style Node3 fill:#fff4e1
```

### Hash Slots

```mermaid
graph LR
    A[Key] --> B[CRC16 Hash]
    B --> C[Modulo 16384]
    C --> D[Hash Slot]
    D --> E[Node Assignment]

    F[16384 Slots] --> G[Distributed Across Nodes]
    G --> H[Automatic Rebalancing]

    style D fill:#e1f5ff
    style E fill:#fff4e1
```

**Hash Slot Distribution**:

- 16,384 hash slots total
- Each key maps to a slot: `CRC16(key) % 16384`
- Slots distributed across nodes
- Automatic rebalancing when nodes added/removed

### Cluster Operations

```mermaid
sequenceDiagram
    participant C as Client
    participant N1 as Node 1
    participant N2 as Node 2

    C->>N1: GET key:123
    N1->>N1: Calculate Slot
    N1->>N1: Check Slot Ownership

    alt Slot on Node 1
        N1->>C: Return Value
    else Slot on Node 2
        N1->>C: MOVED <slot> <node2>
        C->>N2: GET key:123
        N2->>C: Return Value
    end
```

**Cluster Features**:

- **Automatic sharding**: Data distributed across nodes
- **High availability**: Master-replica pairs per shard
- **Automatic failover**: Replica promotes to master
- **No single point of failure**: Quorum-based decisions
- **Client-side routing**: Clients handle redirections

### Cluster Failover

```mermaid
graph TB
    A[Master Node Fails] --> B[Replicas Detect Failure]
    B --> C[Election Process]
    C --> D[Replica Promoted]
    D --> E[Update Cluster State]
    E --> F[Notify Other Nodes]
    F --> G[Client Redirects]

    style A fill:#ffcccc
    style D fill:#ccffcc
```

---

## Pub/Sub System

Redis Pub/Sub enables real-time messaging between clients.

### Pub/Sub Architecture

```mermaid
graph TB
    Publisher[Publisher] --> Channel[Channel]
    Channel --> Sub1[Subscriber 1]
    Channel --> Sub2[Subscriber 2]
    Channel --> Sub3[Subscriber 3]

    Publisher2[Publisher 2] --> Pattern[Pattern Match]
    Pattern --> Sub4[Subscriber 4<br/>news.*]
    Pattern --> Sub5[Subscriber 5<br/>news.*]

    style Channel fill:#e1f5ff
    style Pattern fill:#fff4e1
```

### Pub/Sub Flow

```mermaid
sequenceDiagram
    participant P as Publisher
    participant R as Redis
    participant S1 as Subscriber 1
    participant S2 as Subscriber 2

    S1->>R: SUBSCRIBE news
    S2->>R: SUBSCRIBE news
    R->>S1: subscribe
    R->>S2: subscribe

    P->>R: PUBLISH news "Hello"
    R->>S1: message news "Hello"
    R->>S2: message news "Hello"
```

**Pub/Sub Characteristics**:

- **Fire-and-forget**: No message persistence
- **Fan-out**: One message to many subscribers
- **Pattern matching**: Subscribe to multiple channels
- **No message queuing**: Offline subscribers miss messages

---

## Performance Characteristics

### Throughput and Latency

```mermaid
graph LR
    A[Operations/sec] --> B[100K+ OPS]
    C[Latency] --> D[< 1ms P99]
    E[Concurrent Connections] --> F[10K+]

    style B fill:#e1f5ff
    style D fill:#fff4e1
```

**Performance Metrics**:

- **Throughput**: 100,000+ operations/second (single instance)
- **Latency**: Sub-millisecond for in-memory operations
- **Concurrent connections**: 10,000+ per instance
- **Memory efficiency**: Optimized data structures

### Performance Factors

```mermaid
graph TB
    A[Performance] --> B[Memory Speed]
    A --> C[Network Latency]
    A --> D[Command Complexity]
    A --> E[Persistence Overhead]

    B --> F[RAM Access: ~100ns]
    C --> G[Local: <1ms<br/>Remote: 1-10ms]
    D --> H[O1: Fast<br/>ON: Slower]
    E --> I[RDB: Low<br/>AOF: Medium]

    style A fill:#e1f5ff
    style F fill:#fff4e1
```

### Optimization Strategies

1. **Pipelining**: Batch multiple commands
2. **Connection pooling**: Reuse connections
3. **Appropriate data structures**: Choose right type
4. **Memory limits**: Set maxmemory with eviction
5. **Persistence tuning**: Balance durability vs. performance

---

## Design Decisions

### 1. Single-Threaded Event Loop

**Decision**: Use single-threaded event loop instead of multi-threading

**Rationale**:

- Eliminates locking overhead
- No race conditions
- Predictable performance
- Simpler codebase

**Trade-offs**:

- CPU-bound operations can block
- Solution: Multiple instances for CPU scaling

### 2. In-Memory First

**Decision**: Store all data in memory

**Rationale**:

- Sub-millisecond latency
- High throughput
- Simple architecture

**Trade-offs**:

- Memory cost
- Data loss risk (mitigated by persistence)
- Solution: Optional persistence (RDB/AOF)

### 3. Rich Data Structures

**Decision**: Support multiple data structures, not just key-value

**Rationale**:

- Reduces application complexity
- Atomic operations on structures
- Better performance for specific use cases

**Trade-offs**:

- More complex implementation
- More memory overhead
- Solution: Optimized encodings (ZipList, IntSet)

### 4. Optional Persistence

**Decision**: Persistence is optional, not mandatory

**Rationale**:

- Flexibility for different use cases
- Performance when persistence not needed
- User chooses durability level

**Trade-offs**:

- Data loss risk if not configured
- Solution: Clear documentation and defaults

### 5. Asynchronous Replication

**Decision**: Replication is asynchronous

**Rationale**:

- Master doesn't block on replica writes
- Better performance
- Replicas can be geographically distributed

**Trade-offs**:

- Potential data loss if master fails
- Solution: Acknowledge writes, Sentinel monitoring

### 6. Client-Side Sharding (Cluster)

**Decision**: Clients handle slot routing

**Rationale**:

- No proxy layer needed
- Lower latency
- Simpler cluster architecture

**Trade-offs**:

- Client complexity
- Solution: Client libraries handle routing

---

## System Limits and Constraints

### Memory Constraints

- Limited by available RAM
- Eviction policies when limit reached
- Memory fragmentation considerations

### Network Constraints

- Bandwidth for replication
- Latency for remote operations
- Connection limits

### CPU Constraints

- Single-threaded: one CPU core per instance
- CPU-bound operations can block
- Solution: Multiple instances

### Scalability

- **Vertical**: Limited by single machine
- **Horizontal**: Clustering for scale-out
- **Read scaling**: Replication
- **Write scaling**: Sharding (Cluster)

---

## Use Cases and Trade-offs

### When to Use Redis

✅ **Good For**:

- Caching
- Session storage
- Real-time analytics
- Leaderboards
- Rate limiting
- Pub/Sub messaging
- Counting/queuing

❌ **Not Ideal For**:

- Large datasets exceeding RAM
- Complex queries (joins, aggregations)
- ACID transactions across keys
- Long-term archival storage

---

## Summary

Redis is designed around these core principles:

1. **Speed First**: In-memory storage for maximum performance
2. **Simplicity**: Single-threaded, predictable behavior
3. **Flexibility**: Rich data structures for diverse use cases
4. **Durability Options**: Choose your persistence level
5. **Scalability**: Replication and clustering support

The architecture balances performance, simplicity, and flexibility, making Redis suitable for a wide range of applications requiring low-latency data access.

---

## References

- [Redis Official Documentation](https://redis.io/docs/)
- [Redis Internals](https://redis.io/docs/management/internals/)
- [Redis Persistence](https://redis.io/docs/management/persistence/)
- [Redis Cluster Specification](https://redis.io/docs/management/scaling/)
