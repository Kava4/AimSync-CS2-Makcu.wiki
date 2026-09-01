# Troubleshooting

---

## Install & startup

| Symptom | Fix |
|---------|-----|
| Python not found (venv path) | Install Python 3.10+ with **Add to PATH**, or use the exe |
| `scripts\install.bat` fails | Read error output; ensure pip can reach PyPI |
| Port 5000 in use | Close other AimSync instances |
| Dashboard won't open | Check firewall; use `http://127.0.0.1:5000` |

---

## Makcu

| Symptom | Fix |
|---------|-----|
| Disconnected | USB cable, driver, close other Makcu tools |
| No movement | Input method = **Hardware**; master switch on |
| Wrong mouse buttons | Only one app may hold Makcu COM port |

---

## Recoil

| Symptom | Fix |
|---------|-----|
| No compensation | Master on + hotkey held + correct weapon |
| Pattern wrong scale | Match CS2 sensitivity in Game Engine |

---

## Pi Docker

| Symptom | Fix |
|---------|-----|
| Wrong LAN IP in sidebar | Set `AIMSYNC_LAN_IP` in `docker-compose.yml` |
| Can't reach from phone | Same Wi‑Fi; use `http://<pi-ip>:5000` |
| Container won't start | `docker compose logs aimsync-recoil` |

---

## Logs

**Windows:**

```
%APPDATA%\AimSync\aimsync.log
```

**Pi:**

```bash
docker compose logs -f aimsync-recoil
```

---

## Verify dev stack

```bat
.venv\Scripts\python.exe scripts\verify_build_stack.py
.venv\Scripts\python.exe -m pytest tests\
```
