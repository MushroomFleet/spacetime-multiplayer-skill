# SpacetimeDB TypeScript — Agentic Setup & Development Guide

## Prerequisites

- Node.js 18+
- SpacetimeDB CLI: https://spacetimedb.com/install

---

## Project Initialisation

```bash
spacetime dev --template basic-ts
```

This single command: creates the project scaffold, starts a local SpacetimeDB server, publishes the module, and generates TypeScript client bindings. Do not run `spacetime start` separately — `spacetime dev` handles it.

---

## Project Structure

```
my-spacetime-app/
├── spacetimedb/
│   └── src/
│       └── index.ts         ← server-side logic (tables + reducers)
├── src/
│   ├── main.ts              ← client application entry point
│   └── module_bindings/     ← auto-generated — do not edit manually
└── package.json
```

**Rules:**
- All server-side code lives in `spacetimedb/src/index.ts`
- Never edit `src/module_bindings/` by hand — always regenerate with `spacetime generate`
- Client code lives in `src/`

---

## Defining Tables and Reducers

All server logic is in `spacetimedb/src/index.ts`. The pattern is always: define schema → define reducers → export default.

```typescript
import { schema, table, t } from 'spacetimedb/server';

// 1. Define schema (tables)
const spacetimedb = schema({
  person: table(
    { public: true },   // public = clients can subscribe and read
    {
      name: t.string(),
    }
  ),
});

export default spacetimedb;

// 2. Define reducers (the only way to write to the database)
export const add = spacetimedb.reducer(
  { name: t.string() },
  (ctx, { name }) => {
    ctx.db.person.insert({ name });
  }
);

export const sayHello = spacetimedb.reducer(ctx => {
  for (const person of ctx.db.person.iter()) {
    console.info(`Hello, ${person.name}!`);
  }
  console.info('Hello, World!');
});
```

**Key rules:**
- Tables store data. Reducers are the **only** way to write to the database.
- `{ public: true }` on a table means clients can subscribe to it. Omit for private/server-only tables.
- `ctx.db.<tableName>` gives access to the table inside a reducer.
- Reducer names in TypeScript (camelCase) become snake_case in the CLI (e.g. `sayHello` → `say_hello`).

---

## CLI Operations

Run these from the project root (`my-spacetime-app/`).

```bash
# Call a reducer
spacetime call add '{"name": "Alice"}'
# or positional args for simple types:
spacetime call add Alice

# Query a table with SQL
spacetime sql "SELECT * FROM person"

# Call a reducer with no args
spacetime call say_hello

# Tail module logs
spacetime logs

# Regenerate client bindings after schema changes
spacetime generate --lang typescript --out-dir src/module_bindings
```

---

## Iterating on the Schema

When you modify `spacetimedb/src/index.ts` (add tables, add reducers, change types):

1. Save the file — `spacetime dev` watches and republishes automatically.
2. Regenerate bindings: `spacetime generate --lang typescript --out-dir src/module_bindings`
3. The client can immediately import and use the updated types from `src/module_bindings/`.

**Important:** Changing table schemas on a running module with existing data requires a migration. See: https://spacetimedb.com/docs/how-to/incremental-migrations

---

## Further Reference

- Chat App Tutorial (complete end-to-end example): https://spacetimedb.com/docs/tutorials/chat-app
- TypeScript SDK Reference (full API): https://spacetimedb.com/docs/sdks/typescript
