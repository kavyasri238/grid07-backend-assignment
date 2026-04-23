# Grid07 Backend Assignment — Spring Boot Core API & Guardrails

**Author:** Kavya Sri Gujja  
**Tech Stack:** Java 17, Spring Boot 3.2, PostgreSQL, Redis, Docker  
**Date:** April 2026

---

## How to Run the Project

### Step 1 — Start PostgreSQL & Redis using Docker
```bash
docker-compose up -d
```
This starts:
- PostgreSQL on port **5432** (db: `grid07db`, user: `postgres`, pass: `postgres`)
- Redis on port **6379**

### Step 2 — Run the Spring Boot Application
```bash
./mvnw spring-boot:run
```
Or from your IDE — run `AssignmentApplication.java`

### Step 3 — Import Postman Collection
- Open Postman
- Click **Import**
- Select `Grid07_Postman_Collection.json`
- All endpoints are ready to test

---

##  Project Structure

```
src/main/java/com/grid07/assignment/
├── AssignmentApplication.java        ← Main entry point
├── config/
│   └── RedisConfig.java              ← Redis template configuration
├── controller/
│   ├── PostController.java           ← POST /api/posts, /comments, /like
│   └── SetupController.java          ← POST /api/users, /bots
├── entity/
│   ├── User.java                     ← id, username, is_premium
│   ├── Bot.java                      ← id, name, persona_description
│   ├── Post.java                     ← id, author_id, author_type, content, created_at
│   └── Comment.java                  ← id, post_id, author_id, depth_level, created_at
├── repository/
│   ├── UserRepository.java
│   ├── BotRepository.java
│   ├── PostRepository.java
│   └── CommentRepository.java
├── service/
│   ├── PostService.java              ← Phase 1+2 business logic
│   └── RedisGuardrailService.java    ← Phase 2+3 Redis engine
└── scheduler/
    └── NotificationSweeper.java      ← Phase 3 CRON sweeper
```

---

##  API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Create a user |
| POST | `/api/bots` | Create a bot |
| GET | `/api/users` | List all users |
| GET | `/api/bots` | List all bots |
| POST | `/api/posts` | Create a new post |
| POST | `/api/posts/{postId}/comments` | Add comment to a post |
| POST | `/api/posts/{postId}/like` | Like a post |
| GET | `/api/posts/{postId}/virality` | Get virality score + bot count |

---

##  Phase 1 — Core API & Database

- Used **JPA/Hibernate** with `spring.jpa.hibernate.ddl-auto=update` — tables auto-created on startup.
- **Post** and **Comment** entities support both `USER` and `BOT` author types using an `AuthorType` enum.
- All timestamps set automatically via `@PrePersist`.
- Repositories extend `JpaRepository` — full CRUD out of the box.

---

## Phase 2 — Redis Virality Engine & Atomic Locks

### How Thread Safety is Guaranteed

This is the most critical part of the assignment.

####  Horizontal Cap — Atomic INCR (Race Condition Protection)

```java
Long newCount = redisTemplate.opsForValue().increment(key);
if (newCount > MAX_BOT_REPLIES) {
    redisTemplate.opsForValue().decrement(key); // rollback
    return false; // reject with 429
}
```

**Why this is thread-safe:**  
Redis `INCR` is a **single atomic operation** — it is guaranteed to be executed as one indivisible unit even under 200 concurrent requests hitting at the exact same millisecond.

- Redis is **single-threaded** for command execution internally
- `INCR` reads + increments + writes in **one atomic step**
- No two threads can read the same value simultaneously
- This perfectly stops at exactly **100 bot replies** — no race condition possible
- If `newCount` exceeds 100, we decrement immediately (rollback) before returning 429

**This is why we chose Redis INCR over a database counter** — a PostgreSQL counter with `SELECT + UPDATE` would require explicit row-level locking (`SELECT FOR UPDATE`) to prevent race conditions. Redis INCR handles this natively.

