# BetterF3 Parity Manifest (`PARITY.md`)

- **Mod ID / Package / Namespace:** `betterf3` (`side: .Client`)
- **Upstream:** `https://github.com/TreyRuffy/BetterF3`
- **Pinned Branch / Tag / SHA:** `architectury/26.3` (`v20.0.0`), `d7c9ba60bad11e68dbfb7f1a210bb2c74e4bcc2f` (2026-10-04)
- **Upstream License:** `MIT` (`LICENSE.txt` blob SHA `472970904e84d545e33ad05e7b0c320c6eaeefb2`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.9` (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`, `sdk: "^0.3.8"`)
- **Overall Status:** `SHIPPED` (`v0.0.2` pre-release: `56` done, `0` remaining, `0` blocked, `0` N/A)

## Summary by Surface

| # | Surface | Upstream Count | Done | Remaining | Blocked | N/A |
|---|---|---:|---:|---:|---:|---:|
| 1 | Blocks / Items / Creative Tabs / Recipes | 0 | 0 | 0 | 0 | 0 |
| 2 | Data / Worldgen / Entities / Effects / Fluids / Particles | 0 | 0 | 0 | 0 | 0 |
| 3 | Audio (`sounds.json` / `.ogg`) | 0 | 0 | 0 | 0 | 0 |
| 4 | Networking (C2S / S2C) | 0 | 0 | 0 | 0 | 0 |
| 5 | F3 HUD Overlay, Animation & Rendering | 6 | 6 | 0 | 0 | 0 |
| 6 | F3 Modules (73 upstream lines + 1 MC `26.4.1` line) | 15 | 15 | 0 | 0 | 0 |
| 7 | General Options | 15 | 15 | 0 | 0 | 0 |
| 8 | Config GUI Screens & Persistence | 7 | 7 | 0 | 0 | 0 |
| 9 | Debug-Key Shortcuts (`F3+<key>`) | 4 | 4 | 0 | 0 | 0 |
| 10 | Client Commands | 0 (1 port bonus) | 1 | 0 | 0 | 0 |
| 11 | Localization (`assets/betterf3/lang/*.json`) | 108 files (234 keys) | 1 | 0 | 0 | 0 |
| 12 | Textures / Icons | 1 | 1 | 0 | 0 | 0 |
| 13 | Cross-Mod Interop (Mod Menu) | 1 (optional) | 1 | 0 | 0 | 0 |
| 14 | Security & Fair-Play Invariants | 5 | 5 | 0 | 0 | 0 |


## 1. F3 Debug HUD Overlay, Animation, and Rendering

| ID | Feature | Upstream Source | Blood Implementation | Status |
|---|---|---|---|---|
| `HUD-01` | Replace vanilla F3 left/right text columns without double-drawing; preserve vanilla `F3+1/2/3/4` charts, custom renderers, and `ALWAYS_ON` entries when overlay is closed | `DebugMixin`, `FabricDebugMixin`, `NeoForgeDebugMixin` | `on_hud_phase` (`HUD_PHASE_PRE_HUD` / `HUD_PHASE_PRE_DEBUG`), `HUD_SUPPRESS_DEBUG_TEXT`, `render_debug_column_scaled` | `done` |
| `HUD-02` | Smooth slide-in (`START_X_POS = 200` -> `0`) and slide-out (`0` -> `300`, 10 ms step, `animationSpeed` `1..3`), keeping bossbar/sidebar/crosshair suppressed until slide-out completes | `DebugMixin`, `DebugScreenEntryListMixin`, `Utils` | `AnimState`, `sync_debug_overlay` (`host_vis \|\| st.anim.closing`) | `done` |
| `HUD-03` | Right-column alignment with `Options.debugGuiScale` and non-divisible `framebuffer / guiScale` (`3440x1440` @ `guiScale: 3`) | `DebugRenderer.drawRightText`, `v20.0.0` changelog | `compute_effective_debug_scale`, `compute_effective_debug_width`, `compute_line_plate`, `StyledLine.to_rich_hex` | `done` |
| `HUD-04` | Visibility gating: visible in-world on no screen, `ChatScreen`, and `ModulesScreen` (with live draft preview); hidden on `F1`, `PauseScreen`, `InventoryScreen`, `TitleScreen`, and overlays; strictly behind `F3+1/2/3/4` charts and `MarrowScreen` | `DebugRenderer.newText`, `DebugScreenOverlay` | `classify_active_screen`, `should_render_debug_hud`, `HUD_PHASE_PRE_DEBUG` | `done` |
| `HUD-05` | Dirty-flag + state-hash caching and `250 ms` throttling for non-per-frame modules (`Minecraft`, `Graphics`, `Empty`), invalidated on `reducedDebugInfo` flip, locale switch, and `mark_all_dirty` | `BaseModule`, `DebugRenderer`, `BaseModuleCachingTest` | `ModuleCacheEntry`, `ColumnCache`, `module_state_hash` | `done` |
| `HUD-06` | Sharp `0px` ARGB translucent per-line background plates drawn before text, skipping empty spacer lines; single-call `§#RRGGBB` native `mc.font` rendering per line | `DebugRenderer.drawBackground` | `render_debug_column_scaled(..., use_rich_hex = true)`, `argb_to_rgba` | `done` |

