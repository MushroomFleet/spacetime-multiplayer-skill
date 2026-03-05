# SpacetimeDB Multiplayer Integration Plan
## Project: AstroMiner
> Stack: React 18 + Three.js (raw) + Zustand + Vite + TypeScript  
> Generated: 2026-03-05

---

## Executive Summary
AstroMiner is a 3D browser-based space mining game where a player flies a ship through an asteroid field, mines ore, and upgrades at a space station. Multiplayer will add shared asteroid fields (shared world state), visible other players' ships, competitive/cooperative mining, and a persistent leaderboard of credits — introduced in clean phases so the game remains shippable after each one. The core challenge is bridging SpacetimeDB's reactive subscriptions into AstroMiner's raw `requestAnimationFrame` loop without React re-render storms.

---

## Codebase Assessment

### Detected Stack
| Dependency | Role |
|---|---|
| `react` ^18 | UI layer, HUD, StationMenu |
| `three` | 3D rendering, scene, camera |
| `zustand` | Global game state store |
| `vite` | Build / dev server |
| `typescript` | Language |

No existing networking. No auth system. Identity is implicit (single local player).

### State Inventory
| State | Current location | Multiplayer scope | Phase |
|---|---|---|---|
| Ship position (x,y,z) | `gameStore.ts` Zustand | Shared — all players see all ships | 1 |
| Ship rotation (yaw, pitch) | `gameStore.ts` Zustand | Shared — all players see all ships | 1 |
| Ship health (0–100) | `gameStore.ts` Zustand | Shared — visible to others | 1 |
| Ship fuel (0–100) | `gameStore.ts` Zustand | Local only — no gameplay reason to share | — |
| Ore inventory Map | `gameStore.ts` Zustand | Server-authoritative (cheat target) | 3 |
| Credits | `gameStore.ts` Zustand | Server-authoritative (cheat target) | 3 |
| Asteroid positions | `game/asteroids.ts` generated locally | Shared world — must be identical for all | 2 |
| Asteroid oreAmount remaining | `game/asteroids.ts` | Server-authoritative (changes as mined) | 2 |
| Laser charge | `game/laser.ts` | Local only | — |
| Camera state | `GameCanvas.tsx` | Local only | — |
| Station modal open | React `useState` | Local only | — |

### Game Loop
RAF loop lives in `GameCanvas.tsx` inside a `useEffect`. Each frame: reads input from a `useRef` keymap → calls physics.ts to update position → updates Zustand store → Three.js reads store each frame to position meshes.

**Integration strategy:** Because this is raw Three.js with a manual RAF loop (not R3F), we use the **Ref Store Pattern** — SpacetimeDB `onUpdate` callbacks write into a plain `Map` ref; the RAF loop reads it every frame. This avoids React re-renders for positional data entirely. Zustand remains for UI-facing state (HUD, menus).

### Integration Complexity: Medium
Three.js raw + Zustand is well-understood but requires careful wiring of the SpacetimeDB callbacks into the existing store without disrupting the RAF loop. Shared asteroid world state adds moderate complexity (seeded generation or server-owned table).

---

## Prerequisites

```bash
# Install SpacetimeDB CLI
curl -sSf https://install.spacetimedb.com | sh

# Install client SDK into existing Vite project
pnpm install spacetimedb

# Initialise dev project (creates cursor rules, server/ scaffold)
spacetime dev
```

**Server module language: TypeScript** — the team is already in a TypeScript codebase, so a TypeScript module minimises context switching. Note: SpacetimeDB 2.0 TypeScript modules run inside V8 embedded in the DB. If you need maximum throughput later, the module can be rewritten in Rust with no client-side changes (the SDK bindings are generated from the schema, not the language).

**New project structure after `spacetime dev`:**
```
astrominer/
  client/          ← existing Vite app (rename src/ → client/src/ or configure)
  server/          ← new SpacetimeDB TypeScript module
    src/
      module.ts
    package.json
```

