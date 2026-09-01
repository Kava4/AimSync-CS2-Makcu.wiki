# Raspberry Pi — recoil only (Docker + Makcu)

Run AimSync **recoil + web UI** on a Raspberry Pi 4/5 (64-bit) with the **Makcu** plugged into the Pi instead of a second Windows PC.

## What you need

| Item | Notes |
|------|--------|
| Raspberry Pi 4 or 5 | 64-bit Raspberry Pi OS (Bookworm) |
| Docker + Compose | `curl -fsSL https://get.docker.com \| sh` |
| Makcu | USB into the Pi (direct port, not a cheap hub) |
| Game PC | CS2 + gaming mouse wired through Makcu as usual |

No Windows drivers on the Pi. Makcu speaks **USB-serial (CH343, VID:PID `1A86:55D3`)**. Modern Pi OS usually already has `ch341` / `cdc_acm`.

## Wiring

```text
[Gaming PC]  CS2 + gaming mouse
      │
      ▼  Makcu cable path
[Makcu USB] ──► [Raspberry Pi] AimSync Docker (:5000)
                      ▲
                      │ browser
              phone / LAN PC → http://<pi-ip>:5000
```

## Setup

1. Clone or copy this repo onto the Pi.
2. Plug in Makcu, then check the device:

```bash
lsusb | grep -i 1a86
ls -l /dev/ttyUSB* /dev/ttyACM*
dmesg | tail
```

3. Edit `docker-compose.yml` if needed — set `devices:` to the real path (e.g. `/dev/ttyACM0:/dev/ttyACM0`).
4. Build and start:

```bash
docker compose up -d --build
```

5. Open the hub: `http://<pi-ip>:5000`  
   Config persists in Docker volume `aimsync-data` (`/data` in the container).

6. **Optional — Homepage dashboard:** `python scripts/pi/configure_homepage.py` (see [homepage-aimsync.yaml](../docker/homepage-aimsync.yaml)).

## Environment

| Variable | Default | Meaning |
|----------|---------|---------|
| `AIMSYNC_DOCKER` | `1` | Headless Docker mode |
| `AIMSYNC_HEADLESS` | `1` | No browser / no tkinter |
| `AIMSYNC_RECOIL_ONLY` | `1` | Lighter Pi UI (no Windows-only settings) |
| `AIMSYNC_CONFIG_DIR` | `/data` | Config JSON location |
| `AIMSYNC_MAKCU_DEVICE` | auto | e.g. `/dev/ttyUSB0` if auto-detect fails |

The entrypoint tries to find VID `1A86` / PID `55D3` automatically when `AIMSYNC_MAKCU_DEVICE` is unset.

## Troubleshooting

**No `/dev/ttyUSB*`**
- Re-seat the cable; try another USB port on the Pi.
- `dmesg` should mention `ch341` / `ch343` / `cdc_acm`.
- Rare on old kernels: install/load a CH34x module.

**Container starts but Status = Disconnected**
- Wrong device mapping in compose — update `devices:` and recreate:  
  `docker compose up -d --force-recreate`
- Or set `AIMSYNC_MAKCU_DEVICE=/dev/ttyUSB0` under `environment:`.

**Permission denied on serial**
- Compose already adds `group_add: dialout`. If you run Python on the host instead of Docker:  
  `sudo usermod -aG dialout $USER` then re-login.

**Port already in use**
- Change host mapping: `"5001:5000"`.

**Portainer shows no published port / no quick link**
- Use bridge mode with `ports: "5000:5000"` (default in `docker-compose.yml`). Open `http://<pi-ip>:5000` or click the Portainer port link.

**Logs**

```bash
docker compose logs -f aimsync
```

## Scope

Included: Dashboard, Game Engine (weapons / sensitivity), Makcu recoil.  
Excluded on Pi: randomisation, in-app updates, Win32 mouse, Windows shutdown-on-stop.