## 2. All 15 F3 Modules (Default Order, Lines, Colors, and `reducedDebugInfo`)

Default left order (12): `minecraft`, `fps`, `graphics`, `server`, `coords`, `chunks`, `location`, `entity`, `sound`, `help`, `empty`, `miscleft`.
Default right order (4): `system`, `miscright`, `empty`, `target`.

| ID | Module (`id`) | Lines (`*` = allowed in `reducedDebugInfo`) | Default Colors & Extra Config | Status |
|---|---|---|---|---|
| `MOD-MC` | `MinecraftModule` (`minecraft`) | `minecraft*` | name `#A0522D`, value `#00AA00`; static (250 ms) | `done` |
| `MOD-FPS` | `FpsModule` (`fps`) | `fps*` (unlimited cutoff `260`, V-Sync suffix) | `color_high` `#55FF55`, `color_med` `#FFFF55`, `color_low` `#FF5555` | `done` |
| `MOD-GFX` | `GraphicsModule` (`graphics`) | `render_distance*`, `graphics`, `clouds`, `biome_blend_radius*`, `shader` (all applied post effects) | name `#FFAA00`, value `#55FFFF`; static (250 ms) | `done` |
| `MOD-SRV` | `ServerModule` (`server`) | `server_tick*`, `packets_sent*`, `packets_received*`, `tick_manager_status*` (`normal`/`frozen`/`stepping`/`sprinting`) | name `#AAAAAA`, value `#FFFF55` | `done` |
| `MOD-CRD` | `CoordsModule` (`coords`) | `player_coords`, `block_coords`, `chunk_relative_coords*` (from `MDT1.chunk_rel_*`), `chunk_coords`, `velocity`, `absolute_velocity`, `horizontal_velocity` | name `#FF5555`, value `#FFFFFF`, `color_x` `#FF5555`, `color_y` `#55FF55`, `color_z` `#55FFFF` | `done` |
| `MOD-CHK` | `ChunksModule` (`chunks`) | `chunk_sections*`, `chunk_culling`, `pending_chunks*`, `pending_uploads*`, `available_buffers*`, `client_chunk_cache*` (omitted when host-redacted to `0`), `loaded_chunks`, `loaded_chunks_server`, `forceloaded_chunks`, `spawn_chunks`, `chunk_file` | name `#00AAFF`, value `#FFFF55`, `chunks_enabled_color` `#55FF55`, `chunks_disabled_color` `#FF5555`, `total_chunks_color` `#FFAA00` | `done` |
| `MOD-LOC` | `LocationModule` (`location`) | `dimension`, `facing`, `rotation`, `light`, `light_server`, `highest_block`, `highest_block_server`, `biome`, `local_difficulty`, `day_ticks`, `days_played`, `slime_chunk` (none in reduced) | name `#00AA00`, value `#55FFFF` | `done` |
| `MOD-ENT` | `EntityModule` (`entity`) | `particles*`, `entities*`, `monster`, `creature`, `ambient`, `axolotls`, `underground_water_creature`, `water_creature`, `water_ambient`, `misc` | name `#FF5555`, value `#FFFF55`, `total_entities_color` `#FFAA00` | `done` |
| `MOD-SND` | `SoundModule` (`sound`) | `sounds`, `ambient_sounds`, `mood` (none in reduced) | name `#FFAA00`, value `#55FFFF`, `maximum_color` `#00AAAA` | `done` |
| `MOD-HLP` | `HelpModule` (`help`) | `pie_graph_new*`, `fps_tps_new*`, `ping*`, `help*` | name `#FDFD96`, value `#55FFFF`, `enabled_color` `#55FF55`, `disabled_color` `#FF5555` | `done` |
| `MOD-MISCL` | `MiscLeftModule` (`miscleft`) | `misc_left*` (reads `MDE1` non-vanilla `DEBUG_SCREEN_ENTRY` groups/facts; strips vanilla left lines; per-entry `allowed_in_reduced` enforced) | name `#FDFD96`, value `#55FFFF` | `done` |
| `MOD-MISCR` | `MiscRightModule` (`miscright`) | `misc_right*` (prepends `BetterF3 Version: <ver>`; reads `MDE1` right-preferred groups/facts; strips vanilla right & `Targeted *` sections; per-entry `allowed_in_reduced` enforced) | name `#FDFD96`, value `#55FFFF` | `done` |
| `MOD-SYS` | `SystemModule` (`system`) | `time*` (`LocalDateTime`), `java_version*`, `memory_usage*`, `allocation_rate*`, `allocated_memory*`, `cpu*` (trimmed), `display*`, `gpu*`, `gpu_utilization*`, `graphics_api*` (Renderpearl Vulkan/Metal), `gpu_driver*` | name `#FFAA00`, value `#55FFFF`, `memory_color_toggle` `true`, `time_format` `"HH:mm:ss"` | `done` |
| `MOD-TGT` | `TargetModule` (`target`) | `targeted_block`, `id_block`, `block_states`, `block_tags`, `nothing`, `targeted_fluid`, `id_fluid`, `fluid_states`, `fluid_tags`, `nothing2`, `targeted_entity`, `entity_tags` (MC `26.4.1` addition via `MDG1`; none in reduced) | name `#00AAFF`, value `#FFFF55` | `done` |
| `MOD-EMP` | `EmptyModule` (`empty`) | `nothing*` (emits `empty_lines` blank rows) | name `#FFFFFF`, value `#FFFFFF`, `empty_lines` `1` (`1..=20`); static (250 ms) | `done` |

