# Downloads

| File | Version | SHA-256 |
|---|---|---|
| [ReColor3MF_v0.4.0.zip](ReColor3MF_v0.4.0.zip?raw=1) | 0.4.0 (beta), Windows | `e4f33db5822994d4fea72a0d89ec5b3faa15be320920d1a8406444d5ba385017` |

Unzip and run `ReColor3MF.exe` (Windows 10/11 64-bit, .NET Desktop Runtime 8). The macOS and Linux versions (experimental) are in [Releases](../../../releases). See the main [README](../README.md).

## Changes

- **0.4.0** — macOS (Apple Silicon and Intel) and Linux (x64) versions, experimental, with the same features and the same engine as Windows: .NET included, nothing else to install. Settings are kept in `~/Library/Application Support/ReColor3MF` (macOS) and `~/.config/ReColor3MF` (Linux). Windows version: same features as 0.3.3, rebuilt on the shared code. Previous version: [Releases](../../../releases).
- **0.3.3** — Disclaimer and terms of use shown at first start (must be accepted to use the app; can be read again from the status bar). Fixes from a full review of the sources: walls / infill / support filament settings (project, objects, height ranges) are remapped with the colours; a custom plate filament order is reset instead of pointing to wrong filaments; settings with a variable number of values per filament are copied filament by filament; model files whose name differs in letter case are rewritten; stricter 3MF reading (bad numbers are refused instead of read as 0); projects saved without colour mixing support are handled; panels locked while loading or exporting; warnings shown as warnings, not as failed checks.
- **0.3.2** — Nozzle count per printer from 1 to 16 (tool changers such as the H3C, up to 9 nozzles). The purge warning now compares the nozzle count with the number of spools used in the colour mixes.
- **0.3.1** — Interface fixes found by running the app: compact settings panel (no more scrollbar), export checks on one line each, symbols that display on every Windows font. Previous version: [Releases](../../../releases).
- **0.3.0** — App in English. Several printers, each with its own AMS spools and 1 or 2 nozzles, with a comparison of the result per printer; export file name includes the printer name.
- **0.1.0** — First beta: colour grouping, automatic Bambu colour mixes, live side-by-side 3D preview, export reloaded and checked before it is written.
