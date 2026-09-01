# Application overview

AimSync starts a local Flask server and opens a tabbed web dashboard.

---

## Tabs

| Tab | Purpose |
|-----|---------|
| **Dashboard** | Recoil master switch, input method, randomisation, updates |
| **Game Engine** | CS2 weapon spray profiles (CT/T sides, rifles & SMGs) |

On the Pi Docker profile, the UI is lighter (no randomisation / updates / footer links).

---

## Input methods

| Method | Description |
|--------|-------------|
| **Hardware (Makcu)** | Recommended — low-latency HID movement on the gaming PC via Makcu |
| **Win32 (dev)** | Local mouse only — for development without Makcu |

---

## Startup behavior

1. `main.py` acquires single-instance mutex.
2. Flask serves UI on port **5000** (all interfaces).
3. Makcu connection attempted in background.
4. Recoil worker thread runs continuously.
5. Update check runs on dashboard load (Windows build).

---

## Data locations

| Data | Path |
|------|------|
| Config | `%APPDATA%\AimSync\config.json` (Windows) or `/data/config.json` (Pi Docker) |
| Update downloads | `%APPDATA%\AimSync\updates\` |
| App log | `%APPDATA%\AimSync\aimsync.log` |

---

## Related

- [Global settings](Global-Settings)
- [Game Engine](Game-Engine)
- [Configuration](Configuration)