---

## Phase 1: Foundation — Ship State on SpacetimeDB
*Goal: Player ship state lives in SpacetimeDB. Game plays identically to before. No other players visible yet.*

### 1.1 Server Module — Player Table

```typescript
// server/src/module.ts
import { table, reducer, primaryKey, ReducerContext, Identity } from 'spacetimedb';

@table({ public: true })
export class Player {
  @primaryKey identity: Identity;
  x: number = 0;
  y: number = 0;
  z: number = 0;
  yaw: number = 0;
  pitch: number = 0;
  health: number = 100;
  name: string = 'Pilot';
}

// Called by client on connect
@reducer
export function spawnPlayer(ctx: ReducerContext, name: string) {
  const existing = Player.filterByIdentity(ctx.sender).first();
  if (existing) return; // already spawned
  Player.insert({
    identity: ctx.sender,
    x: (Math.random() - 0.5) * 200,
    y: 0,
    z: (Math.random() - 0.5) * 200,
    yaw: 0, pitch: 0,
    health: 100,
    name,
  });
}

// Throttled by client to ~20/sec
@reducer
export function updateShip(
  ctx: ReducerContext,
  x: number, y: number, z: number,
  yaw: number, pitch: number
) {
  Player.filterByIdentity(ctx.sender).update({ x, y, z, yaw, pitch });
}

// Called on clean disconnect or when player docks
@reducer
export function despawnPlayer(ctx: ReducerContext) {
  Player.filterByIdentity(ctx.sender).delete();
}
```

**Build and run locally:**
```bash
cd server
spacetime start            # starts local SpacetimeDB on port 3000
spacetime publish astrominer --skip-clippy
```

**Generate TypeScript bindings:**
```bash
mkdir -p client/src/module_bindings
spacetime generate --lang typescript \
  --out-dir client/src/module_bindings \
  --project-path server
```

This generates `client/src/module_bindings/`:
```
module_bindings/
  player_table.ts
  player_type.ts
  update_ship_reducer.ts
  spawn_player_reducer.ts
  index.ts           ← re-exports DbConnection
```

### 1.2 Wrap App with SpacetimeDBProvider

```tsx
// client/src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { SpacetimeDBProvider } from 'spacetimedb/react';
import { DbConnection, ErrorContext } from './module_bindings';
import App from './App';

const WS_URL = import.meta.env.PROD
  ? 'wss://maincloud.spacetimedb.com'
  : 'ws://localhost:3000';

const connectionBuilder = DbConnection.builder()
  .withUri(WS_URL)
  .withModuleName('astrominer')
  .withToken(localStorage.getItem('stdb_token') || undefined)
  .onConnect((conn, identity, token) => {
    localStorage.setItem('stdb_token', token);
    // Spawn or re-join
    conn.reducers.spawnPlayer('Pilot');
  })
  .onDisconnect(() => console.log('Disconnected'))
  .onConnectError((_ctx: ErrorContext, err: Error) => console.error(err));

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <SpacetimeDBProvider connectionBuilder={connectionBuilder}>
      <App />
    </SpacetimeDBProvider>
  </StrictMode>
);
```

### 1.3 Bridge SpacetimeDB into the Existing RAF Loop

Create a new hook that owns the SpacetimeDB → Three.js bridge:

