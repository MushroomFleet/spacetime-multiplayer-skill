# SpacetimeDB TypeScript — Chat App Reference Example
## Agentic Integration Guide

This document is a complete, instruction-dense reference for building a real-time multiplayer app with SpacetimeDB using TypeScript. All patterns here are drawn from the official chat example and reflect correct SpacetimeDB 2.0 API usage.

---

## Project Scaffold

```bash
spacetime init --lang typescript quickstart-chat
cd quickstart-chat

# Client setup (inside project root)
pnpm create vite@latest . -- --template react-ts
pnpm install
pnpm install spacetimedb
```

**Package note:** Use `spacetimedb` (not the deprecated `@clockworklabs/spacetimedb-sdk`). Requires SpacetimeDB CLI 1.4.0+.

---

## Server Module (`spacetimedb/src/index.ts`)

### Imports

```typescript
import { schema, t, table, SenderError } from 'spacetimedb/server';
```

- `table` — defines SpacetimeDB tables
- `t` — column/type builders
- `schema` — composes the database schema and registers reducers
- `SenderError` — throws a user-visible error that aborts the transaction

### Table Definitions

```typescript
const user = table(
  { name: 'user', public: true },
  {
    identity: t.identity().primaryKey(),
    name: t.string().optional(),
    online: t.bool(),
  }
);

const message = table(
  { name: 'message', public: true },
  {
    sender: t.identity(),
    sent: t.timestamp(),
    text: t.string(),
  }
);

const spacetimedb = schema({ user, message });
export default spacetimedb;
```

**Rules:**
- Tables are private by default. Use `{ public: true }` for client-readable tables.
- `t.identity().primaryKey()` marks a column as unique and indexed.
- `ctx.timestamp` is the server-side authoritative timestamp — always use this, never client-supplied time.
- Pass all tables into `schema({...})` to get `ctx.db.<tableName>` inside reducers.

### Reducers

**Name setter with validation:**
```typescript
function validateName(name: string) {
  if (!name) throw new SenderError('Names must not be empty');
}

export const set_name = spacetimedb.reducer({ name: t.string() }, (ctx, { name }) => {
  validateName(name);
  const user = ctx.db.user.identity.find(ctx.sender);
  if (!user) throw new SenderError('Cannot set name for unknown user');
  ctx.db.user.identity.update({ ...user, name });
});
```

**Message sender with validation:**
```typescript
function validateMessage(text: string) {
  if (!text) throw new SenderError('Messages must not be empty');
}

export const send_message = spacetimedb.reducer({ text: t.string() }, (ctx, { text }) => {
  validateMessage(text);
  ctx.db.message.insert({
    sender: ctx.sender,
    text,
    sent: ctx.timestamp,
  });
});
```

### Lifecycle Reducers (connect / disconnect)

```typescript
export const init = spacetimedb.init(_ctx => {});

export const onConnect = spacetimedb.clientConnected(ctx => {
  const user = ctx.db.user.identity.find(ctx.sender);
  if (user) {
    ctx.db.user.identity.update({ ...user, online: true });
  } else {
    ctx.db.user.insert({ identity: ctx.sender, name: undefined, online: true });
  }
});

export const onDisconnect = spacetimedb.clientDisconnected(ctx => {
  const user = ctx.db.user.identity.find(ctx.sender);
  if (user) {
    ctx.db.user.identity.update({ ...user, online: false });
  } else {
    console.warn(`Disconnect event for unknown user with identity ${ctx.sender}`);
  }
});
```

**Rules:**
- `clientConnected` and `clientDisconnected` fire automatically — do not call them manually.
- Always handle the case where a user row doesn't exist yet in `clientConnected` (first connect).
- Always handle the missing-user case in `clientDisconnected` (defensive).

---

## Build & Publish

```bash
# Start local server (separate terminal, leave running)
spacetime start

# Publish module
spacetime publish --server local --module-path spacetimedb quickstart-chat

# Generate TypeScript client bindings (run from project root after any schema change)
spacetime generate --lang typescript --out-dir src/module_bindings --module-path spacetimedb
```

**Generated `src/module_bindings/` structure:**
```
module_bindings/
├── index.ts
├── message_table.ts
├── message_type.ts
├── send_message_reducer.ts
├── set_name_reducer.ts
├── user_table.ts
├── user_type.ts
└── types/
    ├── index.ts
    ├── procedures.ts
    └── reducers.ts
```

Never edit `module_bindings/` by hand. Regenerate whenever the server schema changes.

---

## CLI Testing

```bash
# Call a reducer
spacetime call --server local quickstart-chat send_message 'Hello, World!'

# Query a table
spacetime sql --server local quickstart-chat "SELECT * FROM message"

# View server logs
spacetime logs --server local quickstart-chat
```

---

## Client (`src/main.tsx`) — Connection Setup

```typescript
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import App from './App.tsx';
import { Identity } from 'spacetimedb';
import { SpacetimeDBProvider } from 'spacetimedb/react';
import { DbConnection, type ErrorContext } from './module_bindings/index.ts';

const HOST = import.meta.env.VITE_SPACETIMEDB_HOST ?? 'ws://localhost:3000';
const DB_NAME = import.meta.env.VITE_SPACETIMEDB_DB_NAME ?? 'quickstart-chat';
const TOKEN_KEY = `${HOST}/${DB_NAME}/auth_token`;

const onConnect = (conn: DbConnection, identity: Identity, token: string) => {
  localStorage.setItem(TOKEN_KEY, token);
};

const onDisconnect = () => {};

const onConnectError = (_ctx: ErrorContext, err: Error) => {
  console.error('SpacetimeDB connection error:', err);
};

const connectionBuilder = DbConnection.builder()
  .withUri(HOST)
  .withDatabaseName(DB_NAME)
  .withToken(localStorage.getItem(TOKEN_KEY) || undefined)
  .onConnect(onConnect)
  .onDisconnect(onDisconnect)
  .onConnectError(onConnectError);

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <SpacetimeDBProvider connectionBuilder={connectionBuilder}>
      <App />
    </SpacetimeDBProvider>
  </StrictMode>
);
```

