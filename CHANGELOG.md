# Changelog

All notable changes to ReColor. Downloads: [download/](download/README.md) or the [latest release](https://github.com/o0mdg0o/ReColor/releases/latest).

## 0.18.1

*Best settings…* moves to the top of the window, next to *Import settings…*: in the result panel it pushed *Paint 2 mm deep* to a second line (Windows) or out of the window (macOS, Linux) on narrower windows. Screenshots of 0.18.1, with the new Best settings window.

## 0.18.0

New **Best settings…** button: tries every combination of Smooth paint, Texture noise filter (converted models), colour mixing and Fewer colour changes on the open model for the selected printer, measures the colour fidelity of each (average ΔE between the model's colours and the printed colours over the whole surface) and the time the colours cost, and marks three proposals (most faithful, balanced, fastest) to apply in one click. **Check with Bambu Studio** has your Bambu Studio slice the three proposals from the command line and shows its own print time. Converting the same model again with other paint settings no longer redoes the simplification.

## 0.17.0

Shorter prints for textured models. *Fewer colour changes* now also tries, for a mix of three spools (all three printed on every layer it is on), the closest mix of two of them: on an AI-generated textured model (H3C, Bambu Studio 2.9.2) 11 h 58 → 9 h 18 on Low (average ΔE 9.4 → 9.9) and 8 h 25 on Medium. New **Texture noise filter** (Import settings): grain and speckles melt into the colour around them before matching, clear edges stay; about 30 % fewer pieces of wall per layer, 9 h 18 → 8 h 48 on Low and 8 h 25 → 7 h 42 on Medium on the same model. Also tested and left out because they did not shorten the print reliably: cleaning small spots, ignoring baked shading, a colour budget per layer.

## 0.16.0

Converted models are written without non-manifold edges: the simplification no longer merges two parts of the surface into one edge (Bambu Studio reported 146 non-manifold edges on the Sigil test model, now *manifold = yes*), and a note says when the source model itself has holes or non-manifold edges. Sliders no longer freeze the window: while one is dragged only its value changes, and the colours are matched once it is released, away from the window, every printer side by side; a newer change cancels the matching still running, and Export waits for the latest result.

## 0.15.0

Change times measured with Bambu Studio 2.9.2 on the H2D (95 s per change: each of its two nozzles still swaps filaments) and the H2C (38 s: Vortek hotend swaps), next to the X1 Carbon, P2S, A1 (about 80 s) and H3C (6.5 s); on the same textured model the counted changes matched Bambu Studio within 3 % on every printer. Sigil test model, H2D: 3 d 9 h without smoothing, 2 d 3 h with Strong, 1 d 7 h 44 with Strong and *Fewer colour changes* on Medium; H2C: 1 d 18 h 21 → 1 d 1 h 36 with Strong. Export: settings with one value per nozzle type (1 or 2 per filament depending on the printer and Bambu Studio version) are now remapped by filament, settings left at another size are resized, and flushing volumes get one table per extruder.

## 0.14.0

**Smooth paint redone** (Import settings: Off / Light / Strong): the painting of a textured model is redrawn as clean areas of colour (a graph cut weighing the colour lost against the length of the borders), instead of a local vote. Measured with Bambu Studio 2.9.2 on an AI-generated model: tool changer (H3C) 18 h 53 → 11 h 58 (Light) → 11 h 30 (Strong); single nozzle (X1 Carbon) 3 d 1 h 53 → 2 d 14 h (Light) → 2 d 2 h (Strong) → 1 d 11 h (Strong, *Fewer colour changes* Medium). At the same colour accuracy as the 0.12 smoothing, about 45 % fewer wall pieces. **Filament changes counted like Bambu Studio** (one per spool on each layer, mixes with all their spools: within a few % of Bambu Studio's G-code; ReColor counted about half before) and timed per printer type: about 80 s on one nozzle, 6.5 s on a tool changer, in between on two nozzles. **Fewer colour changes** now gives up at most a set colour loss per hour saved (Low 0.25 ΔE per hour, 2.5 at most; Medium 0.5, 5 at most; High 1, 10 at most), so the same level suits every Bambu printer. Correction: *Paint 2 mm deep* saved 7 % on the test model with Bambu Studio 2.9.2 (not the 61 % reported in 0.13, measured on another run).

## 0.13.0

**Paint 2 mm deep** (next to Export, on by default): the painted colours go only 2 mm into the model, the inside prints with the object's own filament. Bambu Studio's default carries every painted spot through the whole model, each colour cell with its own walls; on an AI-generated textured model the slicer's estimate went from 1 day 13 h 24 min to 14 h 41 min with this setting alone, the outside unchanged. It sets Bambu Studio's “Maximum width of a segmented region”, which its settings do not show; a value already set in the project is kept.

## 0.12.0

**Smooth paint** (Import settings: Off, the default / Light 0.4 mm / Strong 0.8 mm), for textured models (AI-generated, scans): the tiny spots of colour take the main colour around them. Each spot cut by a layer is a separate piece of outer wall printed with its own travel, which is what made such models take many times longer to print than in one colour (an AI-generated test model sliced to 1 day 13 h, mostly travel and outer wall). On that model, the wall pieces went from ×82 the model in one colour to ×19 (Light) and ×12 (Strong). The result now gives the **wall pieces per layer**, and a warning says when the paint is fragmented (above ×10). Leave Smooth paint off for models painted with clean areas of colour.

## 0.11.0

**Orientation tip**: ReColor counts the colour changes with the model standing as placed and lying on each side, and suggests turning it when that saves at least a quarter of the changes (and at least 30), with the axis to rotate around in Bambu Studio. **Purge into infill** (next to Export, off by default): turns on Bambu Studio's “Flush into objects' infill” in the exported project (smaller prime tower, faster print; needs the prime tower). The export reminds you to let Bambu Studio recalculate the flushing volumes when colours changed. **New app icon** (also in the Windows exe and window). Spools show their **brand** (“Bambu PLA Basic”, “Polymaker PolyLite PLA”…), named from your Bambu Studio filament profiles. The result says the time is only the time of the colour changes (“≈ 557 colour changes take 9 h 17 min”). Windows: settings scroll instead of being cut, long spool names end with “…”, the result header and check boxes wrap in a small window.

## 0.10.0

**Fewer colour changes** (new setting: Off / Low, the default / Medium / High). ReColor counts, layer by layer, the colours the print needs and shows the estimated colour changes and their time in the result (about 60 s per change when the filament is swapped and purged, about 3 s when the printer has a nozzle for each spool). With a level on, a model colour may get a slightly farther spool or mix when that removes many changes; the result list says “fewer colour changes”. On test models with 8 spools and a single nozzle, Low divided the estimated changes by 3.5 and 4.4 on the two most detailed models (33 h 48 → 9 h 46 of changes on one of them) for a colour seen 1.1 and 2.2 ΔE farther on average. **Spool types** are shown next to the colours (“PLA Basic”, “PETG”…), from the printer or from the last AMS sync in Bambu Studio.

## 0.9.0

**Match by zone** (new setting, on by default): ReColor now looks at where each colour is on the model. Colour mixes are kept for near-vertical walls, where Bambu's layer alternation actually blends (Bambu Studio advises against mixes on top, bottom and sloped surfaces); a colour mostly on flat faces gets the closest spool. Two different neighbouring colours are no longer sent to the same spool when another close spool or mix keeps the border visible, so small details stay visible. The result list says why a colour got a farther match. On test models (4 models × 3 spool sets), the colour actually seen on the print came 10 % closer on average, and the borders lost between distinct colours went from 6.3 % to 2.0 %.

## 0.8.3

glTF texture transforms (KHR_texture_transform: offset, rotation, scale) are applied instead of ignored, so such textures give the right colours. Small models show their exact triangle count (“526 triangles” instead of “0.00 M triangles”). New screenshots with free CC0 models by Kenney.

## 0.8.2

Code review fixes: an unpainted area of a painted 3MF keeps its own colours (vertex colours) instead of turning white; PLY files separated by tabs are read; clearer errors for damaged OBJ files and printer messages; the export check no longer stops on a project whose filament count differs; the preview highlight is cleared when another file is opened; texts updated (no more mention of removed buttons, empty preview and disclaimer now describe models and the automatic simplification). Disclaimer updated: it must be accepted again.

## 0.8.1

The printer information line now wraps to the width of the panel instead of being cut off (Windows). New screenshots.

## 0.8.0

**Automatic simplification** (new default in Import settings): removes the triangles the shape does not need while keeping the surface within about 0.05 mm of the original, far below what a printer can show; colours are painted again from the original model, so nothing visible is lost. Very detailed models (scans, AI-generated models) get much lighter: a 373,728-triangle test model went down to 27,083 triangles with the same colour accuracy. *Keep a percentage of triangles* is still available and now keeps open borders in place (much smaller shape changes). Colours of thin parts are taken from the right side. Simplification of large models is much faster.

## 0.7.0

**Printers taken from Bambu Studio automatically**: no more manual printers, spools or nozzle count. At start, ReColor reads your printers from Bambu Studio and the spools loaded in their AMS over the local network (last AMS sync used when a printer does not answer); **Refresh from Bambu Studio** reads them again. Opening a Bambu Studio project selects the printer it was made for. Converted models (GLB, OBJ, PLY, other 3MF) use the settings of your latest Bambu Studio project for the selected printer (built-in template otherwise), and are converted again when you choose another printer. Removed: manual spool editing, printer presets, **+** / **Rename…** / **×**, nozzle count, template chooser in Import settings. Disclaimer updated: it must be accepted again.

## 0.6.0

**ReColor 3MF is now ReColor.** Opens coloured models, not only Bambu projects: **GLB / glTF** (textures, vertex colours), **OBJ** + MTL + texture, **PLY** with colours, **3MF from PrusaSlicer** (painted) or with 3MF colours. The colours are painted onto the model (adaptive subdivision, about 0.4 mm detail) and the model becomes a Bambu Studio project, checked like any export. **Import settings**: size, up axis, **simplification** (colours painted again on the simplified model), painting detail, number of colours, and a Bambu Studio project of your own for the printer settings. Painted areas are drawn sharply in the preview. Settings of ReColor 3MF are taken over; the disclaimer must be accepted again. 

## 0.5.0

**Detect printers (Bambu Studio)**: your printers are found in Bambu Studio (model, nozzle count, e.g. 9 on an H3C) and the spools loaded in their AMS are read over the local network (read only, LAN access code from Bambu Studio, external spools included). **Refresh spools** reads them again. A printer not found on the network can be reached by its IP address; otherwise the colours of the last AMS sync in Bambu Studio are offered. Disclaimer updated (network access): it must be accepted again.

## 0.4.0

macOS (Apple Silicon and Intel) and Linux (x64) versions, experimental, with the same features and the same engine as Windows: .NET included, nothing else to install. Settings are kept in `~/Library/Application Support/ReColor3MF` (macOS) and `~/.config/ReColor3MF` (Linux). Windows version: same features as 0.3.3, rebuilt on the shared code.

## 0.3.3

Disclaimer and terms of use shown at first start (must be accepted to use the app; can be read again from the status bar). Fixes from a full review of the sources: walls / infill / support filament settings (project, objects, height ranges) are remapped with the colours; a custom plate filament order is reset instead of pointing to wrong filaments; settings with a variable number of values per filament are copied filament by filament; model files whose name differs in letter case are rewritten; stricter 3MF reading (bad numbers are refused instead of read as 0); projects saved without colour mixing support are handled; panels locked while loading or exporting; warnings shown as warnings, not as failed checks.

## 0.3.2

Nozzle count per printer from 1 to 16 (tool changers such as the H3C, up to 9 nozzles). The purge warning now compares the nozzle count with the number of spools used in the colour mixes.

## 0.3.1

Interface fixes found by running the app: compact settings panel (no more scrollbar), export checks on one line each, symbols that display on every Windows font.

## 0.3.0

App in English. Several printers, each with its own AMS spools and 1 or 2 nozzles, with a comparison of the result per printer; export file name includes the printer name.

## 0.1.0

First beta: colour grouping, automatic Bambu colour mixes, live side-by-side 3D preview, export reloaded and checked before it is written.
