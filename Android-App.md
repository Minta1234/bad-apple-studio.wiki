# Using the Android App

The Bad Apple Studio Android App (introduced in v2.1.0) allows you to process and upload videos to your ESP32 CYD board entirely from your phone, completely wirelessly over Bluetooth Low Energy (BLE).

## 1. Installation
* Download the latest `app-release.apk` from the [Releases page](../../releases).
* Transfer the APK to your Android device and install it. (You may need to enable "Install from unknown sources" in your Android settings).
* Open the app and grant the required **Bluetooth** and **Nearby Devices** permissions.

## 2. Preparing the Media
1. **Select Board:** Choose your specific CYD board model from the top dropdown (e.g., `ESP32-2432S028`).
2. **Select Media:** Tap the file picker to choose an image or video from your phone's gallery.
3. **Adjust Framing:** Use the live preview to rotate, pan, and zoom the image to fit your board's screen perfectly.

## 3. Conversion
* Tap **Convert**. The app uses a background WorkManager to convert the media to an RGB565 `.dat` file using FFmpegKit. 
* *Note: Conversion happens entirely on your phone. It may take a few minutes for long videos depending on your phone's processor.*

## 4. Bluetooth Upload
1. Ensure your ESP32 board is powered on and running the Bad Apple Studio firmware.
2. Check the **"Use SD card"** box if your video is large and you have an SD card inserted in the board.
3. Tap **Upload**. The app will scan for your board (looking for devices named `BadApple_Studio`) and automatically begin transferring the data.

### Tips for BLE Uploads
* Keep your phone close to the board for a stable connection.
* BLE uploads are inherently slower than USB Serial. For files larger than a few megabytes, uploading via USB on your PC is highly recommended.
