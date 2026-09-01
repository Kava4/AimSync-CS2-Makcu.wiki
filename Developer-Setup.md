# Developer setup

Clone [Kava4/AimSync](https://github.com/Kava4/AimSync) (branch **Beta**).

---

## Prerequisites

- Windows 10/11 (or Linux for Pi deploy scripts)
- Python 3.10+ (3.12 recommended)
- Makcu device (hardware tests)

---

## Run from source

```bat
scripts\install.bat
scripts\run_dev.bat
```

Production (Makcu):

```bat
scripts\run.bat
```

Tests:

```bat
.venv\Scripts\python.exe -m pytest tests\
```

Config & logs: `%APPDATA%\AimSync\`

---

## Project layout

See [Architecture](Architecture).

---

## Build exe (maintainer)

```bat
scripts\create_build_venv.bat
scripts\build_app.bat
scripts\package_release.bat
```

Debug console build: `scripts\build_debug.bat`

Output: `dist\AimSync.exe`

---

## Pi deploy

```bash
python scripts/deploy_pi.py --host <pi-ip>
```

See [Raspberry Pi (Docker)](Raspberry-Pi).

---

## Publish release

1. Bump `release/version.json`
2. Build + `scripts\package_release.bat`
3. Create GitHub Release with tag `vX.Y.Z`
4. Attach `AimSync.exe` or zip

Wiki auto-syncs from `wiki/` on push (`.github/workflows/wiki-sync.yml`).

---

## Related

- [Architecture](Architecture)
- [Local API](Local-API)
