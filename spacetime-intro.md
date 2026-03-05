# SpacetimeDB 2.0 — Introduction & Getting Started

> Based on the official SpacetimeDB 2.0 announcement by Tyler, co-founder of Clockwork Labs.

---

## What is SpacetimeDB?

SpacetimeDB is an all-in-one real-time backend platform that combines three traditionally separate layers into a single system:

| Ingredient | Feature | What it does |
|---|---|---|
| Transactional Storage | **Tables** | Define and persist your data |
| Serverside Compute | **Reducers** | Write server-side logic (like Node.js/Bun endpoints) |
| Real-Time Networking | **Subscriptions** | Auto-sync table state to clients with no extra work |

Because your server logic runs **inside** the database, data access takes **nanoseconds** rather than microseconds or milliseconds — at least 1,000× faster than traditional server/database architectures separated by a network.

---

## Key Stats (as of announcement)

- **800,000+** developers watched the 1.0 launch and started building
- **100 billion+** transactions processed on Maincloud
- **BitCraft Online** (a full MMORPG) was built and shipped by only **7 game engineers**
- Players have collectively logged **6 million+ hours** in BitCraft

---

## What's New in 2.0

### Language & Platform Support
- **TypeScript and JavaScript modules** — first-class support, powered by the V8 engine running inside the database
- **Unreal Engine 5 and C++ modules** — now officially supported
- **Web platform** — SpacetimeDB is now targeting the world's largest developer community

### Protocol & Compatibility
- **Postgres wire protocol compliant** — use any existing Postgres client or tool (e.g. `psql`, ORMs, GUI clients)
- **SpacetimeSQL** — query your tables using familiar SQL syntax

### New Features
- **Procedure functions** — call external APIs (e.g. OpenAI/ChatGPT) directly from within a module
- **Views** — server-side functions that behave like tables on the client; enable row-level access control (e.g. private messages)
- **Event tables** — new in 2.0
- **First-party auth solution** — built-in authentication, no third-party needed
- **New video tutorials** for TypeScript

### Developer Experience
- `spacetime dev` — initializes a project with a **Cursor rules file** pre-configured for LLM-assisted development
- SpacetimeDB improves LLM one-shot success rates by **up to 15%** on the latest models
- Templates available at [spacetimedb.com/templates](https://spacetimedb.com/templates)

---

## Core Concepts

### Tables
Define your data schema. Tables provide transactional, persistent storage.

```typescript
// Example: users and messages tables
Table: users   { id, name, ... }
Table: messages { id, text, from, to?, ... }
```

### Reducers
Server-side functions that handle writes and business logic. Every reducer is **transactional and atomic by default**.

```typescript
// Example: send a message reducer
reducer sendMessage(text: string) {
  // validate, then insert into messages table
}
```

No need to manage ORMs, connection pools, or manual transactions.

### Subscriptions (Client)
Clients subscribe to server-side state. In React, a `useTable` hook re-renders automatically when data changes.

```typescript
// React client example
const messages = useTable('messages');        // subscribes to live data
const sendMessage = useReducer('sendMessage'); // type-safe reducer call

sendMessage({ text: "Hello!" });
```

### Views
Functions on the server that behave like tables on the client. Used for filtered or access-controlled data.

```typescript
// Server: returns only messages addressed to the caller
view myMessages() → messages where to == caller
```

---

## Building a Real-Time App (Example: Chat)

A full real-time chat app with private messages and AI integration can be built in minutes:

1. **Define tables** — `users`, `messages` (with optional `to` field for private messages)
2. **Write a reducer** — `sendMessage` validates and inserts into the table
3. **Add a view** — filter messages by recipient for private DMs
4. **Call an external API** — invoke the ChatGPT API from inside a reducer for `/ask` commands
5. **Connect the client** — use `useTable` and `useReducer` hooks in React (or your preferred framework)

No websocket setup, no ORM, no wire format, no relay server — SpacetimeDB handles all of it.

---

## CLI Quick Start

```bash
# Start local dev environment with project scaffold + Cursor rules
spacetime dev

# Deploy to Maincloud production
spacetime publish
```

---

## Maincloud Pricing

| Tier | Price | Energy Credits | Approx. Reducer Calls/month |
|---|---|---|---|
| **Free** | $0 | Generous free tier | 1.5 million+ |
| **Pro** | $25/mo | 40× free tier | 65 million+ |
| **Team** | Contact | Higher credits + org features | Custom |

**Pro tier** also includes: automatic replication, advanced analytics.  
**Team tier** also includes: reserved org name, advanced developer permissions.

Pricing details: [spacetimedb.com/pricing](https://spacetimedb.com/pricing)

---

## Space Race Referral Program (Limited Time)

- Active for **12 weeks** from announcement
- Refer friends to permanently increase your free monthly credits by up to **400×**
- Up to **650 million reducer calls/month — free forever**
- Details: [spacetimedb.com/space-race](https://spacetimedb.com/space-race)

---

## Performance Benchmarks

Benchmark: simplified banking transfer app, 50 concurrent clients on separate machines.

| Solution | Transactions/sec |
|---|---|
| Convex | ~tens |
| Postgres on PlanetScale | Low hundreds |
| Supabase | ~1,300 |
| Node.js + Postgres (multi-server) | ~4,000 |
| Bun + Postgres | ~4,800 |
| CockroachDB (5-node cluster) | ~400 (coordination overhead) |
| SQLite (embedded) | Beats Postgres |
| **SpacetimeDB** | **Significantly faster** (nanosecond data access) |

The key insight: in SpacetimeDB, **your database is your server**. No network round-trip between app and DB layer.

---

## Links

| Resource | URL |
|---|---|
| Homepage / Playground | [spacetimedb.com](https://spacetimedb.com) |
| Templates | [spacetimedb.com/templates](https://spacetimedb.com/templates) |
| Pricing | [spacetimedb.com/pricing](https://spacetimedb.com/pricing) |
| Space Race Referral | [spacetimedb.com/space-race](https://spacetimedb.com/space-race) |
| BitCraft Online (Steam) | Available on Steam Early Access |
