# Realview

Record a front-camera video with the same left-to-right orientation throughout preview, capture and playback.

[Download the latest Android APK](https://github.com/Hkoryy01/realview/releases/latest/download/Realview.apk) · [Open the web app](https://hkoryy01.github.io/realview/) · [Release notes and checksums](https://github.com/Hkoryy01/realview/releases)

## Android installation

Use Android 10 or newer with an up-to-date Android System WebView. Download Realview.apk from this repository's Releases page. Each current build uses a separate signing certificate. Save your clips before uninstalling a previous build, then install the new APK.

## Record a clip

1. Open the camera and grant camera access. The microphone is optional.
2. Check orientation by holding up a printed word. It should read normally. The app uses the camera stream directly and applies no horizontal flip.
3. Tap the grid for framing or select a 3 or 10 second delay. Neither overlay appears in recordings.
4. Tap the red circle to record. Tap the square to stop or cancel a countdown.
5. Review and tap **Save video**. Android saves to **Movies/Realview**. The browser uses downloads. Check that your clip saved before leaving.

## Privacy and limitations

The Android app bundles its camera interface locally and requests no internet permission. Recordings stay in memory until saved or discarded. Very long recordings may exceed available memory. Keep the app in the foreground. The recording format depends on WebView or browser support.

## Verification

The Android workflow tests the web camera interface in Chrome with a simulated device before packaging and verifying the APK signature. These checks do not cover every phone, Android permission dialog, or hardware camera driver.
