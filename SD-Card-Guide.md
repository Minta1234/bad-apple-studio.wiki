# Uploading to SD Card

By default, Bad Apple Studio uploads your video files to the ESP32's internal flash memory (SPIFFS). However, internal flash is usually limited to 1MB–3MB depending on the board's partition scheme. For long videos, you will quickly run out of space.

To bypass this limit, you can use the built-in MicroSD card slot on your CYD board!

## 1. Format your SD Card
1. Insert a MicroSD card into your computer.
2. Format the card to **FAT32** (exFAT or NTFS will not work with the ESP32 SD library).
3. Insert the formatted SD card into the slot on your ESP32 CYD board.

## 2. Uploading via USB or BLE
Whether you are using the Desktop App (USB Serial) or the Android App (Bluetooth), the process is the same:

1. In the app's UI, check the box labeled **"Use SD card for long videos"**.
2. Start the upload process.
3. The app will send a special flag (`:SD`) during the initial handshake, instructing the ESP32 to open `/video.dat` on the SD card instead of SPIFFS.

## Important Notes
* **Speed:** Writing to an SD card over Serial or BLE can be slow. For very large videos (e.g., hundreds of megabytes), it is significantly faster to copy the `video.dat` file directly to the SD card using your PC's SD card reader, and then insert it into the board.
* **Firmware:** The ESP32 will automatically prioritize reading `video.dat` from the SD card if one is inserted. If no SD card is found (or it fails to mount), it falls back to playing from internal SPIFFS.
