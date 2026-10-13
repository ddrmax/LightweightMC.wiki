# Configuration

The server reads a single file: **`server.properties`** in the current working directory
(`ConfigManager::getInstance().load("server.properties")` inside `Server::start()`).
`/reload` (op level 4) re-reads it at runtime, so most options can be changed without a restart —
options that gate boot-time allocation (planes, port) still need a restart.

## File format

The parser is `include/core/IniParser.hpp`, driven by `include/core/ConfigManager.hpp`:

| Rule | Detail |
| --- | --- |
| Sections | `[name]` headers scope the keys below them |
| Assignment | `key = value`; whitespace around `=` is trimmed |
| Comments | `#` at line start; blank lines ignored |
| Case | Section and key names match **as written** (`gen-style` ≠ `GEN-STYLE`) |
| Missing file | logs `[ConfigManager] Warning: Could not open server.properties. Generating default settings.`, writes a fresh canonical file, and uses defaults for the current run |
| Older schema | missing canonical keys are backfilled, user values are never overwritten, and the log reads `[ConfigManager] Upgraded server.properties from an older schema to the current one (N key(s) added).` |
| Truthiness | `getBool()` accepts `true`, `1`, `yes`, `on` (case-insensitive); anything else is `false` |

### Canonical example (what a fresh install writes)

```ini
[server]
port = 25565
max-players = 100
motd = LightweightMC C++ Engine
[security]
enable-antiscan = true
blocklist-url = https://raw.githubusercontent.com/pebblehost/hunter/master/ips.txt
[world]
gen-style = overworld
superflat-preset = minecraft:flat
world-seed = 0
overworld-active = true
nether-active = true
end-active = true
aether-active = true
aether-special-dimension = true
```

## `server.properties` reference

Every canonical key lives in `ConfigManager::forEachCanonicalDefault()` — that list is the single
source of truth for both fresh files and schema migration.

| Option | Section | Type | Default | Possible values | Notes |
| --- | --- | --- | --- | --- | --- |
| `port` | `server` | uint16 | `25565` | `1`–`65535` | Passed to `NetworkManager::start(port)` (epoll listener). Fallback when absent: `25565`. |
| `max-players` | `server` | int | `100` | `1`…`1024` practical | Logged as `[CONFIG] Max Players: N`. ⚠️ `Server::start()` passes a **50** fallback, so a missing key yields 50 while a canonical file yields 100 — keep the key present. |
| `motd` | `server` | string | `LightweightMC C++ Engine` | any single-line text | Logged at boot and carried to joining clients. Code fallback if absent: `A C++ Minecraft Server`. |
| `enable-antiscan` | `security` | bool | `true` | `true` / `false` | Master switch for the IP-blocklist module; read in `Server.cpp`, `NetworkSocket.cpp` and `ReloadCommand`. Fallback if absent: **`true`**. |
| `blocklist-url` | `security` | string (URL) | `https://raw.githubusercontent.com/pebblehost/hunter/master/ips.txt` | any HTTP(S) raw-text URL, or empty = disabled | Fetched list merged into `antiscan_ips.txt`; a local `custom_ips.txt` is merged too — see [AntiScan & Security](AntiScan-and-Security). |
| `gen-style` | `world` | enum string | `overworld` | `overworld`, `nether`, `aether`, `superflat`, `test-grid` | Base-plane generator: 1.7-style (sea level 62, Perlin, caves, trees) / underworld caverns with lava floor / floating islands with slime-trunk trees / legacy flat layers / protocol-validation grid. |
| `superflat-preset` | `world` | enum string | `minecraft:flat` | `minecraft:flat`, `minecraft:stone`, `minecraft:water` | **Only consulted when `gen-style = superflat`** (read in `src/storage/WorldStorage.cpp`). |
| `world-seed` | `world` | uint64 | `0` | `0`…`18446744073709551615`; `0` = unseeded | Mixed into every LCG/Perlin stream, so the same seed reproduces terrain, biomes, villages, mineshafts, dungeons and ore. Java seeds are signed longs — values ≥ 2^63 are engine-only. |
| `overworld-active` | `world` | bool | `true` | `true` / `false` | ⚠️ Plane id 0 is the fallback plane every accessor uses; setting it `false` makes the server **refuse to boot**. |
| `nether-active` | `world` | bool | `true` | `true` / `false` | Gates allocation of the Nether plane (id `-1`) and its `world-nether.db`. |
| `end-active` | `world` | bool | `true` | `true` / `false` | Gates the End plane (id `1`) — a hollow shell with no ore veins by design. |
| `aether-active` | `world` | bool | `true` | `true` / `false` | Gates the Aether "sky world" (id `100`), a Legends-style **special dimension** sharing the `world_registry`. |
| `aether-special-dimension` | `world` | bool | `true` | `true` / `false` | Marks Aether as a special dimension (ids ≥ 100) rather than a vanilla pre-1.12 plane (`0` / `-1` / `1`). |

