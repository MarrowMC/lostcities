# Parity Matrix: The Lost Cities (`lostcities`)

- **Upstream:** `McJtyMods/LostCities`, branch `26.4_neo`, version `26.4-13.0.1`, commit `faa84e2835a4bd0a4dea296830eb5da25af96a7e` (2026-12-20), MIT (`LICENSE` blob `8864d4a39633c1bcb33a8983d146d0b6390ed3d0`).
- **Port:** Unofficial standalone Marrow port (`MarrowMC/lostcities`), clean-room Blood `0.0.22`, Minecraft `26.4.1`, `sdk: "^0.3.9"`, `include_c_tags: true`, `deps: []`.
- **Verified snapshot:** `snap-b5925135` (`marrow 0.3.9`, `SDK_SCHEMA_HASH = 0x1E714BF64720FB9E`, `720` opcodes).
- **Release status:** `SHIPPED` (`v0.0.1` pre-release; **63 / 63** applicable rows `DONE`).

## Summary Counts

| Status | Count |
| --- | ---: |
| `DONE` | 63 |
| `BLOCKED` | 0 |
| `TODO` | 0 |
| `N/A` (excluded / disabled upstream) | 5 |
| **Total** | **68** |

Applicable parity: **63 / 63 (100.0%)** complete and verified live on standalone Minecraft `26.4.1`.

## 1. Profiles & Configuration

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `PRF-01` | All 163 `LostCityProfile` keys across all categories | `DONE` | `profile.blood`; typed struct, defaults, atomic validation, JSON serialize/deserialize round-trip. |
| `PRF-02` | 15 public built-in profiles (`default`, `ancient`, `atlantis`, `biosphere`, `biosphere_caves`, `cavern`, `floating`, `largecities`, `nodamage`, `onlycities`, `rarecities`, `safe`, `space`, `tallbuildings`, `wasteland`) | `DONE` | `profile.blood`; verified in `all_17_profiles_valid_and_json_roundtrip` and live E2E (`onlycities`, `tallbuildings`, `ancient`, `atlantis`, `biosphere`). |
| `PRF-03` | 2 private built-in outside profiles (`bio_wasteland`, `void_outside`) | `DONE` | `profile.blood`; `is_public = false`, referenced by `biosphere` / `space` / `floating`. |
| `PRF-04` | `customized` profile editing and JSON sync | `DONE` | `profile.blood`, `gui.blood`, `codec.blood`; `MAX_PROFILE_JSON_BYTES = 24576`. |
| `PRF-05` | `ModConfig` (14 common/server/client options, `dimensionProfiles`, `todoQueueSize`, portal blocks) | `DONE` | `profile.blood`, `lib.blood`; loaded via `marrow.Save` and refreshed on `on_config_reload` without needless cache clears. |
| `PRF-06` | Commented-out profiles (`waterbubbles`, `chisel`, `realistic`, `water_empty`) | `N/A` | Commented out in upstream `ProfileSetup.java` on `26.4-13.0.1`. |
| `PRF-07` | Disk load/save of `config/lostcities/profiles/*.json` | `DONE` | `worldgen_live.blood`, `lib.blood`; common-side `Files.write_config_json`, `Files.list`, and `Files.read` (Marrow `#908`). Verified live in `01_city_720p` (`demo_atlantis.json`, `5,308 B`) and `04_reload_720p` (`relaunch=true`, `Loaded 1 custom profile(s) from config/lostcities/profiles/.`). |

