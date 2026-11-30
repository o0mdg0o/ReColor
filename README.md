# ReColor 3MF

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/o0mdg0o)

**Your model's colours, your spools.** ReColor 3MF remaps a Bambu Studio project (.3mf) to the filaments actually loaded in your AMS: it groups near-identical colours, adds Bambu colour mixes (Color Mixing) automatically for the missing shades, and shows the original and the recoloured model side by side, live.

> ⚠️ **Beta.** The engine is tested, but the app is new: check every exported project in Bambu Studio before printing. Feedback and bug reports are welcome in [Issues](../../issues).

> 🛑 **USE AT YOUR OWN RISK.** ReColor 3MF rewrites the colours, filaments and colour mixes of your Bambu Studio projects. The exported projects have **not** been tested or validated by Bambu Lab. Wrong colours, AMS mapping, flushing volumes or filament settings can cause failed prints, wasted filament or damage to your printer. **You alone are responsible** for checking every exported project in Bambu Studio before printing. The author accepts **no liability** for any damage or loss. See the full [Disclaimer](#disclaimer).

*© 2026 by mdg*

---

## Screenshots

![ReColor 3MF: original model on the left, recoloured to the AMS spools on the right](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@3174d9275c12/images/screenshot-main.png)

Hover a row of the result to highlight, in both views, every area that goes to that spool or mix:

![Hovering a mix highlights its areas in both views](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@3174d9275c12/images/screenshot-highlight.png)

Every export is reloaded and checked before the file is written:

![Export checks](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@3174d9275c12/images/screenshot-export.png)

## Download

**Latest version: 0.3.2 (beta)**

**[⬇ Download ReColor 3MF v0.3.2 (beta) for Windows](download/ReColor3MF_v0.3.2.zip?raw=1)** — unzip it and run `ReColor3MF.exe`.

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

## How to use


1. **Open 3MF…**, or drop the file onto the window (you can also use "Open with" on a .3mf).
2. **My printers and their AMS spools**: create one printer per machine (**+**, **Rename…**, **×**), set its number of nozzles (1 to 16, e.g. up to 9 on an H3C tool changer), then its spools: one row per slot, in AMS order. Click the swatch to pick a colour or type the hex code. Presets are available, or import the printer's MQTT report. Each printer keeps its own spools.
3. **Settings** (instant recalculation):
   - *Colour matching rate*: 100% = exact colours only; lower, close model colours are grouped and a spool within the threshold is used as is (threshold ΔE = (100 − rate) / 2).
   - *Automatic colour mixing*, *max colour mixes*, *2 or 3 filaments per mix*, *ratio step*.
   - *Minimum gain*: a mix is only added if it brings the colour at least this ΔE closer than the best spool.
   - *Keep every spool*: each AMS slot becomes a filament of the project (1:1 mapping).
4. **Result**: computed for the selected printer. With several printers, a *Comparison* line gives the average ΔE reached with each printer's spools (the closest is marked “best”); pick another printer in the list to see its result. Each original colour is listed with the spool or mix chosen, its ΔE and its share of the surface. Hover a row to highlight those areas in both views.
5. **Export recoloured 3MF…**: the suggested file name contains the printer name (e.g. `hummingbird_H2S.3mf`). The original is never modified.

Mouse in the preview: left drag = orbit, right drag = pan, wheel = zoom, double-click = reset view.

## What guarantees a correct file

The export is written to a temporary file, **fully reloaded**, then checked. The final file is only created when every check passes:

- the file reloads as a Bambu Studio project;
- every per-filament setting has the right size;
- every spool and mix is correctly defined (physical components, ratios summing to 1);
- every object / part keeps the right default filament;
- geometry identical to the original, triangle by triangle;
- every painted area is on its new colour, with the same subdivisions;
- every other file of the 3MF is copied unchanged.

Numbers are always written the Bambu way (0.35, never 0,35), whatever the Windows language.

## Good to know

- **Colour mixes** need Bambu Studio 2.5.3 or newer. Each mix alternates its filaments layer by layer: with fewer nozzles than spools used in the mixes (always the case on a single-nozzle printer), that means many filament changes and a lot of purge. The app warns you, based on the printer's nozzle count.
- The mix preview uses the same model as Bambu Studio (filament-mixer). It matches Bambu's colours exactly for most mixes; cyan + magenta mixes look duller in Bambu.
- **Flushing volumes** are taken from the closest colour pairs of the original project: click "Auto" in Bambu Studio to recalculate them.
- Filament profiles (material, settings) are copied from the original project. Project thumbnails are not updated.
- The printer stored in the project is not changed: switch it in Bambu Studio if you target another machine.
- If the 3MF contains sliced G-code, it is removed: slice again.

## ☕ Support the project

ReColor 3MF is free and will stay free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/o0mdg0o).

**A donation is a voluntary thank-you.** It is not a payment for a product or a service: it doesn't entitle you to support, assistance, new features or priority, and it doesn't change the [Disclaimer](#disclaimer). Donations are non-refundable.

## Disclaimer

1. **Use at your own risk.** ReColor 3MF is provided free of charge, "AS IS", **without warranty of any kind**, express or implied. It is a **beta** version and may contain errors.
2. **Check before printing.** The exported project is checked automatically, but you alone are responsible for checking it in Bambu Studio before printing (colours, AMS mapping, flushing volumes, filament profiles), and for supervising your prints.
3. **No liability.** To the maximum extent permitted by applicable law, the author (mdg) shall not be liable for any damage of any kind, including damage to printers or equipment, loss of material, prints, data or time, arising from the use of the software.
4. **Made with AI assistance.** Parts of the app (code and documentation) were created with the help of an AI (Claude, by Anthropic), under the author's direction. AI-created content may contain errors that were not detected.
5. **Not affiliated.** ReColor 3MF is an independent project, not affiliated with, endorsed or supported by Bambu Lab. All brand names belong to their owners.

## License

The application (`ReColor3MF.exe`) is freeware: free to use and share unmodified. Its source code is not public. See [LICENSE.md](LICENSE.md).

## Credits

The colour mixing preview uses [filament-mixer](https://github.com/justinh-rahb/filament-mixer) (MIT, © 2026 Justin Hayes), the model Bambu Studio vendors.

---

Made by **mdg** · Bug or idea? Open an [issue](../../issues).
