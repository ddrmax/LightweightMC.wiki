# Multiworld & Dimensions

A single LightweightMC server hosts **multiple Minecraft-style dimension planes**
at once, keyed by `PlayerSession::worldId`. Each plane gets its own `WorldStorage`
instance, its own SQLite file, its own `GenStyle`, and its own off-thread generation
worker. Standard planes use the pre-1.12 vanilla dimension IDs from Java MC 1.7
(including a **negative** one); a Minecraft Legends-style "special dimension" sits
at id 100; custom planes created with `/world create` allocate ids 101+.

## The plane table

Every plane the server knows about is registered in the SQLite `world_registry`
table inside `server_data.db`. Standard planes are hard-wired in
`NetworkSocket.cpp::NetworkManager::start`; custom planes are appended by
`Database::registerWorld`. See [Storage & Save Files](Storage-and-Save-Files) for
the `world_registry` schema.

| id | Name | Style | SQLite file | Registered by |
| -- | ---- | ----- | ----------- | ------------- |
| **0** | `overworld` | `OVERWORLD` / `SUPERFLAT` / `TEST_GRID` per `[world] gen-style` | `world.db` | `NetworkManager::start` — `planeSpecs[4]` → `Database::setWorldById` |
| **-1** | `nether` | `NETHER` | `world-nether.db` | same |
| **1** | `end` | `END` | `world-end.db` | same |
| **100** | `aether` | `AETHER` | `world-aether.db` | same — reserved in the 100-series so a future Legends-style plane can claim another id without colliding |
| **>= 101** | custom `<name>` | caller-supplied | `world-<safeName>.db` | `Database::registerWorld` via `/world create` |

Two consequences of using the pre-1.12 IDs:

1. **`m_worlds` is a `std::unordered_map<int32_t, unique_ptr<WorldStorage>>`,
   not a vector indexed by worldId.** Subscripting a vector with `worldId = -1`
   (the Nether id) after `static_cast` to `std::size_t` is UB and previously
   crashed the server on any Nether transition. Every accessor uses `find()`
   and falls back to Overworld on a miss.
2. **`NetworkManager::lookupWorldId(name)` returns the int32 sentinel
   `std::numeric_limits<int32_t>::min()` (i.e. -2147483648) on miss**, not `-1`,
   because `-1` is a real Nether id. Callers must test the sentinel, not `id < 0`.

`describeWorld(name, outId, outStyle, outDbPath)` is a friendlier lookup used by
`/world info`; on a hit for Nether it returns `true` with `outId = -1`, so callers
must **not** test `outId` for "not found" the way `lookupWorldId`'s sentinel does.

## Configuration


The `[world]` block in `server.properties` decides which standard planes exist
on startup. Custom planes live only in `world_registry` — no config key per
custom plane:

```ini
[world]
gen-style = overworld
world-seed = 1337
overworld-active = true
nether-active = true
end-active = true
aether-active = true
aether-special-dimension = true
```

| Key | Type | Default | Read at | Effect |
| --- | --- | --- | --- | --- |
| `overworld-active` | bool | `true` | `NetworkManager::start` | If `false`, `start()` refuses to boot and logs an error — every accessor falls back to plane 0 when a session's `worldId` is unknown or a plane is missing. Cannot be turned off. |
| `nether-active` | bool | `true` | `NetworkManager::start` | If `false`, the `world-nether.db` plane is skipped at startup but the `world_registry` row is preserved (`Skipping inactive plane id=…` info log). Re-enable by flipping the key; nothing needs to be re-registered. |
| `end-active` | bool | `true` | same | Same for plane id = 1. |
| `aether-active` | bool | `true` | same | Same for plane id = 100. |
| `aether-special-dimension` | bool | `true` | **written only, never read** — see the mismatch note | Documents that id 100 is the reserved Legends-style slot. The code hard-codes 100 in `planeSpecs[4]` and `kFirstCustomWorldId = 101`; changing this key changes nothing today. |

Standard planes are registered by walking a fixed `planeSpecs` array in
`NetworkSocket.cpp::NetworkManager::start`:

