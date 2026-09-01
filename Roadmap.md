# Roadmap

AimSync is **recoil + Makcu + web UI**. Vision AI / NDI were removed from the product (2026).

---

## Done

| Area | Status | Notes |
|------|--------|-------|
| Web hub UI | **Done** | Dashboard + Game Engine |
| CS2 recoil profiles | **Done** | CT/T weapons, sensitivity scaling |
| Makcu HID | **Done** | Dual-PC movement |
| Slim Windows exe | **Done** | ~50–120 MB onefile |
| Pi Docker profile | **Done** | Recoil-only, headless |
| In-app updates | **Done** | GitHub Releases (Windows) |
| Homepage card helper | **Done** | `scripts/pi/configure_homepage.py` |

---

## In progress / planned

| Item | Priority | Notes |
|------|----------|-------|
| More games | Medium | Beyond CS2 profiles |
| Pattern cloud sync | Low | Community recoil patterns |
| Mobile UX polish | Low | Hub sidebar on phone |
| Auto weapon detect | Low | From game state / binds |

---

## Removed (won't return in this repo)

- Vision AI / YOLO / NDI capture
- AI runtime bootstrap (embeddable Python)
- Full offline AI exe (~GB)
- AI premium / free quota gating

---

## Related

- [Architecture](Architecture)
- [Developer setup](Developer-Setup)
