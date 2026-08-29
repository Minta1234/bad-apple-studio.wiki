# Troubleshooting

Having issues getting Bad Apple Studio to work? Check the common solutions below.

## USB Serial Upload Issues

### 1. "The board did not respond" or Board Reboots (`POWERON_RESET`)
**Symptom:** During a USB serial upload, the progress bar stalls, and the board reboots itself (you might see `esp_core_dump_flash` in a serial monitor).
**Solution:** 
* Ensure you are running **v4.0.0 or newer** of both the Desktop App and the ESP32 Firmware. Version 4.0.0 fixed a critical UART buffer overflow issue by introducing the `load_serial` handshake and optimizing chunk sizes (128 bytes). 
* Re-flash your board with the latest firmware from the app.

### 2. No USB Port Detected
**Symptom:** The desktop app says "No compatible USB ports found" when you click Connect.
**Solution:**
* **Driver Missing:** Most CYD boards use the CH340 or CP2102 USB-to-Serial chip. Download and install the appropriate driver for Windows.
* **Bad Cable:** You might be using a "power-only" USB cable (common with cheap chargers). Try a known-good data cable.

## Firmware Compilation Errors

### 1. "PIO Core Call Error" or missing dependencies
**Symptom:** The background auto-compile fails or PlatformIO complains about missing packages.
**Solution:**
The Zero-Config setup usually handles this, but if your Python environment is corrupted:
1. Open a command prompt and run `pip install -U platformio`.
2. Delete the `.pio` folder inside the `firmware/` directory and restart the app to force a clean rebuild.

### 2. White Screen / Touch not working
**Symptom:** The firmware flashes successfully, but the screen stays white.
**Solution:**
You likely selected the wrong board model from the dropdown. There are several CYD variants (e.g., `2432S028` vs `2432S032`) that have different screen drivers (ILI9341 vs ST7789) and pinouts. Check the sticker on the back of your board and re-flash the correct firmware.

## FFmpeg Conversion Errors
**Symptom:** Video conversion fails instantly.
**Solution:**
Ensure FFmpeg is installed and accessible in your system PATH. Open a terminal and type `ffmpeg -version`. If it's not recognized, run `winget install -e --id Gyan.FFmpeg` and restart your PC.