```cpp
struct PlaneSpec
{
    int32_t id;
    const char *dbPath;
    Storage::GenStyle style;
    bool active;
};
const PlaneSpec planeSpecs[4] = {
    {   0,   "world.db",        overworldStyle,              overworldActive},
    {  -1,   "world-nether.db", Storage::GenStyle::NETHER,   netherActive},
    {   1,   "world-end.db",    Storage::GenStyle::END,      endActive},
    { 100,   "world-aether.db", Storage::GenStyle::AETHER,   aetherActive},
};
```

For each spec: if `!spec.active`, log an info (`Skipping inactive plane id=…`)
and continue — the registry row still exists but no `WorldStorage` is created.
Otherwise allocate a `WorldStorage` and `storage->init(spec.dbPath)`, then
call `Database::setWorldById(spec.id, name, style)` (idempotent).

`Database::registerWorld(name, style, &outId)` and `Database::setWorldById(id,
name, style)` are the two halves of the registry: `setWorldById` is used only
for the four hard-wired ids, so a fork that wants `overworld` at a different id
has to switch both places. `registerWorld` picks the next id as
`max(id) + 1` starting at `kFirstCustomWorldId = 101`.

## Style ↔ name mapping

`NetworkWorlds.cpp::styleFromName` (used by `/world create <name> <style>`):

| Style string | `GenStyle` value |
| ------------ | ---------------- |
| `overworld` | `OVERWORLD` (also the fallback for unknown / empty) |
| `nether` | `NETHER` |
| `end` | `END` |
| `aether` | `AETHER` |
| `superflat` | `SUPERFLAT` |
| `test-grid` | `TEST_GRID` |
| anything else | `OVERWORLD` silently (no warn — unlike `NetworkManager::start` which logs) |



## Session → plane resolution

`PlayerSession::worldId` (see `include/player/PlayerSession.hpp:116`) is the
single integer that decides which plane a client is currently on. Every
accessor in `WorldManager` goes through `getWorldStorageFor(session.worldId)`:

```cpp
Storage::WorldStorage &WorldManager::getWorldStorageFor(int32_t worldId)
{
    auto it = network.m_worlds.find(worldId);
    if (it != network.m_worlds.end())
        return *it.second;
    return *network.m_worlds.at(0);   // fall back to Overworld
}
```

The `m_worlds` map is `std::unordered_map<int32_t, unique_ptr<WorldStorage>>` —
keyed by signed `int32_t`, never indexed with `[]` or `at(worldId)` directly.
The pre-1.12 Nether id **−1** is legal; `m_worlds.at(-1)` works and
`std::vector<...>` indexed by −1 is UB. That was the bug `NetworkManager::start`
calls out in the startup comment:

```cpp
Core::Logger::info("[NetworkManager] Multiworld ready: pre-1.12 dimension IDs "
                   "are now signed int32_t (Overworld=0, Nether=-1, End=1, "
                   "Aether=100 reserved special dimension); custom planes via "
                   "/world create get IDs 101+ and are stored in the SQLite "
                   "world_registry table in server_data.db.");
```

## Login flow

`LoginHandler.cpp::handle` (Login Start, packet `0x00`) does not set
`session.worldId` itself. The login path:

1. `LoginHandler::handle` reads the username, resolves the player UUID via
   `PlayerManager::getPlayerUuid(username)`, replies `0x02` Login Success.
2. Calls `PlayerManager::sendPlayPackets(clientFd, session, username, clients,
   worldManager, database, …)`.
3. `sendPlayPackets` calls `worldManager.getWorldStorageFor(session.worldId)`
   (in `src/managers/WorldManager.cpp:219` and other sites).
4. Right after login, `LoginHandler.cpp:52` calls
   `EntityManager::spawnForSession(session, worldManager.getWorldStorageFor(session.worldId), …)`
   so a session on a non-default plane gets its mobs seeded from that plane's
   terrain, not the Overworld's.

`session.worldId` starts at 0 for every fresh session because `PlayerSession`
default-initialises it to 0 (line 116). The `players` SQLite table has a
`world_id INTEGER DEFAULT 0` column and `Database::setPlayerWorldIdByName`
persists a plane change, but **nothing currently reads that column back on
login** — see the mismatch note below.

## Plane switch on `/gotor` (or `/gowe`, `/gworld`)