## 2. Data-Driven Assets, Registries & Blockstates

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `AST-01` | All 13 asset registries (322 JSON files under `data/lostcities/lostcities/**`) | `DONE` | `assets.blood`; live load: `parts=207 buildings=37 multi=14 palettes=39 variants=12 styles=4 citystyles=5 worldstyles=2 conditions=3 scattered=5 stuff=3 errors=0`. |
| `AST-02` | Stacked datapack loading + `/reload` revision tracking | `DONE` | `assets.blood`, `lib.blood`; `Data.list_data_resources`, `Data.read_data_resource`, `Data.data_revision`. |
| `AST-03` | `CityStyle` inheritance (`inherit`) and `WorldStyle` selection | `DONE` | `assets.blood`; resolved cleanly with cycle guard. |
| `AST-04` | `PredefinedCity`, `PredefinedBuilding`, `PredefinedStreet` | `DONE` | `assets.blood`, `planners.blood`; tested in `predefined_city_and_dimension_profile_resolution`. |
| `AST-05` | `CompiledPalette` (128-entry, `frompalette`, weighted variants, damaged, info/loot/mob/torch/tag) | `DONE` | `palette.blood`; live resolved `659` blockstates (`missing=0`). |
| `AST-06` | Partial blockstate property resolution (`ns:path[k=v]`) | `DONE` | `palette.blood`; resolved directly in one call by `WorldRead.block_state_id` (Marrow `#838`), `659` states, `missing=0`. |
| `AST-07` | 7-way `Transform` LUT (rotations, mirrors, rail shapes, facing/axis) | `DONE` | `palette.blood`; tested in `transform_rotate_mirror_and_rail_shapes`. |
| `AST-08` | Pane, iron bar, fence, wall, and stair connection LUTs | `DONE` | `palette.blood`, `chunk_driver.blood` (`cd_correct_connections`); `conn_groups=9, stair_groups=40`, visually verified live. |
| `AST-09` | Standalone `26.4.1` data migrations (palettes, tags, loot tables, dimension) | `DONE` | `iron_chain`, `cut_red_sandstone`, `count`, `#minecraft:base_stone_overworld`, 18 vanilla glass blocks in `easybreakable.json` (+ optional `#c:glass_blocks`), normalized loot tables, `dimension/lostcity.json` without `forge:use_server_seed`. |
| `AST-10` | 18 GUI textures + `16x16` `lostcities:icon/cities` sprite + 5 UTF-8 locales (`en_us`, `de_de`, `en_ud`, `es_ar`, `zh_cn`) | `DONE` | `assets/lostcities/textures/gui/`, `assets/lostcities/lang/*.json`. |
| `AST-11` | 6 block tags (`easybreakable`, `notbreakable`, `foliage`, `lights`, `needspoi`, `rotatable`) + 2 loot tables (`lostcitychest`, `raildungeonchest`) | `DONE` | `data/lostcities/tags/block/`, `data/lostcities/loot_table/chests/`. |