```tsx
// client/src/hooks/useSpacetimeBridge.ts
import { useRef } from 'react';
import { useTable, useSpacetimeDB } from 'spacetimedb/react';
import { DbConnection, Player } from '../module_bindings';
import * as THREE from 'three';

export interface RemotePlayerState {
  position: THREE.Vector3;
  quaternion: THREE.Quaternion;
  mesh: THREE.Mesh | null;
}

export function useSpacetimeBridge(scene: THREE.Scene | null) {
  const conn = useSpacetimeDB<DbConnection>();
  const remotePlayersRef = useRef<Map<string, RemotePlayerState>>(new Map());

  useTable<DbConnection, Player>('player', undefined, {
    onInsert: (player) => {
      const id = player.identity.toHexString();
      if (player.identity.isEqual(conn.identity)) return; // skip self

      const geo = new THREE.ConeGeometry(0.5, 2, 8);
      const mat = new THREE.MeshStandardMaterial({ color: 0x4488ff });
      const mesh = scene ? new THREE.Mesh(geo, mat) : null;
      if (mesh && scene) scene.add(mesh);

      remotePlayersRef.current.set(id, {
        position: new THREE.Vector3(player.x, player.y, player.z),
        quaternion: new THREE.Quaternion().setFromEuler(
          new THREE.Euler(player.pitch, player.yaw, 0)
        ),
        mesh,
      });
    },
    onUpdate: (_, player) => {
      const id = player.identity.toHexString();
      if (player.identity.isEqual(conn.identity)) return;
      const state = remotePlayersRef.current.get(id);
      if (!state) return;
      state.position.set(player.x, player.y, player.z);
      state.quaternion.setFromEuler(new THREE.Euler(player.pitch, player.yaw, 0));
    },
    onDelete: (player) => {
      const id = player.identity.toHexString();
      const state = remotePlayersRef.current.get(id);
      if (state?.mesh && scene) {
        scene.remove(state.mesh);
        state.mesh.geometry.dispose();
      }
      remotePlayersRef.current.delete(id);
    },
  });

  // Call this once per RAF frame to apply buffered state to meshes
  const syncRemotePlayers = () => {
    remotePlayersRef.current.forEach((state) => {
      if (state.mesh) {
        state.mesh.position.copy(state.position);
        state.mesh.quaternion.copy(state.quaternion);
      }
    });
  };

  return { conn, remotePlayersRef, syncRemotePlayers };
}
```

### 1.4 Update GameCanvas to Call Reducer + Sync Meshes

```tsx
// client/src/components/GameCanvas.tsx  (key changes only)
import { useSpacetimeBridge } from '../hooks/useSpacetimeBridge';

export function GameCanvas() {
  const sceneRef = useRef<THREE.Scene | null>(null);
  // ... existing setup ...

  const { conn, syncRemotePlayers } = useSpacetimeBridge(sceneRef.current);

  // Throttle tracker for ship updates
  const lastSendRef = useRef(0);

  useEffect(() => {
    // ... existing scene/renderer/camera setup unchanged ...

    let frameId: number;
    const animate = (time: number) => {
      frameId = requestAnimationFrame(animate);

      // 1. Existing local physics (unchanged)
      const dt = ...; // delta time
      updateShipPhysics(dt);

      // 2. Send position to SpacetimeDB at ~20fps
      if (time - lastSendRef.current > 50) {
        const { x, y, z, yaw, pitch } = getLocalShipState();
        conn.reducers.updateShip(x, y, z, yaw, pitch);
        lastSendRef.current = time;
      }

      // 3. Apply remote player positions (reads refs, no re-renders)
      syncRemotePlayers();

      renderer.render(scene, camera);
    };
    animate(0);
    return () => cancelAnimationFrame(frameId);
  }, [conn, syncRemotePlayers]);
  // ...
}
```

### Phase 1 Checklist
- [ ] `spacetime start` runs without errors
- [ ] Module publishes: `spacetime publish astrominer`
- [ ] `spacetime generate` produces `module_bindings/` with no TS errors
- [ ] `SpacetimeDBProvider` wraps app in `main.tsx`
- [ ] `spawnPlayer` reducer called on connect
- [ ] `updateShip` called ~20/s from RAF loop (check Network tab: WS frames)
- [ ] Player row visible in Maincloud dashboard table view
- [ ] Game plays identically to Phase 0 singleplayer

---

## Phase 2: Shared Asteroid World
*Goal: All players see the same asteroids. Mining by anyone depletes shared ore. Destroyed asteroids disappear for everyone.*

This is the key multiplayer world-state problem. Two options:

