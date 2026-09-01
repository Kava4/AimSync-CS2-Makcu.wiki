# Architecture

High-level module map (2026 rebuild — recoil + Makcu + web UI).

---

## Process model

```
main.py
  └── app/web/runner.py
        ├── Flask (web/app.py)       → browser UI + REST API
        └── Recoil worker thread     → CS2 spray via Makcu
```

Single-instance mutex: `AimSync_Rebuild_v1`

---

## Layout

```
AimSync/
├── main.py
├── app/
│   ├── core/          # config, cloud, licensing, updates, feature flags
│   ├── makcu/         # HID manager
│   ├── recoil/        # CS2 recoil engine + weapon data (sealed)
│   ├── runtime/       # recoil_worker
│   └── web/           # runner (Flask + workers)
├── web/
│   ├── app.py         # Flask routes
│   ├── routes/        # recoil, updates, support, projects
│   ├── templates/     # index.html, hub sidebar
│   └── static/        # CSS, logos, hotkey JS
├── scripts/
│   ├── windows/       # run, install, build (Win)
│   └── pi/            # deploy, Homepage helpers
├── tests/
├── wiki/
├── Dockerfile         # Pi image
└── release/           # version.json, app-config.json
```

Two deployments: **Windows** (`requirements.txt`, exe) and **Pi** (`requirements-pi.txt`, Docker).

---

## Recoil path

```
config.json → app/recoil/engine.py → Makcu move(dx, dy)
```

CS2 weapon profiles in sealed `app/recoil/` + `%APPDATA%\AimSync\config.json`.

---

## Config

`app/core/config.py` — `DEFAULTS` merged into user `config.json`.

---

## UI

- **Tailwind CSS** + **HTMX** + vanilla JS
- Tabs: Dashboard · Game Engine (CS2)
- Templates: `web/templates/`

---

## Remote config & updates

- `release/app-config.json` on GitHub — optional remote flags
- GitHub Releases — in-app update check (`app/core/updates.py`)
