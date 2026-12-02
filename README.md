# ReColor

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/o0mdg0o)

**Your model's colours, your spools.** ReColor remaps a Bambu Studio project (.3mf), or a coloured 3D model (GLB / glTF, OBJ, PLY, 3MF from PrusaSlicer…), to the filaments actually loaded in your AMS: it groups near-identical colours, adds Bambu colour mixes (Color Mixing) automatically for the missing shades, and shows the original and the recoloured model side by side, live.

For **Windows**, and **macOS** and **Linux** (experimental).

> ⚠️ **Beta.** The engine is tested, but the app is new: check every exported project in Bambu Studio before printing. Feedback and bug reports are welcome in [Issues](../../issues).

> 🛑 **USE AT YOUR OWN RISK.** ReColor rewrites the colours, filaments and colour mixes of your Bambu Studio projects. The exported projects have **not** been tested or validated by Bambu Lab. Wrong colours, AMS mapping, flushing volumes or filament settings can cause failed prints, wasted filament or damage to your printer. **You alone are responsible** for checking every exported project in Bambu Studio before printing. The author accepts **no liability** for any damage or loss. See the full [Disclaimer](#disclaimer).

*© 2026 by mdg*

---

## Screenshots

The models shown are free models in the public domain (CC0) by [Kenney](https://kenney.nl): the robot of the 3D Platformer Starter Kit and the red truck of the Racing Starter Kit.

A Bambu Studio project recoloured to the spools of the selected printer, original on the left, result on the right:

![ReColor: original model on the left, recoloured to the AMS spools on the right](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-main.png)

Hover a row of the result to highlight, in both views, every area that goes to that spool or mix:

![Hovering a mix highlights its areas in both views](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-highlight.png)

Every export is reloaded and checked before the file is written:

![Export checks](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-export.png)

Any coloured model can be opened: here a textured GLB, converted into a painted Bambu Studio project and recoloured to the AMS spools:

![A textured GLB converted into a painted Bambu Studio project](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-convert.png)

At first start, the disclaimer must be read and accepted:

![Disclaimer shown at first start](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-disclaimer.png)

## Download

**Latest version: 0.13.0 (beta)** — [release notes](../../releases/tag/v0.13.0)

**[⬇ Download ReColor v0.13.0 (beta) for Windows](download/ReColor_v0.13.0.zip?raw=1)** — unzip it and run `ReColor.exe`.

[![VirusTotal: 0/66 detections](https://img.shields.io/badge/VirusTotal-0%2F66%20detections-brightgreen?logo=virustotal)](https://www.virustotal.com/gui/file/ba4fb242eee40d3099c779bee32fc232ecde466308811c1bbb0784fd45e909ae/detection) — antivirus scan of `ReColor_v0.13.0.zip` (2 December 2026, SHA-256 `ba4fb242…45e909ae`).

The release is also on the [Releases](../../releases) page, and the Windows, macOS and Linux files are in the [`download/`](download/) folder (only the latest version is kept).

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

### 🍎 macOS (experimental)

The macOS version has the same features as Windows. Download it from the [`download/`](download/) folder:

| File | For |
|---|---|
| [`ReColor_v0.13.0_macOS_AppleSilicon.zip`](download/ReColor_v0.13.0_macOS_AppleSilicon.zip?raw=1) | Mac with Apple chip (M1, M2, M3, M4…) |
| [`ReColor_v0.13.0_macOS_Intel.zip`](download/ReColor_v0.13.0_macOS_Intel.zip?raw=1) | Mac with Intel processor |

- **macOS 12 Monterey or newer.** Nothing else to install: .NET is included.
- Unzip, drag `ReColor.app` into **Applications**.
- The app is not signed by Apple yet, so run this once in Terminal:
  ```
  xattr -dr com.apple.quarantine /Applications/ReColor.app
  ```
  (or double-click the app, then System Settings → Privacy & Security → **Open Anyway**).
- ⚠️ **Experimental:** it has not been tested on many Macs yet. Please report any problem in [Issues](../../issues).

### 🐧 Linux (experimental)

The Linux version has the same features as macOS. Download it from the [`download/`](download/) folder:

| File | For |
|---|---|
| [`ReColor_v0.13.0_Linux_x64.tar.gz`](download/ReColor_v0.13.0_Linux_x64.tar.gz?raw=1) | Linux 64-bit (x86_64) desktop |

- Nothing else to install: .NET is included. Needs a desktop session (X11, or Wayland with XWayland).
- Unpack the archive, then:
  ```
  chmod +x ReColor
  ./ReColor
  ```
  `./install-menu.sh` adds it to your applications menu.
- ⚠️ **Experimental:** tested on a virtual desktop, not yet on many real Linux machines. Please report any problem in [Issues](../../issues).

![ReColor on Linux](https://cdn.jsdelivr.net/gh/o0mdg0o/ReColor@af13e1c7804d/images/screenshot-linux.png)

## How to use

At first start, read the disclaimer and accept it (it can be read again later from the status bar).

1. **Open model…**, or drop the file onto the window (you can also use "Open with").
   - A **Bambu Studio project** (.3mf, also Orca Slicer) is recoloured as is.
   - Any other **coloured model** is first converted into a Bambu Studio project: **GLB / glTF** (textures, vertex colours, materials), **OBJ** + MTL + texture, **PLY** with colours, **3MF** from PrusaSlicer (painted colours) or with 3MF colours. Its textures and colours are painted onto the model (detail about 0.4 mm), then matched with your spools like any project.
   - **Import settings…** (converted models): size (largest side), up axis, **simplification** (*Automatic*, the default: removes the triangles the shape does not need while keeping the surface within about 0.05 mm of the original, far below what a printer can show; very detailed models such as scans or AI-generated models get much lighter with no visible change. *Keep a percentage of triangles* forces a number of triangles and can change the shape. In both cases the colours are painted again from the original model), painting detail, number of model colours, **Smooth paint** (see below). The converted project uses the settings (printer, process, filaments) of the selected printer, taken from your latest Bambu Studio project for that printer; choosing another printer in the list converts the model again with its settings. If Bambu Studio has no recent project for that printer, a built-in template is used: open and save any project for it in Bambu Studio once.
   - **Smooth paint** (Import settings: Off, the default / Light 0.4 mm / Strong 0.8 mm), for textured models (AI-generated, scans). Their textures scatter tiny spots of colour everywhere. Every spot cut by a layer is a separate piece of outer wall, printed on its own with a travel to reach it, so the walls and travels can take many times longer than the same model in one colour (on an AI-generated test model: 1 day 13 h in Bambu Studio, mostly travel and outer wall). With Smooth paint, a colour holding less than about a third of the area around a point takes the main colour there; larger areas and their borders stay as painted. On that model, the wall pieces went from ×82 the model in one colour to ×19 (Light) and ×12 (Strong), with the details still recognisable but softer. Leave it off for models painted with clean areas of colour: there it changes little and can even cut walls into more pieces.
2. **My printers (from Bambu Studio)**: nothing to enter. At start, ReColor takes your printers from Bambu Studio (model, number of nozzles, e.g. 9 on an H3C) and reads the spools loaded in their AMS over the local network (read only: the app only asks the printer for its status). A printer that does not answer gets the colours of its last AMS sync in Bambu Studio, marked as possibly outdated. **Refresh from Bambu Studio** reads everything again and, for a printer not found on the network, asks its IP address (printer screen: Settings → Network / WLAN). Your printers must have been connected once in Bambu Studio (Device tab) and be on the same network as this computer. Windows may ask to allow ReColor on private networks: allow it, it is needed to find the printers.
   - Each spool shows its brand and type next to its colour (“Bambu PLA Basic”, “Polymaker PolyLite PLA”, “Generic PETG”…): the filament set for the slot, named from your Bambu Studio filament profiles (yours included), or from the last AMS sync in Bambu Studio.
   - When you open a Bambu Studio project, the printer it was made for is selected automatically (when it is one of yours).
3. **Settings** (instant recalculation):
   - *Colour matching rate*: 100% = exact colours only; lower, close model colours are grouped and a spool within the threshold is used as is (threshold ΔE = (100 − rate) / 2).
   - *Automatic colour mixing*, *max colour mixes*, *2 or 3 filaments per mix*, *ratio step*.
   - *Minimum gain*: a mix is only added if it brings the colour at least this ΔE closer than the best spool.
   - *Keep every spool*: each AMS slot becomes a filament of the project (1:1 mapping).
   - *Match by zone* (on by default): ReColor looks at where each colour is on the model. **Colour mixes are kept for near-vertical walls**: Bambu Studio mixes colours by alternating layers, which only blends on walls and is not recommended on top, bottom or sloped surfaces, where the separate filaments show. A colour that is mostly on flat faces gets the closest spool instead. **Neighbouring colours are kept apart**: two different colours that touch are not sent to the same spool when another close spool or mix can keep the border visible, so small details (eyes, stripes, lettering) do not disappear into the area around them. The result list says why a colour got a farther match (“flat faces: no mix”, “kept apart from F3”).
   - *Fewer colour changes* (Off / **Low**, the default / Medium / High): every layer printed with several colours needs colour changes, and they can take a large part of the print time. ReColor counts, layer by layer, the colours each choice needs, and estimates their time: about **60 s** per change when the filament has to be swapped and purged (one nozzle for several spools), about **3 s** when the printer has a nozzle for each spool (tool changers such as the H3C). With a level on, a model colour may get a slightly farther spool or mix when that removes many changes, for example a colour present on many layers merged into a close one; the result list then says “fewer colour changes”. Low accepts about 0.25 average ΔE per hour of changes saved, Medium 0.5, High 1 (High can print a model with far fewer colours). On test models with 8 spools and a single nozzle, Low divided the estimated changes by 3.5 on a detailed bird (33 h 48 → 9 h 46 of changes, for a colour seen on the print 1.1 ΔE farther on average) and by 4.4 on a textured helmet (2.2 ΔE farther), cut them by 13 % on a toy truck (0.1 ΔE farther), and left a simple robot unchanged.
4. **Result**: computed for the selected printer. With several printers, a *Comparison* line gives the average ΔE reached with each printer's spools (the closest is marked “best”); pick another printer in the list to see its result. The second line also gives the estimated number of colour changes and the time they take on this printer (only the changes, not the whole print time), and the **wall pieces per layer** with how many times more they are than with the model in one colour. Above ×10, a warning says the paint is fragmented and suggests Smooth paint. Each original colour is listed with the spool or mix chosen, its ΔE and its share of the surface. Hover a row to highlight those areas in both views.
5. **Export recoloured 3MF…**: the suggested file name contains the printer name (e.g. `robot_H3C.3mf`). The original is never modified.
   - *Paint 2 mm deep* (next to the button, **on by default**): the painted colours go only 2 mm into the model and the inside prints with the object's own filament (Bambu Studio's “Maximum width of a segmented region”, which its settings do not show). Left at Bambu Studio's default, every painted spot is carried through the whole model, and the borders between these colour cells inside the model are printed as walls with travels between them. On an AI-generated textured model, this alone took the slicer's estimate from 1 day 13 h 24 min to 14 h 41 min, with the same look (the outside is unchanged; 1.2 mm gave the same time). A value already set in the project is kept.
   - *Purge into infill* (next to the button, off by default): turns on Bambu Studio's “Flush into objects' infill” in the exported project, so that purging after a filament change goes into the infill when possible: a smaller prime tower and a faster print. It needs the prime tower, and the purged colours can show through translucent walls.
   - When a model would need far fewer colour changes printed on its side (at least a quarter fewer, and at least 30), a tip under the settings says so and which way to rotate it in Bambu Studio. Only you can judge whether its shape, supports and look allow it.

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

Numbers are always written the Bambu way (0.35, never 0,35), whatever the language of the computer. Converted models go through the same checks.

## Good to know

- **Colour mixes** need Bambu Studio 2.5.3 or newer. Each mix alternates its filaments layer by layer: with fewer nozzles than spools used in the mixes (always the case on a single-nozzle printer), that means many filament changes and a lot of purge. The app warns you, based on the printer's nozzle count.
- **Colour mixes** blend only on walls: on top and bottom surfaces the visible layer is a single filament, and on gentle slopes the layers show as stripes. With *Match by zone*, ReColor only counts a mix as matching on the near-vertical parts of each colour, so a colour mostly on flat faces gets a spool.
- The mix preview uses the same model as Bambu Studio (filament-mixer). It matches Bambu's colours exactly for most mixes; cyan + magenta mixes look duller in Bambu.
- **Converted models** (GLB, OBJ, PLY, other 3MF): check size and orientation in Bambu Studio. When the built-in template was used (warning shown), select your printer in Bambu Studio (the colours are kept). Compressed glTF (Draco, meshopt) is not supported: export it again without compression. A model larger than the build volume is reported.
- **Flushing volumes** are taken from the closest colour pairs of the original project, and the export reminds you to let Bambu Studio recalculate them for the new colours (its automatic calculation uses measured data for your nozzle and filaments, which ReColor does not try to imitate).
- Filament profiles (material, settings) are copied from the original project. Project thumbnails are not updated.
- The printer stored in the project is not changed: switch it in Bambu Studio if you target another machine.
- If the 3MF contains sliced G-code, it is removed: slice again.
- A custom filament order set on a plate uses the old filament numbers: it is reset (Bambu Studio's automatic order) and the export tells you so.

## ☕ Support the project

ReColor is free and will stay free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/o0mdg0o).

**A donation is a voluntary thank-you.** It is not a payment for a product or a service: it doesn't entitle you to support, assistance, new features or priority, and it doesn't change the [Disclaimer](#disclaimer). Donations are non-refundable.

## Disclaimer

**By downloading, installing or using ReColor, you accept the following terms. If you do not accept them, do not use the software.**

1. **Use at your own risk.** ReColor is provided free of charge, "AS IS", **without warranty of any kind**, express or implied, including but not limited to warranties of accuracy, reliability, merchantability, fitness for a particular purpose and non-infringement. It is a **beta** version and may contain errors.

2. **Untested projects.** The recoloured projects are computed automatically (colour matching, grouping of colours, colour mixes). They have **not** been tested or validated by the author, by Bambu Lab or by the filament manufacturers. Colours on screen are only an approximation of the printed filament, the colour of a mix is a prediction, the flushing volumes are estimated and the filament settings are copied from the original project. The checks made before each export confirm that the file is consistent; they cannot guarantee that the print will succeed or look as expected. **AI-created content** (part of the code and documentation) may contain undetected errors.

3. **Your responsibility.** You alone are responsible for:
   - opening every exported project in Bambu Studio and checking it before printing (colours, AMS mapping, filament types and settings, colour mixes, flushing volumes);
   - slicing it and checking the preview before printing;
   - following the recommendations of the filament and printer manufacturers;
   - supervising your prints and never leaving a 3D printer unattended without appropriate safety precautions.

4. **No liability.** To the maximum extent permitted by applicable law, **the author (mdg) and the publisher shall not be liable for any direct, indirect, incidental, special or consequential damage of any kind**, including but not limited to damage to printers, nozzles, hotends, build plates, equipment or property, fire, loss of material, prints, data, time or profit, arising from the use of, the inability to use, or the results of the software or of the projects it exports, even if advised of the possibility of such damage. This applies whatever the legal basis of the claim.

5. **Your printers and your network.** At start and when you click *Refresh from Bambu Studio*, ReColor reads the settings file of Bambu Studio (serial numbers and LAN access codes of your printers) and connects to your printers on your local network only to read the spools loaded in their AMS. It sends them no print or control command; the access codes are not stored by ReColor nor sent anywhere else.

6. **Your files.** ReColor never modifies the original project, the configuration of Bambu Studio or your printers: it writes a new file at the location you choose. Keep your original projects; the author is not responsible for any loss of files.

7. **Not affiliated.** ReColor is an independent project. It is not affiliated with, endorsed, approved or supported by Bambu Lab or by any filament manufacturer. All brand names and trademarks belong to their respective owners.

8. **Mandatory acceptance.** The application shows these terms at first start (and again when they change) and cannot be used until you accept them.

Nothing in these terms excludes or limits any liability that cannot be excluded or limited under the law applicable to you.

## License

The application (Windows, macOS and Linux versions) is freeware: free to use and share unmodified. Its source code is not public. See [LICENSE.md](LICENSE.md).

## Credits

The colour mixing preview uses [filament-mixer](https://github.com/justinh-rahb/filament-mixer) (MIT, © 2026 Justin Hayes), the model Bambu Studio vendors. The macOS and Linux versions use [Avalonia](https://avaloniaui.net/) (MIT) and include the official Microsoft [.NET](https://dotnet.microsoft.com/) runtime (MIT). Images (textures) are read with [StbImageSharp](https://github.com/StbSharp/StbImageSharp) (public domain / MIT); model simplification follows [Fast-Quadric-Mesh-Simplification](https://github.com/sp4cerat/Fast-Quadric-Mesh-Simplification) (MIT, Sven Forstmann).

---

Made by **mdg** · Bug or idea? Open an [issue](../../issues).
