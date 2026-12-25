# The Lost Cities (Unofficial Marrow Port)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of [McJtyMods/LostCities](https://github.com/McJtyMods/LostCities) (`26.4-13.0.1`, commit `faa84e2835a4bd0a4dea296830eb5da25af96a7e`, MIT) written in Blood `0.0.22` for standalone, unmodified vanilla Minecraft `26.4.1`.

> **Not affiliated with McJty or McJtyMods.** Original mod, design, data assets, and GUI textures are copyright McJty and upstream LostCities contributors under the MIT license. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

![The Lost Cities on standalone Minecraft 26.4.1](./docs/cover.webp)

## Features (`v0.0.1`, 63/63 Applicable Parity)

See [`PARITY.md`](./PARITY.md) for the full 68-row matrix (`63 DONE`, `0 BLOCKED`, `0 TODO`, `5 N/A`).

- **Create World integration:** Pick a profile before creating a world using the `Cities` button (with a `16x16` icon and tooltip) on `CreateWorldScreen`'s `More` tab. Closing `GuiLCConfig` restores your world-creation settings intact.
- **17 built-in profiles and all 163 config keys:** 15 public profiles (`default`, `ancient`, `atlantis`, `biosphere`, `biosphere_caves`, `cavern`, `floating`, `largecities`, `nodamage`, `onlycities`, `rarecities`, `safe`, `space`, `tallbuildings`, `wasteland`) plus 2 private outside profiles (`bio_wasteland`, `void_outside`), and custom JSON profiles stored in `config/lostcities/profiles/*.json`.
- **Staged, batched world generation:** Cities, streets, highways, railways, bridges, and ruins run at `RAW_GENERATION` before vanilla decoration (so vanilla snow, lighting, and initial mob spawns see them). Glass `CitySphere` domes and monorails run at `TOP_LAYER_MODIFICATION`. Blocks flush through batched `WorldWrite.write_chunk_sections` with automatic heightmap priming and `PoiManager` sync for `lostcities:needspoi` job sites.
- **Terrain- and biome-aware, order-independent planning:** Samples unloaded-chunk heights (`OCEAN_FLOOR_WG`) and noise biomes via `WorldRead.sample_gen_columns` for multi-level terraced cities, `citystyle_desert` sandstone/terracotta cities, ocean/river multipliers, and deep-ocean oil rigs.
- **Vanilla structure avoidance:** Reads `ChunkAccess.getAllReferences()` via `WorldRead.chunk_structure_refs` to keep cities (and optional terrain flattening) out of `#minecraft:village` and configured structures (including stacked datapack structure tags), with a 1-chunk transition ring.
- **Populated mob spawners, loot chests, and forced trees:** Populates `minecraft:spawner` blocks (`zombie`, `skeleton`, `spider`, `blaze`, `witch`) directly during chunk generation with `WorldWrite.set_spawner_entity` (no `.Admin` capability), assigns deterministic `lostcitychest` / `raildungeonchest` / vanilla loot tables directly on the `ProtoChunk`, writes non-op block-entity NBT, and grows park and rooftop saplings via `WorldWrite.apply_bonemeal_ex`.
- **All 322 upstream data assets and 659 blockstates:** Loaded across 13 registries with stacked datapack support and `/reload` tracking (`0` errors, `0` missing blockstates), 7-way rotation/mirror/rail-shape transforms, and automatic connection LUTs for panes, iron bars, fences, walls, and stairs.
- **Lost City dimension, bed portal, and safe world spawn:** Sleep in a bed placed on 2 diamond blocks surrounded by 6 skulls to travel between the Overworld and `lostcities:lostcity` (intercepted via `BEV_START_SLEEP` without setting your respawn point). `.WorldSpawn` places initial and respawned players safely inside biosphere domes, caverns, and floating cities.
- **In-game `GuiLCConfig` (`OPEN_CONFIG` / `/lostcities config`):** Native dark-slate beveled Minecraft UI with profile list, thumbnail icons, 6 tabs (`Cities`, `Buildings`, `Damage`, `Transport`, `Various`, `All` with 163-key search), and a live `36x36` chunk preview map.
- **Sandboxed profile and part JSON export:** `/lostcities saveprofile`, `/lostcities exportpart`, and `/lostcities update` write atomically inside `config/lostcities/profiles/` and `exports/lostcities/` on both integrated and dedicated servers, refusing path traversal and reserved names.

