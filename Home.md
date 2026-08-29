# Welcome to the Bad Apple Studio Wiki! 🍎🎥

**Bad Apple Studio** is an all-in-one desktop application (and Android companion app) designed to make it incredibly easy to flash videos and images directly to ESP32-based displays, specifically the Cheap Yellow Display (CYD) family. 

Whether you want to play the iconic "Bad Apple" video or upload your own custom media, this studio handles everything: converting video formats, compiling firmware, and uploading directly via USB Serial or Bluetooth (BLE).

---

## 🚀 Key Features

* **Zero-Configuration Setup:** Automatically installs dependencies (Python, Git, FFmpeg, PlatformIO) on Windows.
* **Auto-Compilation:** Intelligently compiles ESP32 firmware in the background for your selected board.
* **Direct USB & BLE Uploads:** Flash converted media directly to the board's SPIFFS or SD card without leaving the app.
* **Accurate Color Previews:** See exactly how your media will look on the board with precise RGB565 previews.
* **Smart Framing:** Rotate, pan, and zoom your video to fit the screen perfectly.
* **Android Companion App:** Do it all from your phone via Bluetooth!

---

## 📱 Supported Hardware (CYD Boards)

We currently support the following ESP32 development boards:

| Board Model | Screen Size | Resolution | Driver |
| :--- | :--- | :--- | :--- |
| **ESP32-2432S028** | 2.8" | 320×240 | ILI9341 (SPI) |
| **ESP32-2432S032** | 3.2" | 320×240 | ST7789 (SPI) |
| **ESP32-3248S035** | 3.5" | 480×320 | ST7796 (SPI) |
| **ESP32-4827S043** | 4.3" | 480×272 | RGB Parallel |
| **ESP32-8048S043** | 4.3" | 800×480 | RGB Parallel |
| **ESP32-8048S070** | 7.0" | 800×480 | RGB Parallel |

---

## 📖 Quick Navigation

Here are some helpful links to get you started:

* **[Getting Started / Installation](wiki/Getting-Started)** - How to install and run the desktop app.
* **[Using the Android App](wiki/Android-App)** - How to upload media via Bluetooth from your phone.
* **[Uploading to SD Card](wiki/SD-Card-Guide)** - How to bypass SPIFFS limits for long videos.
* **[Troubleshooting](wiki/Troubleshooting)** - Solutions for common USB serial, driver, and compilation errors.
* **[Firmware Architecture](wiki/Firmware)** - For developers: how the `load_serial` handshake and RGB565 rendering works.

---

*Need help? Feel free to open an issue or check out our [Update Log](../blob/main/update.md) for the latest features!*
