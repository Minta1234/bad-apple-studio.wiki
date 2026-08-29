# Firmware Architecture

This page outlines how the Bad Apple Studio ESP32 firmware operates under the hood, specifically focusing on the video rendering pipeline and the robust USB Serial / BLE upload mechanisms.

## The Rendering Loop
The core of the firmware (`main.cpp`) revolves around reading a raw RGB565 `.dat` file and pushing it to the TFT screen.
* **Storage Layer:** The firmware automatically detects if an SD card is present and prioritized. If not, it falls back to the internal SPIFFS partition.
* **Display Driver:** We use `TFT_eSPI` for high-performance SPI/Parallel communication with the display. The `pushImage` function is utilized to blast chunks of pixels to the screen as fast as the hardware allows.
* **Raw Format:** By avoiding video decoding (like MJPEG or MP4) on the ESP32 itself, we save massive amounts of RAM and CPU cycles, allowing smooth playback even on 800x480 RGB parallel displays.

## Upload Handshake (`load_serial`)
Introduced in **v4.0.0**, the firmware implements a strict handshake protocol to safely transition from "rendering mode" to "upload mode". 

If the ESP32 tries to write data to internal SPIFFS while simultaneously receiving high-speed UART data and rendering to the screen, the Hardware UART FIFO (128 bytes) easily overflows because flash-write operations temporarily disable CPU interrupts. This leads to watchdog resets (`POWERON_RESET`).

**The Protocol:**
1. **Client (Web/Android):** Sends the string `load_serial` (or `load_serial:SD` to force SD card).
2. **ESP32:** Pauses the video loop, closes any open files, opens `/video.dat` for writing, and responds with `BAS:OK:SPIFFS` or `BAS:OK:SD`.
3. **Client:** Upon receiving the `OK` response, it begins streaming the file size as a 32-bit integer, followed by the raw binary data.
4. **Buffering Strategy:** The client streams data in conservative **128-byte chunks** with a 40ms delay between chunks. This perfectly matches the ESP32's hardware FIFO size and gives the ESP32 enough time to flush the buffer to SPIFFS/SD without dropping bytes.
5. **Completion:** Once all bytes are received, the ESP32 closes the file, replies with `BAS:OK:DONE`, and immediately reloads the video loop to play the new file.

## Bluetooth Low Energy (BLE)
The BLE pipeline operates similarly but uses MTU-sized chunks. It advertises as `BadApple_Studio`. The handshake uses the `BAS:START:<size>` format over a custom RX characteristic, and progress is reported back over a TX characteristic. Due to BLE throughput limits, uploads take significantly longer than USB Serial, making it ideal for short clips or when using the Android Companion App.