`GotorCommand` (`include/commands/WorldCommands.hpp`) delegates to
`Server.cpp::consoleCtx.switchPlayerWorld`, which calls
`NetworkManager::lookupWorldId(worldName)` and hands the resulting id to
`NetworkManager::setPlayerWorldId(playerName, id)`:

```cpp
const int32_t id = m_network.lookupWorldId(worldName);
// lookupWorldId returns the -2147483648 sentinel when the plane is
// unknown -- -1 is a *real* Nether id, so callers must compare to the
// sentinel, not to 0 or a sign check.
if (id == std::numeric_limits<int32_t>::min()) return false;
return m_network.setPlayerWorldId(playerName, id);
```

`setPlayerWorldId(playerName, newWorldId)` (in
`src/network/NetworkWorlds.cpp:258`) does the following in order:

1. `m_worlds.find(newWorldId)` — refuse if the plane is not registered.
2. Look up the client by username and require that it's in the `PLAY` state;
   a mid-login player has no position to preserve/animate against.
3. Read the current X/Z of the session and call
   `target->findStandingFeetY(wx, wz, 62)` on the **new** plane so the player
   surfaces on real terrain. If that returns −1 (nowhere to stand on the
   column), the change is refused.
4. Write the new plane's Y/pos into the session.
5. **Clear `session.loadedChunks`** — that set is the "chunks already sent to
   this client" set; clearing it means the next
   `updateChunksAroundPlayer` streams the new plane's chunks fresh.
6. Send an S2C `Position` packet (`0x08`) so the client animates the jump
   instead of walking through walls the player built on the old plane.
7. Assign `session.worldId = newWorldId` (the only place in the codebase that
   writes this field).
8. Persist the change with `Database::setPlayerWorldIdByName(username, newWorldId)`.

Aliases: `gowe` and `gworld`. Requires op level 2. The console can only use
the two-argument form (`/gotor <player> <worldName>`); the one-argument form
only works from a chat client because the console has no world position of
its own (see the `ctx.isConsole` guard in `GotorCommand::execute`).



## `/world` subcommand tree

`WorldCommand::execute` (also `include/commands/WorldCommands.hpp`) wires three
sub-verbs via `CommandContext` closures in `src/core/Server.cpp`:

| Verb | Backing call | Notes |
| ---- | ------------ | ----- |
| `/world list` | `ctx.listWorlds()` → `NetworkManager::listWorldNames()` | Walks live in-memory `m_worlds`; a plane registered but skipped at startup (`active = false` in the config) is **omitted** because the server isn't serving chunks for it. |
| `/world create <name> <style>` | `ctx.createWorld(name, style)` → `NetworkManager::createWorld` | Registers a new plane. Allocates the next id starting at **101** (`kFirstCustomWorldId`), writes a row to `world_registry`, opens `world-<safeName>.db`, sets `GenStyle` from `styleFromName(style)`, copies the Overworld's `worldSeed` (`primary->getWorldSeed()`), and emplaces the `WorldStorage` into `m_worlds`. Idempotent — calling again for the same name returns the same id. |
| `/world info <name>` | `ctx.describeWorld(name, &outId, &outStyle, &outDbPath)` → `NetworkManager::describeWorld` | Returns `true` on hit with `outId` (may legitimately be −1 for Nether) plus the style and the SQLite path. Uses the friendly `outId == -1 is fine` contract — see the plane table above. |

`safeName` for custom planes lowercases and replaces anything outside
`[A-Za-z0-9_-]` with `_` — see `NetworkWorlds.cpp:120`. This prevents a
rogue `/world create ../evil overworld` from smuggling a path traversal into
the working directory.

**There is no `/world delete`.** A plane that lives in `world_registry` stays
in the registry forever; to hide it, set `<name>-active = false` (standard
planes only) or leave the plane unregistered. `/world list` deliberately
skips inactive planes so they're invisible to operators without having to be
deleted.

## Custom-plane db path derivation

`NetworkWorlds.cpp::describeWorld` maps the plane id to its SQLite file:

