# Infrastructure Best Practices

## Docker

### Core Rules
- Multi-stage builds to minimize image size
- Run as non-root user
- Minimal base images (alpine, distroless, slim)
- Health checks for orchestration
- `.dockerignore` to exclude unnecessary files
- Pin dependency versions (not `latest`)

### Patterns
```dockerfile
# Multi-stage build
FROM node:22-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM node:22-alpine AS runner
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/main.js"]
```

### Anti-Patterns
- Running as root
- `COPY . .` without `.dockerignore`
- `RUN apt-get install` without cleanup
- No health check
- Secrets in build args or environment

---

## AWS

### Core Rules (Well-Architected Framework)
- IAM: Least privilege, no wildcard permissions, use roles over keys
- VPC: Private subnets for backends, public for load balancers only
- Encryption: At rest (KMS) and in transit (TLS)
- Monitoring: CloudWatch alarms, X-Ray tracing, CloudTrail logging
- IaC: CDK or Terraform, never manual console changes in production

### Patterns
```yaml
# IAM least privilege
- Effect: Allow
  Action:
    - s3:GetObject
    - s3:PutObject
  Resource: arn:aws:s3:::my-bucket/uploads/*

# VPC design
Public Subnet  → ALB, NAT Gateway
Private Subnet → ECS/Lambda, RDS
Isolated Subnet → RDS (no internet)
```

### Anti-Patterns
- `Action: "*"` or `Resource: "*"`
- Hardcoded credentials
- Security groups with `0.0.0.0/0` on non-HTTP ports
- No encryption at rest
- Manual infrastructure changes

---

## PostgreSQL

### Core Rules
- Third normal form (3NF) minimum for schema design
- Indexes: B-tree (equality/range), GIN (arrays/JSONB/full-text), GiST (geometry/range)
- `EXPLAIN ANALYZE` before and after optimization
- Partitioning for tables > 100M rows
- Connection pooling (PgBouncer, Supavisor)

### Patterns
```sql
-- Proper indexing
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);
CREATE INDEX idx_posts_tags ON posts USING GIN (tags);
CREATE INDEX idx_orders_created ON orders (created_at DESC) WHERE status = 'pending';

-- Efficient pagination (keyset, not OFFSET)
SELECT * FROM posts
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Avoid N+1: use JOIN or lateral join
SELECT p.*, u.name as author_name
FROM posts p
JOIN users u ON u.id = p.author_id
WHERE p.published = true;
```

### Anti-Patterns
- No indexes on foreign keys
- `SELECT *` in production queries
- OFFSET-based pagination on large tables
- Missing `EXPLAIN ANALYZE` for slow queries
- No connection pooling

---

## Redis

### Core Rules
- Choose correct data structure (String, Hash, List, Set, Sorted Set, Stream)
- Always set TTL/expiration on cache entries
- Use pipelining for batch operations
- Pub/Sub for real-time messaging
- Lua scripts for atomic multi-step operations

### Patterns
```redis
-- Cache with TTL
SET user:123 '{"name":"John"}' EX 3600

-- Rate limiting with sorted set
ZADD rate:user:123 <timestamp> <request_id>
ZRANGEBYSCORE rate:user:123 <window_start> +inf
ZREMRANGEBYSCORE rate:user:123 -inf <window_start>

-- Distributed lock
SET lock:resource <uuid> NX EX 30
```

---

## Kafka

### Core Rules
- Partition by business key for ordering guarantees
- Consumer groups for parallel processing
- Schema registry (Avro/Protobuf) for schema evolution
- Idempotent producers (`enable.idempotence=true`)
- Monitor consumer lag

### Patterns
```
# Topic design
topic: orders.created    (partitioned by customer_id)
topic: orders.updated    (partitioned by order_id)
topic: orders.dlq        (dead letter queue)

# Consumer group config
group.id: order-processor
auto.offset.reset: earliest
enable.auto.commit: false  # manual commit after processing
max.poll.records: 100
```

### Anti-Patterns
- Random partitioning when order matters
- Auto-commit without processing guarantee
- No dead letter queue
- Unbounded consumer lag
- Messages > 1MB (use reference pattern)

---

## Airflow

### Core Rules
- Idempotent DAGs (safe to re-run)
- No heavy processing in DAG file (parsed frequently)
- XComs for small data between tasks (< 48KB)
- Sensors with timeout and poke_interval
- Retry configuration with exponential backoff

### Patterns
```python
@dag(
    schedule="@daily",
    start_date=datetime(2024, 1, 1),
    catchup=False,
    default_args={"retries": 3, "retry_delay": timedelta(minutes=5)},
)
def etl_pipeline():
    @task
    def extract(): ...

    @task
    def transform(data): ...

    @task
    def load(data): ...

    raw = extract()
    transformed = transform(raw)
    load(transformed)
```

---

## dbt

### Core Rules
- Layer structure: staging → intermediate → marts
- Incremental models for large tables
- Tests on every model (unique, not_null, relationships)
- Documentation with descriptions and column-level docs
- Use `ref()` and `source()` — never hardcode table names

### Patterns
```sql
-- Staging model (1:1 with source)
WITH source AS (
    SELECT * FROM {{ source('raw', 'orders') }}
),
renamed AS (
    SELECT
        id AS order_id,
        customer_id,
        amount_cents / 100.0 AS amount,
        created_at
    FROM source
)
SELECT * FROM renamed

-- Incremental model
{{
    config(
        materialized='incremental',
        unique_key='order_id',
        incremental_strategy='merge'
    )
}}
SELECT * FROM {{ ref('stg_orders') }}
{% if is_incremental() %}
WHERE updated_at > (SELECT max(updated_at) FROM {{ this }})
{% endif %}
```

---

## Spark

### Core Rules
- DataFrame API over RDD
- Partition data appropriately (avoid skew)
- Broadcast joins for small tables (< 100MB)
- Cache/persist intermediate results used multiple times
- Avoid UDFs when built-in functions exist

### Patterns
```python
# Broadcast join
from pyspark.sql.functions import broadcast

result = large_df.join(
    broadcast(small_df),
    on="key",
    how="left"
)

# Repartition for skewed keys
df = df.repartition(200, "partition_key")

# Window functions over self-joins
from pyspark.sql.window import Window
window = Window.partitionBy("user_id").orderBy("timestamp")
df = df.withColumn("prev_value", lag("value").over(window))
```

---

## Snowflake

### Core Rules
- Right-size warehouses (start small, scale up)
- Zero-copy cloning for dev/test environments
- Streams and tasks for change data capture
- Clustering keys for large tables (> 1TB)
- Resource monitors to control costs

### Patterns
```sql
-- Zero-copy clone
CREATE DATABASE dev_db CLONE prod_db;

-- Stream for CDC
CREATE STREAM orders_stream ON TABLE orders;

-- Task for processing
CREATE TASK process_orders
  WAREHOUSE = compute_wh
  SCHEDULE = '5 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('orders_stream')
AS
  INSERT INTO orders_processed
  SELECT * FROM orders_stream;

-- Clustering
ALTER TABLE events CLUSTER BY (event_date, event_type);
```
