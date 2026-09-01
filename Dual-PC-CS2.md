# Dual-PC CS2

Two machines:

- **Gaming PC** — runs CS2
- **AimSync PC** (or **Raspberry Pi**) — runs AimSync + Makcu

No helper app on the gaming PC. Mouse movement goes through Makcu HID.

---

## AimSync PC — one-time

```bat
scripts\install.bat
```

Or download `AimSync.exe` from [Releases](https://github.com/Kava4/AimSync/releases).

---

## Every session

```bat
scripts\run.bat
```

### Web UI checklist

1. **Dashboard** → Input method: **Hardware (Makcu)**.
2. Enable master recoil switch + set hotkey (default **M4**).
3. **Game Engine** → pick weapon + match CS2 sensitivity.
4. Sidebar → Makcu **Connected**.

---

## Gaming PC

1. Run CS2 as usual (fullscreen or windowed).
2. Mouse plugs into Makcu; Makcu USB goes to AimSync PC.

---

## Test procedure

1. Hold recoil hotkey and fire — spray compensation moves via Makcu.
2. Logs: `%APPDATA%\AimSync\aimsync.log`

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Makcu disconnected | USB cable, close other Makcu tools |
| No movement | Master switch on, hotkey held, input = **Hardware** |
| Wrong scale | Match sensitivity in Game Engine |

See [Troubleshooting](Troubleshooting).
