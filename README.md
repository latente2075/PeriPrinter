# Peripage A6+ Print

A small Windows-friendly tool to print photos and line drawings on a **Peripage A6+** thermal printer, with proper
dithering, tone controls and a minimal GUI. It talks to the printer over the Bluetooth virtual COM port and sends
ready-made 1-bit raster rows, the same way the official Windows driver does.

It comes as two files:

| File | What it is |
| --- | --- |
| `peripage_gui.py` | Tkinter GUI: pick photos, preview the result, print. English and Italian interface. |
| `peripage_dither.py` | The engine and a command-line tool (image processing, dithering, byte stream, serial sending). |

> **Unofficial project.** Not affiliated with Peripage. The protocol details come from a capture of the official
> driver's output and from the [`peripage-python`](https://github.com/bitrate16/peripage-python) documentation.
> Use at your own risk.

## Features

- **Dithering methods:** Floyd–Steinberg, Jarvis, Stucki, Sierra, Sierra-Lite, Burkes, Atkinson, Bayer, blue noise,
  plus a **line art** mode (plain threshold, no dithering). Error diffusion uses serpentine scanning.
- **Tone controls:** gamma, sharpness (unsharp mask), local contrast, auto-contrast, line-art threshold.
- **Right size:** images are scaled to the printable width (**576 dots = 48 mm at 304 dpi**), with 90° rotation.
- **Print density** (`concentration` 0 / 1 / 2) and an experimental adaptive mode that varies it per band of rows.
- **GUI extras:** photo list with multi-selection, drag and drop (files and folders), live preview, original vs.
  result side by side, tooltips, progress bar and cancel, printer status, test ruler, English/Italian, saved settings.
- **Command line:** everything above, plus preview and contact-sheet output, and dumping the byte stream to a file.

## Requirements

- Python 3.9 or newer (developed and tested with Python 3.12). Tkinter is included in the python.org Windows installer.
- A Peripage A6+ paired over Bluetooth, which creates a virtual COM port on Windows.
- Python packages:

```
pip install pillow numpy pyserial
pip install tkinterdnd2      # optional: drag and drop of files onto the window
```

Other Peripage models, USB and non-Windows systems have not been tested.

## Quick start

### GUI

```
python peripage_gui.py
```

