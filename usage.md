# Redis Cheatsheet - Your Friendly Guide 🚀

Welcome! This guide will help you master Redis commands with practical examples and friendly explanations. Whether you're caching data, building leaderboards, or managing sessions, you'll find what you need here.

---

## 🎯 Quick Start

**Getting Connected**

```bash
# Connect to Redis (default: localhost:6379)
redis-cli

# Connect to a remote server
redis-cli -h your-server.com -p 6379

# Test your connection
PING
# Output: PONG  ← If you see this, you're connected! 🎉

# Authenticate (if password is set)
AUTH yourpassword
# Output: OK
```

**Basic Operations**

```bash
# Store a value
SET mykey "Hello Redis"
# Output: OK

# Get it back
GET mykey
# Output: "Hello Redis"

# Check if it exists
EXISTS mykey
# Output: (integer) 1  ← 1 means yes, 0 means no

# Delete it
DEL mykey
# Output: (integer) 1  ← Number of keys deleted
```

---

## 📦 Working with Keys

Keys are how you identify your data in Redis. Think of them as labels on boxes.

### Checking and Managing Keys

```bash
# Does this key exist?
EXISTS user:123
# Output: (integer) 1  (yes) or (integer) 0 (no)

# What type of data is stored here?
TYPE user:123
# Output: "hash"  ← Could be: string, list, set, zset, hash, stream

# Delete one or more keys
DEL user:123
# Output: (integer) 1

DEL key1 key2 key3
# Output: (integer) 3  ← Deleted 3 keys

# Rename a key
RENAME oldname newname
# Output: OK
```

### Making Keys Expire (Auto-Cleanup)

Perfect for temporary data like sessions or cache entries!

```bash
# Set a key that expires in 60 seconds
SET session:abc "user_data" EX 60
# Output: OK

# Or set expiration separately
EXPIRE session:abc 60
# Output: (integer) 1  ← 1 = success, 0 = key doesn't exist

# Check how much time is left
TTL session:abc
# Output: (integer) 45  ← 45 seconds remaining
#         -1 = never expires
#         -2 = key doesn't exist

# Remove expiration (make it permanent)
PERSIST session:abc
# Output: (integer) 1
```

**💡 Pro Tip**: Always set expiration for temporary data! It prevents memory bloat.

### Finding Keys (Be Careful!)

```bash
# ⚠️ WARNING: KEYS blocks the server! Only use in development
KEYS user:*
# Output: 1) "user:123"
#         2) "user:456"

# ✅ Use SCAN in production (non-blocking)
SCAN 0 MATCH user:* COUNT 100
# Output: 1) "17"  ← Next cursor (use this for next scan)
#         2) 1) "user:123"
#            2) "user:456"
```

---

## 💬 Strings - The Basics

Strings are the simplest data type. Use them for simple values, counters, or when you just need to store text.

### Basic String Operations

```bash
# Store a string
SET name "Alice"
# Output: OK

# Get it back
GET name
# Output: "Alice"

# Get old value while setting new one
GETSET name "Bob"
# Output: "Alice"  ← Returns the old value

# Set multiple at once
MSET name "Alice" age "30" city "NYC"
# Output: OK

# Get multiple at once
MGET name age city
# Output: 1) "Alice"
#         2) "30"
#         3) "NYC"
```

### Conditional Sets (Useful for Locks!)

```bash
# Only set if key doesn't exist (great for locks!)
SET lock:resource "token" NX EX 30
# Output: OK  ← Success! or (nil) if key already exists

# Only set if key exists
SET name "Bob" XX
# Output: OK  ← Success! or (nil) if key doesn't exist
```

### Working with Numbers

```bash
# Increment a counter
INCR page_views
# Output: (integer) 1

INCR page_views
# Output: (integer) 2

# Increment by a specific amount
INCRBY page_views 5
# Output: (integer) 7

# Decrement
DECR page_views
# Output: (integer) 6

# Work with decimals
INCRBYFLOAT price 0.5
# Output: "10.5"  ← Returns as string
```

