[한국어](README.md) · **English**

# AA_HUD_CUSTOM — AA HUD advanced settings, MINI custom (nbt-aahud)

Makes the releases behind the MINI Custom App Installer's **NBT 'Android Auto HUD' tab → 'classic'** (split out of the installer repo on 2026-12-16).
Android Auto route guidance on the NBT Evo HUD: `libaahud.so`, loaded into nbt-aad with LD_PRELOAD, plus the iDrive Connected menu 'AA HUD advanced settings'.
For the Wide View picture use [AA_HUD_WIDE_VIEW](https://github.com/shinjy0720/AA_HUD_WIDE_VIEW) instead.

| Path | Contents |
|---|---|
| `tools/nbt-aahud/` | shim (aa_hud_shim.c), drawing (aa_draw.cpp), AA copy build (build-aa-variant.sh), install script, tests, home-screen tile packing |
| `.github/workflows/nbt-aahud-release.yml` | Build and release (manual run, version as input) → tag `nbt-aahud-V<version>-<commit>`, `mini-nbt-aahud-payload-V<version>.zip` |

## How it is built
The workflow **checks out MINI-Custom-App-Installer as the base** (camera DB, picture notices, home-screen tile third_party/nbt-aa-tile),
lays **Carplay_Hud_Custom**'s patch chain, upstream zip and build-hud-release.yml (read by `apply-hud-patches.sh` so it draws exactly like the CarPlay HUD of the same commit)
and this repo's `tools/nbt-aahud` on top, and builds from the same paths as before.

## Used by
- Carplay_Hud_Custom: shares the HUD defaults file `tools/nbt-aahud/aahud-defaults`
- AA_HUD_WIDE_VIEW: home-screen tile packing (`pack-aa-tile.sh`)
- Rule: CP (Carplay_Hud_Custom) and AA (this repo) are changed and released together.

Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto). PolyForm Noncommercial 1.0.0.