## 3. General Options (15/15)

| ID | Config Key | Type / Range | Default | Status |
|---|---|---|---|---|
| `GEN-01` | `general.disable_mod` | `bool` | `false` | `done` |
| `GEN-02` | `general.auto_start` | `bool` | `false` | `done` |
| `GEN-03` | `general.space_modules` | `bool` | `false` | `done` |
| `GEN-04` | `general.performance_optimizations` | `bool` | `true` | `done` |
| `GEN-05` | `general.shadow_text` | `bool` | `true` | `done` |
| `GEN-06` | `general.animations` | `bool` | `true` | `done` |
| `GEN-07` | `general.animationSpeed` | `f64` (`1.0..=3.0`) | `1.0` | `done` |
| `GEN-08` | `general.fontScale` | `f64` (`0.1..=2.0`) | `1.0` | `done` |
| `GEN-09` | `general.background_color` | ARGB `u32` | `#6F505050` | `done` |
| `GEN-10` | `general.hide_debug_crosshair` | `bool` | `false` | `done` |
| `GEN-11` | `general.hide_sidebar` | `bool` | `true` | `done` |
| `GEN-12` | `general.hide_bossbar` | `bool` | `true` | `done` |
| `GEN-13` | `general.always_show_profiler` | `bool` | `false` | `done` |
| `GEN-14` | `general.always_show_tps` | `bool` (mutex w/ ping) | `false` | `done` |
| `GEN-15` | `general.always_show_ping` | `bool` (mutex w/ tps) | `false` | `done` |

