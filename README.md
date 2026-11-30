# ReColor 3MF

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/o0mdg0o)

**Your model's colours, your spools.** ReColor 3MF remaps a Bambu Studio project (.3mf) to the filaments actually loaded in your AMS: it groups near-identical colours, adds Bambu colour mixes (Color Mixing) automatically for the missing shades, and shows the original and the recoloured model side by side, live.

For **Windows**, and **macOS** and **Linux** (experimental).

> ⚠️ **Beta.** The engine is tested, but the app is new: check every exported project in Bambu Studio before printing. Feedback and bug reports are welcome in [Issues](../../issues).

> 🛑 **USE AT YOUR OWN RISK.** ReColor 3MF rewrites the colours, filaments and colour mixes of your Bambu Studio projects. The exported projects have **not** been tested or validated by Bambu Lab. Wrong colours, AMS mapping, flushing volumes or filament settings can cause failed prints, wasted filament or damage to your printer. **You alone are responsible** for checking every exported project in Bambu Studio before printing. The author accepts **no liability** for any damage or loss. See the full [Disclaimer](#disclaimer).

*© 2026 by mdg*

---

## Screenshots

![ReColor 3MF: original model on the left, recoloured to the AMS spools on the right](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@34da70f2f0ef/images/screenshot-main.png)

Hover a row of the result to highlight, in both views, every area that goes to that spool or mix:

![Hovering a mix highlights its areas in both views](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@34da70f2f0ef/images/screenshot-highlight.png)

Every export is reloaded and checked before the file is written:

![Export checks](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@34da70f2f0ef/images/screenshot-export.png)

At first start, the disclaimer must be read and accepted:

![Disclaimer shown at first start](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@34da70f2f0ef/images/screenshot-disclaimer.png)

## Download

**Latest version: 0.5.0 (beta)** — [release notes](../../releases/tag/v0.5.0)

**[⬇ Download ReColor 3MF v0.5.0 (beta) for Windows](download/ReColor3MF_v0.5.0.zip?raw=1)** — unzip it and run `ReColor3MF.exe`.

All versions are in [Releases](../../releases). The current Windows, macOS and Linux versions are also in the [`download/`](download/) folder.

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

### 🍎 macOS (experimental)

The macOS version has the same features as Windows. Download it from the [`download/`](download/) folder:

| File | For |
|---|---|
| [`ReColor3MF_v0.5.0_macOS_AppleSilicon.zip`](download/ReColor3MF_v0.5.0_macOS_AppleSilicon.zip?raw=1) | Mac with Apple chip (M1, M2, M3, M4…) |
| [`ReColor3MF_v0.5.0_macOS_Intel.zip`](download/ReColor3MF_v0.5.0_macOS_Intel.zip?raw=1) | Mac with Intel processor |

- **macOS 12 Monterey or newer.** Nothing else to install: .NET is included.
- Unzip, drag `ReColor3MF.app` into **Applications**.
- The app is not signed by Apple yet, so run this once in Terminal:
  ```
  xattr -dr com.apple.quarantine /Applications/ReColor3MF.app
  ```
  (or double-click the app, then System Settings → Privacy & Security → **Open Anyway**).
- ⚠️ **Experimental:** it has not been tested on many Macs yet. Please report any problem in [Issues](../../issues).

### 🐧 Linux (experimental)

The Linux version has the same features as macOS. Download it from the [`download/`](download/) folder:

| File | For |
|---|---|
| [`ReColor3MF_v0.5.0_Linux_x64.tar.gz`](download/ReColor3MF_v0.5.0_Linux_x64.tar.gz?raw=1) | Linux 64-bit (x86_64) desktop |

- Nothing else to install: .NET is included. Needs a desktop session (X11, or Wayland with XWayland).
- Unpack the archive, then:
  ```
  chmod +x ReColor3MF
  ./ReColor3MF
  ```
  `./install-menu.sh` adds it to your applications menu.
- ⚠️ **Experimental:** tested on a virtual desktop, not yet on many real Linux machines. Please report any problem in [Issues](../../issues).

![ReColor 3MF on Linux](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@4dae8c464c3e/images/screenshot-linux.png)

## How to use


At first start, read the disclaimer and accept it (it can be read again later from the status bar).

1. **Open 3MF…**, or drop the file onto the window (you can also use "Open with" on a .3mf).
2. **My printers and their AMS spools**: create one printer per machine (**+**, **Rename…**, **×**), set its number of nozzles (1 to 16, e.g. up to 9 on an H3C tool changer), then its spools: one row per slot, in AMS order. Click the swatch to pick a colour or type the hex code. Presets are available, or import the printer's MQTT report. Each printer keeps its own spools.
   - **Detect printers (Bambu Studio)…** finds your printers in Bambu Studio (model, nozzle count) and reads the spools loaded in their AMS over the local network. **Refresh spools** reads them again for the selected printer. Your printers must have been connected once in Bambu Studio (Device tab) and be on the same network as this computer. It is read only: the app only asks the printer for its status. If a printer is not found, type its IP address (printer screen: Settings → Network / WLAN); otherwise the colours of the last AMS sync in Bambu Studio are offered, marked as possibly outdated. Windows may ask to allow ReColor 3MF on private networks: allow it, it is needed to find the printers.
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
- every object / part keeps the right filaments (default, walls, infill, supports), also in height-range modifiers;
- geometry identical to the original, triangle by triangle;
- every painted area is on its new colour, with the same subdivisions;
- every other file of the 3MF is copied unchanged.

Numbers are always written the Bambu way (0.35, never 0,35), whatever the language of the computer.

## Good to know

- **Colour mixes** need Bambu Studio 2.5.3 or newer. Each mix alternates its filaments layer by layer: with fewer nozzles than spools used in the mixes (always the case on a single-nozzle printer), that means many filament changes and a lot of purge. The app warns you, based on the printer's nozzle count.
- The mix preview uses the same model as Bambu Studio (filament-mixer). It matches Bambu's colours exactly for most mixes; cyan + magenta mixes look duller in Bambu.
- **Flushing volumes** are taken from the closest colour pairs of the original project: click "Auto" in Bambu Studio to recalculate them.
- Filament profiles (material, settings) are copied from the original project. Project thumbnails are not updated.
- The printer stored in the project is not changed: switch it in Bambu Studio if you target another machine.
- If the 3MF contains sliced G-code, it is removed: slice again.
- A custom filament order set on a plate uses the old filament numbers: it is reset (Bambu Studio's automatic order) and the export tells you so.

## ☕ Support the project

ReColor 3MF is free and will stay free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/o0mdg0o).

**A donation is a voluntary thank-you.** It is not a payment for a product or a service: it doesn't entitle you to support, assistance, new features or priority, and it doesn't change the [Disclaimer](#disclaimer). Donations are non-refundable.

## Disclaimer

**By downloading, installing or using ReColor 3MF, you accept the following terms. If you do not accept them, do not use the software.**

1. **Use at your own risk.** ReColor 3MF is provided free of charge, "AS IS", **without warranty of any kind**, express or implied, including but not limited to warranties of accuracy, reliability, merchantability, fitness for a particular purpose and non-infringement. It is a **beta** version and may contain errors.

2. **Untested projects.** The recoloured projects are computed automatically (colour matching, grouping of colours, colour mixes). They have **not** been tested or validated by the author, by Bambu Lab or by the filament manufacturers. Colours on screen are only an approximation of the printed filament, the colour of a mix is a prediction, the flushing volumes are estimated and the filament settings are copied from the original project. The checks made before each export confirm that the file is consistent; they cannot guarantee that the print will succeed or look as expected. **AI-created content** (part of the code and documentation) may contain undetected errors.

3. **Your responsibility.** You alone are responsible for:
   - opening every exported project in Bambu Studio and checking it before printing (colours, AMS mapping, filament types and settings, colour mixes, flushing volumes);
   - slicing it and checking the preview before printing;
   - following the recommendations of the filament and printer manufacturers;
   - supervising your prints and never leaving a 3D printer unattended without appropriate safety precautions.

4. **No liability.** To the maximum extent permitted by applicable law, **the author (mdg) and the publisher shall not be liable for any direct, indirect, incidental, special or consequential damage of any kind**, including but not limited to damage to printers, nozzles, hotends, build plates, equipment or property, fire, loss of material, prints, data, time or profit, arising from the use of, the inability to use, or the results of the software or of the projects it exports, even if advised of the possibility of such damage. This applies whatever the legal basis of the claim.

5. **Your printers and your network.** When you use *Detect printers* or *Refresh spools*, ReColor 3MF reads the settings file of Bambu Studio (serial numbers and LAN access codes of your printers) and connects to your printers on your local network only to read the spools loaded in their AMS. It sends them no print or control command; the access codes are not stored by ReColor 3MF nor sent anywhere else.

6. **Your files.** ReColor 3MF never modifies the original project, the configuration of Bambu Studio or your printers: it writes a new file at the location you choose. Keep your original projects; the author is not responsible for any loss of files.

7. **Not affiliated.** ReColor 3MF is an independent project. It is not affiliated with, endorsed, approved or supported by Bambu Lab or by any filament manufacturer. All brand names and trademarks belong to their respective owners.

8. **Mandatory acceptance.** The application shows these terms at first start (and again when they change) and cannot be used until you accept them.

Nothing in these terms excludes or limits any liability that cannot be excluded or limited under the law applicable to you.

## License

The application (Windows, macOS and Linux versions) is freeware: free to use and share unmodified. Its source code is not public. See [LICENSE.md](LICENSE.md).

## Credits

The colour mixing preview uses [filament-mixer](https://github.com/justinh-rahb/filament-mixer) (MIT, © 2026 Justin Hayes), the model Bambu Studio vendors. The macOS and Linux versions use [Avalonia](https://avaloniaui.net/) (MIT) and include the official Microsoft [.NET](https://dotnet.microsoft.com/) runtime (MIT).

---

Made by **mdg** · Bug or idea? Open an [issue](../../issues).
