# Downloads

| File | Version | SHA-256 |
|---|---|---|
| [ReColor_v0.6.0.zip](ReColor_v0.6.0.zip?raw=1) | 0.6.0 (beta), Windows | `be2a5be2ba136fa6a41c2f106557e00313a28707f8d738177658596aa0e44ee4` |
| [ReColor_v0.6.0_macOS_AppleSilicon.zip](ReColor_v0.6.0_macOS_AppleSilicon.zip?raw=1) | 0.6.0 (beta), macOS Apple Silicon (experimental) | `2cc5f140759f47ac9c972975412fa81d4459ff29069b7e3e45bda83679687f37` |
| [ReColor_v0.6.0_macOS_Intel.zip](ReColor_v0.6.0_macOS_Intel.zip?raw=1) | 0.6.0 (beta), macOS Intel (experimental) | `3c1239cb1adaaa72d1d27cd4752e5d8739d95acf9e75f8cc7237e9192eb94583` |
| [ReColor_v0.6.0_Linux_x64.tar.gz](ReColor_v0.6.0_Linux_x64.tar.gz?raw=1) | 0.6.0 (beta), Linux x64 (experimental) | `4e51a4b493a345a52074b5cb8438a431ad2d0488dd12ab04d74f28951bef1ee7` |

Unzip and run `ReColor.exe` (Windows 10/11 64-bit, .NET Desktop Runtime 8). macOS: unzip and drag `ReColor.app` into Applications (macOS 12+). Linux: unpack, `chmod +x ReColor`, `./ReColor`. See the main [README](../README.md).

## Changes

- **0.6.0** — **ReColor 3MF is now ReColor.** Opens coloured models, not only Bambu projects: **GLB / glTF** (textures, vertex colours), **OBJ** + MTL + texture, **PLY** with colours, **3MF from PrusaSlicer** (painted) or with 3MF colours. The colours are painted onto the model (adaptive subdivision, about 0.4 mm detail) and the model becomes a Bambu Studio project, checked like any export. **Import settings**: size, up axis, **simplification** (colours painted again on the simplified model), painting detail, number of colours, and a Bambu Studio project of your own for the printer settings. Painted areas are drawn sharply in the preview. Settings of ReColor 3MF are taken over; the disclaimer must be accepted again. Previous version: [Releases](../../../releases).
- **0.5.0** — **Detect printers (Bambu Studio)**: your printers are found in Bambu Studio (model, nozzle count, e.g. 9 on an H3C) and the spools loaded in their AMS are read over the local network (read only, LAN access code from Bambu Studio, external spools included). **Refresh spools** reads them again. A printer not found on the network can be reached by its IP address; otherwise the colours of the last AMS sync in Bambu Studio are offered. Disclaimer updated (network access): it must be accepted again.
- **0.4.0** — macOS (Apple Silicon and Intel) and Linux (x64) versions, experimental, with the same features and the same engine as Windows: .NET included, nothing else to install. Settings are kept in `~/Library/Application Support/ReColor3MF` (macOS) and `~/.config/ReColor3MF` (Linux). Windows version: same features as 0.3.3, rebuilt on the shared code.
- **0.3.3** — Disclaimer and terms of use shown at first start (must be accepted to use the app; can be read again from the status bar). Fixes from a full review of the sources: walls / infill / support filament settings (project, objects, height ranges) are remapped with the colours; a custom plate filament order is reset instead of pointing to wrong filaments; settings with a variable number of values per filament are copied filament by filament; model files whose name differs in letter case are rewritten; stricter 3MF reading (bad numbers are refused instead of read as 0); projects saved without colour mixing support are handled; panels locked while loading or exporting; warnings shown as warnings, not as failed checks.
- **0.3.2** — Nozzle count per printer from 1 to 16 (tool changers such as the H3C, up to 9 nozzles). The purge warning now compares the nozzle count with the number of spools used in the colour mixes.
- **0.3.1** — Interface fixes found by running the app: compact settings panel (no more scrollbar), export checks on one line each, symbols that display on every Windows font. Previous version: [Releases](../../../releases).
- **0.3.0** — App in English. Several printers, each with its own AMS spools and 1 or 2 nozzles, with a comparison of the result per printer; export file name includes the printer name.
- **0.1.0** — First beta: colour grouping, automatic Bambu colour mixes, live side-by-side 3D preview, export reloaded and checked before it is written.