## 3. Deterministic Planners & World Generation

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `GEN-01` | `JavaRng` (48-bit LCG), Perlin/Simplex/rarity noise, `pack_cc`, `floor_div` | `DONE` | `rng_noise.blood`; exact `java.util.Random` parity, `9x9` forward-vs-reverse bit-identical determinism. |
| `GEN-02` | `City` placement (radius, Perlin rarity, threshold, spawn-distance, sphere gating) | `DONE` | `planners.blood`. |
| `GEN-03` | `HGRIDV1` hierarchical street grid & `INTERV1` intersections | `DONE` | `planners.blood`; verified live in `/lostcities map`, `GuiLCConfig` preview, and `02_onlycities_avenue_720p.png`. |
| `GEN-04` | Legacy & hierarchical `Highway` planner (levels 0/1, tunnels, supports, bridges) | `DONE` | `planners.blood`, `gen_features.blood`. |
| `GEN-05` | `Railway` planner (all 13 types, underground/surface stations, stairs, rail dungeons) | `DONE` | `planners.blood`, `gen_features.blood`; verified live in `03_subway_station_720p.png`. |
| `GEN-06` | `MultiChunk` (2x2 / 3x3 multibuildings), `ChunkChars`, `BuildingInfo` | `DONE` | `building_info.blood`; verified live in `onlycities`, `ancient`, `atlantis`, and `biosphere`. |
| `GEN-07` | `HierarchicalBridgePlanner` & legacy bridges, underground corridors, slopes, stairs | `DONE` | `building_info.blood`, `gen_features.blood`. |
| `GEN-08` | Buildings (cellars, floors, roofs, roof parts, doorways, fronts, `@budget(max_heap_allocs: 0)` `stamp_part_fast`) | `DONE` | `gen_features.blood`. |
| `GEN-09` | Streets, parks, fountains, street parts, rubble layer, `StuffGenerator`, `Scattered` | `DONE` | `gen_features.blood`. |
| `GEN-10` | `DamageArea` (explosions, mini-explosions), ruins, decay, edge vines (anchored to intact walls) | `DONE` | `planners.blood`, `gen_features.blood`; verified live in `10_ancient_720p.png`. |
| `GEN-11` | `CitySphere` glass domes, equatorial borders, `clearAbove`/`clearBelow`, monorails, outside profiles | `DONE` | `planners.blood`, `gen_features.blood`; runs in `CHUNK_STAGE_TOP_LAYER` (`top=228` in `lostcities:lostcity`). |
| `GEN-12` | `LandscapeType` modes (`default`, `floating`, `space`, `cavern`, `spheres`) and `atlantis` sea level | `DONE` | `gen_features.blood`; tested across all 17 profiles; `atlantis` (`2.99M` blocks) and `spheres` verified live. |
| `GEN-13` | `ChunkDriver` reusable `16x16x384` buffer + O(1) section-palette LUT + command-mode `fill_box` flush | `DONE` | `chunk_driver.blood`; `cd_flush_sections` in `HOOK_CHUNK_DECORATE`, `cd_flush_live` in `/lostcities createpart` and `createbuilding`. |
| `GEN-14` | Staged `RAW_GENERATION` + `TOP_LAYER_MODIFICATION` execution + batched `LevelChunkSection` write + heightmaps + `PoiManager` sync (`needspoi`) | `DONE` | `lib.blood` (`on_chunk_decorate`), `chunk_driver.blood` (`cd_flush_sections` -> `WorldWrite.write_chunk_sections` + `SEC_FLAG_SYNC_POI`, Marrow `#894`). Verified live: vanilla snow lands on rooftops, `top=228` in `lostcities:lostcity`, `0` `BLOCK_CHANGE_RING_FULL`, `/locate poi #minecraft:acquirable_job_site` finds `minecraft:cleric` at `[1969, ~, 2025]` and `[3974, ~, 3995]`. |
| `GEN-15` | Unloaded-chunk terrain height & noise biome sampling (`city_level`, `citybiomemultipliers`, desert `citystyle`, `Highway`/`Railway`/`Bridge`/`Scattered`, `CitySphere`) | `DONE` | `worldgen_live.blood` (`BiomeCatalog` + `WorldRead.sample_gen_columns` `HEIGHTMAP_OCEAN_FLOOR_WG` at `cx*16+8, cz*16+8` with miss-driven convergence, Marrow `#894`). Verified live: multi-level snowy terraced city (`minecraft:snowy_plains`) and `citystyle_desert` sandstone/terracotta city (`minecraft:desert`). |
| `GEN-16` | `StructureAvoidance` (`avoidVillages*`, `avoidStructures*`, `avoidFlattening`) | `DONE` | `worldgen_live.blood` (`StructureAvoidSet` + `WorldRead.chunk_structure_refs` + stacked datapack `tags/worldgen/structure/*.json`), `building_info.blood`, `gen_features.blood` (Marrow `#894`). Verified live avoiding `minecraft:village_snowy` (`avoided=108`) and `minecraft:desert_pyramid`. |
| `GEN-17` | Direct container loot-table assignment inside chunk gen without deadlock or `CMD_SERVER_UNHANDLED` | `DONE` | `lib.blood`; calls `WorldWrite.set_container_loot_table` directly on the active `ProtoChunk` in `CHUNK_STAGE_RAW_GEN` (Marrow `#835`, `#894`). Verified live (`3972, 120, 3997` -> `lostcities:chests/lostcitychest`, `0` `CMD_SERVER_UNHANDLED`). |
| `GEN-18` | Mob spawner `SpawnData` entity assignment (`easymobs`, `hardmobs`) without `.Admin` cap | `DONE` | `lib.blood`; calls `WorldWrite.set_spawner_entity` directly in `CHUNK_STAGE_RAW_GEN` (Marrow `#894`, no `.Admin`). Verified live: `471/471`, `671/671`, `265/265`, `334/334`, `32/32`, `777/777` (including `zombie`, `spider`, `skeleton`, and `blaze`), confirmed via `/data get block` and interior close-up screenshot. |
| `GEN-19` | Non-op block-entity NBT (e.g. furnace coal) directly during chunk gen | `DONE` | `lib.blood`; calls `WorldWrite.set_block_entity_nbt` synchronously in `CHUNK_STAGE_RAW_GEN` (Marrow `#894`). |
| `GEN-20` | Deferred sapling growth (`GlobalTodo`) with forced `TreeGrower.growTree` | `DONE` | `lib.blood`; `WorldWrite.apply_bonemeal_ex(..., BONEMEAL_FORCE_SUCCESS \| BONEMEAL_GROW_TREE)` once the 3x3 chunk halo is loaded (Marrow `#840`). Verified live (full-grown spruce and acacia trees on biosphere rooftop garden and parks). |