```cpp
switch (outId)
{
case 0:   outDbPath = "world.db";          break;
case -1:  outDbPath = "world-nether.db";   break;
case 1:   outDbPath = "world-end.db";      break;
case 100: outDbPath = "world-aether.db";   break;
default:  // safeName(name): lower-case, non-[A-Za-z0-9_-] -> '_'
          outDbPath = "world-" + safeName + ".db";
}
```

All plane DBs sit next to `server_data.db` in the process working directory
(the server is documented to be started from the repo root — see
[Installation](Installation)).

## Persistence

Two SQLite structures participate:

- **`world_registry`** in `server_data.db` — one row per registered plane
  (`id`, `name`, `style`). Created by `Database::initWorldRegistry` inside
  `NetworkManager::start`, immediately after `Database::init`. See
  [Storage & Save Files](Storage-and-Save-Files) for the schema and for the
  WAL/NORMAL pragmas.
- **`players.world_id`** in `server_data.db` — the plane a logged-in player
  currently lives on. `Database::setPlayerWorldIdByName(username, worldId)`
  writes it from `NetworkManager::setPlayerWorldId`.

Each plane's per-plane `world*.db` file (`chunks` + `generated_chunks` tables)
is documented on [Storage & Save Files](Storage-and-Save-Files).



## Doc/code mismatches worth flagging

> **`players.world_id` is written but never read on login.** `Database::loadPlayerData`
> (`src/storage/Database.cpp:210`) selects `username`, spawn coordinates,
> last-position, inventory blob, and the `player.dat`-mirrored columns (12..33),
> but **does not** select the `world_id` column, and `LoginHandler::handle`
> never writes `session.worldId` from a `PlayerData` field. So a player who
> used `/gotor nether` and then reconnects gets put back in plane 0 (Overworld)
> even though the DB says plane −1. `Database::setPlayerWorldIdByName`
> continues to persist the change — the wire works for a live session; only
> relogin is affected. Fix by adding `world_id` to the SELECT and copying
> through to `session.worldId` before the first `getWorldStorageFor(session.worldId)`
> call in `sendPlayPackets`.

> **`PlayerSession.hpp` comment says the plane layout differently than the code.** The
> comment block at line 103 documents `worldId = 0 → Overworld, 1 → Nether, 2 → End`,
> "IDs 3..99 reserved", and "IDs 100+ auto-allocated on `/world create`". The
> actual code uses `0 / −1 / 1 / 100` for the standard planes (pre-1.12 vanilla
> IDs) and allocates custom planes starting at `kFirstCustomWorldId = 101`. Read
> the **code**, not the comment, until the comment is fixed.

> **`aether-special-dimension` is not read anywhere.** `ConfigManager.hpp::emit(...)`
> writes the key into `server.properties`, but no `getBool` / `getInt` call
> reads it back — plane id 100 is hard-coded in `planeSpecs[4]`, `describeWorld`'s
> switch, and `kFirstCustomWorldId`. Setting the key to `false` today has no effect.

> **`WorldCommand`'s inline comment says "`/world create` gets IDs 100+"**.
> The registry call sites (`Database::registerWorld`, `NetworkWorlds.cpp::createWorld`)
> use `kFirstCustomWorldId = 101` — 100 is the reserved Aether row. The comment
> is a typo.

> **`pregenerateWorld` at `createWorld` is commented out.** `NetworkWorlds.cpp:210`
> contains `// storage->pregenerateWorld(12);`. A new `/world create <name>`
> currently has an empty plane DB; the first client to walk there generates
> chunks on-demand (login burst). See the same note on
> [World Generation](World-Generation).

## Related pages

- [World Generation](World-Generation) — the per-plane generators, ore profiles,
  and standing-surface helpers `setPlayerWorldId` calls.
- [Storage & Save Files](Storage-and-Save-Files) — SQLite schema for `world_registry`
  and the per-plane chunk store.
- [Configuration](Configuration) — the `[world]` block keys referenced here.
- [Commands](Commands) — the full 84-verb list including `/gotor`,
  `/world list`, `/world create`, `/world info`.
- [Protocol & Clients](Protocol-and-Clients) — where the `0x08 Position` packet
  from a plane switch is on the wire for a given era.
- [Game Rules](Game-Rules) — gamerules consumed by `EntityManager::spawnForSession`
  on login (per-plane mob seeding).