### String Manipulation

```bash
# Append to a string
APPEND greeting " World"
# Output: (integer) 11  ← New total length

# Get string length
STRLEN greeting
# Output: (integer) 11

# Get a substring
GETRANGE greeting 0 4
# Output: "Hello"  ← Characters 0-4

# Get entire string
GETRANGE greeting 0 -1
# Output: "Hello World"
```

---

## 📋 Lists - Ordered Collections

Lists are perfect for queues, timelines, or any ordered sequence. Think of them like arrays that you can push/pop from either end.

### Adding Elements

```bash
# Add to the left (beginning) - like a stack
LPUSH tasks "task1" "task2" "task3"
# Output: (integer) 3  ← New list length

# Add to the right (end) - like a queue
RPUSH tasks "task4"
# Output: (integer) 4

# View the list
LRANGE tasks 0 -1
# Output: 1) "task3"  ← Leftmost (most recent)
#         2) "task2"
#         3) "task1"
#         4) "task4"  ← Rightmost
```

### Removing Elements

```bash
# Pop from left (get and remove)
LPOP tasks
# Output: "task3"

# Pop from right
RPOP tasks
# Output: "task4"

# Blocking pop (waits if list is empty)
BLPOP tasks 10
# Output: 1) "tasks"  ← Key name
#         2) "task2"  ← Value
# Or: (nil) if timeout (10 seconds)
```

### Getting Information

```bash
# Get all elements
LRANGE tasks 0 -1
# Output: 1) "task1"

# Get a specific element
LINDEX tasks 0
# Output: "task1"  ← Element at position 0

# Get list length
LLEN tasks
# Output: (integer) 1
```

**💡 Common Use Cases**: Message queues, activity feeds, task lists

---

## 🎲 Sets - Unique Collections

Sets store unique, unordered values. Perfect for tags, followers, or "liked" items.

### Adding and Removing

```bash
# Add members
SADD tags "redis" "database" "cache"
# Output: (integer) 3  ← Number added

# Remove a member
SREM tags "cache"
# Output: (integer) 1

# Check if member exists
SISMEMBER tags "redis"
# Output: (integer) 1  ← Yes! or 0 for no

# Get all members
SMEMBERS tags
# Output: 1) "database"
#         2) "redis"

# Count members
SCARD tags
# Output: (integer) 2
```

### Set Operations (Like Math Class!)

```bash
# Intersection (items in BOTH sets)
SINTER set1 set2
# Output: 1) "common_item"

# Union (items in EITHER set)
SUNION set1 set2
# Output: 1) "item1"
#         2) "item2"
#         3) "common_item"

# Difference (items in set1 but NOT in set2)
SDIFF set1 set2
# Output: 1) "only_in_set1"
```

**💡 Common Use Cases**: Tags, followers, "liked" posts, unique visitors

---

## 🏆 Sorted Sets - Ranked Collections

Sorted sets are like sets, but each member has a score. Perfect for leaderboards, rankings, or time-series data!

### Adding and Ranking

```bash
# Add members with scores
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"
# Output: (integer) 3

# Get top players (highest scores first)
ZREVRANGE leaderboard 0 9 WITHSCORES
# Output: 1) "player2"  ← Highest score
#         2) "200"
#         3) "player3"
#         4) "150"
#         5) "player1"
#         6) "100"

# Get a player's score
ZSCORE leaderboard "player1"
# Output: "100"

# Get a player's rank (0 = first place)
ZRANK leaderboard "player1"
# Output: (integer) 2  ← 3rd place (0-indexed)

# Increment a score
ZINCRBY leaderboard 50 "player1"
# Output: "150"  ← New score
```

### Filtering by Score

```bash
# Get players with scores between 100 and 200
ZRANGEBYSCORE leaderboard 100 200
# Output: 1) "player1"
#         2) "player3"

# Count players in score range
ZCOUNT leaderboard 100 200
# Output: (integer) 2
```

