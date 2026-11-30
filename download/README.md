# Downloads

| File | Version | SHA-256 |
|---|---|---|
| [ReColor3MF_v0.5.0.zip](ReColor3MF_v0.5.0.zip?raw=1) | 0.5.0 (beta), Windows | `324562b4906b0a900043a82dae8514413d6925227efd65768497b4c55b692c40` |
| [ReColor3MF_v0.5.0_macOS_AppleSilicon.zip](ReColor3MF_v0.5.0_macOS_AppleSilicon.zip?raw=1) | 0.5.0 (beta), macOS Apple Silicon (experimental) | `b0d85783562bcd5e53355a32f8029f0f0bc15b93b10016dafba76b5cb512c9ba` |
| [ReColor3MF_v0.5.0_macOS_Intel.zip](ReColor3MF_v0.5.0_macOS_Intel.zip?raw=1) | 0.5.0 (beta), macOS Intel (experimental) | `8c1959a65b51a5b172e0b62d65e8babfa6b4af9ce419d1c10c52f3abe47d15d6` |
| [ReColor3MF_v0.5.0_Linux_x64.tar.gz](ReColor3MF_v0.5.0_Linux_x64.tar.gz?raw=1) | 0.5.0 (beta), Linux x64 (experimental) | `d77725970c91a2e4d718c68f95f5522e60defc5c7c4febd6ada5eb125cbf9ee9` |

Unzip and run `ReColor3MF.exe` (Windows 10/11 64-bit, .NET Desktop Runtime 8). macOS: unzip and drag `ReColor3MF.app` into Applications (macOS 12+). Linux: unpack, `chmod +x ReColor3MF`, `./ReColor3MF`. See the main [README](../README.md).

## Changes

- **0.5.0** — **Detect printers (Bambu Studio)**: your printers are found in Bambu Studio (model, nozzle count, e.g. 9 on an H3C) and the spools loaded in their AMS are read over the local network (read only, LAN access code from Bambu Studio, external spools included). **Refresh spools** reads them again. A printer not found on the network can be reached by its IP address; otherwise the colours of the last AMS sync in Bambu Studio are offered. Disclaimer updated (network access): it must be accepted again. Previous version: [Releases](../../../releases).
- **0.4.0** — macOS (Apple Silicon and Intel) and Linux (x64) versions, experimental, with the same features and the same engine as Windows: .NET included, nothing else to install. Settings are kept in `~/Library/Application Support/ReColor3MF` (macOS) and `~/.config/ReColor3MF` (Linux). Windows version: same features as 0.3.3, rebuilt on the shared code.
- **0.3.3** — Disclaimer and terms of use shown at first start (must be accepted to use the app; can be read again from the status bar). Fixes from a full review of the sources: walls / infill / support filament settings (project, objects, height ranges) are remapped with the colours; a custom plate filament order is reset instead of pointing to wrong filaments; settings with a variable number of values per filament are copied filament by filament; model files whose name differs in letter case are rewritten; stricter 3MF reading (bad numbers are refused instead of read as 0); projects saved without colour mixing support are handled; panels locked while loading or exporting; warnings shown as warnings, not as failed checks.
- **0.3.2** — Nozzle count per printer from 1 to 16 (tool changers such as the H3C, up to 9 nozzles). The purge warning now compares the nozzle count with the number of spools used in the colour mixes.
- **0.3.1** — Interface fixes found by running the app: compact settings panel (no more scrollbar), export checks on one line each, symbols that display on every Windows font. Previous version: [Releases](../../../releases).
- **0.3.0** — App in English. Several printers, each with its own AMS spools and 1 or 2 nozzles, with a comparison of the result per printer; export file name includes the printer name.
- **0.1.0** — First beta: colour grouping, automatic Bambu colour mixes, live side-by-side 3D preview, export reloaded and checked before it is written.
