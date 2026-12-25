# Parity Matrix: The Lost Cities (`lostcities`)

- **Upstream:** `McJtyMods/LostCities`, branch `26.4_neo`, version `26.4-13.0.1`, commit `faa84e2835a4bd0a4dea296830eb5da25af96a7e` (2026-12-20), MIT (`LICENSE` blob `8864d4a39633c1bcb33a8983d146d0b6390ed3d0`).
- **Port:** Unofficial standalone Marrow port (`MarrowMC/lostcities`), clean-room Blood `0.0.22`, Minecraft `26.4.1`, `sdk: "^0.3.8"`.
- **Verified snapshot:** `snap-40b25370` (`marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`).
- **Release status:** `BLOCKED_ON_CORE` (pushed untagged; `v0.0.1` withheld until `GAP-LC-00`..`GAP-LC-08` land and 100% of applicable rows pass live on `26.4.1`).

## Summary Counts

| Status | Count |
| --- | ---: |
| `DONE` | 52 |
| `BLOCKED` | 11 |
| `TODO` | 0 |
| `N/A` (excluded / disabled upstream) | 5 |
| **Total** | **68** |

Applicable parity: **52 / 63 (82.5%)** complete and verified; **11 / 63** blocked on Marrow core (`GAP-LC-00`..`GAP-LC-08`, plus `GAP-MA-03` for deterministic forced sapling growth).

## 1. Profiles & Configuration

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `PRF-01` | All 163 `LostCityProfile` keys across all categories | `DONE` | `profile.blood`; typed struct, defaults, atomic validation, JSON serialize/deserialize round-trip. |
| `PRF-02` | 15 public built-in profiles (`default`, `ancient`, `atlantis`, `biosphere`, `biosphere_caves`, `cavern`, `floating`, `largecities`, `nodamage`, `onlycities`, `rarecities`, `safe`, `space`, `tallbuildings`, `wasteland`) | `DONE` | `profile.blood`; verified in `all_17_profiles_valid_and_json_roundtrip` and live E2E (`onlycities`, `tallbuildings`, `ancient`, `atlantis`, `biosphere`). |
| `PRF-03` | 2 private built-in outside profiles (`bio_wasteland`, `void_outside`) | `DONE` | `profile.blood`; `is_public = false`, referenced by `biosphere` / `space` / `floating`. |
| `PRF-04` | `customized` profile editing and JSON sync | `DONE` | `profile.blood`, `gui.blood`, `codec.blood`; `MAX_PROFILE_JSON_BYTES = 24576`. |
| `PRF-05` | `ModConfig` (14 common/server/client options, `dimensionProfiles`, `todoQueueSize`, portal blocks) | `DONE` | `profile.blood`, `lib.blood`; loaded via `marrow.Save` and refreshed on `on_config_reload` without needless cache clears. |
| `PRF-06` | Commented-out profiles (`waterbubbles`, `chisel`, `realistic`, `water_empty`) | `N/A` | Commented out in upstream `ProfileSetup.java` on `26.4-13.0.1`. |
| `PRF-07` | Disk load/save of `config/lostcities/profiles/*.json` | `BLOCKED` | `GAP-LC-08`. Profiles persist in world save (`LCW1`); server-side disk write/read of `config/lostcities/profiles/` is unavailable (`Files.write_export` from `#809` is client-only and confined to `exports/<mod_id>/`). |

