# The Lost Cities (Unofficial Marrow Port)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of [McJtyMods/LostCities](https://github.com/McJtyMods/LostCities) (`26.4-13.0.1`, commit `faa84e2835a4bd0a4dea296830eb5da25af96a7e`, MIT) written in Blood `0.0.22` for standalone, unmodified vanilla Minecraft `26.4.1`.

> **Not affiliated with McJty or McJtyMods.** Original mod, design, data assets, and GUI textures are copyright McJty and upstream LostCities contributors under the MIT license. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

## Status: `BLOCKED_ON_CORE` (Untagged Working Slice)

This repository is pushed **untagged** (`v0.0.1` is withheld) because 11 of 63 applicable parity items wait on additive Marrow core primitives and one core bug fix (`GAP-LC-00` through `GAP-LC-08`, plus shared `GAP-MA-03`). See [`PARITY.md`](./PARITY.md) for the full 68-row matrix (52 `DONE`, 11 `BLOCKED`, 0 `TODO`, 5 `N/A`).

### What works live on Minecraft `26.4.1`

- **All 322 upstream data assets** across 13 registries (`207` parts, `37` buildings, `14` multibuildings, `39` palettes, `12` variants, `4` styles, `5` citystyles, `2` worldstyles, `3` conditions, `5` scattered, `3` stuff; `0` load errors), with stacked datapack loading and `/reload` tracking.
- **659 resolved blockstates** (`0` missing), including partial property merging, 7-way rotation/mirror/rail-shape transforms, and automatic connection LUTs for panes, iron bars, fences, walls (`9` groups), and stairs (`40` groups).
- **17 built-in profiles and all 163 config keys** (15 public + 2 private outside profiles `bio_wasteland` and `void_outside`), with JSON round-trip and atomic validation.
- **Deterministic city generation** (`9x9` forward-vs-reverse bit-identical): `HGRIDV1` streets, `INTERV1` intersections, legacy/hierarchical highways, 13 railway types (including underground stations and rail dungeons), `2x2`/`3x3` multibuildings, bridges, corridors, parks, fountains, ruins, explosions, edge vines, `atlantis` flooding, and `CitySphere` glass domes with monorails.
- **Loot chests:** `lostcities:chests/lostcitychest`, `lostcities:chests/raildungeonchest`, and vanilla chest loot tables, verified live with deterministic seeds (drained on `on_server_tick` after chunk promotion until `GAP-LC-00` is fixed).
- **Classic bed portal and `lostcities:lostcity` dimension:** Right-click a bed placed on 2 diamond blocks surrounded by 6 skulls to travel into `lostcities:lostcity` (`minecraft:noise`, `min_y=0`, `height=256`, default `biosphere` profile with city-bearing glass domes).
- **In-game `GuiLCConfig` (`OPEN_CONFIG` / `/lostcities config`):** Native dark-slate beveled Minecraft UI with profile list, thumbnail icons, 6 tabs (`Cities`, `Buildings`, `Damage`, `Transport`, `Various`, `All` with 163-key search), and a live `36x36` chunk preview map. Verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).
- **Persistence & networking:** Checksummed `LCW1` world save blob (`lostcities.msav`) and permission-gated C2S/S2C profile sync (`perm_level >= 2`, `[a-z0-9_-]{0,48}`, `24 KiB` cap).
- **Declarative Brigadier commands** (`/lostcities`, alias `/lost`) with non-op permission gating.

### Remaining core blockers (before `v0.0.1`)

- `GAP-LC-00` (P0): `Mc264EntityCombat.handleSetContainerLootTable` calls `be.setChanged()` (deadlocks during `HOOK_CHUNK_GEN`) and returns `false` (`CMD_SERVER_UNHANDLED`) on unloaded or non-container targets.
- `GAP-LC-01` (P0): Staged `RAW_GENERATION` and `TOP_LAYER_MODIFICATION` chunk-gen hooks, batched `LevelChunkSection` writer, and `PoiManager` sync for `needspoi`.
- `GAP-LC-02` (P0): Synchronous batched unloaded-chunk height (`ChunkGenerator.getFirstFreeHeight`) and noise biome (`BiomeSource.createCachingResolver` / `NoiseBiomeResolver.getNoiseBiome`) query.
- `GAP-LC-03` (P0): `CreateWorldScreen$MoreTab` `"Cities"` button target and `SCREEN_FLAG_ALLOW_OVER_MENU` parent support.
- `GAP-LC-04` (P0): Least-privilege `WorldWrite.set_spawner_entity` (without `.Admin`) because `MOB_SPAWNER` is in `BlockEntityTypes.OP_ONLY_CUSTOM_DATA`.
- `GAP-LC-05` (P0): Initial world-spawn and `PlayerSpawnFinder.findSpawn` override for `CavernSpawn`, `SphereSpawn`, `space`/`floating`, and `spawn*` options.
- `GAP-LC-06` (P1): `StructureManager` / `ChunkAccess.getAllReferences` query for `StructureAvoidance`.
- `GAP-LC-07` (P1): `ServerPlayer.startSleepInBed` interception for exact `CanPlayerSleepEvent` parity.
- `GAP-LC-08` (P1): Server-side sandboxed JSON export for `config/lostcities/profiles/*.json`, `/lostcities saveprofile`, `/lostcities exportpart`, and `/lostcities update`.
- `GAP-MA-03` (shared): Deterministic forced `SaplingBlock.advanceTree` (current `apply_bonemeal` retry loop grows saplings probabilistically).

