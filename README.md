# BetterF3 (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [TreyRuffy/BetterF3](https://github.com/TreyRuffy/BetterF3) (`v20.0.0`, `architectury/26.3`, commit `d7c9ba60bad11e68dbfb7f1a210bb2c74e4bcc2f`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with `cominixo`, `TreyRuffy`, or Mojang Studios.

![BetterF3 live debug HUD on standalone Minecraft 26.4.1](docs/cover.webp)

## Features

- **All 15 customizable F3 modules:** `Minecraft`, `FPS`, `Graphics`, `Server`, `Coordinates`, `Chunks`, `Location`, `Entities`, `Sounds`, `Help`, `Misc Left`, `Misc Right`, `System` (including Renderpearl Vulkan/Metal backend, JVM memory/allocation rate, and `LocalDateTime` formatting), `Targeted` (20-block block, fluid, and entity inspection with state properties and `#tags`, including MC `26.4.1` `entity_tags`), and `Separator` (`1..20` blank lines).
- **Clean vanilla integration:** Replaces vanilla F3's left and right text columns inside Minecraft's debug stratum with zero double-drawing. Preserves `F3 + 1/2/3/4` charts, custom renderers, `ALWAYS_ON` entries when F3 is closed, and other mods' `DEBUG_SCREEN_ENTRY` lines and facts.
- **Visual polish and HUD control:** Smooth slide-in/slide-out animations (`animationSpeed` `1.0..3.0`), fractional `fontScale` (`0.1..2.0`, honoring `Options.debugGuiScale`), custom ARGB `background_color`, `shadow_text`, `space_modules`, `auto_start`, `always_show_profiler` / `always_show_tps` / `always_show_ping`, `hide_bossbar`, `hide_sidebar`, non-destructive `hide_debug_crosshair`, and `disable_mod` to restore vanilla F3 immediately.
- **Strict `reducedDebugInfo` compliance:** Both Marrow's host layer and BetterF3 redact coordinates, region file, velocity, location, biome, light, heightmaps, local difficulty, slime chunk, mob counts, sound/mood, targeted block/fluid/entity, and restricted third-party entries, while keeping in-chunk relative coordinates (`0..15`).
- **5 native Minecraft config screens:** `ModConfigScreen`, `GeneralOptionsScreen`, `ModulesScreen` (with live F3 preview behind the panel, pixel-art reorder arrows, add, and delete), `EditModulesScreen` (live sample strip, editable hex fields, RGB/ARGB swatches with alpha checkerboard, inline 16-color Minecraft palette, and per-line toggles), and `AddModuleScreen`, with two-step `Escape`.
- **108 translations:** Bundles all 108 upstream locale files (`25,272` entries) with live active-locale switching.

See [`PARITY.md`](PARITY.md) for the complete parity manifest.

## Shortcuts and Commands

- **`F3 + M`:** Open the BetterF3 config menu (works even while `Disable Mod` is enabled, and honors rebound debug-modifier keys).
- **`F3 + F` / `F3 + Shift + F`:** Cycle render distance (`2..32`) with local `[Debug]:` chat feedback.
- **`F3 + Ctrl + F` / `F3 + Ctrl + Shift + F`:** Cycle simulation distance (`5..32`) with local `[Debug]:` chat feedback.
- **`/betterf3` or `/betterf3 config`:** Open the BetterF3 config menu.
- **`/betterf3 general` | `left` | `right`:** Jump directly to General Settings, Left Modules, or Right Modules.
- **`/betterf3 reload` | `reset`:** Reload `config/betterf3.bcfg` or reset all settings to upstream defaults.

All vanilla `F3 + <key>` shortcuts (`F3 + 1/2/3/4`, `B`, `G`, `H`, `Q`, `F6`, etc.) pass through unchanged.

## Compatibility

- **Minecraft:** `26.4.1` (client-only, standalone vanilla).
- **Marrow:** `v0.3.8+` (post-`v0.3.7` `259ac118+`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`, `HOOK_HUD_PHASE` and `HOOK_DEBUG_KEY`).
- **Capabilities:** `WorldRead`, `Input`, `Hud`, `Assets`, `Save` (no `Fs`, `Process`, `Net`, or `WorldWrite`).

## Configuration

Settings persist to `<gameDir>/config/betterf3.bcfg`:

- All 15 `general.*` keys (`disable_mod`, `auto_start`, `space_modules`, `shadow_text`, `animations`, `animationSpeed`, `fontScale`, `background_color`, `hide_debug_crosshair`, `hide_sidebar`, `hide_bossbar`, `always_show_profiler`, `always_show_tps`, `always_show_ping`, `performance_optimizations`).
- `modules_left` and `modules_right` as compact JSON arrays using upstream `ModConfigFile` field names (legacy `modules` + `modules_*_order` documents are also supported by the JSON decoder).

## Development

```sh
marrow test . --sdk <marrow-sdk-dir> --db <private-temp-db>
marrow check . --strict-wiring
marrow fuse --compile . -o betterf3.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --no-export-content --no-vessel-patches --release
```

## License and Credits

- Port code: MIT (`LICENSE`).
- Upstream BetterF3: MIT, `Copyright (c) 2020 - 2026 cominixo / TreyRuffy` (`LICENSE-UPSTREAM`).
- Icon by `@Nirewen`; translations by the BetterF3 community and Crowdin contributors. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for full provenance.