## Capabilities

Declared in `marrow.blood` (least privilege, no `.Admin`, no PC-wide host access):

`[.WorldRead, .WorldWrite, .Gen, .Input, .Hud, .Assets, .Net, .Save, .Files]`

## Commands

Root: `/lostcities` (alias `/lost`).

| Subcommand | Permission | Description |
| --- | :---: | --- |
| `config` | 0 | Open `GuiLCConfig` on the client. |
| `debug` | 0 | Print chunk profile, city factor, level, sampled height, biome, avoidance, building, highway, and rail info. |
| `stats` | 0 | Print chunk, `TOP_LAYER`, section, POI-section, block, loot, spawner, NBT, avoided, sampled, and missing-state counts. |
| `map` | 0 | Print a `21x11` ASCII chunk map centered on the player. |
| `refreshworld`, `revert`, `palette` | 1 | Clear dimension caches, clear active edit session, or inspect the block below. |
| `profile [name]` | 2 | Show or set the active overworld profile (`disabled` to turn off). |
| `saveprofile <name>` | 2 | Save the active profile to `config/lostcities/profiles/<name>.json` and world data. |
| `update` | 2 | Export the active edit session or tracked chunk parts to `exports/lostcities/datapack/data/lostcities/lostcities/parts/`. |
| `locate <building>`, `locatepart <part>` | 3 | Find the nearest matching building (40 chunks) or part (30 chunks). |
| `createpart <part>`, `createbuilding <building> [floors] [cellars]` | 3 | Stamp a part or building in the world. |
| `listparts`, `editpart`, `resumeedit`, `exportpart <name>` | 3 | Inspect/edit parts and export JSON to `exports/lostcities/parts/<name>.json`. |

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
marrow fuse --compile . -o lostcities.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <private-temp-db> --release
marrow pack . -o dist --json
```

Verified on `snap-b5925135` (`marrow 0.3.9`, `SDK_SCHEMA_HASH = 0x1E714BF64720FB9E`, `blood 0.0.22`):

| Check | Result |
| --- | --- |
| `marrow check . --strict-wiring` | PASS (`0` violations) |
| `marrow check <unpacked .marrow> --sandbox --allow-files` | PASS (`0` violations) |
| `marrow test .` | PASS (`20/20`) |
| `marrow fuse --compile --release` | PASS (`2,441,856 B`, `676` assets, `320` `c:*` tags, `0` warnings) |
| `marrow fuzz` (`0x6D6172726F77`, `200x100`, fault `0.05`) | PASS (`0` traps, `0` violations) |
| `marrow fuzz` (`0x4C4F535443495459`, `200x100`, fault `0.25`) | PASS (`0` traps, `0` violations) |
| E2E `01_city_720p.json` (`deep_flat`, 5 profiles, loot, `BEV_START_SLEEP`, `Files` + traversal) | PASS (`248/248`) |
| E2E `02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`, `default` noise + structures) | PASS (`53/53`) |
| E2E `03_nonop_720p.json` (`survival`, `cheats: false`) | PASS (`29/29`) |
| E2E `04_reload_720p.json` (`relaunch=true`, `LCW1` + disk profile reload) | PASS (`39/39`) |
| E2E `05_worldgen_proof_720p.json` (spawners, POI, village avoidance, desert style, `WORLD_SPAWN_FIND`) | PASS (`79/79`) |
| E2E `06_create_world_720p.json` (`CreateWorldScreen` `More` tab, restore, `WORLD_SPAWN_INITIAL`) | PASS (`63/63`) |

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
