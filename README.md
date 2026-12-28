# DIY Bearing Press Kit

3D-printable adapters and build instructions for a **DIY bicycle hub bearing press**.

---

## What it is

A bearing press installs and removes cartridge bearings and bushings in hubs, bottom brackets, and suspension linkages.

The press is a DIY-built alternative to the **[WheelsMFG Hub Bearing Press Essential Kit](https://www.wheelsmfg.com/products/hub-bearing-press-essential-kit)**.

The printed parts are a **modified version** of **[Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)** by Jurre Vijn (CC BY-NC 4.0).

### Why this design?

**Print only what you need, when you need it.**

- Print only the adapters for the current job. Keep the ones in good condition in the press box.
- If an adapter breaks or wears out, print a new one.
- If you lose or bend the metal hardware, buy new parts at any hardware store. See [BUILD.md](./BUILD.md).

### Modification

The original drifts and rod spacers have a **10 mm** hole sized for a **3/8" rod (9.525 mm)**. We rebuilt that hole as a clean **8.5 mm** cylinder so the parts fit standard European **M8 threaded rod**. The outer diameters and engraved labels are unchanged.

---

## How it works

One M8 rod passes through the hub with a printed part on each side, then a washer. The rod has a star knob on one end and a nut on the other. Hold the knob and turn the nut with a 13 mm spanner. This pulls the printed parts together and presses the bearing in. To press a part out, use a pusher on one side and a receiver cup on the other.

```
Knob → Washer → Drift → [Hub] → Drift/Spacer → Washer → Nut
 ↑_____________________ M8 rod _____________________↑
```

---

## Files

| Folder                | Contents                                   | Hole                          |
| --------------------- | ------------------------------------------ | ----------------------------- |
| `bearing-drifts/`     | 21 drifts for common bearings              | 8.5 mm (fits rod)             |
| `over-axle-adapters/` | 10 adapters that slide over the axle       | 10–20 mm (fits axle, not rod) |
| `spacers/`            | Rod spacers and axle spacers               | Mixed, see below              |
| `tools/`              | `make_drift.py` generator for custom parts | n/a                           |

### Rod spacers (8.5 mm hole)

- `spacers/speed-spacer-30mm.obj`
- `spacers/linkage-standoff-20mm.obj`
- `spacers/linkage-standoff-30mm.obj`

### Axle spacers (axle-size hole, too loose for the rod)

These also work as receiver cups when you press parts out.

- `spacers/speed-spacer-15x*.obj` (15 mm hole)
- `spacers/speed-spacer-17x*.obj` (17 mm hole)
- `spacers/speed-spacer-20x*.obj` (20 mm hole)

---

## Printing parts

**Match the file name to the bearing:**

- `6000.obj` → 6000 bearing; `6802.obj` → 6802 bearing
- `1526.obj` → 15 × 26 mm bearing; `27537.obj` → 27.5 × 37 mm bearing
- `dub.obj` → SRAM DUB; `gxp-left.obj` → SRAM GXP, left side

### 3D-print settings

- **Material:** PETG
- **Infill:** 50 % (100 % for pushers and receiver cups)
- **Perimeters:** 3–4
- **Layer height:** 0.2 mm
- **Orientation:** Flat on the bed, largest face down

---

## Custom parts

Need a part that isn't here, like a pusher for a shock bushing or a receiver cup? Generate it from your caliper measurements:

```bash
python3 tools/make_drift.py --step 22:6 --step 14.2:14 --name "DU bushing pusher" -o custom/du-bushing-pusher.obj
```

Steps are listed from the print bed up, as `DIAMETER:HEIGHT` in mm. The default bore is 8.5 mm for M8 rod. Design rules are in [AGENTS.md](./AGENTS.md). You can also point an AI assistant at that file and give it your measurements.

---

## License

Original models by **Jurre Vijn**, licensed under **CC BY-NC 4.0**.  
Original: [Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)
