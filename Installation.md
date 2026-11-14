# Installation Guide

Choose your platform below. All builds are published on [GitHub Releases](https://github.com/Tenkayro/StreamDash/releases/latest).

---

## Windows (10 & 11 · x64)

- **Installer (Recommended):** Download [`StreamDash-Setup.msi`](https://github.com/Tenkayro/StreamDash/releases/latest/download/StreamDash-Setup.msi) and run it. Built-in signed auto-updates work automatically from the title bar.
- **Microsoft Store:** Install directly from the [Microsoft Store](https://apps.microsoft.com/detail/9P8MCZJVPTDQ). Store builds update through the Microsoft Store.

---

## macOS (Apple Silicon & Intel · Universal)

1. Download the `.dmg` file from [GitHub Releases](https://github.com/Tenkayro/StreamDash/releases/latest).
2. Open the `.dmg` and drag **StreamDash** into **Applications**.
3. **First launch (unsigned build):** Right-click **StreamDash** in Applications → **Open** → confirm **Open**.

Built-in signed updates (`.app.tar.gz`) work directly inside the app afterwards as long as your macOS account has permission to write to `/Applications/StreamDash.app`.

---

## Linux (x86_64)

### Option 1: Auto-Installer (Recommended)

Run this one command in your terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash
```

The installer automatically detects your distribution (`.deb`, `.rpm`, `.AppImage`, or raw `.tar.gz` binary), downloads the latest release from GitHub, and sets up your launcher shortcut.

You can also force a specific format non-interactively:

```bash
# Raw binary (.tar.gz) — works everywhere, including headless servers & without FUSE
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method binary --yes

# Debian / Ubuntu / Mint (.deb)
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method deb --yes

# Fedora / RHEL / openSUSE (.rpm)
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method rpm --yes

# Universal AppImage (requires FUSE)
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method appimage --yes
```

### Option 2: Manual Download

- **Raw Binary (`StreamDash-linux-x86_64.tar.gz`)** *(no AppImage/FUSE or package manager needed)*:
  ```bash
  tar -xzf StreamDash-linux-x86_64.tar.gz
  chmod +x streamdash
  ./streamdash
  ```
- **AppImage:** `chmod +x StreamDash_*.AppImage && ./StreamDash_*.AppImage`
- **Debian / Ubuntu / Mint (`.deb`):** `sudo apt install ./StreamDash_*.deb`
- **Fedora / RHEL (`.rpm`):** `sudo dnf install ./StreamDash-*.rpm`
- **openSUSE (`.rpm`):** `sudo zypper install ./StreamDash-*.rpm`

> Running on a server without a monitor? Follow the dedicated **[Headless Linux Server Guide](Headless-Linux-Server)**.

---

## Android Companion (Android 8.0+)

Download [`StreamDash-Android.apk`](https://github.com/Tenkayro/StreamDash/releases/latest/download/StreamDash-Android.apk) and install it on your phone. See the **[Android Companion App](Android-Companion)** page for pairing steps.
