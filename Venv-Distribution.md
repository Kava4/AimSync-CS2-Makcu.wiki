# Venv distribution

Run AimSync from source with a local Python virtualenv (developers and advanced users).

---

## Setup

```bat
git clone -b Beta https://github.com/Kava4/AimSync.git
cd AimSync
scripts\install.bat
scripts\run.bat
```

`scripts\install.bat` creates `.venv` and installs `requirements.txt` (Flask + makcu).

---

## vs frozen `.exe`

| | venv | exe |
|---|------|-----|
| Download size | Small (source) | ~50–120 MB |
| System Python | Required | Not required |
| Dependencies | `pip install -r requirements.txt` | Bundled |
| Updates | `git pull` + reinstall | In-app or new release |

For end users, the **exe** from [Releases](https://github.com/Kava4/AimSync/releases) is recommended.

---

## Dual-PC summary

| Machine | Role |
|---------|------|
| AimSync PC or Pi | `scripts\run.bat` or Docker |
| Gaming PC | CS2 + mouse via Makcu |

Config: `%APPDATA%\AimSync\config.json`

---

## Related

- [Installation](Installation)
- [Developer setup](Developer-Setup)
