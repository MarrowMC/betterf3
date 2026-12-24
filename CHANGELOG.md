# Changelog

All notable changes to `MarrowMC/betterf3` (unofficial Marrow port of `TreyRuffy/BetterF3`) are documented in this file.

## Unreleased

`v0.0.1` is held pending Marrow core F3 debug-overlay, telemetry, `DEBUG_SCREEN_ENTRY`, target-tag, and `F3 + <key>` primitives (`GAP-BF3-01`..`GAP-BF3-08`).

### Highlights

- Clean-room Blood implementation of all 15 BetterF3 `v20.0.0` modules, all 15 `GeneralOptions`, strict `reducedDebugInfo` redaction, slide-in/slide-out animations, dirty-flag caching, and fail-closed `config/betterf3.bcfg` persistence.
- All 5 native `kit_vanilla` configuration screens live-verified on standalone Minecraft `26.4.1` at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).
- All 108 upstream locale files (`25,272` entries) and `@Nirewen`'s MIT icon bundled with full attribution.
