# Verysemporna's Vibecoded Utilities

Small tools I built for everyday use, starting with a keyboard for phones that struggle to keep up.

**Version 1 · Build 1** is the first unified release of all seven apps. Each has a new Android package ID and installs separately from earlier copies. Settings and permissions stay with the old installation. Set up the new apps and switch any defaults before removing older copies.

## Keyboard XXS · Version 1 · Build 1

`vvu.keyboardxxs`

A lightweight Android keyboard for Android 6 and up. The signed APK is under 50 KB and requests no permissions.

[Download Keyboard XXS](./Keyboard-XXS-v1.apk?raw=true) · [Source and build instructions](./Keyboard-XXS-v1-source.zip?raw=true)

1. Install the APK and open Keyboard XXS.
2. Tap **Enable keyboard** and enable it in Android settings.
3. Return to the app and tap **Choose keyboard**.

All 95 printable ASCII characters are available on the standard layouts. Open **#+= → U+** for emoji or manual hexadecimal input. Adjust the spacebar, key size, colors and typing behavior in Settings.

Clipboard history is optional and keeps up to 20 text clips in memory. Private text can be captured if the source app hasn't marked it sensitive. Tap **Off** in Clipboard to clear the history and disable it.

## DeepCam · Version 1 · Build 1

`vvu.deepcam`

Take photos with auxiliary cameras that Android exposes to apps. DeepCam captured a colour photo using the Vivo Y30’s depth camera. It saves photographic images, not depth maps.

[Download DeepCam](./DeepCam-v1.apk?raw=true) · [Source and build instructions](./DeepCam-v1-source.zip?raw=true)

Open **Settings** to select a camera ID and resolution. Try ID 2 on the Y30. JPEG and PNG support colour profiles. RAW, zoom and MP4 recording depend on device support. Microphone audio is optional and off by default. Video recording still needs on-device testing.

## Stop Edge Roaming · Version 1 · Build 1

`vvu.stopedgeroaming`

Experimental mobile data guard for Android 10 and up. A local VPN drops traffic when it detects roaming, a legacy mobile network or an unknown connection. It allows Wi-Fi and non-roaming LTE or NR.

[Download Stop Edge Roaming](./StopEdgeRoaming-v1.apk?raw=true) · [Source code](./StopEdgeRoaming-v1-source.zip?raw=true)

Turn off data roaming for each SIM in system settings. For a radio lock, record your original network mode and choose **LTE only** on the Vivo Y30 or **NR/LTE** on a 5G phone if available. Calls may fail without VoLTE.

The guard cannot prevent roaming registration or change the radio mode itself. It replaces other VPNs and checks every 1.5 seconds. Traffic can pass during transitions or if Android stops the app. Do not rely on it to prevent roaming charges. On-device testing is pending.

## Livewaller · Version 1 · Build 1

`vvu.livewaller`

Browse installed live wallpapers on Android 8 and up. Search by name or package, save favourites and open Android’s preview to apply a wallpaper.

[Download Livewaller](./Livewaller-v1-build1.apk?raw=true) · [Source and build instructions](./Livewaller-v1-build1-source.zip?raw=true)

## Silver Sparkle · Version 1 · Build 1

`vvu.silversparkle`

A live wallpaper for Android 5 and up. Fine mica sparkles along four flowing silver folds. The animation pauses when hidden.

[Download Silver Sparkle](./SilverSparkle-v1.apk?raw=true) · [Source and build instructions](./SilverSparkle-v1-source.zip?raw=true)

Install the APK and select **Silver Sparkle** in Livewaller or the Android live wallpaper picker. There is no launcher shortcut.

## Videview · Version 1 · Build 1

`vvu.videview`

A local video player for Android 7 and up. Rust handles playback controls and file access, and Android decodes the video.

[Download Videview](Videview-v1.apk?raw=true) · [Source and build instructions](Videview-v1-source.zip?raw=true)

Open a video in a file manager or your browser’s downloads and choose **Videview**. There’s no launcher shortcut. Double-tap either side to skip ten seconds, or tap the centre twice to pause or resume.

## Tilings · Version 1 · Build 1

`vvu.tilings`

A monochrome launcher for Android 8 and up with resizable glass tiles, media controls and radial menus.

[Download Tilings](Tilings-v1.apk?raw=true) · [Source and build instructions](Tilings-v1-source.zip?raw=true)

Choose **Tilings** as your default Home app. Swipe left for apps or right for settings. Song titles and opening the active player require optional notification access.

## Contributors

- **[Verysemporna](https://github.com/verysemporna)** created Keyboard XXS, directed its design, and tested it on Android.
- **ChatGPT (OpenAI)** helped write the code, build the APK, and test the keyboard layouts.
