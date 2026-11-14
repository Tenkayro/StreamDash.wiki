# Headless Linux Server Guide

StreamDash can run silently in the background on a Linux VPS, home server, or mini-PC **without a monitor** (`--headless`), while hosting its full dashboard over your network for any browser or the **StreamDash Android Companion** app.

---

## 1. Install Runtime Libraries & Virtual Display (`xvfb`)

Even in `--headless` mode, the StreamDash binary dynamically links GTK3 / WebKitGTK4.1 and needs an X11 display session (provided cleanly by `xvfb` without a GPU or monitor).

### Debian / Ubuntu
```bash
sudo apt update
sudo apt install -y curl xvfb libwebkit2gtk-4.1-0 libgtk-3-0 librsvg2-2 libappindicator3-1
```
*(If `libappindicator3-1` is unavailable on newer Ubuntu/Debian releases, install `libayatana-appindicator3-1` instead.)*

### Fedora / RHEL
```bash
sudo dnf install -y curl xorg-x11-server-Xvfb webkit2gtk4.1 gtk3 librsvg2 libappindicator-gtk3
```

### Arch Linux
```bash
sudo pacman -S --needed curl xorg-server-xvfb webkit2gtk-4.1 gtk3 librsvg libappindicator-gtk3
```

---

## 2. Install the Raw Linux Binary

Using the installer script (no AppImage, FUSE, or `sudo` needed for StreamDash itself):

```bash
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --install --method binary --yes
```

This installs the binary to `~/.local/share/StreamDash/bin/streamdash` and links `~/.local/bin/streamdash`.

*(Or download manually from [GitHub Releases](https://github.com/Tenkayro/StreamDash/releases/latest):)*
```bash
curl -fsSLO https://github.com/Tenkayro/StreamDash/releases/latest/download/StreamDash-linux-x86_64.tar.gz
tar -xzf StreamDash-linux-x86_64.tar.gz
chmod +x streamdash
```

> Make sure `~/.local/bin` is in your `PATH`, or call `~/.local/bin/streamdash` directly.

---

## 3. Start StreamDash in Headless Mode

Launch with `xvfb-run` and a fixed `--pin` so you can log in from any browser or phone:

```bash
xvfb-run -a ~/.local/bin/streamdash --headless --port 48950 --pin CHANGE_ME
```

### Supported CLI Flags

| Flag | Description |
| :--- | :--- |
| `--headless` | Keeps the desktop window hidden and automatically starts the Web Host |
| `--host` / `--web-host` | Enables the Web Host on startup while keeping the desktop window visible |
| `--port <PORT>` / `--port=<PORT>` | Custom Web Host TCP port (default: `48950`, minimum: `1024`) |
| `--pin <TOKEN>` / `--token <TOKEN>` | Custom access PIN/token required by browser & Companion clients |

---

## 4. Run Automatically in the Background (`systemd` User Service)

To keep StreamDash running after you close SSH and start automatically on reboot:

1. Create `~/.config/systemd/user/streamdash.service`:

```ini
[Unit]
Description=StreamDash Headless Host
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/xvfb-run -a %h/.local/bin/streamdash --headless --port 48950 --pin CHANGE_ME
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

2. Enable and start the service (and allow user services to run without an active login session):

```bash
loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user enable --now streamdash
```

3. Useful service commands:

```bash
systemctl --user status streamdash
journalctl --user -u streamdash -f
systemctl --user restart streamdash
```

---

## 5. Firewall & Connecting

- **Web Browser / Android Companion (TCP):** Allow port `48950/tcp` (or your custom `--port`) on your LAN / VPN (e.g. Tailscale / WireGuard).
  - Example with UFW: `sudo ufw allow 48950/tcp`
- **LAN Auto-Discovery (optional, UDP):** Allow `48951/udp` on your local network so the Android app discovers the server automatically.
  - Example with UFW: `sudo ufw allow 48951/udp`
- Open `http://<SERVER-IP>:48950` in your browser and enter your `--pin`, or enter `<SERVER-IP>`, port `48950`, and PIN manually in the **StreamDash Android Companion** app.

> **Security note:** Host Mode serves plain HTTP inside your network. If you access a remote VPS over the internet, connect through **Tailscale / WireGuard / SSH tunnel** (e.g. `ssh -L 48950:127.0.0.1:48950 user@server`) or a TLS reverse proxy rather than exposing port `48950` directly to the public internet.

---

## 6. Updating a Headless Server

```bash
curl -fsSL https://raw.githubusercontent.com/Tenkayro/StreamDash/main/install.sh | bash -s -- --update --yes
systemctl --user restart streamdash
```
