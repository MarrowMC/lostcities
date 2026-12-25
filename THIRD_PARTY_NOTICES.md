# Third-Party Notices and Provenance

This repository (`MarrowMC/lostcities`) is an **unofficial Marrow port** of
**The Lost Cities** (`McJtyMods/LostCities`). It is not made by, endorsed by,
or affiliated with McJty or McJtyMods.

## Upstream Source

- **Name:** The Lost Cities (`lostcities`)
- **Author:** McJty and contributors
- **Repository:** https://github.com/McJtyMods/LostCities
- **Pinned branch:** `26.4_neo`
- **Pinned version:** `26.4-13.0.1`
- **Pinned commit SHA:** `faa84e2835a4bd0a4dea296830eb5da25af96a7e` (2026-12-20)
- **License:** MIT License (verbatim copy in `LICENSE-UPSTREAM`)
- **Upstream `LICENSE` blob SHA:** `8864d4a39633c1bcb33a8983d146d0b6390ed3d0`
- **Modrinth:** https://modrinth.com/mod/the-lost-cities (`8VDCUS3b`)
- **CurseForge:** https://www.curseforge.com/minecraft/mc-mods/the-lost-cities (`269024`)

## Imported Upstream Assets and Data (MIT)

- `assets/lostcities/textures/gui/*.png` (18 profile thumbnail and config icons, verbatim).
- `assets/lostcities/lang/{en_us,de_de,en_ud,es_ar,zh_cn}.json` (converted from upstream `en_us.json` and UTF-8 `.lang` files to Minecraft `26.4.1` JSON; unused `generator.lostcities_bop` key removed; UI labels added to `en_us.json`).
- `data/lostcities/dimension/lostcity.json` (removed NeoForge-only `forge:use_server_seed` and legacy `seed` field; qualified `minecraft:overworld` preset).
- `data/lostcities/dimension_type/lostcity.json` (verbatim `26.4` schema).
- `data/lostcities/loot_table/chests/{lostcitychest,raildungeonchest}.json` (normalized to `type: "minecraft:chest"`, `minecraft:item`, and single-object `modifier` for `26.4.1`).
- `data/lostcities/tags/block/*.json` (6 generated block tags; `easybreakable.json` expands `#c:glass_blocks` to all 18 vanilla glass blocks plus an optional `#c:glass_blocks` reference).
- `data/lostcities/lostcities/**/*.json` (all 322 data-driven asset files across 11 subdirectories), with four `26.4.1` standalone migrations:
  - `palettes/common.json`: `minecraft:chain` -> `minecraft:iron_chain`.
  - `palettes/bricks_desert_redsand.json`: `minecraft:red_sandstone@2` -> `minecraft:cut_red_sandstone`.
  - `palettes/default.json`: furnace `tag.Items[0].Count` -> `count`.
  - `stuff/example.json`: `#forge:stone` -> `#minecraft:base_stone_overworld`.

## Exclusions

- `src/api/java/ivorius/reccomplex/dimensions/DimensionDictionary.java` (unused legacy 1.12 third-party API stub; not referenced by `src/main` and excluded).
- `src/main/resources/data/lostcities/neoforge/**`, `lostcities.mixins.json`, `META-INF/accesstransformer.cfg`, `META-INF/neoforge.mods.toml`, and `data/lostcities/worldgen/{feature,placed_feature}/**` (NeoForge/Mixin-specific integration files; excluded).
- All `.blood` source files are clean-room implementations written for standalone Marrow.
