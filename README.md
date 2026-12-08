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

![ReColor: original model on the left, recoloured to the AMS spools on the right](images/screenshot-main.png)

Hover a row of the result to highlight, in both views, every area that goes to that spool or mix:

![Hovering a mix highlights its areas in both views](images/screenshot-highlight.png)

Every export is reloaded and checked before the file is written:

![Export checks](images/screenshot-export.png)

**Best settings…** tries the settings on the open model and marks the most faithful, the balanced and the fastest proposal; *Check with Bambu Studio* adds Bambu Studio's own print time:

![Best settings: every combination tried, three proposals marked](images/screenshot-best.png)

Any coloured model can be opened: here a textured GLB, converted into a painted Bambu Studio project and recoloured to the AMS spools:

![A textured GLB converted into a painted Bambu Studio project](images/screenshot-convert.png)

At first start, the disclaimer must be read and accepted:

![Disclaimer shown at first start](images/screenshot-disclaimer.png)

## Download

**Latest version: 0.18.1 (beta)** — [release notes](../../releases/tag/v0.18.1) · [all changes](CHANGELOG.md)

**[⬇ Download ReColor v0.18.1 (beta) for Windows](download/ReColor_v0.18.1.zip?raw=1)** — unzip it and run `ReColor.exe`.

[![VirusTotal: 0/67 detections](https://img.shields.io/badge/VirusTotal-0%2F67%20detections-brightgreen?logo=virustotal)](https://www.virustotal.com/gui/file/32452e5fbdea73f835c14ff9e15d7590d4c0eaba9bb2936f57a835025c443c9c/detection) — antivirus scan of `ReColor_v0.18.1.zip` (3 December 2026, SHA-256 `32452e5f…5c443c9c`).

The release is also on the [Releases](../../releases) page, and the Windows, macOS and Linux files are in the [`download/`](download/) folder (only the latest version is kept).

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

### 🍎 macOS (experimental)

The macOS version has the same features as Windows. Download it from the [`download/`](download/) folder:

| File | For |
|---|---|
| [`ReColor_v0.18.1_macOS_AppleSilicon.zip`](download/ReColor_v0.18.1_macOS_AppleSilicon.zip?raw=1) | Mac with Apple chip (M1, M2, M3, M4…) |
| [`ReColor_v0.18.1_macOS_Intel.zip`](download/ReColor_v0.18.1_macOS_Intel.zip?raw=1) | Mac with Intel processor |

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
| [`ReColor_v0.18.1_Linux_x64.tar.gz`](download/ReColor_v0.18.1_Linux_x64.tar.gz?raw=1) | Linux 64-bit (x86_64) desktop |

- Nothing else to install: .NET is included. Needs a desktop session (X11, or Wayland with XWayland).
- Unpack the archive, then:
  ```
  chmod +x ReColor
  ./ReColor
  ```
  `./install-menu.sh` adds it to your applications menu.
- ⚠️ **Experimental:** tested on a virtual desktop, not yet on many real Linux machines. Please report any problem in [Issues](../../issues).

![ReColor on Linux](images/screenshot-linux.png)

## How to use

At first start, read the disclaimer and accept it (it can be read again later from the status bar).

1. **Open model…**, or drop the file onto the window (you can also use "Open with").
   - A **Bambu Studio project** (.3mf, also Orca Slicer) is recoloured as is.
   - Any other **coloured model** is first converted into a Bambu Studio project: **GLB / glTF** (textures, vertex colours, materials), **OBJ** + MTL + texture, **PLY** with colours, **3MF** from PrusaSlicer (painted colours) or with 3MF colours. Its textures and colours are painted onto the model (detail about 0.4 mm), then matched with your spools like any project.
   - **Import settings…** (converted models): size (largest side), up axis, **simplification** (*Automatic*, the default: removes the triangles the shape does not need while keeping the surface within about 0.05 mm of the original, far below what a printer can show; very detailed models such as scans or AI-generated models get much lighter with no visible change. *Keep a percentage of triangles* forces a number of triangles and can change the shape. In both cases the colours are painted again from the original model), painting detail, number of model colours, **Smooth paint** (see below). The converted project uses the settings (printer, process, filaments) of the selected printer, taken from your latest Bambu Studio project for that printer; choosing another printer in the list converts the model again with its settings. If Bambu Studio has no recent project for that printer, a built-in template is used: open and save any project for it in Bambu Studio once.
   - **Smooth paint** (Import settings: Off, the default / Light / Strong), for textured models (AI-generated, scans). Their textures scatter tiny spots of colour everywhere. Every spot cut by a layer is a separate piece of outer wall, printed on its own with a travel to reach it, and often one more filament change. ReColor redraws the painting as clean areas of colour, weighing the colour lost against the length of the borders between colours (a graph cut, like vector drawing from a photo); borders along sharp edges of the shape cost less, so parts keep their own colour. Light keeps small spots of strong contrast; Strong loses more detail (thin parts such as cables can take the colour around them). Measured with Bambu Studio 2.9.2 on an AI-generated textured model (100 mm, 0.2 mm layers): on a tool changer (H3C) 18 h 53 without smoothing, 11 h 58 with Light, 11 h 30 with Strong; on a single-nozzle printer (X1 Carbon) 3 days 1 h 53 without, 2 days 14 h with Light, 2 days 2 h with Strong (1 day 11 h with Strong and *Fewer colour changes* on Medium). Leave it off for models painted with clean areas of colour.
   - **Texture noise filter** (Import settings, off by default), for the same textured models: grain, rust and speckles melt into the colour around them before the colours are matched (each point's colours are averaged with those up to 1.6 mm around it, except across clear colour edges, which stay sharp). With Smooth paint Light on the same AI-generated model (H3C, Bambu Studio 2.9.2): about 30 % fewer pieces of wall per layer and 5 to 8 % less print time, with no measurable colour loss.
2. **My printers (from Bambu Studio)**: nothing to enter. At start, ReColor takes your printers from Bambu Studio (model, number of nozzles, e.g. 9 on an H3C) and reads the spools loaded in their AMS over the local network (read only: the app only asks the printer for its status). A printer that does not answer gets the colours of its last AMS sync in Bambu Studio, marked as possibly outdated. **Refresh from Bambu Studio** reads everything again and, for a printer not found on the network, asks its IP address (printer screen: Settings → Network / WLAN). Your printers must have been connected once in Bambu Studio (Device tab) and be on the same network as this computer. Windows may ask to allow ReColor on private networks: allow it, it is needed to find the printers.
   - Each spool shows its brand and type next to its colour (“Bambu PLA Basic”, “Polymaker PolyLite PLA”, “Generic PETG”…): the filament set for the slot, named from your Bambu Studio filament profiles (yours included), or from the last AMS sync in Bambu Studio.
   - When you open a Bambu Studio project, the printer it was made for is selected automatically (when it is one of yours).
3. **Settings** (instant recalculation):
   - *Colour matching rate*: 100% = exact colours only; lower, close model colours are grouped and a spool within the threshold is used as is (threshold ΔE = (100 − rate) / 2).
   - *Automatic colour mixing*, *max colour mixes*, *2 or 3 filaments per mix*, *ratio step*.
   - *Minimum gain*: a mix is only added if it brings the colour at least this ΔE closer than the best spool.
   - *Keep every spool*: each AMS slot becomes a filament of the project (1:1 mapping).
   - *Match by zone* (on by default): ReColor looks at where each colour is on the model. **Colour mixes are kept for near-vertical walls**: Bambu Studio mixes colours by alternating layers, which only blends on walls and is not recommended on top, bottom or sloped surfaces, where the separate filaments show. A colour that is mostly on flat faces gets the closest spool instead. **Neighbouring colours are kept apart**: two different colours that touch are not sent to the same spool when another close spool or mix can keep the border visible, so small details (eyes, stripes, lettering) do not disappear into the area around them. The result list says why a colour got a farther match (“flat faces: no mix”, “kept apart from F3”).
   - *Fewer colour changes* (Off / **Low**, the default / Medium / High): every layer printed with several colours needs filament changes, and they can take most of the print time on a printer with one nozzle. ReColor counts them the way Bambu Studio makes them (one change for each spool printed on a layer, the first included; a colour mix prints all its spools on each of its layers: checked against Bambu Studio's G-code within a few %), and estimates their time: as Bambu Studio 2.9 estimates them on a textured test model (flush, prime tower and moves): about **80 s** per change on a printer with one nozzle (X1 Carbon, P2S, A1), **95 s** on the H2D (each of its two nozzles still swaps filaments), **38 s** on the H2C (Vortek hotend swaps), **6.5 s** on the H3C. With a level on, a model colour may get a slightly farther spool or mix when that saves change time; the result list then says “fewer colour changes”. Low gives up at most 0.25 average ΔE per hour of changes saved (2.5 at most), Medium 0.5 (5 at most), High 1 (10 at most: High can print a model with far fewer colours). Changes saving less than 10 minutes are not worth a farther colour. A mix of three spools prints all three on every layer it is on: with a level on, ReColor also tries the closest mix of two of its spools. On the AI-generated model (H3C, Bambu Studio 2.9.2): 11 h 58 → 9 h 18 on Low (average ΔE 9.4 → 9.9), 8 h 25 on Medium.
4. **Result**: computed for the selected printer. With several printers, a *Comparison* line gives the average ΔE reached with each printer's spools (the closest is marked “best”); pick another printer in the list to see its result. The second line also gives the estimated number of colour changes and the time they take on this printer (only the changes, not the whole print time), and the **wall pieces per layer** with how many times more they are than with the model in one colour. Above ×10, a warning says the paint is fragmented and suggests Smooth paint. The number of filament changes and their time are counted the way Bambu Studio makes them. Each original colour is listed with the spool or mix chosen, its ΔE and its share of the surface. Hover a row to highlight those areas in both views.
5. **Export recoloured 3MF…**: the suggested file name contains the printer name (e.g. `robot_H3C.3mf`). The original is never modified.
   - *Paint 2 mm deep* (next to the button, **on by default**): the painted colours go only 2 mm into the model and the inside prints with the object's own filament (Bambu Studio's “Maximum width of a segmented region”, which its settings do not show). Left at Bambu Studio's default, every painted spot is carried through the whole model. The outside is unchanged. The time saved depends on the model and the Bambu Studio version: 7 % on our textured test model with Bambu Studio 2.9.2. A value already set in the project is kept.
   - *Purge into infill* (next to the button, off by default): turns on Bambu Studio's “Flush into objects' infill” in the exported project, so that purging after a filament change goes into the infill when possible: a smaller prime tower and a faster print. It needs the prime tower, and the purged colours can show through translucent walls.
   - **Best settings…** (top of the window) tries, on the open model and the selected printer, every combination of the settings that change the colours and the print time: Smooth paint and Texture noise filter for a converted model (the slow steps of the conversion are done once), colour mixing, Fewer colour changes. For each it measures how faithful the printed colours are (average ΔE between the model's own colours and the printed colours over the whole surface) and estimates what the colours cost in time (filament changes, and pieces of wall printed one by one). Three proposals are marked: **Most faithful**, **Balanced** (at most 1.5 ΔE farther, quickest), **Fastest** (at most 3 ΔE farther, quickest); *Apply selected* sets them. **Check with Bambu Studio** has your Bambu Studio slice the three proposals from the command line (it is found in its usual folder, or asked once) and shows the print time Bambu Studio itself estimates. On an AI-generated textured model (H3C): most faithful ΔE 8.8, 17 h 42; balanced ΔE 10.2, about 8 h 50; fastest ΔE 11.8, 7 h 05. Bambu Studio's command line refuses a project whose print preset does not belong to its printer (the window shows its message).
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