**💡 Common Use Cases**: Leaderboards, rankings, time-series data, priority queues

---

## 📁 Hashes - Objects/Dictionaries

Hashes are perfect for storing objects with multiple fields. Think of them like JSON objects or database rows.

### Setting and Getting Fields

```bash
# Set a single field
HSET user:123 name "Alice"
# Output: (integer) 1  ← Fields added

# Set multiple fields at once
HSET user:123 name "Alice" age "30" email "alice@example.com"
# Output: (integer) 3

# Get a single field
HGET user:123 name
# Output: "Alice"

# Get all fields and values
HGETALL user:123
# Output: 1) "name"
#         2) "Alice"
#         3) "age"
#         4) "30"
#         5) "email"
#         6) "alice@example.com"

# Get multiple specific fields
HMGET user:123 name email
# Output: 1) "Alice"
#         2) "alice@example.com"

# Get just field names
HKEYS user:123
# Output: 1) "name"
#         2) "age"
#         3) "email"

# Get just values
HVALS user:123
# Output: 1) "Alice"
#         2) "30"
#         3) "alice@example.com"
```

### Working with Hash Fields

```bash
# Check if field exists
HEXISTS user:123 name
# Output: (integer) 1  ← Yes

# Count fields
HLEN user:123
# Output: (integer) 3

# Increment a numeric field
HINCRBY user:123 age 1
# Output: (integer) 31

# Delete a field
HDEL user:123 email
# Output: (integer) 1
```

**💡 Common Use Cases**: User profiles, session data, configuration objects

---

## 🔔 Pub/Sub - Real-time Messaging

Pub/Sub lets you send messages to multiple subscribers in real-time. Great for chat, notifications, or event broadcasting!

### Publishing and Subscribing

```bash
# In one terminal: Subscribe to a channel
SUBSCRIBE news
# Output: 1) "subscribe"
#         2) "news"
#         3) (integer) 1
# (Now waiting for messages...)

# In another terminal: Publish a message
PUBLISH news "Breaking: Redis is awesome!"
# Output: (integer) 1  ← Number of subscribers who received it

# The subscriber receives:
# 1) "message"
# 2) "news"
# 3) "Breaking: Redis is awesome!"

# Subscribe to multiple channels
SUBSCRIBE news sports weather

# Pattern subscribe (matches multiple channels)
PSUBSCRIBE news.*
# Output: 1) "psubscribe"
#         2) "news.*"
#         3) (integer) 1
# (Will receive messages from news.tech, news.sports, etc.)
```

### Managing Subscriptions

```bash
# List active channels
PUBSUB CHANNELS
# Output: 1) "news"
#         2) "sports"

# Count subscribers for a channel
PUBSUB NUMSUB news
# Output: 1) "news"
#         2) (integer) 5  ← 5 subscribers

# Unsubscribe
UNSUBSCRIBE news
# Output: 1) "unsubscribe"
#         2) "news"
#         3) (integer) 0
```

**💡 Common Use Cases**: Chat systems, real-time notifications, event broadcasting, live updates

---

## 🔒 Transactions - Atomic Operations

Transactions let you execute multiple commands as a single atomic operation. Either all succeed or all fail!

### Basic Transactions

```bash
# Start a transaction
MULTI
# Output: OK

# Queue commands (they don't execute yet)
SET account:123:balance 100
# Output: QUEUED

INCR account:123:balance
# Output: QUEUED

SET account:123:status "active"
# Output: QUEUED

# Execute all commands at once
EXEC
# Output: 1) OK
#         2) (integer) 101
#         3) OK

# Or discard if you change your mind
DISCARD
# Output: OK  ← All queued commands are cancelled
```

### Optimistic Locking with WATCH