## 2. Data-Driven Assets, Registries & Blockstates

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `AST-01` | All 13 asset registries (322 JSON files under `data/lostcities/lostcities/**`) | `DONE` | `assets.blood`; live load: `parts=207 buildings=37 multi=14 palettes=39 variants=12 styles=4 citystyles=5 worldstyles=2 conditions=3 scattered=5 stuff=3 errors=0`. |
| `AST-02` | Stacked datapack loading + `/reload` revision tracking | `DONE` | `assets.blood`, `lib.blood`; `Data.list_data_resources`, `Data.read_data_resource`, `Data.data_revision`. |
| `AST-03` | `CityStyle` inheritance (`inherit`) and `WorldStyle` selection | `DONE` | `assets.blood`; resolved cleanly with cycle guard. |
| `AST-04` | `PredefinedCity`, `PredefinedBuilding`, `PredefinedStreet` | `DONE` | `assets.blood`, `planners.blood`; tested in `predefined_city_and_dimension_profile_resolution`. |
| `AST-05` | `CompiledPalette` (128-entry, `frompalette`, weighted variants, damaged, info/loot/mob/torch/tag) | `DONE` | `palette.blood`; live resolved `659` blockstates (`missing=0`). |
| `AST-06` | Partial blockstate property resolution (`ns:path[k=v]`) | `DONE` | `palette.blood`; merges overrides onto `block_state_name(block_state_id(base))`. |
| `AST-07` | 7-way `Transform` LUT (rotations, mirrors, rail shapes, facing/axis) | `DONE` | `palette.blood`; tested in `transform_rotate_mirror_and_rail_shapes`. |
| `AST-08` | Pane, iron bar, fence, wall, and stair connection LUTs | `DONE` | `palette.blood`, `chunk_driver.blood` (`cd_correct_connections`); `conn_groups=9, stair_groups=40`, visually verified live. |
| `AST-09` | Standalone `26.4.1` data migrations (palettes, tags, loot tables, dimension) | `DONE` | `iron_chain`, `cut_red_sandstone`, `count`, `#minecraft:base_stone_overworld`, 18 vanilla glass blocks in `easybreakable.json` (+ optional `#c:glass_blocks`), normalized loot tables, `dimension/lostcity.json` without `forge:use_server_seed`. |
| `AST-10` | 18 GUI textures + 5 UTF-8 locales (`en_us`, `de_de`, `en_ud`, `es_ar`, `zh_cn`) | `DONE` | `assets/lostcities/textures/gui/*.png`, `assets/lostcities/lang/*.json`. |
| `AST-11` | 6 block tags (`easybreakable`, `notbreakable`, `foliage`, `needspoi`, etc.) + 2 loot tables (`lostcitychest`, `raildungeonchest`) | `DONE` | `data/lostcities/tags/block/`, `data/lostcities/loot_table/chests/`. Both loot tables verified live. |