1. Add photos with **Add…** or drag files/folders onto the window.
2. On the **Printer** tab choose the **COM port** (see [Finding the right COM port](#finding-the-right-com-port)).
3. On the **Image** tab choose the dithering method and adjust gamma, sharpness, local contrast, auto-contrast.
   The preview updates as you move the sliders. Double-click a slider to reset it.
4. Press **Print**. With photos selected in the list it prints those; with none selected it prints them all.

Notes:

- *Show original side by side* puts the source image next to the dithered result. If the window is too narrow both
  halves are reduced to the same scale; turn it off to see the dots at 1:1.
- **Line art** disables dithering and gamma and uses a threshold instead: good for ink drawings.
- The **↺ 90° / ↻ 90°** buttons rotate the selected photos. A landscape photo printed in portrait comes out larger
  because its short side fills the whole paper width.
- Settings are stored in `%APPDATA%\PeripagePrint\settings.json`.

### Command line

```
# preview only, nothing is printed
python peripage_dither.py photo.png --dither stucki --gamma 1.2 --preview preview.png

# compare all dithering methods on a crop of the photo
python peripage_dither.py photo.png --compare compare.png --gamma 1.2 --sharpen 80

# print on the Bluetooth COM port with a fixed density
python peripage_dither.py photo.png --dither stucki -c 1 --gamma 1.2 --com COM9

# line drawing, no dithering, rotated by 90 degrees
python peripage_dither.py drawing.png --dither threshold --threshold 160 --rotate 90 --com COM9

# test sheet with ruler and squares (to check printable area and 304 dpi)
python peripage_dither.py --ruler --com COM9

# read name, firmware, resolution and battery from the printer
python peripage_dither.py --status --com COM9

# write the byte stream to a file instead of sending it
python peripage_dither.py photo.png --dump job.bin
```

Main options (run `python peripage_dither.py --help` for all of them; messages of the command-line tool are in Italian):

| Option | Meaning |
| --- | --- |
| `--dither METHOD` | `floyd`, `jarvis`, `stucki`, `sierra`, `sierra-lite`, `burkes`, `atkinson` (default), `bayer`, `bluenoise`, `threshold` (line art) |
| `--threshold N` | Line-art threshold, 0–255. Raise it to keep thin or light strokes. |
| `--gamma G` | Above 1 lightens the midtones (1.2–1.5 usually suits thermal paper). |
| `--autocontrast P` / `--sharpen P` / `--clarity C` | Auto-contrast cut (%), unsharp mask (%), local contrast (e.g. 0.3–0.8). |
| `--rotate {0,90,180,270}` | Clockwise rotation before scaling. |
| `--width N` | Image width in dots (default 576; maximum 640). |
| `-c {0,1,2}` | Print density. Without it no command is sent and the printer keeps its current value. |
| `--row-density` | Experimental adaptive density (`--levels`, `--band`, `--smooth`, `--row-dither`). |
| `--com PORT` | Serial port to send to. Without `--com` or `--dump` nothing is sent. |
| `--delay S` | Pause between 80-byte chunks while sending (default 0.01 s). |

## Finding the right COM port

The port list is read from Windows when the window opens, whenever you open the drop-down, and when you press ↻.
Nothing is hard-coded.

With Bluetooth, Windows usually creates **two** COM ports for one paired printer (outgoing and incoming). Use the one
that answers to **Printer status** (GUI, *Printer* tab) or `--status --com COMx`: only the port connected to the
printer replies. If neither does, check that the printer is on and that no other program is holding the port.

## How it works

Notes on the byte stream, as observed on an A6+ (these are findings, not official documentation):

- Rows are sent as 1-bit raster images with `GS v 0` (`1d 76 30 00 xL xH yL yH`), in blocks of 24 rows of
  **80 bytes (640 dots)** separated by a `00` byte. A set bit burns a dot.
- Only the first **576 dots** of each row are printed (48 mm at 304 dpi), so images are rendered at 576 dots and padded
  with white. A 640-dot image loses its right edge.
- A job is: `10 ff fe 01` (reset), `1b 40` (init), `00`, `1b 4a 78` (feed 120 dot lines, about 10 mm), optionally
  `10 ff 10 00 nn` (density 0–2), the raster blocks, and `10 ff fe 45` (end of job, sent as a separate write).
- Every raster command advances the paper, even with a height of one row. Overprinting the same row several times
  (a multi-pass "grayscale" scheme) is therefore not possible with these commands; grays come from dithering.
- Density levels differ clearly on solid areas; on dithered dots density 1 and 2 looked very similar and 0 slightly
  lighter.
- Read-only queries documented by `peripage-python`: `10 ff 30 11` (name), `10 ff 20 f1` (firmware, which may include
  the resolution) and `10 ff 50 f1` (battery).
- Data is sent in 80-byte chunks with a short pause. Cancelling stops at the end of the raster command in progress and
  still sends the end-of-job command, so the printer is never left waiting for missing data.

## Paper margins

Each print starts with a feed of 120 dot lines (about 10 mm, the `1b 4a 78` above) and the GUI adds 120 blank rows at
the end so the print can be torn off. Between two photos the GUI waits 5 seconds so the reset of the next job does not
interrupt the current one. You can tune these:

| Setting | Where | Default |
| --- | --- | --- |
| Initial feed | `DRIVER_HEAD` in `peripage_dither.py` (last byte of `1b4a78`) | `78` = 120 lines |
| Blank rows at the end | `TAIL_FEED_ROWS` in `peripage_gui.py` | 120 |
| Wait between photos | `PAUSE_BETWEEN_JOBS` in `peripage_gui.py` | 5 s |
| Pause between chunks | `SEND_DELAY` in `peripage_gui.py` / `--delay` on the command line | 0.01 s |

The unit of the feed command is assumed to be one dot line (1/304 inch), so `0e` would be about 1.2 mm and `18`
about 2 mm. Measure on paper after changing it; very low values have not been tested.

## Build a Windows executable

```
pip install pillow numpy pyserial tkinterdnd2 pyinstaller
pyinstaller --onefile --windowed --name PeripagePrint peripage_gui.py
```

The `.exe` ends up in `dist\`. If an antivirus flags a `--onefile` build, try `--onedir`, which usually triggers fewer
false positives. `peripage_dither.py` must be next to `peripage_gui.py` when building.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The right edge of the print is cut | Use the default width of 576 dots. Print the **test ruler** to measure the real limit and lower **Width** if needed. |
| Prints come out too dark | Raise gamma (1.2–1.5) and/or lower the density. |
| Thin lines disappear in line art | Raise the threshold. |
| Rows are missing or the print stops | Increase the delay between chunks; large dark areas heat the head. |
| No COM ports listed | Pair the printer over Bluetooth, then press ↻. |
| *Printer status* gets no answer | Try the other Bluetooth COM port; make sure the printer is on and the port is not in use. |
| Drag and drop does nothing | `pip install tkinterdnd2` before building; PyInstaller's package hook includes the required platform-specific files automatically. |
| The photo is far smaller than expected | The image is fitted to 48 mm width. Rotate landscape photos by 90°. |

## Status and limitations

- Developed and used with one Peripage A6+ (304 dpi) over a Bluetooth virtual COM port on Windows.
- Implemented but not verified on hardware: the printer status query, the adaptive density mode
  (`--row-density`) and drag and drop from Windows Explorer. Update this list as you test them.
- Not supported: other Peripage models, USB, macOS/Linux serial naming, per-pixel gray levels.

## Credits

- [`peripage-python`](https://github.com/bitrate16/peripage-python) by bitrate16 for the documented commands.
- The command structure follows a USB capture of the official Windows driver.

## License

Not chosen yet. Add a `LICENSE` file (for example MIT) before publishing.