**Option A — Server-owned asteroids (recommended):** The server generates and owns all asteroid rows. Any player can mine them. This is the correct approach for a shared world.

**Option B — Seeded client generation:** All clients generate the same asteroids from a shared seed. Only depletion/destruction is tracked server-side. Lower bandwidth, slightly more complex to keep in sync.

**Recommendation: Option A** — simpler to reason about and SpacetimeDB handles it efficiently.

### 2.1 Server Module — Asteroid Table

```typescript
// server/src/module.ts (additions)
import { tableIndex } from 'spacetimedb';

export type OreType = 'iron' | 'gold' | 'platinum';

@table({ public: true })
export class Asteroid {
  @primaryKey id: number;
  x: number;
  y: number;
  z: number;
  size: number;       // 1–5
  oreType: OreType;
  oreRemaining: number;
}

// Called once at module init to seed asteroids
@reducer
export function initAsteroids(ctx: ReducerContext) {
  // Only allow this once
  if (Asteroid.count() > 0) return;
  
  const oreTypes: OreType[] = ['iron', 'gold', 'platinum'];
  for (let i = 0; i < 200; i++) {
    const size = Math.ceil(Math.random() * 5);
    Asteroid.insert({
      id: i,
      x: (Math.random() - 0.5) * 2000,
      y: (Math.random() - 0.5) * 200,
      z: (Math.random() - 0.5) * 2000,
      size,
      oreType: oreTypes[Math.floor(Math.random() * 3)],
      oreRemaining: size * 10,
    });
  }
}

// Called ~1/sec while laser is active on a target
@reducer
export function mineAsteroid(ctx: ReducerContext, asteroidId: number) {
  const player = Player.filterByIdentity(ctx.sender).first();
  if (!player) return;

  const asteroid = Asteroid.filterById(asteroidId).first();
  if (!asteroid || asteroid.oreRemaining <= 0) return;

  // Validate range server-side
  const dx = player.x - asteroid.x;
  const dy = player.y - asteroid.y;
  const dz = player.z - asteroid.z;
  const dist = Math.sqrt(dx * dx + dy * dy + dz * dz);
  if (dist > 50) return; // must be within 50 units

  const extracted = Math.min(1, asteroid.oreRemaining);
  asteroid.update({ oreRemaining: asteroid.oreRemaining - extracted });

  if (asteroid.oreRemaining - extracted <= 0) {
    asteroid.delete();
  }

  // Add ore to player inventory
  const existing = OreInventory.filterByIdentityAndOreType(ctx.sender, asteroid.oreType).first();
  if (existing) {
    existing.update({ amount: existing.amount + extracted });
  } else {
    OreInventory.insert({ identity: ctx.sender, oreType: asteroid.oreType, amount: extracted });
  }
}
```

### 2.2 Ore Inventory Table

```typescript
// server/src/module.ts (additions)
@table({ public: false }) // private — only the owning player sees their own
export class OreInventory {
  @primaryKey identity: Identity;
  @primaryKey oreType: OreType;
  amount: number = 0;
}
```

### 2.3 Client — Asteroid Sync Hook