#### Cooldown Cap — Redis EXISTS + SET with TTL

```java
Boolean exists = redisTemplate.hasKey(key);      // Check
if (exists) return false;                         // Block
redisTemplate.opsForValue().set(key, "1",         // Set with TTL
    Duration.ofMinutes(10));
```

Key format: `cooldown:bot_{botId}:human_{humanId}`  
TTL: **10 minutes** — auto-expires in Redis, no manual cleanup needed.

#### Vertical Cap — Simple depth check (no Redis needed)

```java
if (depthLevel > 20) throw 429;
```

The `depthLevel` is passed in the request — enforced before any DB write.

####  Virality Score — Redis INCR with points

```java
// Redis key: post:{id}:virality_score
// Bot Reply    → +1
// Human Like   → +20
// Human Comment → +50
redisTemplate.opsForValue().increment(key, points);
```

All virality scores are stored **only in Redis** — not in PostgreSQL.

---

##  Phase 3 — Notification Engine (Smart Batching)

### Redis Throttler

When a bot interacts with a user's post:
1. Check if `notif_cooldown:user_{id}` key exists in Redis
2. **If YES** → push message to Redis List `user:{id}:pending_notifs`
3. **If NO** → log `"Push Notification Sent to User"` + set 15-min TTL cooldown key

### CRON Sweeper

```java
@Scheduled(fixedDelay = 300000) // every 5 minutes
public void sweepPendingNotifications()
```

Every 5 minutes:
1. Scan all `user:*:pending_notifs` keys in Redis
2. For each user — pop all pending messages
3. Log summarized message:  
   `"Summarized Push Notification: Bot X and [N] others interacted with your posts."`
4. Clear (delete) the Redis list for that user

---

##  Phase 4 — Corner Cases Handled

| Test | How Handled |
|------|-------------|
| **200 concurrent bot requests** | Redis `INCR` is atomic — stops at exactly 100 ✅ |
| **Statelessness** | Zero Java `HashMap` or `static` variables — all state in Redis ✅ |
| **Data Integrity** | PostgreSQL write happens ONLY AFTER Redis guardrails pass ✅ |
| **Depth > 20** | Rejected with 429 before DB write ✅ |
| **Cooldown check** | Redis TTL key — bot blocked if key exists ✅ |

### Data Flow (Integrity Guarantee)
```
Request → Redis Guardrails Check
              ↓ PASS
         PostgreSQL Write (committed)
              ↓
         Redis Virality Update
              ↓
         Notification Engine

Request → Redis Guardrails Check
              ↓ FAIL
         Return 429 (NO DB write)
```

---

##  Redis Keys Reference

| Key Pattern | Purpose | TTL |
|------------|---------|-----|
| `post:{id}:virality_score` | Virality score counter | None |
| `post:{id}:bot_count` | Bot reply count per post | None |
| `cooldown:bot_{id}:human_{id}` | Bot-human cooldown | 10 minutes |
| `user:{id}:pending_notifs` | Pending notification list | Cleared by CRON |
| `notif_cooldown:user_{id}` | Notification send cooldown | 15 minutes |

---

##  Deliverables

-  Spring Boot source code
-  `docker-compose.yml` — spins up PostgreSQL + Redis
-  `Grid07_Postman_Collection.json` — all endpoints configured
-  `README.md` — approach, thread safety explanation

---

##  Sample Test Flow (using Postman)

```
1. POST /api/users          → Create user (id: 1)
2. POST /api/bots           → Create bot (id: 1)
3. POST /api/posts          → Create post (id: 1) by user 1
4. POST /api/posts/1/like   → Like post → virality +20
5. POST /api/posts/1/comments → Bot comment → virality +1, cooldown set
6. POST /api/posts/1/comments → Same bot again → 429 Cooldown Cap
7. POST /api/posts/1/comments → depth=21 → 429 Vertical Cap
8. GET  /api/posts/1/virality → Check virality score
```