## 3. Deterministic Planners & World Generation

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `GEN-01` | `JavaRng` (48-bit LCG), Perlin/Simplex/rarity noise, `pack_cc`, `floor_div` | `DONE` | `rng_noise.blood`; exact `java.util.Random` parity, `9x9` forward-vs-reverse bit-identical determinism. |
| `GEN-02` | `City` placement (radius, Perlin rarity, threshold, spawn-distance, sphere gating) | `DONE` | `planners.blood`. |
| `GEN-03` | `HGRIDV1` hierarchical street grid & `INTERV1` intersections | `DONE` | `planners.blood`; verified live in `/lostcities map`, `GuiLCConfig` preview, and `02_onlycities_avenue_720p.png`. |
| `GEN-04` | Legacy & hierarchical `Highway` planner (levels 0/1, tunnels, supports, bridges) | `DONE` | `planners.blood`, `gen_features.blood`. |
| `GEN-05` | `Railway` planner (all 13 types, underground/surface stations, stairs, rail dungeons) | `DONE` | `planners.blood`, `gen_features.blood`; verified live in `03_subway_station_720p.png` and `raildungeonchest` at `(163, 55, 170)`. |
| `GEN-06` | `MultiChunk` (2x2 / 3x3 multibuildings), `ChunkChars`, `BuildingInfo` | `DONE` | `building_info.blood`; verified live in `onlycities`, `ancient`, `atlantis`, and `biosphere`. |
| `GEN-07` | `HierarchicalBridgePlanner` & legacy bridges, underground corridors, slopes, stairs | `DONE` | `building_info.blood`, `gen_features.blood`. |
| `GEN-08` | Buildings (cellars, floors, roofs, roof parts, doorways, fronts, `@budget(max_heap_allocs: 0)` `stamp_part_fast`) | `DONE` | `gen_features.blood`. |
| `GEN-09` | Streets, parks, fountains, street parts, rubble layer, `StuffGenerator`, `Scattered` | `DONE` | `gen_features.blood`. |
| `GEN-10` | `DamageArea` (explosions, mini-explosions), ruins, decay, edge vines (anchored to intact walls) | `DONE` | `planners.blood`, `gen_features.blood`; verified live in `10_ancient_720p.png`. |
| `GEN-11` | `CitySphere` glass domes, equatorial borders, `clearAbove`/`clearBelow`, monorails, outside profiles | `DONE` | `planners.blood`, `gen_features.blood`; verified live in `lostcities:lostcity` (`(8, 24)` and `(-8, -8)` city-bearing domes, `(8, 8)` ocean dome). |
| `GEN-12` | `LandscapeType` modes (`default`, `floating`, `space`, `cavern`, `spheres`) and `atlantis` sea level | `DONE` | `gen_features.blood`; tested across all 17 profiles; `atlantis` and `spheres` verified live. |
| `GEN-13` | `ChunkDriver` reusable `16x16x384` buffer + vertical-run-coalesced `fill_box`/`set_block` diff flush | `DONE` | `chunk_driver.blood`; verified on both `min_y=-64, h=384` and `min_y=0, h=256`. |
| `GEN-14` | Staged `RAW_GENERATION` + `TOP_LAYER_MODIFICATION` execution (before vanilla features/lighting/mobs) + batched `LevelChunkSection` write + `PoiManager` sync (`needspoi`) | `BLOCKED` | `GAP-LC-01`. Currently runs in `HOOK_CHUNK_GEN` (`ChunkStatusTasks.full`) via `fill_box`/`set_block` (causes occasional `BLOCK_CHANGE_RING_FULL` bursts on dense `atlantis`/noise chunks and runs after vanilla decoration). |
| `GEN-15` | Unloaded-chunk terrain height & noise biome sampling (`city_level`, `citybiomemultipliers`, desert `citystyle`, `Highway`/`Railway`/`Bridge`/`Scattered` `oilrig`, `CitySphere`) | `BLOCKED` | `GAP-LC-02`. `dc_height` uses `height_oracle` (tests) else `profile.groundlevel` to keep generation 100% order-independent; `biome_oracle` awaits `WorldRead.sample_gen_columns`. |
| `GEN-16` | `StructureAvoidance` (`avoidVillages*`, `avoidStructures*`, `avoidFlattening`) | `BLOCKED` | `GAP-LC-06`. Needs `StructureManager` / `ChunkAccess.getAllReferences` query. |
| `GEN-17` | Container loot-table assignment directly inside `HOOK_CHUNK_GEN` without deadlock or `CMD_SERVER_UNHANDLED` | `BLOCKED` | `GAP-LC-00`. Deferred `on_server_tick` drain with `is_loot_container_block` guard works live (verified deterministic `lostcitychest` loot and `raildungeonchest`), but `Mc264EntityCombat.java:661` deadlocks inside `HOOK_CHUNK_GEN` and lines `636`/`650` emit `CMD_SERVER_UNHANDLED` if a chunk unloads before drain (reproduced on `/tp` in `01_city_720p`). |
| `GEN-18` | Mob spawner `SpawnData` entity assignment (`easymobs`, `hardmobs`) without `.Admin` cap | `BLOCKED` | `GAP-LC-04`. Spawner blocks are placed and mob IDs resolved (`zombie`, `skeleton`, `spider`, `blaze`, `witch`), but `MOB_SPAWNER` is in `BlockEntityTypes.OP_ONLY_CUSTOM_DATA` and requires `BE_NBT_ALLOW_OPERATOR` (`.Admin`). |
| `GEN-19` | Non-op block-entity NBT (e.g. furnace coal) during chunk gen | `DONE` | `lib.blood`; drained on `on_server_tick` via `WorldWrite.set_block_entity_nbt` (`GAP-LC-04` also proposes `HOOK_CHUNK_GEN`-safe deferral). |
| `GEN-20` | Deferred sapling growth (`GlobalTodo`) with deterministic `SaplingBlock.advanceTree` | `BLOCKED` | `GAP-MA-03` (shared). Current 3x3-loaded `WorldWrite.apply_bonemeal` retry loop grows saplings probabilistically (trees verified live on rooftops/parks), not deterministically in one forced `advanceTree` call. |