```tsx
// client/src/hooks/useAsteroidSync.ts
import { useRef } from 'react';
import { useTable } from 'spacetimedb/react';
import { DbConnection, Asteroid } from '../module_bindings';
import * as THREE from 'three';

export function useAsteroidSync(scene: THREE.Scene | null) {
  const asteroidMeshesRef = useRef<Map<number, THREE.Mesh>>(new Map());

  useTable<DbConnection, Asteroid>('asteroid', undefined, {
    onInsert: (asteroid) => {
      const radius = asteroid.size * 0.5;
      const geo = new THREE.IcosahedronGeometry(radius, 1);
      const mat = new THREE.MeshStandardMaterial({
        color: asteroid.oreType === 'platinum' ? 0xc0c0c0 :
               asteroid.oreType === 'gold'     ? 0xffd700 : 0x888888,
        roughness: 0.9,
      });
      const mesh = new THREE.Mesh(geo, mat);
      mesh.position.set(asteroid.x, asteroid.y, asteroid.z);
      if (scene) scene.add(mesh);
      asteroidMeshesRef.current.set(asteroid.id, mesh);
    },
    onUpdate: (_, asteroid) => {
      // Visual damage: scale down as ore depletes
      const mesh = asteroidMeshesRef.current.get(asteroid.id);
      if (mesh) {
        const pct = asteroid.oreRemaining / (asteroid.size * 10);
        mesh.scale.setScalar(0.4 + pct * 0.6);
      }
    },
    onDelete: (asteroid) => {
      const mesh = asteroidMeshesRef.current.get(asteroid.id);
      if (mesh && scene) {
        scene.remove(mesh);
        mesh.geometry.dispose();
      }
      asteroidMeshesRef.current.delete(asteroid.id);
    },
  });

  return { asteroidMeshesRef };
}
```

### 2.4 Replace Client-Side Mining Logic

```tsx
// client/src/game/laser.ts — replace mineAsteroid call

// BEFORE
function mineNearest() {
  const target = findAsteroidInRange(localPos, 50);
  if (target) {
    target.oreRemaining -= 1;
    addToInventory(target.oreType, 1);
  }
}

// AFTER — fire reducer, let server update authoritative asteroid state
function mineNearest(conn: DbConnection, localPos: THREE.Vector3, asteroids: Asteroid[]) {
  const target = asteroids
    .filter(a => a.oreRemaining > 0)
    .find(a => new THREE.Vector3(a.x, a.y, a.z).distanceTo(localPos) < 50);
  
  if (target) {
    conn.reducers.mineAsteroid(target.id);
    // Inventory update will arrive via useTable subscription
  }
}
```

### 2.5 Initialize Asteroids on First Deploy

```bash
# After publishing the module, call initAsteroids once via CLI
spacetime call astrominer initAsteroids
# Or add it to identityConnected if this is the first connection ever
```

### Phase 2 Checklist
- [ ] `initAsteroids` called once; 200 asteroids visible in dashboard
- [ ] Asteroid meshes spawn on client from `onInsert`
- [ ] Mining calls `mineAsteroid` reducer
- [ ] Asteroid scales down visually as ore depletes
- [ ] Asteroid row deleted and mesh removed when fully mined
- [ ] Two clients: mining in one window depletes the same asteroid in the other
- [ ] Ore inventory increments server-side (visible in dashboard)

---

## Phase 3: Economy & Station
*Goal: Credits, selling ore, and ship repair are server-authoritative. Leaderboard visible to all.*

### 3.1 Server Module — Credits & Station

```typescript
// server/src/module.ts (additions)
const ORE_PRICES: Record<OreType, number> = {
  iron: 10,
  gold: 50,
  platinum: 200,
};
const REPAIR_COST_PER_HP = 2;

@table({ public: true }) // public so leaderboard works
export class PlayerCredits {
  @primaryKey identity: Identity;
  credits: number = 1000; // starting credits
}

@reducer
export function sellOre(ctx: ReducerContext) {
  // Validate: player must be within 10 units of station (0,0,0)
  const player = Player.filterByIdentity(ctx.sender).first();
  if (!player) return;
  const dist = Math.sqrt(player.x ** 2 + player.y ** 2 + player.z ** 2);
  if (dist > 10) return; // not docked

  let earned = 0;
  for (const oreType of ['iron', 'gold', 'platinum'] as OreType[]) {
    const inv = OreInventory.filterByIdentityAndOreType(ctx.sender, oreType).first();
    if (inv && inv.amount > 0) {
      earned += inv.amount * ORE_PRICES[oreType];
      inv.delete();
    }
  }
  if (earned === 0) return;

  const credits = PlayerCredits.filterByIdentity(ctx.sender).first();
  if (credits) {
    credits.update({ credits: credits.credits + earned });
  } else {
    PlayerCredits.insert({ identity: ctx.sender, credits: 1000 + earned });
  }
}

@reducer
export function repairShip(ctx: ReducerContext, hpAmount: number) {
  const player = Player.filterByIdentity(ctx.sender).first();
  if (!player) return;
  const dist = Math.sqrt(player.x ** 2 + player.y ** 2 + player.z ** 2);
  if (dist > 10) return;

  const cost = Math.min(hpAmount, 100 - player.health) * REPAIR_COST_PER_HP;
  const credits = PlayerCredits.filterByIdentity(ctx.sender).first();
  if (!credits || credits.credits < cost) return;

  credits.update({ credits: credits.credits - cost });
  player.update({ health: Math.min(100, player.health + hpAmount) });
}
```

