# BetterF3 Parity Manifest (`PARITY.md`)

- **Mod ID / Package / Namespace:** `betterf3`
- **Upstream:** `https://github.com/TreyRuffy/BetterF3`
- **Pinned Branch / Tag / SHA:** `architectury/26.3` (`v20.0.0`), `d7c9ba60bad11e68dbfb7f1a210bb2c74e4bcc2f` (2026-10-04)
- **Upstream License:** `MIT` (`LICENSE.txt` blob SHA `472970904e84d545e33ad05e7b0c320c6eaeefb2`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-f2ab81b0`, `marrow 0.3.6`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Overall Status:** `BLOCKED_ON_CORE` (`v0.0.1` held until every `blocked:*` row is resolved and live-verified on MC `26.4.1`)

## Surface Counts (Upstream `v20.0.0`)

| Surface | Upstream Count | Notes |
|---|---:|---|
| Blocks / Items / Creative Tabs / Recipes | 0 | Client-only debug HUD mod |
| Data / Worldgen / Entities / Effects / Fluids / Particles | 0 | None |
| Audio (`sounds.json` / `.ogg`) | 0 | None |
| Networking (C2S / S2C) | 0 | Client-only |
| F3 Modules | 15 | 12 default left entries, 4 default right entries (includes 2 `EmptyModule` spacers) |
| Module Debug Lines | 73 (+1 `26.4.1`) | 73 upstream lines + `entity_tags` for MC `26.4.1` `DebugEntryLookingAtEntityTags` |
| General Options | 15 | All 15 in `GeneralOptions.java` / `ModConfigFile.java` |
| Config GUI Screens | 5 | `ModConfigScreen`, `GeneralOptionsScreen`, `ModulesScreen`, `EditModulesScreen`, `AddModuleScreen` |
| Debug-Key Shortcuts | 3 | `F3+M`, `F3+F` (+Shift), `F3+Ctrl+F` (+Shift) |
| Client Commands | 0 upstream (1 Marrow) | `/betterf3 [config\|general\|left\|right\|reload\|reset]` |
| Textures / Icons | 1 | `assets/betterf3/icon.png` (by `@Nirewen`, MIT; zero Mojang art) |
| Localization Files | 108 | `assets/betterf3/lang/*.json` (234 keys each; 25,272 `MLC2` entries) |
| Cross-Mod Entrypoints | 1 | `ModMenuIntegration` / `NeoForgeModMenu` config-screen factory |

## 1. F3 Debug HUD Overlay, Animation, and Rendering

All pure-Blood formatting, caching, animation, visibility gating, and `render_debug_column` drawing are implemented and tested in `anim.blood`, `modules.blood`, `tests.blood`, and `sim_tests.blood`. Live HUD wiring is intentionally held so BetterF3 never draws over unsuppressed vanilla F3 text or displays fabricated telemetry.

| ID | Feature | Upstream Source | Blood Implementation | Status |
|---|---|---|---|---|
| `HUD-01` | Replace vanilla F3 left/right text columns without double-drawing; preserve vanilla F3+1/2/3/4 charts and `ALWAYS_ON` entries when overlay is closed | `DebugMixin`, `FabricDebugMixin`, `NeoForgeDebugMixin` | `render_debug_column`, `build_column_lines` | `blocked:GAP-BF3-01` |
| `HUD-02` | Smooth slide-in (`START_X_POS = 200` -> `0`) and slide-out (`0` -> `300`, 10 ms step, `animationSpeed` `1..3`) keeping overlay visible until close completes | `DebugMixin`, `DebugScreenEntryListMixin`, `Utils` | `AnimState` (unit-tested, zero-alloc) | `blocked:GAP-BF3-01` |
| `HUD-03` | Right-column alignment with `Options.debugGuiScale` and non-divisible `framebuffer / guiScale` (e.g. `3440x1440` @ `guiScale: 3`) | `DebugRenderer.drawRightText`, `v20.0.0` changelog | `compute_line_plate` (unit-tested, zero-alloc) | `blocked:GAP-BF3-01,GAP-BF3-07` |
| `HUD-04` | Visibility gating: visible in-world on no screen, `ChatScreen`, and `ModulesScreen`; hidden on `F1`, `PauseScreen`, `InventoryScreen`, `TitleScreen`, and other screens; draws in HUD stratum behind screens/toasts/charts | `DebugRenderer.newText`, `DebugScreenOverlay` | `should_render_debug_hud` (unit-tested, zero-alloc) | `blocked:GAP-BF3-01` |
| `HUD-05` | Dirty-flag + state-hash caching and `250 ms` throttling for non-per-frame modules (`Minecraft`, `Graphics`, `Empty`), invalidated on `reducedDebugInfo` flip and `mark_all_dirty` | `BaseModule`, `DebugRenderer`, `BaseModuleCachingTest` | `ModuleCacheEntry`, `ColumnCache`, `module_state_hash` | `done` |
| `HUD-06` | Sharp `0px` ARGB translucent per-line background plates drawn before text, skipping empty spacer lines | `DebugRenderer.drawBackground` | `render_debug_column`, `compute_line_plate`, `argb_to_rgba` | `done` (live hook `blocked:GAP-BF3-01`) |

## 2. All 15 F3 Modules (Default Order, Lines, Colors, and `reducedDebugInfo`)

Default left order (12): `minecraft`, `fps`, `graphics`, `server`, `coords`, `chunks`, `location`, `entity`, `sound`, `help`, `empty`, `miscleft`.
Default right order (4): `system`, `miscright`, `empty`, `target`.

Every module's formatter, config schema, default colors, per-line toggles, `EditModulesScreen` controls, and `reducedDebugInfo` gating are implemented and unit-tested. Live data wiring status is listed below.

| ID | Module (`id`) | Lines (`*` = allowed in `reducedDebugInfo`) | Default Colors & Extra Config | Status |
|---|---|---|---|---|
| `MOD-MC` | `MinecraftModule` (`minecraft`) | `minecraft*` | name `#A0522D`, value `#00AA00`; static (250 ms) | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-FPS` | `FpsModule` (`fps`) | `fps*` (unlimited cutoff `260`, V-Sync suffix) | `color_high` `#55FF55`, `color_med` `#FFFF55`, `color_low` `#FF5555` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-GFX` | `GraphicsModule` (`graphics`) | `render_distance*`, `graphics`, `clouds`, `biome_blend_radius*`, `shader` (all applied post effects) | name `#FFAA00`, value `#55FFFF`; static (250 ms) | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-SRV` | `ServerModule` (`server`) | `server_tick*`, `packets_sent*`, `packets_received*`, `tick_manager_status*` (`normal`/`frozen`/`stepping`/`sprinting`) | name `#AAAAAA`, value `#FFFF55` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-CRD` | `CoordsModule` (`coords`) | `player_coords`, `block_coords`, `chunk_relative_coords*`, `chunk_coords`, `velocity`, `absolute_velocity`, `horizontal_velocity` | name `#FF5555`, value `#FFFFFF`, `color_x` `#FF5555`, `color_y` `#55FF55`, `color_z` `#55FFFF` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-CHK` | `ChunksModule` (`chunks`) | `chunk_sections*`, `chunk_culling`, `pending_chunks*`, `pending_uploads*`, `available_buffers*`, `client_chunk_cache*`, `loaded_chunks`, `loaded_chunks_server`, `forceloaded_chunks`, `spawn_chunks`, `chunk_file` | name `#00AAFF`, value `#FFFF55`, `chunks_enabled_color` `#55FF55`, `chunks_disabled_color` `#FF5555`, `total_chunks_color` `#FFAA00` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-LOC` | `LocationModule` (`location`) | `dimension`, `facing`, `rotation`, `light`, `light_server`, `highest_block`, `highest_block_server`, `biome`, `local_difficulty`, `day_ticks`, `days_played`, `slime_chunk` (none in reduced) | name `#00AA00`, value `#55FFFF` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-ENT` | `EntityModule` (`entity`) | `particles*`, `entities*`, `monster`, `creature`, `ambient`, `axolotls`, `underground_water_creature`, `water_creature`, `water_ambient`, `misc` | name `#FF5555`, value `#FFFF55`, `total_entities_color` `#FFAA00` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-SND` | `SoundModule` (`sound`) | `sounds`, `ambient_sounds`, `mood` (none in reduced) | name `#FFAA00`, value `#55FFFF`, `maximum_color` `#00AAAA` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-HLP` | `HelpModule` (`help`) | `pie_graph_new*`, `fps_tps_new*`, `ping*`, `help*` | name `#FDFD96`, value `#55FFFF`, `enabled_color` `#55FF55`, `disabled_color` `#FF5555` | `blocked:GAP-BF3-01` |
| `MOD-MISCL` | `MiscLeftModule` (`miscleft`) | `misc_left*` (strips vanilla left lines; per-entry `allowed_in_reduced` enforced; includes other mods' `DEBUG_SCREEN_ENTRY` lines) | name `#FDFD96`, value `#55FFFF` | `blocked:GAP-BF3-01,GAP-BF3-04` |
| `MOD-MISCR` | `MiscRightModule` (`miscright`) | `misc_right*` (prepends `BetterF3 Version: <ver>`; strips vanilla right & `Targeted *` sections; per-entry `allowed_in_reduced` enforced) | name `#FDFD96`, value `#55FFFF` | `blocked:GAP-BF3-01,GAP-BF3-04` |
| `MOD-SYS` | `SystemModule` (`system`) | `time*`, `java_version*`, `memory_usage*`, `allocation_rate*`, `allocated_memory*`, `cpu*`, `display*`, `gpu*`, `gpu_utilization*`, `graphics_api*` (Renderpearl Vulkan/Metal), `gpu_driver*` | name `#FFAA00`, value `#55FFFF`, `memory_color_toggle` `true`, `time_format` `"HH:mm:ss"` | `blocked:GAP-BF3-01,GAP-BF3-03` |
| `MOD-TGT` | `TargetModule` (`target`) | `targeted_block`, `id_block`, `block_states`, `block_tags`, `nothing`, `targeted_fluid`, `id_fluid`, `fluid_states`, `fluid_tags`, `nothing2`, `targeted_entity`, `entity_tags` (MC `26.4.1` addition; none in reduced) | name `#00AAFF`, value `#FFFF55` | `blocked:GAP-BF3-01,GAP-BF3-05` |
| `MOD-EMP` | `EmptyModule` (`empty`) | `nothing*` (emits `empty_lines` blank rows) | name `#FFFFFF`, value `#FFFFFF`, `empty_lines` `1` (`1..=20`); static (250 ms) | `done` (live hook `blocked:GAP-BF3-01`) |

## 3. General Options (15/15)

All 15 options are editable in `GeneralOptionsScreen`, sanitized, and persisted to `config/betterf3.bcfg`.

| ID | Config Key | Type / Range | Default | Config & GUI | Live Runtime Effect |
|---|---|---|---|---|---|
| `GEN-01` | `general.disable_mod` | `bool` | `false` | `done` | `blocked:GAP-BF3-01` |
| `GEN-02` | `general.auto_start` | `bool` | `false` | `done` | `blocked:GAP-BF3-01` |
| `GEN-03` | `general.space_modules` | `bool` | `false` | `done` | `done` (in `build_column_lines`) |
| `GEN-04` | `general.performance_optimizations` | `bool` | `true` | `done` | `done` (in `ModuleCacheEntry`) |
| `GEN-05` | `general.shadow_text` | `bool` | `true` | `done` | `done` (in `render_debug_column` & live preview) |
| `GEN-06` | `general.animations` | `bool` | `true` | `done` | `done` (in `AnimState`) |
| `GEN-07` | `general.animationSpeed` | `f64` (`1.0..=3.0`) | `1.0` | `done` | `done` (in `AnimState`) |
| `GEN-08` | `general.fontScale` | `f64` (`0.1..=2.0`) | `1.0` | `done` | `blocked:GAP-BF3-07` (fractional snap/shadow) |
| `GEN-09` | `general.background_color` | ARGB `u32` | `#6F505050` | `done` | `done` (in `render_debug_column` & live preview) |
| `GEN-10` | `general.hide_debug_crosshair` | `bool` | `false` | `done` | `blocked:GAP-BF3-02` |
| `GEN-11` | `general.hide_sidebar` | `bool` | `true` | `done` | `blocked:GAP-BF3-02` |
| `GEN-12` | `general.hide_bossbar` | `bool` | `true` | `done` | `blocked:GAP-BF3-02` |
| `GEN-13` | `general.always_show_profiler` | `bool` | `false` | `done` | `blocked:GAP-BF3-01` |
| `GEN-14` | `general.always_show_tps` | `bool` (mutex w/ ping) | `false` | `done` | `blocked:GAP-BF3-01` |
| `GEN-15` | `general.always_show_ping` | `bool` (mutex w/ tps) | `false` | `done` | `blocked:GAP-BF3-01` |

## 4. Interactive Config GUIs (5/5) & Persistence

Live-verified on standalone MC `26.4.1` at `1280x720` (`guiScale: 2`, `134/134`) and `3440x1440` (`guiScale: 3`, `61/61`).

| ID | Screen / Feature | Details | Status |
|---|---|---|---|
| `GUI-01` | `ModConfigScreen` | General Settings, Left/Right Modules (with counts), live summary strip + ARGB swatch, Reset All, Done; auto-open F3 when opened in-world | `done` (auto-open F3 `blocked:GAP-BF3-01`) |
| `GUI-02` | `GeneralOptionsScreen` | All 15 options in upstream order, toggles, notched sliders + editable numeric fields, ARGB hex field + checkerboard swatch + 16-color palette, `R` reset, TPS/Ping mutex, tooltips, Reset/Cancel/Done | `done` |
| `GUI-03` | `ModulesScreen` + `ModuleListWidget` | Left & right lists, single recessed well, pixel-art Move Up/Down arrows, live colored previews (`Coords`, `Fps`, `Empty`, default), `[OFF]` badge, Delete/Edit/Add/Done, save on close | `done` |
| `GUI-04` | `EditModulesScreen` | Live colored sample over `background_color`, Enable Module, all module-specific color/int/bool/string fields, `#RRGGBB` hex inputs + live swatches + 16-color palette + invalid-input red border + `R` reset, per-line toggles (skipping `nothing`, humanizing empty labels), Reset/Cancel/Done | `done` |
| `GUI-05` | `AddModuleScreen` | All 15 distinct module kinds sorted alphabetically by localized name, default `Separator` (`Empty`), color swatches, Cancel/Add Module | `done` |
| `GUI-06` | Two-step `Escape` & no ghost screens | First `Escape` blurs focused `text_edit`, then closes open palette, then pops sub-screen (`.Modules` saves), then closes `MarrowScreen`; cleared on `on_world_load` and `on_shutdown` | `done` |
| `CFG-01` | `config/betterf3.bcfg` + JSON codec | All 15 `general.*` keys + `modules_left`/`modules_right` JSON arrays using upstream field names, legacy `modules` + `modules_*_order` migration, bounded fail-closed parser, `on_config_reload` | `done` |

## 5. Keybinds, Commands, Localization, Assets, and Interop

| ID | Feature | Details | Status |
|---|---|---|---|
| `KEY-01` | `F3 + M` | Opens `ModConfigScreen` via `KeyboardHandler.handleDebugKeys` without toggling F3 on release; respects rebound `Options.keyDebugModifier` | `blocked:GAP-BF3-06` |
| `KEY-02` | `F3 + F` (+ Shift) | Cycles `Options.renderDistance` (`2..=32`) with local `[Debug]: Render Distance: N` chat feedback | `blocked:GAP-BF3-06` |
| `KEY-03` | `F3 + Ctrl + F` (+ Shift) | Cycles `Options.simulationDistance` (`5..=32`) with local `[Debug]: Simulation Distance: N` chat feedback | `blocked:GAP-BF3-06` |
| `KEY-04` | Preserve vanilla `F3 + <key>` | `classify_debug_key` returns `.PassThrough` for `B`, `G`, `H`, `Q`, `1..3`, `F6`, and all other keys | `done` (live hook `blocked:GAP-BF3-06`) |
| `CMD-01` | `/betterf3` client command | `/betterf3 [config\|general\|left\|right\|reload\|reset]` via `HOOK_CLIENT_COMMAND` (Brigadier tab-complete & `ChatScreen` race noted in `GAP-BF3-08`) | `done` (tab-complete `blocked:GAP-BF3-08`) |
| `LOC-01` | 108 upstream translations | All 108 `assets/betterf3/lang/*.json` packed into `.clot` `LOCALIZATION` (25,272 entries) + verbatim 234-key `en_us_fallback`; active-locale switching needs core | `blocked:GAP-BF3-08` |
| `AST-01` | Mod icon | `assets/betterf3/icon.png` (`@Nirewen`, MIT; zero Mojang art) | `done` |
| `INT-01` | Mod Menu config-screen entrypoint | Standard entrypoint for `MarrowMC/modmenu` to open `CONFIG_SCREEN_ID = 0x4246` | `blocked:GAP-BF3-08` |

## 6. Security and Fair-Play Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| `SEC-01` | Strict `reducedDebugInfo` redaction (never leak world/chunk coords, region file, velocity, facing/rotation, biome, light, heightmaps, local difficulty, slime chunk, mob counts, sound/mood, targeted block/fluid/entity, or disallowed third-party entries) | `reduced_debug_info_strict_redaction_invariant` (fails closed when either caller or `snap.reduced_debug` is `true`); host-side signal pending `GAP-BF3-01`/`03`/`04`/`05` | `done` (live signal `blocked:GAP-BF3-01`) |
| `SEC-02` | Never leak or guess remote server seed | `SlimeStatus.Unknown` when no integrated server is present | `done` |
| `SEC-03` | Fail-closed config parsing | Depth-limited (`16`), size-limited (`64 KiB`), string-limited (`1 KiB`), module-count-capped (`64`/side), every prefix truncation rejected, `NaN`/`Inf`/surrogates rejected | `done` |
| `SEC-04` | No session-state persistence or GUI/input leak | `GuiState` never written to `.bcfg`; cleared on `on_world_load` and `on_shutdown`; full-viewport backdrop captures mouse; zero leak on `PauseScreen` | `done` |
| `SEC-05` | Zero fabricated telemetry | `DebugSnapshot.empty()` emits zero lines for FPS, System, Chunks, Sound, Coords, and Target | `done` |

## 7. Verification Receipts (`snap-f2ab81b0`)

- `marrow test`: `18/18` passed (`0` failed, `0` refused), including `@budget(max_heap_allocs: 0)` across all 15 module kinds and idle `on_input`/`on_hud_2d`.
- `marrow check --strict-wiring`: `0` violations, `0` cycles, `0` upward deps.
- `marrow fuse --compile --release`: `ok`, `109` assets, `25,272` `mloc2` entries, `401,920` B `BWIN`, `0` warnings.
- Live headless MC `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined):
  - `tests/e2e/01_config_gui_720p.json` (`1280x720`, `guiScale: 2`): `134/134` passed; verified persisted `config/betterf3.bcfg` (`3,954` B).
  - `tests/e2e/02_config_gui_3440x1440.json` (`3440x1440`, `guiScale: 3`): `61/61` passed.
