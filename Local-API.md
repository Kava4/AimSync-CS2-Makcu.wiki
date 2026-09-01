# Local API

Flask HTTP API on port **5000**. Base URL: `http://<host>:5000`

Most UI actions use `POST` with form fields and return `204` or JSON.

---

## Health

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/health` | GET | `{ ok, recoil_only }` |

---

## Recoil — `/api/recoil`

| Route | Method | Purpose |
|-------|--------|---------|
| `/toggle` | POST | Enable/disable recoil |
| `/require_rmb` | POST | Require RMB while spraying |
| `/input_method` | POST | `makcu` / `win32` |
| `/hotkey-binding` | POST | Hotkey capture mode |
| `/randomisation` | POST | Randomisation toggle |
| `/x_control`, `/y_control` | POST | Randomisation sliders |
| `/cs2_weapon` | POST | Active CS2 weapon |
| `/cs2_sensitivity` | POST | In-game sensitivity |
| `/shutdown_on_exit_toggle` | POST | Shutdown PC on stop |
| `/makcu_status` | GET | Makcu connection for sidebar |
| `/cloud_username` | POST | Pattern share display name |

---

## Updates — `/api/updates` (Windows)

| Route | Method | Purpose |
|-------|--------|---------|
| `/status` | GET | Version + feature flags |
| `/check` | POST | Force refresh from GitHub |
| `/install` | POST | Download and apply update |

---

## Support / feedback

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/support/feedback` | POST | Send feedback |
| `/api/support/code` | POST | Submit support codes |

---

## Notes

- CORS is local-only; do not expose port 5000 to the public internet.
- Pi profile sets `RECOIL_ONLY=1` — updates and some routes are omitted.
