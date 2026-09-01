# Quick Start

Five-minute checklist after [Installation](Installation).

---

## 1. Hardware

1. Connect **Makcu** to the AimSync PC (or Pi).
2. Connect the gaming mouse through Makcu (dual-PC setup).

---

## 2. Launch

**From source / venv:**

```bat
scripts\run.bat
```

**Exe:** run `AimSync.exe` from [Releases](https://github.com/Kava4/AimSync/releases).

Open the dashboard: `http://<LAN-IP>:5000`

Check the sidebar — Makcu status should show **Connected**.

---

## 3. Basic recoil

1. **Dashboard** → enable master switch.
2. Set hotkey (default **M4**).
3. **Recoil** tab → Input method: **Hardware (Makcu)**.

---

## 4. CS2 Game Engine

1. Open **Game Engine** (CS2).
2. Select weapon (e.g. AK-47).
3. Set in-game sensitivity to match your CS2 settings.
4. Test in-game with hotkey held.

---

## Scripts cheat sheet

| Task | Command |
|------|---------|
| Install once (venv) | `scripts\install.bat` |
| Run (venv) | `scripts\run.bat` |
| Dev run | `scripts\run_dev.bat` |

---

## Related

- [Dual-PC CS2](Dual-PC-CS2)
- [Troubleshooting](Troubleshooting)