**Rules:**
- Import `DbConnection` from `./module_bindings` (not from `spacetimedb`) — the generated type carries full schema type information.
- Store the token in `localStorage` keyed by `HOST/DB_NAME` to support multiple environments.
- Pass `localStorage.getItem(TOKEN_KEY) || undefined` to `withToken` — `undefined` triggers new credential generation; a stored token restores the same identity.
- Wrap the entire app in `<SpacetimeDBProvider>` — this manages the connection lifecycle for all child components.

---

## Client (`src/App.tsx`) — Data Access Patterns

### Imports

```typescript
import { tables, reducers } from './module_bindings';
import type * as Types from './module_bindings/types';
import { useSpacetimeDB, useTable, useReducer } from 'spacetimedb/react';
import { Identity, Timestamp } from 'spacetimedb';
```

### Core Hooks

```typescript
// Connection state and local identity
const { identity, isActive: connected } = useSpacetimeDB();

// Reducer handles — call these to write to the database
const setName = useReducer(reducers.setName);
const sendMessage = useReducer(reducers.sendMessage);

// Table subscriptions — live, re-renders on any row change
const [messages] = useTable(tables.message);

// Filtered subscription — only online users
const [onlineUsers] = useTable(
  tables.user.where(r => r.online.eq(true))
);

// Filtered subscription — only offline users
const [offlineUsers] = useTable(
  tables.user.where(r => r.online.eq(false))
);
```

**Rules:**
- `useTable` returns a live array that re-renders automatically when rows change server-side.
- `useTable` subscriptions include all existing matching rows on initial connect — `onInsert` will fire for pre-existing rows too.
- Use `.where(r => r.<column>.eq(<value>))` for server-side filtered subscriptions. This reduces client cache size and re-renders.
- `useReducer` returns a typed call handle. Call it like a function: `setName({ name: 'Alice' })`.
- `useSpacetimeDB()` gives connection state but does NOT subscribe to any data.

### Calling Reducers

```typescript
const onSubmitNewName = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  setSettingName(false);
  setName({ name: newName });
};

const onSubmitMessage = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  setNewMessage('');
  sendMessage({ text: newMessage });
};
```

### Connection Guard

```typescript
if (!connected || !identity) {
  return <div><h1>Connecting...</h1></div>;
}
```

Always render a loading state before using `identity` — it is `undefined` until the connection resolves.

### Resolving Local User Name

```typescript
const name = (() => {
  const user = [...onlineUsers, ...offlineUsers]
    .find(u => u.identity.isEqual(identity));
  return user?.name || identity?.toHexString().substring(0, 8) || '';
})();
```

### Sorting and Enriching Messages

Messages store `sender` as an `Identity`, not a name. Join to the user table at render time so name changes retroactively update all prior messages.

```typescript
const prettyMessages: PrettyMessage[] = Array.from(messages)
  .concat(systemMessages)
  .sort((a, b) => (a.sent.toDate() > b.sent.toDate() ? 1 : -1))
  .map(message => {
    const user = [...onlineUsers, ...offlineUsers].find(
      u => u.identity.toHexString() === message.sender.toHexString()
    );
    return {
      senderName: user?.name || message.sender.toHexString().substring(0, 8),
      text: message.text,
      sent: message.sent,
      kind: Identity.zero().isEqual(message.sender) ? 'system' : 'user',
    };
  });
```

`Identity.zero()` is the server's own identity — use it to mark system-generated messages.

---

## Event Callbacks (`onInsert` / `onDelete` / `onUpdate`)

Use these for event-driven side effects (notifications, sounds, animations) rather than just state.

```typescript
const [onlineUsers] = useTable(
  tables.user.where(r => r.online.eq(true)),
  {
    onInsert: user => {
      const name = user.name || user.identity.toHexString().substring(0, 8);
      setSystemMessages(prev => [
        ...prev,
        { sender: Identity.zero(), text: `${name} has connected.`, sent: Timestamp.now() },
      ]);
    },
    onDelete: user => {
      const name = user.name || user.identity.toHexString().substring(0, 8);
      setSystemMessages(prev => [
        ...prev,
        { sender: Identity.zero(), text: `${name} has disconnected.`, sent: Timestamp.now() },
      ]);
    },
  }
);
```

**Rules:**
- Callbacks fire in two contexts: after a reducer runs (incremental update) AND on initial subscribe (cache population). Make handlers idempotent.
- `onInsert` on a `.where(r => r.online.eq(true))` subscription fires when a user becomes online — not just when the row is first created.
- `onDelete` on the same subscription fires when a user goes offline — the row still exists server-side but no longer matches the filter.

---

## Key Patterns Summary

| Task | Pattern |
|---|---|
| Read live table data | `const [rows] = useTable(tables.<name>)` |
| Filter subscriptions | `useTable(tables.<name>.where(r => r.<col>.eq(<val>)))` |
| Write to database | `const fn = useReducer(reducers.<name>); fn({ ...args })` |
| Get local identity | `const { identity } = useSpacetimeDB()` |
| Event callbacks | Second arg to `useTable`: `{ onInsert, onUpdate, onDelete }` |
| Store identity across reloads | `localStorage` token via `withToken()` |
| System messages (server identity) | `Identity.zero()` |
| Server-authoritative timestamp | `ctx.timestamp` inside reducer |
| Abort a reducer with user error | `throw new SenderError('reason')` |
