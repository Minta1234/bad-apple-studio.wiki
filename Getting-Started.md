# Getting Started / Installation

Welcome to Bad Apple Studio! This guide will help you set up the desktop application on your Windows machine. Thanks to the **Zero-Configuration Setup** introduced in v3.0, getting started is easier than ever.

## Prerequisites
* A Windows 10 or 11 PC.
* A supported ESP32 CYD (Cheap Yellow Display) board.
* A USB Data cable (make sure it's not a power-only cable).

## Installation Steps

1. **Download the App**
   * Download the latest release ZIP from the [Releases page](../../releases) and extract it to a folder.
   * *Alternatively*, clone the repository using Git: 
     ```bash
     git clone https://github.com/Minta1234/bad-apple-studio.git
     ```

2. **Run the Application**
   * Simply double-click the `run.bat` file located in the project folder.
   * **First Run Magic:** If this is your first time, the script will automatically check for and install all necessary dependencies (Node.js, Python, FFmpeg, Git, and PlatformIO). You don't need to configure anything manually!
   * Once finished, the Electron desktop app will launch automatically.

3. **Connecting your Board**
   * Plug your ESP32 CYD board into your PC via USB.
   * In the app, select your board model (e.g., `ESP32-2432S028`) from the dropdown menu.
   * *Note: The app will automatically compile the firmware for your board in the background if it hasn't been compiled yet.*

4. **Upload Media**
   * Click **Choose File** and pick an image or video (any format supported by FFmpeg).
   * Adjust the Rotation and Zoom if needed using the live RGB565 preview.
   * Click **Upload to ESP32**. The app will compile the media and flash it via USB!

## Manual Compilation (Optional)
If you prefer to build the desktop app executable yourself:
```bash
# Install Node dependencies
npm install

# Build the .exe file
npm run build:win
```
The compiled executable will be located in the `dist/` folder.
