# Changelog

All notable changes to `MarrowMC/betterf3` (unofficial Marrow port of `TreyRuffy/BetterF3`) are documented in this file.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Integration**: BetterF3 now shows its icon, description, authors, credits, and links in Mod Menu, and clicking **Configure** from either the Title Screen or the Pause Menu opens BetterF3's config screen and returns cleanly to Mod Menu on close. ([#2](https://github.com/MarrowMC/betterf3/pull/2))
- **`/betterf3` Tab-Completion**: Declared `/betterf3` and its subcommands (`config`, `general`, `left`, `right`, `reload`, `reset`) as a client command so chat highlights it as valid and offers tab-completion. ([#2](https://github.com/MarrowMC/betterf3/pull/2))

### Mod Menu & Commands

#### Improvements

- Added `MCAT` catalog metadata to `marrow.blood` (`description`, `icon: "assets/betterf3/icon.png"`, `homepage`, `issues`, `contributors`, `links`, `namespaces`, `update_checker: true`, and `has_config_screen: true`), and bumped `sdk` to `^0.3.8` for Marrow `v0.3.9`. ([#2](https://github.com/MarrowMC/betterf3/pull/2))
- Subscribed to `.ScreenLifecycle` (`on_screen_lifecycle`) to handle `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` (`SCREEN_FLAG_ALLOW_OVER_MENU | SCREEN_FLAG_PAUSE | SCREEN_FLAG_MENU_BG`), respect `Ui.is_screen_suspended()`, keep the screen open over `PauseScreen` and `TitleScreen`, and clear state cleanly on `SCREEN_EVENT_CLOSE`. ([#2](https://github.com/MarrowMC/betterf3/pull/2))
- Added the declarative client `commands` entry for `/betterf3 [config|general|left|right|reload|reset]`. ([#2](https://github.com/MarrowMC/betterf3/pull/2))

#### Bug fixes

- Cancelled the `Escape` input event when closing the root config screen from `on_input` so closing BetterF3 back into a parent Mod Menu screen does not also dismiss Mod Menu. ([#2](https://github.com/MarrowMC/betterf3/pull/2))

**Compatibility:** Requires Marrow `v0.3.9+` on Minecraft `26.4.1`.

**Full Changelog**: https://github.com/MarrowMC/betterf3/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Customizable Live F3 Debug HUD**: Replaces Minecraft `26.4.1`'s left and right F3 text columns with all 15 color-coded BetterF3 `v20.0.0` modules, sharp translucent ARGB background plates, and smooth slide-in/slide-out animations. Vanilla `F3 + 1/2/3/4` charts, custom renderers, and `ALWAYS_ON` entries stay intact, and `Disable Mod` restores vanilla F3 right away. ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- **Real `26.4.1` Telemetry and 20-Block Target Inspector**: Displays live FPS, Renderpearl GPU/backend (Vulkan and Metal), CPU, JVM memory and GC-aware allocation rate, local wall-clock time, chunk/entity/sound counts, light, heightmaps, local difficulty, integrated-server slime-chunk status, other mods' `DEBUG_SCREEN_ENTRY` lines, and targeted blocks, fluids, and entities with properties and `#tags`. ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- **Strict `reducedDebugInfo` Redaction**: Hides world and chunk coordinates, region file, velocity, location, biome, light, heightmaps, difficulty, slime chunk, mob counts, sound/mood, targeted block/fluid/entity, and restricted mod entries whenever `reduced_debug_info` is enabled, while preserving in-chunk relative coordinates. ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- **`F3 + M` Config Screens and `F3 + F` Shortcuts**: Press `F3 + M` (or run `/betterf3`) to open 5 native Minecraft-styled screens for general options, reordering, adding, deleting, editing, and recoloring modules with live RGB/ARGB swatches and a 16-color palette. Press `F3 + F` or `F3 + Ctrl + F` (with `Shift` to invert) to cycle render and simulation distance with local `[Debug]:` chat feedback. ([#1](https://github.com/MarrowMC/betterf3/pull/1))

### Debug HUD & Telemetry

#### Improvements

- Added clean-room Blood formatters for all 15 upstream modules (`Minecraft`, `FPS`, `Graphics`, `Server`, `Coordinates`, `Chunks`, `Location`, `Entities`, `Sounds`, `Help`, `Misc Left`, `Misc Right`, `System`, `Targeted` including MC `26.4.1` `entity_tags`, and `Separator`), dirty-flag caching with 250 ms static-module throttling, `AnimState`, `AllocRateTracker`, `VelocityTracker`, and exact 48-bit `is_slime_chunk`. ([`d6923be`](https://github.com/MarrowMC/betterf3/commit/d6923bec1ca2d0470a919247759b93014cab16c7))
- Wired `on_hud_phase` (`.HudPhase`) at `HUD_PHASE_PRE_HUD` and `HUD_PHASE_PRE_DEBUG` using a single `§#RRGGBB` rich-text draw per line onto vanilla `GuiGraphicsExtractor`, giving crisp drop shadows and exact spacing at fractional `fontScale` (`0.1` to `2.0`), `Options.debugGuiScale` scaling, and pixel-flush right-edge alignment at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- Wired lazy `MDT1` telemetry, `MDE1` non-vanilla `DEBUG_SCREEN_ENTRY` snapshots, and `MDG1` 20-block target picks through a reusable 16 KiB heap-backed scratch buffer (zero per-frame stack bloat and zero telemetry polling while F3 is closed). ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- Wired `Ui.set_hud_suppress` for `HUD_SUPPRESS_DEBUG_TEXT`, `hide_bossbar`, `hide_sidebar`, and non-destructive `hide_debug_crosshair` (kept suppressed through the end of the slide-out animation and cleared on shutdown), plus `Ui.debug_overlay_control` for `auto_start`, `always_show_profiler`, `always_show_tps`, `always_show_ping`, and auto-opening F3 with `ModConfigScreen`. ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- Trimmed trailing whitespace from host CPU and GPU strings so right-aligned `System` lines sit flush against the screen margin. ([#1](https://github.com/MarrowMC/betterf3/pull/1))

### Shortcuts, Config & Localization

#### Improvements

- Added all 15 `GeneralOptions` (with TPS/Ping mutual exclusion), fail-closed `config/betterf3.bcfg` persistence, upstream `betterf3.json` and legacy `modules` format decoding, all 5 `kit_vanilla` config screens with two-step `Escape`, and all 108 upstream locale files (`25,272` entries) plus `@Nirewen`'s MIT icon. ([`d6923be`](https://github.com/MarrowMC/betterf3/commit/d6923bec1ca2d0470a919247759b93014cab16c7))
- Wired `on_debug_key` (`.DebugKey`) for `F3 + M` (including while `disable_mod` is enabled), `F3 + F` (+ `Shift`), and `F3 + Ctrl + F` (+ `Shift`), leaving all vanilla `F3 + <key>` shortcuts untouched. ([#1](https://github.com/MarrowMC/betterf3/pull/1))
- Added live F3 draft preview behind `ModulesScreen`, immediate `open_local_screen` from `/betterf3`, local `CLIENT_MSG_DEBUG` confirmation on `/betterf3 reload` and `/betterf3 reset`, and periodic active-locale refreshes for all 143 HUD translation keys. ([#1](https://github.com/MarrowMC/betterf3/pull/1))

**Compatibility:** Requires Marrow `v0.3.8+` (post-`v0.3.7` `259ac118+`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`) on Minecraft `26.4.1`. Optional Mod Menu entrypoint and Brigadier tab-complete for `/betterf3` are planned for `v0.0.2` once the shared core hooks land.

**Note:** Unofficial Marrow port of [TreyRuffy/BetterF3](https://github.com/TreyRuffy/BetterF3) `v20.0.0` (`MIT`), not made by, endorsed by, or affiliated with `cominixo`, `TreyRuffy`, or Mojang Studios. See `THIRD_PARTY_NOTICES.md` for full attribution.

**Full Changelog**: https://github.com/MarrowMC/betterf3/commits/v0.0.1
