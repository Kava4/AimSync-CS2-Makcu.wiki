# Configuration

Settings persist in `config.json`.

---

## File location

**Windows:**

```
%APPDATA%\AimSync\config.json
```

**Pi Docker:** volume `aimsync-data` → `/data/config.json`

Defaults defined in `app/core/config.py` (`DEFAULTS`).

---

## Recoil keys

| Key | Default | Description |
|-----|---------|-------------|
| `recoil_enabled` | `false` | Master switch |
| `recoil_keybind` | `M4` | Toggle hotkey |
| `recoil_mode` | `CS2` | Game mode |
| `mouse_input_method` | `makcu` | `makcu` or `win32` (dev) |
| `recoil_require_rmb` | `false` | Require right-click |
| `recoil_randomisation` | `false` | Jitter |
| `recoil_x_control` / `recoil_y_control` | `100` | Scale % |
| `recoil_cs2_settings` | object | Active weapon + sensitivity |
| `shutdown_on_app_stop` | `false` | Shut down Windows on exit |
| `cloud_username` | `Anonymous` | Display name for cloud pattern share |

---

## Paths on disk

| Data | Path |
|------|------|
| Updates | `%APPDATA%\AimSync\updates\` |
| Log | `%APPDATA%\AimSync\aimsync.log` |

---

## Related

- [Global settings](Global-Settings)
- [Game Engine](Game-Engine)