## 4. Dimension, Bed Portal & World Spawn

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `DIM-01` | `lostcities:lostcity` dimension + `dimension_type` (`minecraft:noise`, `min_y=0, h=256`, default `biosphere`) | `DONE` | `data/lostcities/dimension/lostcity.json`, `dimension_type/lostcity.json`; mounts stably and saves cleanly. |
| `DIM-02` | Classic bed portal (bed on 2 diamond blocks surrounded by 6 skulls, configurable, bidirectional) | `DONE` | `portal_spawn.blood`, `lib.blood`; uses `sample_gen_columns` for unloaded destination surface Y. |
| `DIM-03` | Exact `ServerPlayer.startSleepInBed` / `CanPlayerSleepEvent` interception | `DONE` | `lib.blood` (`on_block_event`, `BEV_START_SLEEP = 13`, Marrow `#908`). Verified live: teleports to `lostcities:lostcity` `y=65`, `respawn` remains unset, `SleepTimer == 0s`. |
| `DIM-04` | Initial world-spawn & `PlayerSpawnFinder` override (`CavernSpawn`, `SphereSpawn`, `space`/`floating`, `spawn*`/`forceSpawn*`) | `DONE` | `portal_spawn.blood`, `lib.blood` (`on_world_spawn`, `WorldWrite.set_world_spawn`, Marrow `#894`). Verified live in `06_create_world_720p` (`WORLD_SPAWN_INITIAL` + `WORLD_SPAWN_FIND` -> `(104, 72, 104)` inside a glass biosphere dome) and `05_worldgen_proof_720p` (respawn `1920, 120, 2048` -> `1920.5, 72.0, 2048.5`). |

## 5. Client UI, Networking & Persistence

| ID | Upstream Feature | Status | Module / Notes |
| --- | --- | --- | --- |
| `GUI-01` | `GuiLCConfig` (`SCREEN_ID_CONFIG = 0x4C43`, `OPEN_CONFIG` / `has_config_screen: true`, `/lostcities config`) | `DONE` | `gui.blood`; native dark-slate beveled Minecraft UI, integer pixel grid, verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| `GUI-02` | Profile list, thumbnail sprite (`Ui.sprite`), `Custom`, `Reset`, `WS: Std` toggle, wrapped warning text | `DONE` | `gui.blood`; verified live. |
| `GUI-03` | 6 tabs (`Cities`, `Buildings`, `Damage`, `Transport`, `Various`, `All` with 163-key search filter) | `DONE` | `gui.blood`; verified live. |
| `GUI-04` | Live `36x36` chunk preview map (`Cities` road grid, `Buildings`, `Damage`, `Transport` HW/rail/station, `Spheres` rings, `Rnd` seed) | `DONE` | `gui.blood`; verified live. |
| `GUI-05` | `CreateWorldScreen$MoreTab` `"Cities"` button + `16x16` icon + opening `GuiLCConfig` over `CreateWorldScreen` preserving typed world state | `DONE` | `worldgen_live.blood`, `lib.blood` (`MENU_TARGET_CREATE_WORLD_MORE`, `MENU_PLACE_FULL_ROW_AFTER_ICONS`, `lostcities:icon/cities`, `SCREEN_FLAG_ALLOW_OVER_MENU`, Marrow `#908`). Verified live in `06_create_world_720p` (`Game Mode: Creative` and `Allow Commands: ON` preserved on return). |
| `NET-01` | `LCW1` checksummed world save blob (`selected_profile`, custom JSON, saved profiles, exported parts) + corrupt-blob rejection | `DONE` | `codec.blood`, `lib.blood`; verified in `04_reload_720p` (`relaunch=true`) and `simhost_lifecycle_config_save_and_corrupt_blob`. |
| `NET-02` | C2S/S2C profile sync packets with server-side `perm_level >= 2`, name regex `[a-z0-9_-]{0,48}`, and `24 KiB` cap | `DONE` | `codec.blood`, `lib.blood`; tested in `bed_portal_coords_codec_corruption_and_spoofed_c2s`. |
| `NET-03` | Client fog/horizon profile overrides (`client.fog*`, `client.horizon`) | `DONE` | Parsed, stored, and editable in `profile.blood` / `gui.blood` (upstream `26.4_neo` no longer registers a custom fog renderer for these keys; kept for JSON compatibility). |

