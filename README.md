# 🚀 spacetime-multiplayer-skill

A **Claude skill** that analyses a singleplayer web game codebase or implementation plan and produces a detailed, staged, project-specific multiplayer integration plan using [SpacetimeDB](https://spacetimedb.com/).

---

## What It Does

Point this skill at a singleplayer game — a codebase or a written plan — and it will:

1. **Assess** the project: detect the tech stack, inventory all game state, identify the game loop pattern, and map out what needs to be shared vs. what stays local.
2. **Detect the client mode** — React (hooks-based) or TypeScript-only (direct callbacks) — and produce a plan that uses the correct API throughout.
3. **Produce** a complete `<projectname>-spacetimeMP-plans.md` implementation plan, broken into clean phases that keep the game shippable at every step.

Every plan includes real, project-specific code — not generic templates. Tables, reducers, client integration, file paths, and checklists are all tailored to the actual game being assessed.

---

## Client Modes

The skill detects which integration style suits the project and uses it consistently across every phase:

| Mode | When Used | Client API |
|---|---|---|
| **React mode** | Project uses React (`.tsx` files, JSX, React in `package.json`) | `SpacetimeDBProvider`, `useTable(tables.x)`, `useReducer(reducers.x)`, `useSpacetimeDB()` |
| **TypeScript mode** | Vite + TypeScript only, no React — or explicitly requested | Direct `DbConnection` callbacks: `conn.db.x.onInsert`, `conn.db.x.onUpdate`, `conn.reducers.x()` |

---

## Supported Stacks

The skill includes deep integration patterns for:

| Stack | Pattern Used |
|---|---|
| React + Three.js (raw) | Ref Store Pattern — RAF reads a plain `Map`, no re-render storms |
| React Three Fiber | Zustand store + `useFrame` bridge |
| React + Phaser | EventBus bridge between React hooks and Phaser scenes |
| Vanilla Three.js / TypeScript | Direct `DbConnection` callbacks, no React needed |

---

## Output Structure

The generated plan follows a 5-phase staging approach:

| Phase | Goal |
|---|---|
| **1 — Foundation** | Replace local state with SpacetimeDB-backed state. Game still feels singleplayer. |
| **2 — Presence** | Render all connected players. Multiplayer becomes visible. |
| **3 — Game Systems** | Add the project's specific multiplayer mechanics (world state, combat, economy, etc.) |
| **4 — Authority** | Move trust-sensitive logic server-side. Validate actions. Prevent cheating. |
| **5 — Auth & Identity** | Named players, persistent identity across sessions via SpacetimeAuth. |

Each phase includes both a **React mode** and a **TypeScript mode** code path where relevant, plus:
- Full server module code using the SpacetimeDB 2.0 TypeScript API
- `spacetime` CLI commands for publish, generate, and deploy
- A phase completion checklist

---

## Installation

This skill is distributed as a `.skill` file (a zip archive) compatible with Claude's skill system.

1. Download `spacetime-multiplayer.skill` from the [releases page](https://github.com/MushroomFleet/spacetime-multiplayer-skill/releases).
2. Install it into your Claude skills directory (e.g. `/mnt/skills/user/`):
   ```bash
   cp spacetime-multiplayer.skill /mnt/skills/user/
   ```
3. Claude will automatically detect and load the skill on next use.

---

## Usage

Trigger the skill by providing a game codebase or plan alongside a multiplayer intent. Example prompts:

```
"Using the spacetime-multiplayer skill, here's my game plan: [paste plan]"

"Add SpacetimeDB multiplayer to this Three.js game codebase."

"Stage multiplayer features for this React + Vite game."

"Add multiplayer to this TypeScript Vite game — no React."
```

Claude will read your input, assess it in detail, then write a `<projectname>-spacetimeMP-plans.md` file to your outputs.

---

## About SpacetimeDB

This skill is built around [SpacetimeDB](https://spacetimedb.com/) — a real-time backend that combines serverside compute, transactional storage, and real-time networking into a single platform. It was originally developed as the backend for the MMORPG [BitCraft Online](https://bitcraftonline.com), built by just 7 engineers.

SpacetimeDB 2.0 adds first-class TypeScript/JavaScript support, making it a natural fit for web game stacks.

- 🌐 Website: [spacetimedb.com](https://spacetimedb.com/)
- 📦 GitHub: [clockworklabs/SpacetimeDB](https://github.com/clockworklabs/SpacetimeDB)
- 📖 Docs: [spacetimedb.com/docs](https://spacetimedb.com/docs)
- 💬 Discord: [discord.gg/spacetimedb](https://discord.gg/spacetimedb)

> This skill is an independent community tool and is not officially affiliated with Clockwork Labs or SpacetimeDB.

---

## Skill Contents

```
spacetime-multiplayer/
├── SKILL.md                        ← Core skill instructions and output template
└── references/
    └── stack-patterns.md           ← Deep integration patterns by stack (Three.js, R3F, Phaser, Vanilla/TS)
```

---

## Changelog

### v1.1.0
- **Dual client mode** — skill now detects and fully supports both React (hooks) and TypeScript-only (direct `DbConnection` callbacks) projects. Every phase in the output plan shows the correct path for the detected mode.
- **Corrected SpacetimeDB 2.0 server API** — all server module code updated from deprecated decorator syntax (`@table`, `@reducer`) to the correct `schema()` / `table()` / `t.*` / `spacetimedb.reducer()` API from `spacetimedb/server`.
- **Corrected connection API** — replaced deprecated `.withModuleName()` with `.withDatabaseName()` throughout. Token now keyed by `HOST/DB_NAME` for multi-environment safety.
- **Corrected React hooks API** — replaced old string-based `useTable<DbConnection, T>('tableName')` calls with the correct generated `useTable(tables.x)` / `useReducer(reducers.x)` pattern.
- **TypeScript-only stack pattern** — `references/stack-patterns.md` Vanilla/TypeScript section rewritten with correct `DbConnection` builder and table callback API.
- **New gotchas** — added `onInsert` idempotency warning (fires for pre-existing rows on subscribe) and explicit deprecation notice for `.withModuleName()`.

### v1.0.0
- Initial release: React-focused 5-phase multiplayer staging skill with stack-pattern reference.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{spacetime_multiplayer_skill,
  title = {Spacetime Multiplayer Skill: A Claude skill for staging SpacetimeDB multiplayer integration},
  author = {[Drift Johnson]},
  year = {2025},
  url = {https://github.com/MushroomFleet/spacetime-multiplayer-skill},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)


### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{spacetime_multiplayer_skill,
  title = {Spacetime Multiplayer Skill: A Claude skill for staging SpacetimeDB multiplayer integration},
  author = {[Drift Johnson]},
  year = {2025},
  url = {https://github.com/MushroomFleet/spacetime-multiplayer-skill},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