```bash
# Watch a key for changes
WATCH account:123:balance
# Output: OK

# Start transaction
MULTI
SET account:123:balance 200
EXEC
# Output: 1) OK  ← Success!

# But if another client changed account:123:balance
# between WATCH and EXEC, the transaction fails:
# Output: (nil)  ← Transaction was cancelled
```

**💡 Use When**: You need multiple operations to succeed together, like transferring money between accounts.

---

## 🎬 Real-World Patterns

Here are common patterns you'll use in actual applications:

### 1. Caching with Expiration

```bash
# Cache user data for 1 hour
SET user:123:profile "{\"name\":\"Alice\"}" EX 3600
# Output: OK

# Check if cached
EXISTS user:123:profile
# Output: (integer) 1  ← Still cached!
```

### 2. Rate Limiting

```bash
# Track API calls per user
INCR rate:user:123
# Output: (integer) 1

EXPIRE rate:user:123 60
# Output: (integer) 1

# Check rate limit
GET rate:user:123
# Output: "1"  ← 1 call so far

# After 60 seconds, key expires and counter resets
```

### 3. Leaderboard

```bash
# Add players
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"
# Output: (integer) 3

# Get top 10
ZREVRANGE leaderboard 0 9 WITHSCORES
# Output: 1) "player2"
#         2) "200"
#         3) "player3"
#         4) "150"
#         5) "player1"
#         6) "100"
```

### 4. Session Store

```bash
# Store session data
HSET session:abc user_id 123 login_time "2024-01-01" ip "192.168.1.1"
# Output: (integer) 3

# Auto-expire in 1 hour
EXPIRE session:abc 3600
# Output: (integer) 1

# Retrieve session
HGETALL session:abc
# Output: 1) "user_id"
#         2) "123"
#         3) "login_time"
#         4) "2024-01-01"
#         5) "ip"
#         6) "192.168.1.1"
```

### 5. Message Queue

```bash
# Producer: Add jobs to queue
LPUSH jobs "send_email" "process_payment" "generate_report"
# Output: (integer) 3

# Consumer: Process jobs (FIFO - first in, first out)
RPOP jobs
# Output: "send_email"  ← Oldest job

# Or block and wait for jobs
BRPOP jobs 10
# Output: 1) "jobs"
#         2) "process_payment"
# (Waits up to 10 seconds if queue is empty)
```

### 6. Unique Counting (HyperLogLog)

```bash
# Track unique visitors (very memory efficient!)
PFADD visitors:2024-01-01 "user1" "user2" "user3"
# Output: (integer) 1

# Count unique visitors (approximate, but very accurate)
PFCOUNT visitors:2024-01-01
# Output: (integer) 3

# Merge multiple days
PFMERGE visitors:week visitors:2024-01-01 visitors:2024-01-02
# Output: OK
```

### 7. Distributed Lock

```bash
# Try to acquire a lock
SET lock:resource "my_token" NX EX 30
# Output: OK  ← Lock acquired! or (nil) if already locked

# Release lock (safely with Lua script)
EVAL "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end" 1 lock:resource my_token
# Output: (integer) 1  ← Lock released
```

### 8. Geospatial Queries

```bash
# Add locations (longitude, latitude, name)
GEOADD cities -122.4194 37.7749 "San Francisco"
# Output: (integer) 1

GEOADD cities -74.0060 40.7128 "New York"
# Output: (integer) 1

# Get distance between cities
GEODIST cities "San Francisco" "New York" km
# Output: "4139.0176"  ← Kilometers

# Find cities within 100km of a point
GEORADIUS cities -122.4194 37.7749 100 km
# Output: 1) "San Francisco"
```

---

## 🛠️ Server Management

### Getting Information

```bash
# Check server status
INFO
# Output: # Server
# redis_version:7.2.0
# ...

# Get memory usage
INFO memory
# Output: # Memory
# used_memory:1048576
# used_memory_human:1.00M
# ...

# Count keys in current database
DBSIZE
# Output: (integer) 100
```

