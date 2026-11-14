# Updating & Uninstalling

## In-App Updates (Desktop)

When a new release is available, an update icon appears next to the version badge in the top-right title bar:

- **Windows (`.msi`):** Downloads the signed installer, runs a passive update, and restarts StreamDash automatically.
- **Windows (Microsoft Store):** Opens the Microsoft Store updates page.
- **macOS (`.dmg` / `.app`):** Downloads the signed `.app.tar.gz` update, replaces the app bundle, and restarts StreamDash automatically.
- **Linux (`.deb`, `.rpm`, `.AppImage`, or raw `.tar.gz` binary):** Runs `install.sh --update --yes` directly in the background using the matching package method (`pkexec` / `sudo` for system `.deb`/`.rpm` packages, or user-level replacement without root for `.AppImage` and raw binaries) and restarts StreamDash automatically.

---

## Linux CLI Update & Method Switching

To update manually or launch the interactive menu on Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash
```

Direct non-interactive commands:

```bash
# Update using your currently installed method (.deb / .rpm / appimage / binary)
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --update --yes

# Switch package format (for example to the raw binary build)
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method binary --yes
```

---

## Uninstalling on Linux

Run the installer script with `--uninstall`:

```bash
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --uninstall
```

You will be asked whether to keep or remove your local StreamDash profiles, settings, and history.