## 4. Interactive Config GUIs (5/5) & Persistence

| ID | Screen / Feature | Details | Status |
|---|---|---|---|
| `GUI-01` | `ModConfigScreen` | General Settings, Left/Right Modules (with counts), live summary strip + ARGB swatch, Reset All, Done; auto-opens F3 when opened in-world (unless `disable_mod` is `true`) | `done` |
| `GUI-02` | `GeneralOptionsScreen` | All 15 options in upstream order, toggles, notched sliders + editable numeric fields, ARGB hex field + checkerboard swatch + 16-color palette, `R` reset, TPS/Ping mutex, tooltips, Reset/Cancel/Done | `done` |
| `GUI-03` | `ModulesScreen` + `ModuleListWidget` | Left & right lists, single recessed well, pixel-art Move Up/Down arrows, live colored previews, `[OFF]` badge, live F3 draft preview behind the panel, Delete/Edit/Add/Done, save on close | `done` |
| `GUI-04` | `EditModulesScreen` | Live colored sample over `background_color`, Enable Module, all module-specific color/int/bool/string fields, `#RRGGBB` hex inputs + live swatches + 16-color palette + invalid-input red border + `R` reset, per-line toggles, Reset/Cancel/Done | `done` |
| `GUI-05` | `AddModuleScreen` | All 15 distinct module kinds sorted alphabetically by localized name, default `Separator` (`Empty`), color swatches, Cancel/Add Module | `done` |
| `GUI-06` | Two-step `Escape` & no ghost screens | First `Escape` blurs focused `text_edit`, then closes open palette, then pops sub-screen (`.Modules` saves), then closes `MarrowScreen`; cleared on `on_world_load` and `on_shutdown` | `done` |
| `CFG-01` | `config/betterf3.bcfg` + JSON codec | All 15 `general.*` keys + `modules_left`/`modules_right` JSON arrays using upstream field names, legacy `modules` + `modules_*_order` migration, bounded fail-closed parser, `on_config_reload`, verified across save -> quit -> relaunch | `done` |

## 5. Keybinds, Commands, Localization, Assets, and Interop

| ID | Feature | Details | Status |
|---|---|---|---|
| `KEY-01` | `F3 + M` | Opens `ModConfigScreen` via `HOOK_DEBUG_KEY` (`KeyboardHandler.handleDebugKeys`) without toggling F3 on release; respects rebound `Options.keyDebugModifier`; works even while `disable_mod = true` | `done` |
| `KEY-02` | `F3 + F` (+ Shift) | Cycles `Options.renderDistance` (`2..=32`) via `Ui.client_option_int_get/set` with local `[Debug]: Render Distance: N` chat feedback (`CLIENT_MSG_DEBUG`) | `done` |
| `KEY-03` | `F3 + Ctrl + F` (+ Shift) | Cycles `Options.simulationDistance` (`5..=32`) via `Ui.client_option_int_get/set` with local `[Debug]: Simulation Distance: N` chat feedback (`CLIENT_MSG_DEBUG`) | `done` |
| `KEY-04` | Preserve vanilla `F3 + <key>` | `classify_debug_key` returns `.PassThrough` for `B`, `G`, `H`, `Q`, `1..3`, `F6`, and all other keys (`F3+1` and `F3+2` verified live) | `done` |
| `CMD-01` | `/betterf3` client command | Port convenience command `/betterf3 [config\|general\|left\|right\|reload\|reset]` via `HOOK_CLIENT_COMMAND` + declarative `commands:` Brigadier tab-complete and local `CLIENT_MSG_DEBUG` feedback on `reload`/`reset` | `done` |
| `LOC-01` | 108 upstream translations | All 108 `assets/betterf3/lang/*.json` packed into `.clot` `LOCALIZATION` (25,272 `MLC2` entries), active-locale `Assets.localize` refreshed via `load_hud_locale_overrides` (143 HUD keys) + 234-key `en_us_fallback` | `done` |
| `AST-01` | Mod icon | `assets/betterf3/icon.png` (`@Nirewen`, MIT; zero Mojang art) | `done` |
| `INT-01` | Mod Menu config-screen entrypoint | `MCAT` metadata (`has_config_screen: true`, `icon`, `description`, `homepage`, `issues`, `contributors`, `links`, `namespaces`) + `.ScreenLifecycle` (`SCREEN_EVENT_OPEN_CONFIG` -> `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU \| SCREEN_FLAG_PAUSE \| SCREEN_FLAG_MENU_BG`) returning cleanly to Mod Menu on Title Screen and Pause Menu | `done` |