### Monitoring

```bash
# Watch all commands in real-time (great for debugging!)
MONITOR
# Output: (streams commands as they happen)
# 1234567890.123456 [0 127.0.0.1:54321] "GET user:123"

# Get slow commands
SLOWLOG GET 10
# Output: 1) 1) (integer) 1
#         2) (integer) 1234567890
#         3) (integer) 100  ← Took 100 microseconds
#         4) 1) "KEYS"
#            2) "*"
```

### Database Operations

```bash
# Save data to disk (blocking - use carefully!)
SAVE
# Output: OK

# Save in background (non-blocking)
BGSAVE
# Output: Background saving started by pid 12345

# ⚠️ DANGER: Delete all keys in current database
FLUSHDB
# Output: OK

# ⚠️ DANGER: Delete all keys in ALL databases
FLUSHALL
# Output: OK
```

---

## 💡 Best Practices & Tips

### Key Naming Convention

Use colons (`:`) to create hierarchies - it makes keys easier to organize and find:

```bash
# ✅ Good
user:123:profile
session:abc:data
order:456:items

# ❌ Avoid
user 123 profile    # Spaces are bad
user_123_profile     # Underscores work but colons are standard
```

### Always Set Expiration

```bash
# For temporary data, always set expiration!
SET cache:key "value" EX 3600
# Output: OK

# This prevents memory from growing forever
```

### Choose the Right Data Structure

- **Strings**: Simple values, counters, flags
- **Lists**: Queues, timelines, ordered sequences
- **Sets**: Unique items, tags, memberships
- **Sorted Sets**: Rankings, leaderboards, time-series
- **Hashes**: Objects, user profiles, configurations
- **Streams**: Event logs, message queues with persistence

### Performance Tips

1. **Use pipelines** when sending multiple commands
2. **Use SCAN** instead of KEYS in production (KEYS blocks!)
3. **Set appropriate expiration** times
4. **Monitor with INFO** and **SLOWLOG**
5. **Use connection pooling** in your applications

### Security

```bash
# Set a password
CONFIG SET requirepass "your_strong_password"
# Output: OK

# Disable dangerous commands in production
CONFIG SET rename-command FLUSHDB ""
# Output: OK  ← FLUSHDB is now disabled

CONFIG SET rename-command FLUSHALL ""
# Output: OK  ← FLUSHALL is now disabled
```

---

## 📊 Quick Reference Table

| What You Want to Do    | Data Structure     | Key Commands                |
| ---------------------- | ------------------ | --------------------------- |
| Cache simple values    | Strings            | `SET`, `GET`, `EXPIRE`      |
| Store user sessions    | Hashes             | `HSET`, `HGETALL`, `EXPIRE` |
| Build leaderboards     | Sorted Sets        | `ZADD`, `ZREVRANGE`         |
| Create message queues  | Lists              | `LPUSH`, `BRPOP`            |
| Rate limiting          | Strings            | `INCR`, `EXPIRE`            |
| Track unique items     | Sets / HyperLogLog | `SADD`, `PFADD`             |
| Real-time messaging    | Pub/Sub            | `PUBLISH`, `SUBSCRIBE`      |
| Location-based queries | Sorted Sets (Geo)  | `GEOADD`, `GEORADIUS`       |
| Counters & analytics   | Strings / Hashes   | `INCR`, `HINCRBY`           |
| Distributed locks      | Strings            | `SET NX`, `DEL`             |

---

## 🎓 Learning Path

1. **Start Simple**: Master `SET`, `GET`, `EXPIRE` for caching
2. **Add Structure**: Learn Hashes for objects, Lists for queues
3. **Get Advanced**: Explore Sorted Sets for rankings, Pub/Sub for real-time
4. **Optimize**: Use transactions, pipelines, and proper data structures

---

**Happy Redis-ing!** 🎉

For complete documentation, visit [redis.io/commands](https://redis.io/commands)
