# Dibowz's Offline Thermal Printer Browser App

A 100% offline, single-file web application for printing images and test receipts directly to 58 mm and 80 mm ESC/POS thermal printers—right from your browser.

No drivers, no server, no cloud, and zero external dependencies. Just open the HTML file in a Chromium-based browser and print.

## Features

* **Single-File & Fully Offline:** Everything (HTML, CSS, SVG logo, and JavaScript) lives in one self-contained file (`Dibowz-Offline-Thermal-Printer-App.html`) with zero network requests.

* **3 Connection Modes:**

  * **Bluetooth printer (BLE):** Primary connection option. Supports both standard ESC/POS BLE printers and "cat printer" models (`51 78` protocol, 384 dots).

  * **WebUSB:** Direct USB connection to thermal receipt printers.

  * **Web Serial (COM Port):** Ideal for paired Bluetooth Classic (SPP) printers—bypasses the Windows driver height limit.

* **Image Processing & Live Preview:**

  * Supports **PNG, JPG, GIF, and WebP** via drag-and-drop or file picker.

  * Paper width presets: **58 mm (384 dots)**, **80 mm (576 dots)**, and **80 mm narrow (512 dots)**.

  * Dithering algorithms: **Floyd–Steinberg** (best photo), **Atkinson** (lighter), and **Threshold** (sharp / line art).

  * Real-time **Brightness**, **Contrast**, **Threshold**, and **Invert colors** controls with a 1-bit pixel preview.

* **On-Device Persistence:**

  * Saves your last used settings and connection type in `localStorage`.

  * Named print presets (up to 12).

  * Favourite images stored locally in `IndexedDB` (up to 6).

  * One-click **Forget everything on this device** option to clear local storage and IndexedDB.

* **ESC/POS Utilities:**

  * Built-in text **Test print**.

  * Manual **Cut paper** command.

  * Export print jobs as raw binary (`dibowz-print-job.bin`).

## Quick Start

1. Download or clone this repository.

2. Open `Dibowz-Offline-Thermal-Printer-App.html` in **Google Chrome**, **Microsoft Edge**, or **Brave**.

3. **Pick an image** (drag-and-drop or click to browse).

4. **Adjust** paper width, dithering, brightness, contrast, and feed/cut options.

5. Click a connection button under **4 · Print**:

   * **Bluetooth printer** for BLE printers.

   * **Connect USB printer** for USB printers.

   * **Serial / COM port** for paired Bluetooth Classic printers (select the outgoing COM port).

6. Click **Print image**.

## Default Settings

| Setting | Default |
| --- | --- |
| Paper width | `58 mm (384 dots)` — RPP02N |
| Dithering | `Floyd–Steinberg` |
| Brightness / Contrast | `0` / `0` |
| Threshold | `128` |
| Feed lines after print | `0` |
| Cut paper after print | `Checked` |
| Invert colors | `Unchecked` |

> **Tip for tear-bar printers:** Uncheck *Cut paper after print* and set *Feed lines after print* to `4–6` so receipts clear the tear bar cleanly without triggering a long feed cycle.

## Browser Compatibility

| Browser | Web Bluetooth | WebUSB | Web Serial |
| --- | --- | --- | --- |
| Chrome (Desktop) | ✅ | ✅ | ✅ |
| Edge (Desktop) | ✅ | ✅ | ✅ |
| Brave (Desktop) | ⚠️ Flag required | ✅ | ✅ |
| Firefox / Safari | ❌ | ❌ | ❌ |

## Troubleshooting

* **Web Serial / COM port busy:** Close any other tab or print utility using the port, or temporarily switch your Windows driver off the COM port.

* **Dark mid-grays:** Try **Atkinson (lighter)** dithering or increase **Brightness** slightly (`+15` to `+25`).

* **macOS WebUSB:** If the USB dialog is empty or fails, remove any POS printer entry under *System Settings → Printers & Scanners*, then unplug and replug USB.

* **Cat printers (BLE):** Automatically switch to `384 dots` (58 mm). These models do not have an auto-cutter, so the *Cut paper* button is disabled.

## Privacy

All images, presets, and settings are processed and stored locally in your browser (`localStorage` and `IndexedDB`). Nothing is ever uploaded or sent to any external server.

## License

MIT License — feel free to use, modify, and distribute.
