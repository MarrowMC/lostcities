# Changelog

## 2026-12-26 v0.0.1

### Highlights

Initial unofficial standalone Marrow port of [McJtyMods/LostCities](https://github.com/McJtyMods/LostCities) `26.4-13.0.1` (MIT) for unmodified vanilla Minecraft `26.4.1`, written in clean-room Blood with full 63/63 applicable feature parity. Requires Marrow `v0.3.10+`.

### World generation

#### Improvements

- Added all 17 built-in profiles (15 public and 2 private outside profiles) and all 163 configuration keys with JSON validation and round-trip support.
- Added all 322 upstream data assets across 13 registries with stacked datapack loading, `/reload` tracking, and 659 resolved blockstates (including 7-way transforms and automatic pane, bar, fence, wall, and stair connections).
- Added staged generation: cities, streets, highways, 13 railway types, multibuildings, bridges, corridors, parks, ruins, and explosions generate before vanilla decoration, while glass biosphere domes and monorails generate in the top-layer pass.
- Added batched chunk-section writes with automatic heightmap priming and villager POI syncing for `lostcities:needspoi` blocks.
- Added order-independent unloaded-chunk height and noise-biome sampling for terraced multi-level cities, desert city styles, ocean and river multipliers, and deep-ocean oil rigs.
- Added structure avoidance for vanilla villages and configured structures (including datapack structure tags), keeping a 1-chunk transition ring and optional unflattened terrain.
- Added direct loot-table assignment (`lostcitychest`, `raildungeonchest`, and vanilla tables), populated mob spawners (`zombie`, `skeleton`, `spider`, `blaze`, `witch`) without requiring admin permissions, block-entity NBT writes, and forced rooftop/park sapling growth.

### Dimension, portal, and spawns

#### Improvements

- Added the `lostcities:lostcity` dimension (default `biosphere` profile) and the classic bed portal (a bed on 2 diamond blocks surrounded by 6 skulls), triggered on sleep without setting a respawn point.
- Added safe initial world-spawn and respawn overrides for biosphere domes, caverns, space, floating cities, and profile spawn constraints.

### UI, commands, and files

#### Improvements

- Added the `Cities` button (with a `16x16` icon and tooltip) to the Create New World `More` tab, opening `GuiLCConfig` and restoring your world-creation settings when closed.
- Added the native dark-slate beveled `GuiLCConfig` screen with 6 tabs, a 163-key search filter, profile thumbnails, and a live `36x36` chunk preview map (verified at `1280x720` and `3440x1440`).
- Added declarative Brigadier `/lostcities` (alias `/lost`) commands with permission gating, including `/lostcities saveprofile`, `/lostcities exportpart`, and `/lostcities update` writing atomically to `config/lostcities/profiles/` and `exports/lostcities/` with path-traversal refusal.
- Added automatic loading of custom JSON profiles from `config/lostcities/profiles/*.json` and checksummed `LCW1` per-world persistence.
