# StudioLite — Local Video & Image Editor + Compare Tool

**StudioLite** is a lightweight, responsive, zero-dependency video and image editing web application designed to run directly in modern desktop browsers on Windows (Edge, Chrome, Brave, Firefox). 

Everything runs **100% locally on your machine** using the HTML5 `<canvas>`, Web Audio API, and `MediaRecorder` APIs—no servers, no uploads, and no installation or build steps required.

---

## ✨ Features

### 1. Single Media Edit Mode
* **Broad Media Support**: Drag-and-drop or browse for local videos (`MP4`, `WebM`, `MOV`) and images (`PNG`, `JPG`, `WebP`).
* **Interactive Canvas Cropping**:
  * Drag any of the 8 resize handles or pan the crop region directly on the preview canvas.
  * Quick aspect ratio presets (`Free`, `16:9`, `9:16`, `1:1`, `4:3`) and fine-grained percentage sliders.
  * Toggle **Preview Final Crop Only** to inspect the exact output frame before exporting.
* **Draggable Text Overlays**:
  * Add multiple text layers and drag them anywhere on the canvas.
  * Customize font family, font size, text color, background pill box, and outline stroke.
* **Timestamp Video Trimming**:
  * Trim videos accurately using `MM:SS.ms` (or seconds) start and end timestamps.
  * Visual dual-handle **Trim Window** slider and one-click **Set to Current** playhead buttons.

### 2. Compare Mode (2 Videos or Images)
* **Side-by-Side & Top-Bottom Layouts**: Compare two videos, two images, or a video against an image. Switch effortlessly between **Side-by-Side** (default) and **Top-Bottom** stacked views.
* **Flexible Framing & Resolution**:
  * Choose between **Contain (Full Frame)** and **Cover (Fill Split)** scaling inside each half.
  * Select standard output presets (`1920×1080`, `1080×1920`, `1440×1440`, `2560×1440`) or automatically match native dimensions.
  * Optional crisp split divider line, one-click **Swap A/B**, and quick **+ Add A/B Labels**.

### 3. Native Local Export
* **Images**: Instant lossless high-resolution `.PNG` export.
* **Videos**: Real-time hardware-accelerated `.MP4` (H.264 on Windows Edge/Chrome) or `.WebM` export with configurable frame rate/bitrate (`30 FPS` / `60 FPS`) and optional routed audio tracks.

---

## 🚀 Getting Started (Windows Laptop)

Because **StudioLite** is built as a single self-contained `index.html` file, no Node.js or Python environment is required.

### Option A: Open Directly (Fastest)
1. Clone or download this repository to your Windows laptop.
2. Double-click `index.html` (or right-click `index.html` → **Open with** → **Microsoft Edge** or **Google Chrome**).
3. Drop your media files onto the workspace or click **Load Sample** in the top bar to test immediately.

### Option B: Run via Local Static Server (Optional)
If you prefer serving over `localhost` during development:
```bash
# Using Python 3
python -m http.server 8080

# Or using Node.js npx
npx serve .
```
Then visit `http://localhost:8080` in your browser.

> **Note:** An active internet connection is only used on first load to fetch styling/icons via CDN (Tailwind CSS, Lucide Icons, and Google Fonts). All media processing stays strictly local on your device.

---

## 📖 Quick Usage Guide

### Cropping, Adding Text & Trimming a Video
1. Ensure **Single Edit** is selected in the top header.
2. Drag and drop a video or image onto the center viewport.
3. **Crop**: In the **Media & Crop** tab, pick an aspect ratio preset or drag the blue crop handles on the canvas.
4. **Add Text**: Switch to the **Text** tab, click **+ Add Text**, customize styling, and drag the caption directly on the preview canvas.
5. **Trim** *(Videos only)*: Use the yellow **Trim Window** handles beneath the preview or enter exact timestamps in the **Trim & Export** tab.
6. Click **Export MP4 / WebM / PNG** in the top-right corner.

### Comparing Two Videos or Images
1. Click **Compare (2 Media)** in the top header.
2. Drop files into **Slot A** and **Slot B** (or drop two files at once onto the canvas).
3. Choose **Side by Side** or **Top - Bottom** under **Split Layout & Framing**, and optionally click **+ Add A/B Labels**.
4. Trim the timeline if comparing videos, then click **Export**.

---

## ⌨️ Shortcuts & Tips

| Action | Shortcut / Interaction |
| :--- | :--- |
| **Play / Pause Video** | `Spacebar` (when outside text inputs) |
| **Move Text Overlay** | Click & drag text directly on the canvas |
| **Resize / Pan Crop Box** | Drag any of the 8 white handles or inside the crop frame |
| **Keep Video Export Smooth** | Keep the browser tab visible in the foreground while video export finishes |

---

## 🛠️ Tech Stack

* **HTML5 Canvas 2D API** — Real-time compositing, cropping, split-screen rendering, and typography
* **HTML5 MediaRecorder & CaptureStream APIs** — Native client-side MP4 / WebM video encoding
* **Web Audio API** — Synchronized `<video>` audio routing into exported video streams
* **Tailwind CSS & Lucide Icons** — Responsive dark-mode studio interface

---

## 🗺️ Roadmap Ideas

- [ ] Per-slot pan/zoom & independent time-offset sync in Compare Mode
- [ ] Interactive wipe/slider comparison preview
- [ ] Custom watermark/logo image overlays
- [ ] Frame-by-frame stepping (`←` / `→`) and snapshot capture from video