### Machine-readable option array

```json
[
  {"option": "port",                     "section": "server",   "type": "uint16", "default": "25565",  "possible": "1..65535",                                     "notes": "epoll listen port; fallback 25565"},
  {"option": "max-players",              "section": "server",   "type": "int",    "default": "100",    "possible": "1..1024",                                      "notes": "code fallback is 50 - keep the key present"},
  {"option": "motd",                     "section": "server",   "type": "string", "default": "LightweightMC C++ Engine", "possible": "any single-line text", "notes": "fallback 'A C++ Minecraft Server'"},
  {"option": "enable-antiscan",          "section": "security", "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "honoured by /reload"},
  {"option": "blocklist-url",            "section": "security", "type": "url",    "default": "https://raw.githubusercontent.com/pebblehost/hunter/master/ips.txt", "possible": "HTTP(S) raw text or empty", "notes": "merged with antiscan_ips.txt and custom_ips.txt"},
  {"option": "gen-style",                "section": "world",    "type": "enum",   "default": "overworld", "possible": "overworld|nether|aether|superflat|test-grid", "notes": "base-plane generator"},
  {"option": "superflat-preset",         "section": "world",    "type": "enum",   "default": "minecraft:flat", "possible": "minecraft:flat|minecraft:stone|minecraft:water", "notes": "only when gen-style=superflat"},
  {"option": "world-seed",               "section": "world",    "type": "uint64", "default": "0",      "possible": "0..2^64-1; 0 = unseeded",                  "notes": "deterministic terrain"},
  {"option": "overworld-active",         "section": "world",    "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "false => server refuses to boot"},
  {"option": "nether-active",            "section": "world",    "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "plane id -1, file world-nether.db"},
  {"option": "end-active",               "section": "world",    "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "plane id 1, no ore veins"},
  {"option": "aether-active",            "section": "world",    "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "plane id 100, file world-aether.db"},
  {"option": "aether-special-dimension", "section": "world",    "type": "bool",   "default": "true",   "possible": "true|false",                                   "notes": "ids >= 100 reserved for special dimensions"}
]
```

## Reading options at runtime

| Accessor | Used for | Behaviour on a missing key |
| --- | --- | --- |
| `getString(section, key, fallback)` | text values | returns `fallback` |
| `get<T>(section, key, fallback)` | `uint16_t`, `int`, `std::uint64_t` | returns `fallback` |
| `getBool(section, key, fallback)` | booleans | returns `fallback` |
| `set(section, key, value)` | write path (`/reload`, tooling) | overwrites the canonical key |

Because every call site passes its own fallback, the **canonical defaults are the only consistent set**:
keep all keys present in the file, otherwise a typo silently changes behaviour.

Related pages: [Commands](Commands) (`/reload`), [World Generation](World-Generation) (`gen-style`,
`world-seed`), [Multiworld & Dimensions](Multiworld-and-Dimensions) (the `*-active` flags).

