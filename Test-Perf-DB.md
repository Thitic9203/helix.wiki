# `/helix test-perf-db` — Database Performance Analysis

> **Tier 3 — Non-Functional: Performance Efficiency** · ISO 25010 · Requires a running environment · Not part of `/helix full`

## Purpose

80% of real-world API performance problems originate in the database. Missing indexes, N+1 query patterns, and unanalyzed slow queries are the most common and highest-leverage places to look when latency is high. `/helix test-perf-db` systematically identifies every slow query, explains its execution plan, detects N+1 patterns in ORM logs, and recommends the specific indexes to create — using only built-in database tools, no paid APM required.

---

## What It Does

1. **Detects DB type** from `package.json`, `.env`, and config files
2. **Enables slow query logging** (> 100ms threshold) temporarily
3. **Finds top slow queries** from `pg_stat_statements` or `performance_schema`
4. **Runs `EXPLAIN ANALYZE`** on every slow query — reads the execution plan
5. **Scans ORM logs** for N+1 patterns
6. **Analyzes indexes** — finds missing indexes AND unused indexes
7. **Checks connection pool** sizing and current usage
8. **Creates indexes** with `CONCURRENTLY` to avoid write-blocking
9. **Reports** with specific before/after latency estimates

---

## Knowledge Base

| File | What It Covers | Primary Sources |
|------|---------------|-----------------|
| `db-perf-patterns.md` | EXPLAIN ANALYZE output interpretation guide, index decision matrix (when to add B-tree vs partial index vs composite), N+1 ORM fix patterns for Prisma/TypeORM/Sequelize, connection pool sizing formula | [Use The Index, Luke — Markus Winand](https://use-the-index-luke.com/) · [PostgreSQL: EXPLAIN Documentation](https://www.postgresql.org/docs/current/sql-explain.html) · [Martin Fowler: Patterns of Enterprise Application Architecture (Repository, Data Mapper — N+1)](https://www.martinfowler.com/books/eaa.html) · [High Performance MySQL — Schwartz, Zaitsev, Tkachenko](https://www.oreilly.com/library/view/high-performance-mysql/9781492080503/) |

---

## Key Concepts

### EXPLAIN ANALYZE — Reading the Output
`EXPLAIN ANALYZE` shows the query planner's chosen execution path and actual runtime statistics:

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT u.*, p.* FROM users u
JOIN posts p ON p.user_id = u.id
WHERE u.status = 'active'
ORDER BY p.created_at DESC;
```

**Critical signals to look for:**

| Node Type | Meaning | Action |
|-----------|---------|--------|
| `Seq Scan` on large table | No index, full table scan | Add index |
| `Nested Loop` with many iterations | Potential N+1 | Review ORM query |
| `Sort` on large result | No index on ORDER BY column | Add index on sort column |
| `actual rows >> estimated rows` | Stale statistics | Run `ANALYZE tablename` |
| Very high `cost` | Expensive operation | Optimize query structure |

Source: [Use The Index, Luke — Execution Plans](https://use-the-index-luke.com/sql/explain-plan/postgresql/operations)

### N+1 Query Pattern
The N+1 problem is named for the pattern it creates: 1 query to fetch N records, then N more queries to fetch related data:

```
Query: SELECT * FROM users LIMIT 10           → 1 query
Query: SELECT * FROM posts WHERE user_id = 1  → ┐
Query: SELECT * FROM posts WHERE user_id = 2  →  10 more queries = N+1
...                                           → ┘
```

**Fix — Eager Loading:**
```typescript
// ❌ N+1
const users = await User.findAll();
for (const user of users) {
  user.posts = await Post.findAll({ where: { userId: user.id } });
}

// ✅ JOIN in one query
const users = await User.findAll({ include: [{ model: Post }] });
```

Source: Martin Fowler's Patterns of Enterprise Application Architecture — this pattern is documented under "Lazy Load" anti-patterns.

### Index Strategy

**When to add an index:**
- Column appears in `WHERE`, `ORDER BY`, or `JOIN ON` clauses
- Table has more than ~1000 rows
- `EXPLAIN ANALYZE` shows `Seq Scan` with high row counts

**When NOT to add an index:**
- Table is very small (< 1000 rows)
- Column has very low cardinality (e.g., boolean flag with 95% `true`)
- Table has heavy write volume — indexes slow down `INSERT`/`UPDATE`

**Always create with CONCURRENTLY** on PostgreSQL (avoids locking the table for writes during index build):
```sql
CREATE INDEX CONCURRENTLY idx_users_status
ON users(status)
WHERE status = 'active';  -- partial index when filtering specific values
```

### Connection Pool Sizing Formula
Based on PostgreSQL guidelines (Depesz, PgBouncer docs):
```
Pool size ≈ (CPU cores × 2) + effective_io_concurrency
```
For a 4-core server with SSDs: `(4 × 2) + 4 = 12 connections`

Symptom of undersized pool: `pg_stat_activity` shows many connections in `idle in transaction` or `waiting` state.

---

## Supported Databases

| Database | Slow Query Tool | EXPLAIN Command |
|----------|----------------|-----------------|
| PostgreSQL | `pg_stat_statements` | `EXPLAIN (ANALYZE, BUFFERS)` |
| MySQL/MariaDB | `performance_schema` | `EXPLAIN ANALYZE` |
| SQLite | `.timer ON` | `EXPLAIN QUERY PLAN` |
| MongoDB | MongoDB Profiler | `.explain("executionStats")` |

---

## HTML Report

```bash
# AI collects slow query results and normalizes to JSON:
# suite = table name, test = query (status: passed/failed vs threshold)
node scripts/helix-report.mjs --input=test-results/results.json --title="DB Performance"
open playwright-report/index.html
```

---

## When to Use

- When API latency is high and load tests show slow response times
- After adding new features that introduce new queries
- When ORM logs show a suspiciously high query count
- After a schema migration — verify indexes are still effective

## When NOT to Use

- As the first performance test — run load test first to confirm the bottleneck is DB
- For non-DB performance issues (CPU-bound computation → use test-perf-profile)

---

## Related Skills

- **Before:** [[Test-Perf-Load]] — confirms the bottleneck is DB-related
- **After fixing queries:** [[Test-Perf-Load]] — re-run to verify improvement
- **If DB is fine but CPU is high:** [[Test-Perf-Profile]]
- **Overview:** [[Test-Perf-Overview]]