### 3.2 Client — Station Menu Integration

```tsx
// client/src/components/StationMenu.tsx
import { useSpacetimeDB, useTable } from 'spacetimedb/react';
import { DbConnection, PlayerCredits, OreInventory } from '../module_bindings';

export function StationMenu({ onClose }: { onClose: () => void }) {
  const conn = useSpacetimeDB<DbConnection>();
  const { rows: creditRows } = useTable<DbConnection, PlayerCredits>('player_credits');
  const { rows: inventory } = useTable<DbConnection, OreInventory>('ore_inventory');

  const myCredits = creditRows.find(r => r.identity.isEqual(conn.identity))?.credits ?? 0;

  return (
    <div className="station-menu">
      <h2>Space Station</h2>
      <p>Credits: {myCredits}</p>
      <h3>Inventory</h3>
      {inventory.map(item => (
        <div key={item.oreType}>
          {item.oreType}: {item.amount} units
        </div>
      ))}
      <button onClick={() => conn.reducers.sellOre()}>Sell All Ore</button>
      <button onClick={() => conn.reducers.repairShip(100)}>Repair (full)</button>
      <button onClick={onClose}>Undock</button>
    </div>
  );
}
```

### 3.3 Leaderboard (HUD)

```tsx
// client/src/components/HUD.tsx (addition)
import { useTable } from 'spacetimedb/react';
import { DbConnection, PlayerCredits, Player } from '../module_bindings';

export function Leaderboard() {
  const { rows: credits } = useTable<DbConnection, PlayerCredits>('player_credits');
  const { rows: players } = useTable<DbConnection, Player>('player');

  const sorted = [...credits].sort((a, b) => b.credits - a.credits).slice(0, 5);

  return (
    <div className="leaderboard">
      <h3>Top Miners</h3>
      {sorted.map((entry, i) => {
        const player = players.find(p => p.identity.isEqual(entry.identity));
        return (
          <div key={entry.identity.toHexString()}>
            {i + 1}. {player?.name ?? entry.identity.toHexString().slice(0, 8)} — {entry.credits}cr
          </div>
        );
      })}
    </div>
  );
}
```

### Phase 3 Checklist
- [ ] `sellOre` reducer validates docking range server-side
- [ ] Credits update reactively in StationMenu
- [ ] Leaderboard shows top 5 across all connected players
- [ ] `repairShip` deducts credits, increases health atomically

---

## Phase 4: Authority & Anti-Cheat
*Goal: Validate all economy-affecting actions server-side.*

### What needs server validation in AstroMiner

| Action | Cheat risk | Mitigation |
|---|---|---|
| `mineAsteroid` | Client claims to be in range | ✅ Already validates dist < 50 in reducer |
| `sellOre` | Client calls outside station | ✅ Already validates dist < 10 |
| `repairShip` | Client requests more HP than affordable | ✅ Already validates credits >= cost |
| `updateShip` | Client teleports to station to sell | Soft-validate speed (max dist/frame) |

### Speed validation on `updateShip`

