# My Little Calendar 🌸

A cute, translucent, pastel desktop widget displaying the current date and a live digital clock, built with **Electron**, **HTML**, **CSS**, and **JavaScript**.

![My Little Calendar Preview](assets/preview.png)

## ✨ Features
- **Live Date & Clock:** Displays the current day and month (`14` / `december`) and a real-time clock (`HH:MM:SS`), updated every second.
- **Aesthetic Pastel UI:** Soft lavender & pink translucent design on an illustrated wallpaper, with the calendar on the right.
- **Frameless & Draggable:** Floating window (`1466×822`) you can drag anywhere on your desktop.

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine

### Installation

```bash
git clone https://github.com/Heidi15/my-electron-calender.git
cd my-electron-calender
npm install
```

### Run the app

```bash
npm start
```

The window is frameless, so it has no close button: click on it, then press **Cmd+Q** (or **Alt+F4** on Windows).

While editing `index.html`, `styles.css` or `script.js`, reload the window with **Cmd+R** instead of restarting the app. If you edit `main.js`, restart the app.

## 📁 Project Structure

| File | Purpose |
| --- | --- |
| `main.js` | Creates the Electron window (1466×822, frameless) |
| `index.html` | The content: title, day, month, clock |
| `styles.css` | The styling: wallpaper, frames, calendar position |
| `script.js` | Fills in the date and time, and updates them every second |
| `assets/` | Images: wallpaper and calendar frames |

## 🔤 Font

The design uses the **Pixeboy** font. It is not included in the repository: without it, the text falls back to a default font. To get it, install it on your computer, or add the font file to `assets/` with an `@font-face` rule in `styles.css`.

---

Made with 💜 by **Heidi Iroudayaradjou**
