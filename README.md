# BetterF3 (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [TreyRuffy/BetterF3](https://github.com/TreyRuffy/BetterF3) (`v20.0.0`, `architectury/26.3`, commit `d7c9ba60bad11e68dbfb7f1a210bb2c74e4bcc2f`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with `cominixo`, `TreyRuffy`, or Mojang Studios.

![BetterF3 Config GUI on standalone Minecraft 26.4.1](docs/cover.webp)

## Status: Blocked on Marrow Core (`v0.0.1` Held)

This repository is under active porting and is **not yet tagged `v0.0.1`**. See [`PARITY.md`](PARITY.md) for the full row-by-row manifest.

- **Working and live-verified on Minecraft `26.4.1` (`marrow 0.3.6`):**
  - All 5 native Minecraft-styled configuration screens (`ModConfigScreen`, `GeneralOptionsScreen`, `ModulesScreen`, `EditModulesScreen`, `AddModuleScreen`) built with `kit_vanilla`.
  - Live RGB and ARGB (checkerboard alpha) color swatches, editable hex fields with validation, inline 16-color Minecraft preset palette, and per-field reset buttons.
  - Module reordering (pixel-art up/down arrows), adding, deleting, enabling/disabling, module-specific options (`empty_lines`, `memory_color_toggle`, `time_format`, custom colors), and per-line toggles.
  - Two-step `Escape` (blurs focused text input, closes open palette, navigates back, then closes) and zero ghost screens across world loads.
  - `/betterf3` client commands and fail-closed `config/betterf3.bcfg` persistence (plus upstream `betterf3.json` and legacy `modules` format parsing).
  - All 108 upstream translation files (`25,272` localization entries) and the upstream icon.
- **Implemented and unit-tested, awaiting Marrow core primitives (`GAP-BF3-01`..`GAP-BF3-08`):**
  - All 15 F3 module formatters (`Minecraft`, `FPS`, `Graphics`, `Server`, `Coordinates`, `Chunks`, `Location`, `Entities`, `Sounds`, `Help`, `Misc Left`, `Misc Right`, `System`, `Targeted`, `Separator`).
  - Strict `reducedDebugInfo` redaction, slide-in/slide-out animations, GC-aware allocation-rate tracking, velocity tracking, exact vanilla slime-chunk LCG, dirty-flag caching with 250 ms static-module throttling, and `render_debug_column`.
  - Live F3 replacement is intentionally **not** drawn yet so the mod never overlaps unsuppressed vanilla F3 text or shows fabricated telemetry.

## Client Commands

- `/betterf3` or `/betterf3 config`: open the BetterF3 config menu.
- `/betterf3 general`: open General Settings directly.
- `/betterf3 left` / `/betterf3 right`: open the Left or Right Modules list directly.
- `/betterf3 reload`: reload `config/betterf3.bcfg`.
- `/betterf3 reset`: reset all options and module lists to upstream defaults and save.

(`F3 + M`, `F3 + F`, and `F3 + Ctrl + F` will be wired once Marrow exposes a `KeyboardHandler.handleDebugKeys` hook.)

## Configuration

Settings persist to `<gameDir>/config/betterf3.bcfg`:

- All 15 `general.*` keys (`disable_mod`, `auto_start`, `space_modules`, `shadow_text`, `animations`, `animationSpeed`, `fontScale`, `background_color`, `hide_debug_crosshair`, `hide_sidebar`, `hide_bossbar`, `always_show_profiler`, `always_show_tps`, `always_show_ping`, `performance_optimizations`).
- `modules_left` and `modules_right` as compact JSON arrays using upstream `ModConfigFile` field names.

## Development

```sh
marrow test . --sdk <marrow-sdk-dir> --db <private-temp-db>
marrow check . --strict-wiring
marrow fuse --compile . -o betterf3.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --no-export-content --no-vessel-patches
```

## License and Credits

- Port code: MIT (`LICENSE`).
- Upstream BetterF3: MIT, `Copyright (c) 2020 - 2026 cominixo / TreyRuffy` (`LICENSE-UPSTREAM`).
- Icon by `@Nirewen`; translations by the BetterF3 community and Crowdin contributors. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for full provenance.