## 6. Security and Fair-Play Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| `SEC-01` | Strict `reducedDebugInfo` redaction (host-side + mod-side defense in depth; never leaks world/chunk coords, region file, velocity, facing/rotation, biome, light, heightmaps, local difficulty, slime chunk, mob counts, sound/mood, targeted block/fluid/entity, or disallowed `MDE1` entries; preserves `Chunk Relative` `0..15`) | `reduced_debug_info_strict_redaction_invariant`, `sim_live_mdt1_mde1_mdg1_and_hud_phase`, and live `f3_06_reduced_debug_720p.png` (`Chunk Relative: 1 0 1`) | `done` |
| `SEC-02` | Never leak or guess remote server seed | Host computes `SLIME_CHUNK_*` only on integrated Overworld and returns `UNKNOWN` otherwise | `done` |
| `SEC-03` | Fail-closed config parsing | Depth-limited (`16`), size-limited (`64 KiB`), string-limited (`1 KiB`), module-count-capped (`64`/side), every prefix truncation rejected, `NaN`/`Inf`/surrogates rejected | `done` |
| `SEC-04` | No session-state persistence, GUI/input leak, or leaked HUD suppression | `GuiState` never written to `.bcfg`; cleared on `on_world_load` and `on_shutdown`; `Ui.set_hud_suppress(0)` on `on_shutdown` and auto-cleared by runtime on disconnect/quarantine; verified across relaunch and `PauseScreen` | `done` |
| `SEC-05` | Zero fabricated telemetry | `DebugSnapshot.empty()` emits zero lines for FPS, System, Chunks, Sound, Coords, and Target; host-redacted `client_chunks_max = 0` is omitted | `done` |

## 7. Verification Receipts

### `v0.0.2` (`snap-40b25370`, Marrow `v0.3.9`)

- `marrow test`: `21/21` passed (`0` failed, `0` refused), including `sim_screen_lifecycle_modmenu_open_config_and_close` and `@budget(max_heap_allocs: 0)` on `on_screen_lifecycle`.
- `marrow check --strict-wiring`: `0` violations, `0` cycles, `0` upward deps.
- `marrow fuse --compile --release`: `0` warnings standalone (`565,248` B `BWIN`, `MCAT` `1,045` B, `MCMD` `155` B) and `0` warnings co-loaded with `modmenu` (`2` mods, `216` assets, `36,105` `mloc2`).
- Live headless MC `26.4.1` E2E (`tests/e2e/05_modmenu_coload_720p.json`, `1280x720`, `guiScale: 2`, `modmenu` + `betterf3`, `--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined): `70/70` passed.

### `v0.0.1` (`snap-259ac118`)

- `marrow test`: `20/20` passed (`0` failed, `0` refused), including `@budget(max_heap_allocs: 0)` across all 15 module kinds and idle `on_input`, `on_hud_2d`, `on_hud_phase`, and `on_debug_key`.
- `marrow check --strict-wiring`: `0` violations, `0` cycles, `0` upward deps.
- `marrow fuse --compile --release`: `ok`, `109` assets, `25,272` `mloc2` entries, `564,224` B `BWIN`, `0` warnings.
- Live headless MC `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined, exit `0`):
  - `tests/e2e/03_live_f3_full_720p.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `359/359` passed.
  - `tests/e2e/04_live_f3_3440x1440.json` (`3440x1440`, `guiScale: 3`): `116/116` passed.
  - `tests/e2e/01_config_gui_720p.json` (`1280x720`, `guiScale: 2`): `134/134` passed.
  - `tests/e2e/02_config_gui_3440x1440.json` (`3440x1440`, `guiScale: 3`): `61/61` passed.
