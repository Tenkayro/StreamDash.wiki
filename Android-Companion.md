# Android Companion App

The **StreamDash Android Companion** connects to a running StreamDash Desktop or Headless Host instance and mirrors the dashboard while providing native notifications, haptic feedback, and background settings sync from your Host.

## 1. Install

1. Download [`StreamDash-Android.apk`](https://github.com/Tenkayro/StreamDash/releases/latest/download/StreamDash-Android.apk) on your Android device (Android 8.0+).
2. Open the APK and allow installation from unknown sources if prompted.

## 2. Enable Host Mode on Desktop / Server

- **Desktop:** Open the **Host** page in the StreamDash sidebar and enable **Web Host** (configure port and optional PIN/Auth).
- **Headless Server:** Start StreamDash with `--headless` (see the [Headless Linux Server Guide](Headless-Linux-Server)).

## 3. Connect Your Phone

Choose one of three ways inside the Android app:

1. **LAN Discovery (1-Tap Pairing):**
   - Make sure phone and PC are on the same local network (TCP port `48950` + UDP discovery port `48951`).
   - Tap your discovered PC in the list.
   - Compare the **6-digit verification code** shown on both your phone and the approval dialog on your PC, then click **Allow** on Desktop.
2. **QR Code Scan:**
   - Open **Host** on Desktop and scan the displayed QR code using the camera button in the Android app.
3. **Manual Connection:**
   - Enter the server IP/host, port (default `48950`), and access PIN/token.

## 4. Troubleshooting

- **Disconnected after turning off Host Mode:** Turning Host Mode off on the Desktop cleanly disconnects the Android app and returns it to the pairing screen without hanging.
- **No PC found in LAN Discovery:** Check that your firewall allows incoming UDP `48951` and TCP `48950`, or connect using the manual IP/Port or QR code.
- **APK Updates:** Debug/installed APKs can check [GitHub Releases](https://github.com/Tenkayro/StreamDash/releases/latest) via `companion-latest.json` (`StreamDash-Android.apk`).