## 4. Dimension, Bed Portal & World Spawn

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `DIM-01` | `lostcities:lostcity` dimension + `dimension_type` (`minecraft:noise`, `min_y=0, h=256`, default `biosphere`) | `DONE` | `data/lostcities/dimension/lostcity.json`, `dimension_type/lostcity.json`; mounts stably and saves cleanly. |
| `DIM-02` | Classic bed portal (bed on 2 diamond blocks surrounded by 6 skulls, configurable, bidirectional) | `DONE` | `portal_spawn.blood`, `lib.blood` (`HOOK_BLOCK_INTERACT`); verified live teleporting into `lostcities:lostcity`. |
| `DIM-03` | Exact `ServerPlayer.startSleepInBed` / `CanPlayerSleepEvent` interception (occupied, `BedRule`, Nether explosion, distance, programmatic sleep) | `BLOCKED` | `GAP-LC-07`. Right-click interception via `HOOK_BLOCK_INTERACT` works live; full sleep-pipeline parity needs a `startSleepInBed` sub-event. |
| `DIM-04` | Initial world-spawn & `PlayerSpawnFinder` override (`CavernSpawn`, `SphereSpawn`, `space`/`floating`, `spawn*`/`forceSpawn*`) | `BLOCKED` | `GAP-LC-05`. `find_safe_spawn_chunk` is implemented and unit-tested in `portal_spawn.blood`, awaiting `setInitialSpawn` / `findSpawn` hook and `WorldWrite.set_world_spawn`. |

## 5. Client UI, Networking & Persistence

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `GUI-01` | `GuiLCConfig` (`SCREEN_ID_CONFIG = 0x4C43`, `OPEN_CONFIG` / `has_config_screen: true`, `/lostcities config`) | `DONE` | `gui.blood`; native dark-slate beveled Minecraft UI, integer pixel grid, verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| `GUI-02` | Profile list, thumbnail sprite (`Ui.sprite`), `Custom`, `Reset`, `WS: Std` toggle, wrapped warning text | `DONE` | `gui.blood`; verified live. |
| `GUI-03` | 6 tabs (`Cities`, `Buildings`, `Damage`, `Transport`, `Various`, `All` with 163-key search filter) | `DONE` | `gui.blood`; verified live. |
| `GUI-04` | Live `36x36` chunk preview map (`Cities` road grid, `Buildings`, `Damage`, `Transport` HW/rail/station, `Spheres` rings, `Rnd` seed) | `DONE` | `gui.blood`; verified live. |
| `GUI-05` | `CreateWorldScreen$MoreTab` `"Cities"` button + preview icon + opening `GuiLCConfig` over `CreateWorldScreen` preserving typed world state | `BLOCKED` | `GAP-LC-03`. `MenuButtonSpec` only supports `MENU_TARGET_TITLE` (`0`) and `MENU_TARGET_PAUSE` (`1`). |
| `NET-01` | `LCW1` checksummed world save blob (`selected_profile`, custom JSON, saved profiles, exported parts) + corrupt-blob rejection | `DONE` | `codec.blood`, `lib.blood`; verified in `04_reload_720p` (`lostcities.msav`, 1,958 B) and `simhost_lifecycle_config_save_and_corrupt_blob`. |
| `NET-02` | C2S/S2C profile sync packets with server-side `perm_level >= 2`, name regex `[a-z0-9_-]{0,48}`, and `24 KiB` cap | `DONE` | `codec.blood`, `lib.blood`; tested in `bed_portal_coords_codec_corruption_and_spoofed_c2s`. |
| `NET-03` | Client fog/horizon profile overrides (`client.fog*`, `client.horizon`) | `DONE` | Parsed, stored, and editable in `profile.blood` / `gui.blood` (note: upstream `26.4_neo` no longer registers a custom fog renderer for `LostCityProfile` keys; kept for JSON compatibility). |