## Capabilities

Declared in `marrow.blood` (least privilege, no `.Admin`):

`[.WorldRead, .WorldWrite, .Gen, .Input, .Hud, .Assets, .Net, .Save]`

## Commands

Root: `/lostcities` (alias `/lost`).

| Subcommand | Permission | Description |
| --- | :---: | --- |
| `config` | 0 | Open `GuiLCConfig` on the client. |
| `debug` | 0 | Print chunk profile, city factor, level, building, highway, and rail info. |
| `stats` | 0 | Print generated chunk, building, block, loot, spawner, and missing-state counts. |
| `map` | 0 | Print a `21x11` ASCII chunk map centered on the player. |
| `profile [name]` | 2 | Show or set the active overworld profile (`disabled` to turn off). |
| `saveprofile <name>` | 2 | Save the active profile into world data (hardened from upstream level 0). |
| `locate <building>` | 2 | Find the nearest matching building within 40 chunks. |
| `locatepart <part>` | 2 | Find the nearest matching part within 30 chunks. |
| `createpart <part>` | 2 | Stamp a building part at the player's chunk. |
| `createbuilding <building> [floors] [cellars]` | 2 | Stamp a building at the player's chunk. |
| `listparts`, `refreshworld`, `revert`, `palette` | 2 | Inspect/manage parts, caches, and palette block lookup. |
| `editpart`, `resumeedit`, `exportpart <name>`, `update` | 3 | Part-editing session and JSON export (`exportpart` saves JSON to world data). |

## Standalone `26.4.1` Data Migrations

- `data/lostcities/lostcities/palettes/common.json`: `minecraft:chain` -> `minecraft:iron_chain`.
- `data/lostcities/lostcities/palettes/bricks_desert_redsand.json`: `minecraft:red_sandstone@2` -> `minecraft:cut_red_sandstone`.
- `data/lostcities/lostcities/palettes/default.json`: `Count` -> `count`.
- `data/lostcities/lostcities/stuff/example.json`: `#forge:stone` -> `#minecraft:base_stone_overworld`.
- `data/lostcities/tags/block/easybreakable.json`: expanded `#c:glass_blocks` to the 18 vanilla glass blocks plus optional `#c:glass_blocks`.
- `data/lostcities/dimension/lostcity.json`: removed `forge:use_server_seed` and `seed`; qualified `minecraft:overworld` preset.
- `data/lostcities/loot_table/chests/*.json`: normalized to `type: "minecraft:chest"`, `minecraft:item`, and single-object `modifier`.

## Build & Verify

```powershell
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <private-temp-db>
marrow fuse --compile . -o lostcities.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <private-temp-db> --release --include-c-tags
```

Verified on `snap-40b25370` (`marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`, `blood 0.0.22`):

- `marrow check . --strict-wiring`: passed (`0` violations).
- `marrow test .`: `14/14` passed (`0` failed, `0` refused).
- `marrow fuse --compile --release --include-c-tags`: `2,326,720 B` (`blake3 dd773fe4bef6ea3b..`, `675` assets, `320` `c:*` tags).
- Live headless Minecraft `26.4.1` E2E (`tests/e2e/`, `0` traps, `0` quarantined):
  - `01_city_720p.json`: `230/231` (1 `strict_logs` violation from `GAP-LC-00`: `CMD_SERVER_UNHANDLED` for `CMD_PLAYER_OP` when a chunk unloaded during `/tp`).
  - `02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`, `minecraft:noise` overworld): `50/50` passed.
  - `03_nonop_720p.json` (`survival`, `cheats: false`): `29/29` passed.
  - `04_reload_720p.json` (save/quit/relaunch `LCW1` persistence): `26/26` passed.

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
