# Installation

AimSync runs on **Windows 10/11** (full app), or on a **Raspberry Pi 4/5** for **recoil-only** via Docker + Makcu — see [Raspberry Pi (Docker)](Raspberry-Pi).

Repository: [Kava4/AimSync](https://github.com/Kava4/AimSync)

---

## Requirements

| Component | AimSync PC / Pi | Gaming PC |
|-----------|-----------------|-----------|
| Windows 10/11 or Pi 64-bit | Yes | Yes (game) |
| Python 3.10+ | Yes (source only) | No |
| Makcu HID device | Yes | Mouse via Makcu |

---

## Install from source (developers)

1. Clone the repo:

```bat
git clone -b Beta https://github.com/Kava4/AimSync.git
cd AimSync
```

2. First-time setup:

```bat
scripts\install.bat
```

3. Every session:

```bat
scripts\run.bat
```

Dev mode (no Makcu):

```bat
scripts\run_dev.bat
```

4. Open `http://<local-ip>:5000` in your browser.

---

## Windows `.exe` (end users)

Download from [Releases](https://github.com/Kava4/AimSync/releases).

1. Run `AimSync.exe` (single file, ~50–120 MB).
2. Open the dashboard from the sidebar LAN address or `http://localhost:5000`.
3. Connect Makcu and enable recoil in **Global Settings**.

Build (maintainers):

```bat
scripts\create_build_venv.bat
scripts\build_app.bat
scripts\package_release.bat
```

---

## Updates

**Global Settings → Updates → Check for updates** (GitHub Releases). In-app install replaces `AimSync.exe` and restarts.

---

## Related

- [Quick Start](Quick-Start)
- [Dual-PC CS2](Dual-PC-CS2)
- [Troubleshooting](Troubleshooting)