```typescript
// server/src/module.ts — harden updateShip
const MAX_SPEED = 50; // units per second
const TICK_RATE = 20; // reducer calls per second expected

@reducer
export function updateShip(
  ctx: ReducerContext,
  x: number, y: number, z: number,
  yaw: number, pitch: number
) {
  const player = Player.filterByIdentity(ctx.sender).first();
  if (!player) return;

  // Soft anti-teleport: reject unreasonable deltas
  const dx = x - player.x, dy = y - player.y, dz = z - player.z;
  const dist = Math.sqrt(dx * dx + dy * dy + dz * dz);
  if (dist > MAX_SPEED / TICK_RATE * 3) return; // 3× tolerance for lag

  Player.filterByIdentity(ctx.sender).update({ x, y, z, yaw, pitch });
}
```

---

## Phase 5: Auth & Persistent Identity
*Goal: Named pilots. Identity persists across page refreshes and sessions.*

SpacetimeDB already assigns a stable cryptographic identity per token. The `localStorage.setItem('stdb_token', token)` in Phase 1 ensures the same identity is recovered on refresh.

For **named accounts** (login across devices), use SpacetimeAuth:

```tsx
// client/src/main.tsx — SpacetimeAuth integration
import { SpacetimeDBProvider } from 'spacetimedb/react';
// See full guide: https://spacetimedb.com/docs/spacetimeauth/react-integration

// SpacetimeAuth provides Google/GitHub OAuth login and returns a token
// compatible with DbConnection.builder().withToken()
```

For Phase 5 of this project, a **name-setting reducer** is sufficient for most use cases:

```typescript
@reducer
export function setPlayerName(ctx: ReducerContext, name: string) {
  if (name.length < 1 || name.length > 24) return;
  Player.filterByIdentity(ctx.sender).update({ name });
}
```

---

## Deployment

```bash
# Local dev
spacetime start
spacetime publish astrominer --skip-clippy

# Maincloud (free — 1.5M reducer calls/month)
# At 20 updates/sec per player, free tier supports ~1 concurrent player
# Pro tier ($25/mo, 65M calls) supports ~40 concurrent players continuously
spacetime publish astrominer --server maincloud
```

**Rough reducer budget for AstroMiner at 10 concurrent players:**
- `updateShip`: 10 players × 20/sec × 3600s/hr = 720,000/hr
- `mineAsteroid`: 10 players × 1/sec × 3600 = 36,000/hr
- **Total ~756,000/hr → ~18M/day** → Pro tier comfortably covers this.

---

## Risk & Gotchas

| Risk | Mitigation |
|---|---|
| RAF loop calling `updateShip` at 60fps | Throttle to 20fps in RAF loop (see Phase 1.4) |
| `onInsert` fires for pre-existing asteroids on subscribe | `useAsteroidSync` `onInsert` is idempotent (checks `asteroidMeshesRef.has()`) |
| Schema changes after launch | Use incremental migrations: https://spacetimedb.com/docs/how-to/incremental-migrations |
| SpacetimeDB 2.0 TS modules still maturing | Switch to Rust module if stability issues arise — client code unchanged |
| Token expiry / identity loss | `localStorage` token + `withToken()` recovers identity on reload |
| Three.js scene not yet initialised when `SpacetimeBridge` runs | Pass `scene` ref; `onInsert` checks `if (scene)` before adding meshes |
| `initAsteroids` called multiple times | Reducer checks `Asteroid.count() > 0` and returns early |

---

## Reference
- SpacetimeDB Docs: https://spacetimedb.com/docs
- TypeScript SDK Reference: https://spacetimedb.com/docs/sdks/typescript
- TypeScript Module Reference: https://spacetimedb.com/docs/modules/typescript
- SpacetimeAuth React: https://spacetimedb.com/docs/spacetimeauth/react-integration
- Incremental Migrations: https://spacetimedb.com/docs/how-to/incremental-migrations
- Quickstart (chat app): https://spacetimedb.com/docs/sdks/typescript/quickstart
- GitHub: https://github.com/clockworklabs/SpacetimeDB
