# 🔴 Node.js & Express Interview Preparation — Master Level (4–6+ Years Experience)

> Senior & Lead Architect interview guide covering V8 JIT internals (Ignition & TurboFan), Hidden Classes & Inline Caches, Event Loop starvation profiling, Zero-Copy buffer pooling, Linux kernel socket tuning, Transactional Outbox + CDC, Distributed Sagas with compensating transactions, High-throughput Kafka batch consumers, OpenTelemetry observability, Piscina worker pools, and Zero-Downtime deployments.

---

## 📑 Table of Contents

- [Q01. How does V8 JIT Compilation work under the hood (Ignition Bytecode Interpreter & TurboFan Optimizing Compiler)?](#q01-how-does-v8-jit-compilation-work-under-the-hood-ignition-bytecode-interpreter--turbofan-optimizing-compiler)
- [Q02. What causes V8 Deoptimizations (Bailouts) and "Polymorphic / Megamorphic Call Sites" in hot code paths?](#q02-what-causes-v8-deoptimizations-bailouts-and-polymorphic--megamorphic-call-sites-in-hot-code-paths)
- [Q03. How do Hidden Classes (Maps) and Inline Caches (IC) work in V8, and how do you write monomorphic code?](#q03-how-do-hidden-classes-maps-and-inline-caches-ic-work-in-v8-and-how-do-you-write-monomorphic-code)
- [Q04. How do you profile and eliminate Node.js Event Loop Starvation when CPU work cannot be offloaded?](#q04-how-do-you-profile-and-eliminate-nodejs-event-loop-starvation-when-cpu-work-cannot-be-offloaded)
- [Q05. How does Node.js manage memory at the OS level (RSS vs Heap Total vs Heap Used vs External Memory)?](#q05-how-does-nodejs-manage-memory-at-the-os-level-rss-vs-heap-total-vs-heap-used-vs-external-memory)
- [Q06. How do you build a zero-copy streaming pipeline using `Buffer.allocUnsafe()`, buffer pooling, and memory re-use?](#q06-how-do-you-build-a-zero-copy-streaming-pipeline-using-bufferallocunsafe-buffer-pooling-and-memory-re-use)
- [Q07. What are the kernel socket queue dynamics (TCP SYN backlog, accept queue, `SO_REUSEPORT`) in Node.js?](#q07-what-are-the-kernel-socket-queue-dynamics-tcp-syn-backlog-accept-queue-so_reuseport-in-nodejs)
- [Q08. How do you tune Linux kernel network parameters for 100,000+ concurrent Node.js connections?](#q08-how-do-you-tune-linux-kernel-network-parameters-for-100000-concurrent-nodejs-connections)
- [Q09. How do you architect a Multi-Tenant SaaS platform in Node.js with dynamic database connection pools?](#q09-how-do-you-architect-a-multi-tenant-saas-platform-in-nodejs-with-dynamic-database-connection-pools)
- [Q10. How do you detect and eradicate complex closure retainers and prototype leaks in long-running services?](#q10-how-do-you-detect-and-eradicate-complex-closure-retainers-and-prototype-leaks-in-long-running-services)
- [Q11. How do you implement the Transactional Outbox Pattern with PostgreSQL and Kafka in Node.js?](#q11-how-do-you-implement-the-transactional-outbox-pattern-with-postgresql-and-kafka-in-nodejs)
- [Q12. How do you design and implement Distributed Sagas with Orchestration and Compensating Transactions?](#q12-how-do-you-design-and-implement-distributed-sagas-with-orchestration-and-compensating-transactions)
- [Q13. How do you build an Event Sourcing engine in Node.js with append-only event logs and snapshotting?](#q13-how-do-you-build-an-event-sourcing-engine-in-nodejs-with-append-only-event-logs-and-snapshotting)
- [Q14. How do you design a 50,000 msg/sec Kafka processing pipeline in Node.js with batch commits and rebalancing?](#q14-how-do-you-design-a-50000-msgsec-kafka-processing-pipeline-in-nodejs-with-batch-commits-and-rebalancing)
- [Q15. How do you implement OpenTelemetry distributed tracing and metrics in Node.js without adding event loop lag?](#q15-how-do-you-implement-opentelemetry-distributed-tracing-and-metrics-in-nodejs-without-adding-event-loop-lag)
- [Q16. How do you implement sliding-window distributed rate limiting across hundreds of pods using Redis Lua scripts?](#q16-how-do-you-implement-sliding-window-distributed-rate-limiting-across-hundreds-of-pods-using-redis-lua-scripts)
- [Q17. How do you architect a high-scale Webhook Delivery Engine with HMAC signing and exponential jitter retries?](#q17-how-do-you-architect-a-high-scale-webhook-delivery-engine-with-hmac-signing-and-exponential-jitter-retries)
- [Q18. How do you prevent split-brain scenarios and race conditions in multi-pod distributed cron workers?](#q18-how-do-you-prevent-split-brain-scenarios-and-race-conditions-in-multi-pod-distributed-cron-workers)
- [Q19. How do you execute zero-downtime database schema migrations using the Expand/Contract pattern in Node.js?](#q19-how-do-you-execute-zero-downtime-database-schema-migrations-using-the-expandcontract-pattern-in-nodejs)
- [Q20. How do you architect a CQRS architecture in Node.js with eventual consistency and read model projections?](#q20-how-do-you-architect-a-cqrs-architecture-in-nodejs-with-eventual-consistency-and-read-model-projections)
- [Q21. How do you build a high-performance native addon using Node-API (N-API) and C++ or Rust?](#q21-how-do-you-build-a-high-performance-native-addon-using-node-api-n-api-and-c-or-rust)
- [Q22. How do you profile Node.js production performance using Linux `perf`, flamegraphs, and eBPF?](#q22-how-do-you-profile-nodejs-production-performance-using-linux-perf-flamegraphs-and-ebpf)
- [Q23. How do you handle graceful socket draining and connection migration during rolling updates in Kubernetes?](#q23-how-do-you-handle-graceful-socket-draining-and-connection-migration-during-rolling-updates-in-kubernetes)
- [Q24. How do you implement Zero-Trust mTLS and dynamic certificate rotation in Node.js internal microservices?](#q24-how-do-you-implement-zero-trust-mtls-and-dynamic-certificate-rotation-in-nodejs-internal-microservices)
- [Q25. How do you build an enterprise dynamic Feature Flagging engine with zero-latency evaluation?](#q25-how-do-you-build-an-enterprise-dynamic-feature-flagging-engine-with-zero-latency-evaluation)
- [Q26. How do you implement high-performance JSON serialization using `fast-json-stringify` or Protocol Buffers?](#q26-how-do-you-implement-high-performance-json-serialization-using-fast-json-stringify-or-protocol-buffers)
- [Q27. How do you design an API Idempotency layer in Node.js with distributed locks and TTL cache envelopes?](#q27-how-do-you-design-an-api-idempotency-layer-in-nodejs-with-distributed-locks-and-ttl-cache-envelopes)
- [Q28. How do you design a thread pool manager with Piscina and Worker Threads for CPU-bound microservices?](#q28-how-do-you-design-a-thread-pool-manager-with-piscina-and-worker-threads-for-cpu-bound-microservices)
- [Q29. How do you handle Poison Pills, Kafka consumer group rebalances, and consumer lag alerts in production?](#q29-how-do-you-handle-poison-pills-kafka-consumer-group-rebalances-and-consumer-lag-alerts-in-production)
- [Q30. How do you design a Resilient Multi-Region Active-Active backend in Node.js with conflict resolution?](#q30-how-do-you-design-a-resilient-multi-region-active-active-backend-in-nodejs-with-conflict-resolution)
- [Q31. How do you build a custom HTTP/2 and gRPC server in Node.js with multiplexed streaming?](#q31-how-do-you-build-a-custom-http2-and-grpc-server-in-nodejs-with-multiplexed-streaming)
- [Q32. What are the subtle differences and pitfalls between Node.js Fastify internals and Express internals under high load?](#q32-what-are-the-subtle-differences-and-pitfalls-between-nodejs-fastify-internals-and-express-internals-under-high-load)
- [Q33. How do you implement Contract Testing with Pact across Node.js microservices in CI/CD?](#q33-how-do-you-implement-contract-testing-with-pact-across-nodejs-microservices-in-cicd)
- [Q34. How do you build a plugin-based Microkernel architecture in Node.js allowing dynamic module hot-reloading?](#q34-how-do-you-build-a-plugin-based-microkernel-architecture-in-nodejs-allowing-dynamic-module-hot-reloading)

---

### Q01. How does V8 JIT Compilation work under the hood (Ignition Bytecode Interpreter & TurboFan Optimizing Compiler)?

#### Answer:
V8 uses a tiered execution pipeline (plus the mid-tier **Sparkplug** / **Maglev** compilers in modern V8) to balance fast startup with peak throughput:
1. **Parser**: Tokenizes JS source into an AST.
2. **Ignition (Interpreter)**: Compiles AST to compact register-based bytecode so execution begins immediately without waiting for machine-code compilation, while recording **Type Feedback Vectors** at call/property sites.
3. **Maglev & TurboFan (Optimizing Compilers)**: When a function becomes "hot", V8 speculatively compiles bytecode to native machine code assuming observed types (e.g., always 31-bit Smi integers).
4. **Deoptimization (Bailout)**: If an unexpected type arrives, a runtime guard fails and V8 discards the optimized frame, falling back to Ignition bytecode.

#### Example:
```bash
# Inspect V8 TurboFan optimization & deoptimization traces in Node.js
node --trace-opt --trace-deopt app.js
```

---

### Q02. What causes V8 Deoptimizations (Bailouts) and "Polymorphic / Megamorphic Call Sites" in hot code paths?

#### Answer:
V8 attaches **Inline Caches (IC)** to property accesses and function call sites:
- **Monomorphic (1 Hidden Class)**: Fastest; TurboFan inlines direct memory offset loads (`mov rax, [rbx+16]`).
- **Polymorphic (2–4 Hidden Classes)**: Generates a small linear check branch.
- **Megamorphic (5+ Hidden Classes)**: Exhausts the IC; V8 falls back to a global hash lookup table, hurting hot loops by 5x–20x.
- **Common Bailout Triggers**: Mixing `number` and `string` arguments, passing `undefined`/sparse array holes (`Holey Elements`), or `try/catch` / dynamic `arguments` mutations in older code.

#### Example:
```javascript
// Monomorphic hot helper vs Megamorphic trap
function sumCoords(point) {
  return point.x + point.y;
}

// Keep object shapes identical (same keys in same order) so `sumCoords` stays Monomorphic:
class Point {
  constructor(x, y) { this.x = x; this.y = y; }
}
sumCoords(new Point(1, 2));
sumCoords(new Point(3, 4));
```

---

### Q03. How do Hidden Classes (Maps) and Inline Caches (IC) work in V8, and how do you write monomorphic code?

#### Answer:
JavaScript objects are dynamic dictionaries, but V8 creates internal C++ structs called **Hidden Classes (Maps)** to track object layout:
- If properties are added in different orders, V8 creates distinct hidden classes.
- **Best Practice for Monomorphic Code**: Always initialize all properties in the constructor in the **exact same order**, and never use `delete obj.prop` (which turns the object into a slow hash dictionary).

#### Example:
```javascript
// Monomorphic: Same hidden class transition
function Point(x, y) {
  this.x = x;
  this.y = y;
}

const p1 = new Point(1, 2);
const p2 = new Point(3, 4);

// ANTI-PATTERN (Megamorphic / Deoptimized):
const objA = {}; objA.x = 1; objA.y = 2;
const objB = {}; objB.y = 2; objB.x = 1; // Different transition tree!
```

---

### Q04. How do you profile and eliminate Node.js Event Loop Starvation when CPU work cannot be offloaded?

#### Answer:
When computational tasks cannot be offloaded to worker threads, break large loops into chunked micro-tasks using `setImmediate()` to interleave I/O events between CPU slices.

#### Example:
```javascript
function processMillions(items, chunkSize = 1000) {
  return new Promise((resolve) => {
    let index = 0;

    function step() {
      const end = Math.min(index + chunkSize, items.length);
      for (; index < end; index++) {
        // CPU work on items[index]
      }

      if (index < items.length) {
        // Yield control back to the Event Loop to handle I/O
        setImmediate(step);
      } else {
        resolve();
      }
    }

    step();
  });
}
```

---

### Q05. How does Node.js manage memory at the OS level (RSS vs Heap Total vs Heap Used vs External Memory)?

#### Answer:
- `process.memoryUsage()` metrics:
  1. **`rss` (Resident Set Size)**: Total memory allocated for the process in physical RAM (includes code segment, stack, V8 heap, and off-heap buffers).
  2. **`heapTotal`**: Total size allocated for the V8 engine heap.
  3. **`heapUsed`**: Actual memory occupied by JavaScript variables, objects, and closures.
  4. **`external`**: Memory bound to C++ objects managed outside V8 (e.g. Node.js `Buffer` instances).
  5. **`arrayBuffers`**: Memory allocated for `ArrayBuffer` and `SharedArrayBuffer`.

---

### Q06. How do you build a zero-copy streaming pipeline using `Buffer.allocUnsafe()`, buffer pooling, and memory re-use?

#### Answer:
`Buffer.alloc(n)` zeros out memory before returning it. `Buffer.allocUnsafe(n)` skips zero-filling, allocating raw memory instantaneously. In network servers handling gigabytes of throughput, reusing pooled buffers eliminates garbage collection churn.

#### Example:
```javascript
class MemoryPool {
  constructor(bufferSize = 65536, poolSize = 100) {
    this.bufferSize = bufferSize;
    this.pool = Array.from({ length: poolSize }, () => Buffer.allocUnsafe(bufferSize));
  }

  acquire() {
    return this.pool.pop() || Buffer.allocUnsafe(this.bufferSize);
  }

  release(buf) {
    if (this.pool.length < 100) {
      this.pool.push(buf);
    }
  }
}
```

---

### Q07. What are the kernel socket queue dynamics (TCP SYN backlog, accept queue, `SO_REUSEPORT`) in Node.js?

#### Answer:
- When a client connects:
  1. Sends `SYN` $\rightarrow$ Kernel places connection in **SYN Queue** (half-open).
  2. Handshake completes $\rightarrow$ Kernel moves connection to **Accept Queue** (backlog).
  3. Node.js calls `uv__accept()` to pull from Accept Queue.
- If the Node.js event loop blocks, the Accept Queue fills up, and incoming clients experience `ECONNREFUSED` or connect timeouts.
- `SO_REUSEPORT`: Allows multiple independent Node processes to bind to the exact same port, letting the Linux kernel distribute connections evenly across processes at the network layer.

---

### Q08. How do you tune Linux kernel network parameters for 100,000+ concurrent Node.js connections?

#### Answer:
In `/etc/sysctl.conf`:
```ini
# Increase socket listen backlog
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# Enlarge local ephemeral port range
net.ipv4.ip_local_port_range = 1024 65535

# Fast TCP connection reuse
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15

# File descriptor limits in /etc/security/limits.conf
* soft nofile 1000000
* hard nofile 1000000
```

---

### Q09. How do you architect a Multi-Tenant SaaS platform in Node.js with dynamic database connection pools?

#### Answer:
Maintain an in-memory cache of tenant connection pools keyed by tenant ID, backed by an LRU eviction strategy to prevent file descriptor exhaustion.

#### Example:
```javascript
const { Pool } = require('pg');

class TenantConnectionManager {
  constructor() {
    this.pools = new Map();
  }

  getPool(tenantId) {
    if (this.pools.has(tenantId)) {
      return this.pools.get(tenantId);
    }

    const pool = new Pool({
      connectionString: `postgres://user:pass@db.internal:5432/tenant_${tenantId}`,
      max: 10,
      idleTimeoutMillis: 30000,
    });

    this.pools.set(tenantId, pool);
    return pool;
  }
}
```

---

### Q10. How do you detect and eradicate complex closure retainers and prototype leaks in long-running services?

#### Answer:
1. Capture core dumps via `gcore <pid>` or `v8.writeHeapSnapshot()`.
2. Inspect the **Retainer Tree** in DevTools: look for closures capturing the outer scope variable `req` or `res`.
3. Eradicate leaks by explicitly assigning `null` to captured large variables (`largeData = null`) when done, and decoupling event listeners on response finish.

---

### Q11. How do you implement the Transactional Outbox Pattern with PostgreSQL and Kafka in Node.js?

#### Answer:
To guarantee at-least-once message delivery without distributed two-phase commits:
1. Persist the domain entity AND an outbox message inside the **same atomic database transaction**.
2. A Change Data Capture (CDC) tool (Debezium) or a dedicated polling worker reads the outbox table and streams events to Kafka.

#### Example:
```javascript
async function createOrderWithOutbox(client, orderData) {
  await client.query('BEGIN');
  try {
    const orderRes = await client.query(
      'INSERT INTO orders (customer_id, amount) VALUES ($1, $2) RETURNING id',
      [orderData.customerId, orderData.amount]
    );

    const orderId = orderRes.rows[0].id;

    // Outbox record in same transaction
    await client.query(
      'INSERT INTO outbox (aggregate_type, aggregate_id, event_type, payload) VALUES ($1, $2, $3, $4)',
      ['Order', orderId, 'OrderCreated', JSON.stringify({ orderId, ...orderData })]
    );

    await client.query('COMMIT');
    return orderId;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  }
}
```

---

### Q12. How do you design and implement Distributed Sagas with Orchestration and Compensating Transactions?

#### Answer:
In a multi-service transaction:
- The **Orchestrator** coordinates each step.
- If Step 3 fails, the Orchestrator invokes **Compensating Transactions** in reverse order (e.g. `releaseInventory()` and `refundPayment()`).

#### Example:
```javascript
class OrderSagaOrchestrator {
  async execute(order) {
    try {
      await paymentService.charge(order.id, order.amount);
      await inventoryService.reserve(order.id, order.items);
      await shipmentService.createShipment(order.id);
    } catch (error) {
      console.error('Saga step failed, triggering rollback compensating actions...');
      await inventoryService.release(order.id).catch(console.error);
      await paymentService.refund(order.id, order.amount).catch(console.error);
      throw error;
    }
  }
}
```

---

### Q13. How do you build an Event Sourcing engine in Node.js with append-only event logs and snapshotting?

#### Answer:
Instead of overwriting mutable row columns, persist an immutable sequence of domain events (`OrderCreated`, `ItemAdded`, `OrderPaid`) keyed by `(aggregate_id, version)` with a `UNIQUE (aggregate_id, version)` constraint for optimistic concurrency. Periodically save a **Snapshot** every $N$ events so rehydrating an aggregate replays only deltas since the last snapshot.

#### Example:
```javascript
async function appendEvent(db, aggregateId, expectedVersion, event) {
  await db.query(
    `INSERT INTO domain_events (aggregate_id, version, type, payload)
     VALUES ($1, $2, $3, $4)`,
    [aggregateId, expectedVersion + 1, event.type, JSON.stringify(event.payload)]
  ); // Fails with unique_violation (23505) on concurrent conflicting writes
}
```

---

### Q14. How do you design a 50,000 msg/sec Kafka processing pipeline in Node.js with batch commits and rebalancing?

#### Answer:
Use `kafkajs` `eachBatch` instead of `eachMessage` to avoid per-message offset commit roundtrips:
1. Process records inside the batch with bounded concurrency (`p-limit`).
2. Call `resolveOffset(message.offset)` incrementally and `heartbeat()` periodically during slow batches so the broker does not evict the consumer and trigger a stop-the-world rebalance.
3. Commit offsets at batch boundaries (`commitOffsetsIfNecessary()`).

#### Example:
```javascript
await consumer.run({
  eachBatchAutoResolve: false,
  eachBatch: async ({ batch, resolveOffset, heartbeat, commitOffsetsIfNecessary, isRunning }) => {
    for (const message of batch.messages) {
      if (!isRunning()) break;
      await handleEvent(JSON.parse(message.value.toString()));
      resolveOffset(message.offset);
      await heartbeat();
    }
    await commitOffsetsIfNecessary();
  },
});
```

---

### Q15. How do you implement OpenTelemetry distributed tracing and metrics in Node.js without adding event loop lag?

#### Answer:
1. Preload instrumentation before any application imports (`node --import ./tracing.mjs server.js` in ESM or `--require` in CJS) so `http`, `pg`, and `ioredis` auto-instrument cleanly.
2. Always use **`BatchSpanProcessor`** (never `SimpleSpanProcessor`) with bounded `maxQueueSize` and non-blocking OTLP gRPC/HTTP export intervals.
3. Configure head-based or tail-based trace sampling (e.g., 5–10% on healthy `200` routes, 100% on `5xx` errors).

#### Example:
```javascript
// tracing.js — loaded before server.js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

---

### Q16. How do you implement sliding-window distributed rate limiting across hundreds of pods using Redis Lua scripts?

#### Answer:
Fixed window counters allow double the permitted burst rate at boundary transitions. 
Use a Redis **Sorted Set (ZSET)** executed in an atomic Lua script:

```lua
-- ARGV[1]: now (timestamp), ARGV[2]: window (ms), ARGV[3]: limit
local key = KEYS[1]
local now = tonumber(ARGV[1])
local clearBefore = now - tonumber(ARGV[2])

redis.call('ZREMRANGEBYSCORE', key, 0, clearBefore)
local count = redis.call('ZCARD', key)

if count < tonumber(ARGV[3]) then
  redis.call('ZADD', key, now, now)
  redis.call('EXPIRE', key, math.ceil(tonumber(ARGV[2]) / 1000))
  return 1 -- Allowed
else
  return 0 -- Throttled
end
```

---

### Q17. How do you architect a high-scale Webhook Delivery Engine with HMAC signing and exponential jitter retries?

#### Answer:
1. Sign outgoing JSON bodies using HMAC-SHA256 (`crypto.createHmac('sha256', secret)`) and include a timestamp header (`X-Webhook-Timestamp`) so receivers can reject replay attacks older than 5 minutes.
2. Enqueue deliveries in BullMQ with **full jitter exponential backoff** (`Math.random() * baseDelay * 2 ** attempt`) to prevent retry storms when a customer endpoint recovers.
3. Track consecutive endpoint failures in Redis to trip a per-tenant circuit breaker.

#### Example:
```javascript
const crypto = require('node:crypto');

function signWebhookPayload(secret, timestamp, rawBody) {
  const signature = crypto
    .createHmac('sha256', secret)
    .update(`${timestamp}.${rawBody}`)
    .digest('hex');
  return `t=${timestamp},v1=${signature}`;
}
```

---

### Q18. How do you prevent split-brain scenarios and race conditions in multi-pod distributed cron workers?

#### Answer:
Running `node-cron` in-process across 10 Kubernetes pods triggers every job 10 times simultaneously.
- **Remedies**:
  1. Acquire a **PostgreSQL Advisory Lock** (`pg_try_advisory_lock(lockId)`) or Redis lock with TTL before executing.
  2. Better yet, offload scheduling to a single **Kubernetes `CronJob`** or BullMQ repeatable job queue with unique `jobId` deduplication.

#### Example:
```javascript
async function runSingletonJob(pool, lockId, taskFn) {
  const client = await pool.connect();
  try {
    const { rows } = await client.query('SELECT pg_try_advisory_lock($1) AS acquired', [lockId]);
    if (!rows[0].acquired) return; // Another pod holds the lock
    await taskFn();
  } finally {
    await client.query('SELECT pg_advisory_unlock($1)', [lockId]).catch(() => {});
    client.release();
  }
}
```

---

### Q19. How do you execute zero-downtime database schema migrations using the Expand/Contract pattern in Node.js?

#### Answer:
Direct destructive DDL (`RENAME COLUMN` or `DROP COLUMN`) breaks running `v1` pods during rolling deployments.
1. **Expand**: Add the new nullable column (`mobile_number`); deploy code writing to **both** `phone` and `mobile_number`, reading `COALESCE(mobile_number, phone)`.
2. **Backfill**: Batch-copy historical rows in small chunks (1,000 rows/tx) to avoid table locks and replication lag.
3. **Switch & Contract**: Deploy code reading/writing only `mobile_number`; once `v1` pods terminate, drop `phone`.

#### Example:
```sql
-- Phase 1 (Expand): safe additive migration with zero table rewrite
ALTER TABLE users ADD COLUMN mobile_number VARCHAR(32);

-- Phase 2 (Backfill in batches):
UPDATE users SET mobile_number = phone WHERE id BETWEEN 1 AND 5000 AND mobile_number IS NULL;
```

---

### Q20. How do you architect a CQRS architecture in Node.js with eventual consistency and read model projections?

#### Answer:
Separate the **Command (Write) Model** (normalized PostgreSQL enforcing strict ACID invariants) from **Query (Read) Models** (denormalized views in Elasticsearch, Redis, or read-optimized Postgres tables). Domain events emitted via the Outbox stream to worker projectors that update read models asynchronously and idempotently using `event.version`.

#### Example:
```javascript
async function projectOrderSummary(readDb, event) {
  await readDb.collection('order_summaries').updateOne(
    { _id: event.orderId, version: { $lt: event.version } }, // Idempotent version guard
    { $set: { status: event.status, updatedAt: event.occurredAt, version: event.version } },
    { upsert: true }
  );
}
```

---

### Q21. How do you build a high-performance native addon using Node-API (N-API) and C++ or Rust?

#### Answer:
Use **Node-API (N-API)** via `napi-rs` (Rust) or `node-addon-api` (C++). Unlike legacy V8 NAN addons, Node-API provides an **ABI-stable** C interface so compiled `.node` binaries continue working across major Node.js upgrades without recompilation. Offload heavy CPU work onto `AsyncWorker` / `tokio` threads so the JS event loop remains unblocked.

#### Example:
```rust
// napi-rs Rust addon compiled to .node binary
use napi_derive::napi;

#[napi]
pub fn fast_checksum(input: &[u8]) -> u32 {
  input.iter().fold(0u32, |acc, &b| acc.wrapping_add(b as u32))
}
```

---

### Q22. How do you profile Node.js production performance using Linux `perf`, flamegraphs, and eBPF?

#### Answer:
Start Node.js with `--interpreted-frames-native-stack` (or `--perf-basic-prof` on older Node) so Linux `perf` resolves JS function symbols alongside C++ V8/libuv/kernel frames:
1. Record stacks at 99Hz (`perf record -F 99 -p <pid> -g -- sleep 30`).
2. Collapse stacks and render an SVG Flamegraph (`stackcollapse-perf.pl | flamegraph.pl`).
3. Use **eBPF (`offcputime` / `tcplife`)** to pinpoint off-CPU kernel/I-O stalls without significant overhead.

#### Example:
```bash
node --interpreted-frames-native-stack server.js &
perf record -F 99 -p $! -g -- sleep 30
perf script > out.perf
```

---

### Q23. How do you handle graceful socket draining and connection migration during rolling updates in Kubernetes?

#### Answer:
When Kubernetes sends `SIGTERM`, `kube-proxy` updates iptables asynchronously — new requests can still arrive for 2–5 seconds after `SIGTERM`!
1. Mark `/healthz/readiness` unhealthy (`503`) immediately.
2. Wait a brief `preStop` / drain delay (e.g., 5s) before calling `server.close()` (and `server.closeIdleConnections()` in Node 18.2+), or let `keepAliveTimeout` expire cleanly.
3. Close DB/Redis pools only after HTTP requests finish draining, with a hard safety timeout before `SIGKILL`.

#### Example:
```javascript
let isShuttingDown = false;
app.get('/healthz/readiness', (_req, res) =>
  res.status(isShuttingDown ? 503 : 200).send(isShuttingDown ? 'DRAINING' : 'OK')
);

process.on('SIGTERM', () => {
  isShuttingDown = true;
  setTimeout(() => {
    server.close(async () => {
      await dbPool.end();
      process.exit(0);
    });
  }, 5000);
});
```

---

### Q24. How do you implement Zero-Trust mTLS and dynamic certificate rotation in Node.js internal microservices?

#### Answer:
Require mutual TLS (`requestCert: true`, `rejectUnauthorized: true`, trusted internal `ca`) on internal `https.createServer` / gRPC services so every caller proves cryptographic identity via SPIFFE/X.509 client certs. Watch mounted secret files (`fs.watch` / rotation interval) and call `server.setSecureContext({ key, cert, ca })` to rotate certificates seamlessly in memory with zero dropped connections.

#### Example:
```javascript
const https = require('node:https');
const fs = require('node:fs');

const server = https.createServer({
  key: fs.readFileSync('/certs/tls.key'),
  cert: fs.readFileSync('/certs/tls.crt'),
  ca: fs.readFileSync('/certs/ca.crt'),
  requestCert: true,
  rejectUnauthorized: true,
}, app);

function reloadCerts() {
  server.setSecureContext({
    key: fs.readFileSync('/certs/tls.key'),
    cert: fs.readFileSync('/certs/tls.crt'),
    ca: fs.readFileSync('/certs/ca.crt'),
  });
}
```

---

### Q25. How do you build an enterprise dynamic Feature Flagging engine with zero-latency evaluation?

#### Answer:
Never make synchronous per-request HTTP calls to a feature flag provider. Maintain an in-memory ruleset pushed via **SSE / WebSocket streaming** (or fast local Redis pub-sub), and evaluate percentage rollouts deterministically using a fast hash (`SHA-256` / MurmurHash3) of `(flagKey + userId)` in $<1\mu\text{s}$.

#### Example:
```javascript
const crypto = require('node:crypto');

function isEnabledForUser(flagKey, userId, rolloutPercent) {
  const hash = crypto.createHash('sha256').update(`${flagKey}:${userId}`).digest();
  const bucket = hash.readUInt32BE(0) % 100;
  return bucket < rolloutPercent;
}
```

---

### Q26. How do you implement high-performance JSON serialization using `fast-json-stringify` or Protocol Buffers?

#### Answer:
Standard `JSON.stringify` traverses objects dynamically via V8.
`fast-json-stringify` precompiles JSON schemas into static C++ string concatenations, achieving 2x–3x higher throughput for large API payloads.

#### Example:
```javascript
const fastJson = require('fast-json-stringify');

const stringify = fastJson({
  title: 'UserSchema',
  type: 'object',
  properties: {
    id: { type: 'integer' },
    name: { type: 'string' },
  },
});

// Up to 3x faster than JSON.stringify({ id: 1, name: 'Alice' })
const json = stringify({ id: 1, name: 'Alice' });
```

---

### Q27. How do you design an API Idempotency layer in Node.js with distributed locks and TTL cache envelopes?

#### Answer:
Using Redis atomic `SET ... NX EX` + Express middleware:
1. Acquire lock: `SET idempotency:<key> "LOCKED" NX EX 30`.
2. If not acquired: inspect existing key; if `"LOCKED"`, return `409 Conflict` (concurrent duplicate in flight); if JSON envelope exists, replay cached `{ status, body }` immediately.
3. If acquired: execute handler, store serialized response envelope in Redis with 24h TTL (`SET idempotency:<key> <json> EX 86400`), and return.

#### Example:
```javascript
async function idempotencyMiddleware(req, res, next) {
  const key = req.get('Idempotency-Key');
  if (!key) return res.status(400).json({ error: 'Missing Idempotency-Key' });

  const redisKey = `idem:${req.user.id}:${key}`;
  const locked = await redis.set(redisKey, JSON.stringify({ status: 'LOCKED' }), 'NX', 'EX', 30);
  if (!locked) {
    const cached = JSON.parse(await redis.get(redisKey));
    if (cached.status === 'LOCKED') return res.status(409).json({ error: 'Request in flight' });
    return res.status(cached.statusCode).json(cached.body);
  }
  const origJson = res.json.bind(res);
  res.json = (body) => {
    redis.set(redisKey, JSON.stringify({ statusCode: res.statusCode, body }), 'EX', 86400);
    return origJson(body);
  };
  next();
}
```

---

### Q28. How do you design a thread pool manager with Piscina and Worker Threads for CPU-bound microservices?

#### Answer:
**Piscina** is an efficient worker thread pool implementation with work-stealing scheduling, fixed queue bounds (`maxQueue`), and automatic `AbortController` task cancellation.

#### Example:
```javascript
const Piscina = require('piscina');
const path = require('path');

const pool = new Piscina({
  filename: path.resolve(__dirname, 'worker-task.js'),
  minThreads: 4,
  maxThreads: 16,
  maxQueue: 1000, // Backpressure: reject early instead of OOMing under spike load
});

async function computeHeavyTask(data, signal) {
  return pool.run(data, { signal });
}
```

---

### Q29. How do you handle Poison Pills, Kafka consumer group rebalances, and consumer lag alerts in production?

#### Answer:
- **Poison Pill**: A malformed payload or deterministic business error crashes the consumer in an infinite retry loop, stalling the entire partition. Catch unrecoverable errors after $N$ retries, publish `{ originalTopic, offset, error, payload }` to a **Dead Letter Queue (DLQ)**, and advance/commit the offset so healthy messages continue flowing.
- **Consumer Lag**: Export `logEndOffset - committedOffset` per partition to Prometheus and alert when lag grows monotonically.

#### Example:
```javascript
async function processWithDlq(producer, topic, message, handler) {
  try {
    await handler(message);
  } catch (err) {
    await producer.send({
      topic: `${topic}.dlq`,
      messages: [{
        key: message.key,
        value: message.value,
        headers: { 'x-error': Buffer.from(err.message) },
      }],
    });
  }
}
```

---

### Q30. How do you design a Resilient Multi-Region Active-Active backend in Node.js with conflict resolution?

#### Answer:
1. Deploy stateless Node.js APIs across multiple regions (`us-east`, `eu-west`, `ap-south`) behind Anycast / GeoDNS health-checked routing.
2. Back them with globally replicated databases (CockroachDB, Spanner, or DynamoDB Global Tables).
3. Resolve concurrent cross-region edits via **Hybrid Logical Clocks (HLC) Last-Write-Wins**, **CRDTs**, or idempotent append-only ledgers (never rely on raw local wall-clock `Date.now()` across regions due to NTP skew).

#### Example:
```javascript
// Deterministic Last-Write-Wins merge using (hlcTimestamp, regionId) tie-breaker
function resolveConflict(local, remote) {
  if (remote.hlc > local.hlc) return remote;
  if (remote.hlc === local.hlc && remote.regionId > local.regionId) return remote;
  return local;
}
```

---

### Q31. How do you build a custom HTTP/2 and gRPC server in Node.js with multiplexed streaming?

#### Answer:
Use Node's native `node:http2` module or `@grpc/grpc-js`:
- HTTP/2 multiplexes hundreds of concurrent bi-directional streams over one persistent TCP+TLS socket without application-layer head-of-line blocking, using HPACK header compression.
- gRPC adds Protocol Buffers binary framing and streaming RPC contracts (`server-streaming`, `client-streaming`, `bidi-streaming`).

#### Example:
```javascript
const http2 = require('node:http2');
const fs = require('node:fs');

const server = http2.createSecureServer({
  key: fs.readFileSync('server.key'),
  cert: fs.readFileSync('server.crt'),
});

server.on('stream', (stream, headers) => {
  stream.respond({ 'content-type': 'application/json', ':status': 200 });
  stream.end(JSON.stringify({ path: headers[':path'], protocol: 'h2' }));
});
server.listen(8443);
```

---

### Q32. What are the subtle differences and pitfalls between Node.js Fastify internals and Express internals under high load?

#### Answer:
- **Routing**: Fastify uses `find-my-way` (Radix Tree, $O(k)$ path length); Express uses a linear layer stack ($O(n)$ regex iteration).
- **Serialization**: Fastify compiles `fast-json-stringify` serializers from JSON Schema; Express calls generic `JSON.stringify()`.
- **Pitfalls**: Returning a value in an `async` Fastify handler AND calling `reply.send()` causes `FST_ERR_REP_ALREADY_SENT`, and Express middleware adapters (`@fastify/middie`) add overhead and break if middleware mutates Node `res` after headers flush.

#### Example:
```javascript
// Fastify schema-accelerated route (validates input & compiles fast response serializer)
fastify.get('/users/:id', {
  schema: {
    response: { 200: { type: 'object', properties: { id: { type: 'string' }, name: { type: 'string' } } } },
  },
}, async (req) => ({ id: req.params.id, name: 'Ada' }));
```

---

### Q33. How do you implement Contract Testing with Pact across Node.js microservices in CI/CD?

#### Answer:
Consumer-Driven Contract Testing prevents integration regressions without fragile end-to-end staging environments:
1. Consumer service tests define expected HTTP/Kafka request & response schemas via `@pact-foundation/pact`, generating a `.json` contract uploaded to a **Pact Broker**.
2. Provider service CI pulls all consumer contracts and replays them against local provider controllers + `can-i-deploy` check before production release.

#### Example:
```javascript
// Consumer Pact test snippet
await provider
  .given('user 42 exists')
  .uponReceiving('a request for user 42')
  .withRequest({ method: 'GET', path: '/users/42' })
  .willRespondWith({ status: 200, body: { id: 42, email: 'ada@example.com' } });
```

---

### Q34. How do you build a plugin-based Microkernel architecture in Node.js allowing dynamic module hot-reloading?

#### Answer:
A microkernel core exposes typed extension hooks (`registerRoutes`, `onEvent`) and a lifecycle interface (`init()`, `dispose()`). For CJS hot-reloading in controlled dev/plugin sandboxes, call `dispose()` to clean listeners/timers, remove the entry from `require.cache`, and re-import; in ESM, append a cache-busting query string (`await import(\`\${fileUrl}?v=\${Date.now()}\`)`) while bounding reloads to avoid ESM module-graph memory leaks.

#### Example:
```javascript
class Microkernel {
  constructor() { this.plugins = new Map(); }

  async loadPlugin(name, entryPath) {
    const prev = this.plugins.get(name);
    if (prev?.dispose) await prev.dispose();
    const resolved = require.resolve(entryPath);
    delete require.cache[resolved];
    const plugin = require(resolved);
    await plugin.init(this);
    this.plugins.set(name, plugin);
  }
}
```
