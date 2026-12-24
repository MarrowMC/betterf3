# Third-Party Notices

`betterf3` (`MarrowMC/betterf3`) is an **unofficial Marrow port** of **BetterF3** for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with `cominixo`, `TreyRuffy`, or Mojang Studios.

## Upstream: BetterF3

- **Repository:** https://github.com/TreyRuffy/BetterF3
- **Branch / Tag:** `architectury/26.3` (`v20.0.0`)
- **Pinned Commit SHA:** `d7c9ba60bad11e68dbfb7f1a210bb2c74e4bcc2f` (2026-10-04)
- **License:** MIT (`LICENSE.txt`, copied verbatim to `LICENSE-UPSTREAM`)
- **License Blob SHA:** `472970904e84d545e33ad05e7b0c320c6eaeefb2`
- **Copyright:** `Copyright (c) 2020 - 2026 cominixo / TreyRuffy`
- **Upstream Authors:**
  - `cominixo` (original creator of BetterF3)
  - `TreyRuffy` (maintainer and multi-loader port author)
- **Icon Credit:** `assets/betterf3/icon.png` is the original BetterF3 icon by `@Nirewen` (https://github.com/Nirewen/), shipped under the upstream MIT license (SHA-256 `34BAEF189097687E85393C4E19978CB610EA397B092F05D9D55D65053C873C5B`; identical in upstream `fabric/` and `neoforge/`).
- **Translations:** All 108 locale files under `assets/betterf3/lang/*.json` originate from upstream `common/src/main/resources/assets/betterf3/lang/` (contributed by the BetterF3 community and Crowdin translators, project `477497`), distributed under the upstream MIT license.

## Audit Summary and Modifications

- **Nested licenses:** None found in the pinned upstream tree. `common/src/main/resources/assets/betterf3/lang/README.md` only links to the Crowdin project.
- **Mojang-derived art:** None bundled. Upstream uses no custom GUI textures or sounds; its `ModuleListWidget` referenced vanilla `server_list/move_up*` and `server_list/move_down*` sprites, which this port renders as clean-room pixel-art arrows via `marrow.Ui.surface` and `kit_vanilla` 9-slice bevels.
- **Code:** All `.blood` files in this repository are clean-room implementations written for Marrow and Blood. No upstream Java code, Gradle wrapper, or build scripts are included or executed.
- **Excluded upstream files:** `docs/readme/readme-image.png`, `docs/readme/readme-gif-image.gif` (legacy non-Marrow screenshots), `gradle/`, `gradlew*`, `*.gradle`, and loader-specific Fabric/NeoForge/Cloth Config/Mixin files.
- **Locale normalization:** Line endings in `assets/betterf3/lang/*.json` were normalized from CRLF to LF, and 5 `U+2014` characters across `be_by.json` (3), `pl_pl.json` (1), and `uk_ua.json` (1) were replaced with ASCII `-` to satisfy repository typography rules. All 108 files were re-validated as UTF-8 JSON.