## 6. Commands (`/lostcities`, alias `/lost`)

| ID | Upstream Subcommand | Status | Perm / Notes |
| --- | --- | --- | --- |
| `CMD-01` | `debug` | `DONE` | Perm `0`; prints height, exact biome ID, and structure-avoidance status; verified live (op + non-op). |
| `CMD-02` | `stats` | `DONE` | Perm `0`; prints `chunks`, `top`, `sections`, `poi_sec`, `blocks`, `loot`, `spawners`, `nbt`, `avoided`, `sampled`, `missing_states`; verified live. |
| `CMD-03` | `map` | `DONE` | Perm `0`; `21x11` ASCII chunk map with prefetched oracles; verified live. |
| `CMD-04` | `config` (port addition for in-game `GuiLCConfig`) | `DONE` | Perm `0`; client command opens `GuiLCConfig`; verified live. |
| `CMD-05` | `profile [name]` (port addition for selecting/querying active profile) | `DONE` | Perm `2`; verified live (op allowed, non-op denied by Brigadier). |
| `CMD-06` | `saveprofile <name>` | `DONE` | Perm `2` (hardened from upstream `LEVEL_ALL`); writes `config/lostcities/profiles/<name>.json` via `Files.write_config_json` + `LCW1` save; rejects `../escape`, `..`, and `con`. |
| `CMD-07` | `locate <building>` | `DONE` | Perm `3`; verified live. |
| `CMD-08` | `locatepart <part>` | `DONE` | Perm `3`; `lib.blood`. |
| `CMD-09` | `createpart <part>` | `DONE` | Perm `3`; `lib.blood`. |
| `CMD-10` | `createbuilding <building> [floors] [cellars]` | `DONE` | Perm `3`; `lib.blood`. |
| `CMD-11` | `listparts` | `DONE` | Perm `3`; `lib.blood`. |
| `CMD-12` | `editpart`, `resumeedit`, `revert`, `refreshworld`, `palette` | `DONE` | Perm `3` / `1`; `commands.blood`, `lib.blood`; `editpart` and `revert` verified live. |
| `CMD-13` | `exportpart <name>` | `DONE` | Perm `3`; writes `exports/lostcities/parts/<name>.json` via `Files.write_export` (`2,639 B` verified live) + `LCW1` save; rejects `../escape`, `..`, and `nul`. |
| `CMD-14` | `update` (edit-mode datapack JSON export) | `DONE` | Perm `2` (hardened from `1` for disk writes); writes `exports/lostcities/datapack/data/lostcities/lostcities/parts/<stem>.json` via `Files.write_export` (verified live). |

## 7. Excluded / Non-Applicable Upstream Artifacts

| ID | Upstream Item | Status | Reason |
| --- | --- | --- | --- |
| `EXC-01` | `src/api/java/ivorius/reccomplex/dimensions/DimensionDictionary.java` | `N/A` | Unused legacy third-party API file in upstream repo; excluded. |
| `EXC-02` | NeoForge `@Mod`, `DeferredRegister`, `BiomeModifier`, `neoforge.mods.toml` | `N/A` | Replaced by standalone Marrow `marrow.blood` manifest and hooks. |
| `EXC-03` | Mixin configs and classes | `N/A` | Standalone Marrow uses zero Mixin/ASM. |
| `EXC-04` | Custom `ChunkGenerator` / `WorldPreset` | `N/A` | Not used in upstream `26.4-13.0.1` (upstream uses `RAW_GENERATION` + `TOP_LAYER_MODIFICATION` features and `CreateWorldScreen$MoreTab`). |
