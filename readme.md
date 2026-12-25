# Dibowz's Offline Thermal Printer Browser App

A 100% offline, single-file web application for printing images and test receipts directly to 58 mm and 80 mm ESC/POS thermal printers, right from your browser.

No drivers, no server, no cloud, and no external requests. Open the HTML file in a Chromium-based browser and print.

## Features

* **Single File, Fully Offline:** All HTML, CSS, JavaScript, and the logo (inline SVG) live in one file, `app.html`. The app makes no network requests.

* **3 Connection Modes:**

  * **Bluetooth printer (BLE):** Primary connection option. Supports standard ESC/POS BLE printers and "cat printer" models (`51 78` protocol, 384 dots).

  * **WebUSB:** Direct USB connection to thermal receipt printers.

  * **Web Serial (COM Port):** Ideal for paired Bluetooth Classic (SPP) printers. Bypasses the Windows driver height limit.

* **Image Processing and Live Preview:**

  * Supports **PNG, JPG, GIF, and WebP** via drag-and-drop or file picker.

  * Paper width presets: **58 mm (384 dots)**, **80 mm (576 dots)**, and **80 mm narrow (512 dots)**.

  * Dithering algorithms: **Floyd–Steinberg** (best photo), **Atkinson** (lighter), and **Threshold** (sharp / line art).

  * Real-time **Brightness**, **Contrast**, and **Invert colors** controls with a 1-bit pixel preview.

  * The **Threshold** slider is active only when Threshold dithering is selected. In the other modes it is dimmed and has no effect.

* **Advanced Settings:**

  * **Serial baud rate** (9600 default, up to 115200). Used only for Serial / COM port connections. Check your printer's manual for the correct rate. The baud rate is read when the port opens, so changing it does not affect an already-open port.

* **On-Device Persistence:**

  * Saves your last used settings, baud rate, and connection type in `localStorage`.

  * Named print presets (up to 12), including baud rate.

  * Favourite images stored locally in `IndexedDB` (up to 6).

  * **Forget everything on this device** clears saved presets, favourites, and remembered settings. It does not revoke USB or Bluetooth permissions in your browser. Remove those in Chrome or Edge's site settings if needed.

* **ESC/POS Utilities:**

  * Built-in text **Test print**.

  * Manual **Cut paper** command.

  * Export print jobs as raw binary (`dibowz-print-job.bin`).

## Quick Start

1. Download or clone this repository.

2. Open `app.html` in **Google Chrome**, **Microsoft Edge**, or **Brave**.

3. **Pick an image** by drag-and-drop or by clicking the drop zone.

4. **Adjust** paper width, dithering, brightness, contrast, and feed/cut options.

5. Click a connection button under **4 · Print**:

   * **Bluetooth printer** for BLE printers.

   * **Connect USB printer** for USB printers.

   * **Serial / COM port** for paired Bluetooth Classic printers. Pick the outgoing COM port.

6. Click **Print image**.

## Default Settings

| Setting | Default |
| --- | --- |
| Paper width | `58 mm (384 dots)`, RPP02N |
| Dithering | `Floyd–Steinberg` |
| Brightness / Contrast | `0` / `0` |
| Threshold | `128` (active only in Threshold dithering) |
| Feed lines after print | `0` |
| Cut paper after print | `Checked` |
| Invert colors | `Unchecked` |
| Serial baud rate | `9600` (Advanced Settings) |

> **Tip for tear-bar printers:** Uncheck *Cut paper after print* and set *Feed lines after print* to `4–6` so receipts clear the tear bar cleanly without triggering a long feed cycle.

## Browser Compatibility

| Browser | Web Bluetooth | WebUSB | Web Serial |
| --- | --- | --- | --- |
| Chrome (Desktop) | ✅ | ✅ | ✅ |
| Edge (Desktop) | ✅ | ✅ | ✅ |
| Brave (Desktop) | ⚠️ Flag may be required | ✅ | ✅ |
| Firefox / Safari | ❌ | ❌ | ❌ |

Brave's Web Bluetooth support depends on its settings and may need a flag. Verify on your machine before relying on the Bluetooth button there.

## Running the File

Open `app.html` directly from disk. Verify that Web Bluetooth, WebUSB, and Web Serial all work when the page is opened from a `file://` path in your browser. If a browser blocks them there, serve the folder from `localhost` with any static file server. The app itself needs no server.

## Troubleshooting

* **Web Serial / COM port busy:** Close any other tab or print utility using the port, or temporarily switch your Windows driver off the COM port.

* **Serial connects but prints garbage or nothing:** The baud rate probably doesn't match the printer. Open **Advanced Settings**, try the rate listed in your printer's manual, then reconnect.

* **Dark mid-grays:** Try **Atkinson (lighter)** dithering or increase **Brightness** slightly (`+15` to `+25`).

* **macOS WebUSB:** If the USB dialog is empty or fails, remove any POS printer entry under *System Settings → Printers & Scanners*, then unplug and replug USB.

* **Cat printers (BLE):** The width switches to `384 dots` (58 mm) on connect. These models have no auto-cutter, so the *Cut paper* button is disabled.

* **Threshold slider is dimmed:** It only works with Threshold dithering. Select that mode to use it.

## Privacy

All images, presets, and settings are processed and stored locally in your browser (`localStorage` and `IndexedDB`). Data is kept per browser profile. Nothing is uploaded or sent to any external server.