## 6. Commands (`/lostcities`, alias `/lost`)

| ID | Upstream Subcommand | Status | Perm / Notes |
| --- | --- | --- | --- |
| `CMD-01` | `debug` | `DONE` | Perm `0`; verified live (op + non-op + console fallback to first online player). |
| `CMD-02` | `stats` | `DONE` | Perm `0`; verified live. |
| `CMD-03` | `map` | `DONE` | Perm `0`; 21x11 ASCII chunk map, verified live. |
| `CMD-04` | `config` (port addition for in-game `GuiLCConfig`) | `DONE` | Perm `0`; client command opens `GuiLCConfig`, verified live. |
| `CMD-05` | `profile [name]` (port addition for selecting/querying active profile) | `DONE` | Perm `2`; verified live (op allowed, non-op denied by Brigadier). |
| `CMD-06` | `saveprofile <name>` | `DONE` | Perm `2` (hardened from upstream `LEVEL_ALL`); saves to `LCW1` world data (disk export to `config/lostcities/profiles/` tracked in `PRF-07` / `GAP-LC-08`). |
| `CMD-07` | `locate <building>` | `DONE` | Perm `2`; verified live (`Found lostcities:building1 at 1976 72 2008`). |
| `CMD-08` | `locatepart <part>` | `DONE` | Perm `2`; `lib.blood`. |
| `CMD-09` | `createpart <part>` | `DONE` | Perm `2`; `lib.blood`. |
| `CMD-10` | `createbuilding <building> [floors] [cellars]` | `DONE` | Perm `2`; `lib.blood`. |
| `CMD-11` | `listparts` | `DONE` | Perm `2`; `lib.blood`. |
| `CMD-12` | `editpart`, `resumeedit`, `revert`, `refreshworld`, `palette` | `DONE` | Perm `3` / `2`; `commands.blood`, `lib.blood`. |
| `CMD-13` | `exportpart <name>` (JSON generation + `LCW1` save) | `DONE` | Perm `3`; verified live (`2639 bytes JSON` saved to `LCW1`); disk file write tracked in `CMD-14`. |
| `CMD-14` | `exportpart` & `update` disk file writes (edit-mode datapack JSON) | `BLOCKED` | `GAP-LC-08`. Needs server-side sandboxed JSON export. |

## 7. Excluded / Non-Applicable Upstream Artifacts

| ID | Upstream Item | Status | Reason |
| --- | --- | --- | --- |
| `EXC-01` | `src/api/java/ivorius/reccomplex/dimensions/DimensionDictionary.java` | `N/A` | Unused legacy third-party API file in upstream repo; excluded. |
| `EXC-02` | NeoForge `@Mod`, `DeferredRegister`, `BiomeModifier`, `neoforge.mods.toml` | `N/A` | Replaced by standalone Marrow `marrow.blood` manifest and hooks. |
| `EXC-03` | Mixin configs and classes | `N/A` | Standalone Marrow uses zero Mixin/ASM. |
| `EXC-04` | Custom `ChunkGenerator` / `WorldPreset` | `N/A` | Not used in upstream `26.4-13.0.1` (upstream uses `RAW_GENERATION` + `TOP_LAYER_MODIFICATION` features and `CreateWorldScreen$MoreTab`). |
