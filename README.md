# DIY Bearing Press Kit

3D-printable adapters and build instructions for a **DIY bicycle hub bearing press**. The press uses standard **M8 threaded rod**.

---

## What it is

A bearing press installs and removes cartridge bearings in hubs, bottom brackets, and suspension linkages.

This is a workshop-built alternative to the **[WheelsMFG Hub Bearing Press Essential Kit](https://www.wheelsmfg.com/products/hub-bearing-press-essential-kit)**.

The printed parts are a **modified version** of **[Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)** by Jurre Vijn (CC BY-NC 4.0).

### Why this design?

**Print only what you need, when you need it.**

- The repo has adapters for many common bearings. Print only the ones you need for the current job.
- If an adapter breaks or wears out, print a new one.
- If you lose or bend the metal hardware, buy new parts at any hardware store. See [BUILD.md](./BUILD.md).
- You don't need to stock a full commercial kit, and there are no proprietary parts.

### Modification

The original drifts have a **10 mm** hole sized for a **3/8" rod (9.525 mm)**. We rebuilt that hole as a clean **8.5 mm** cylinder so the drifts fit standard European **M8 threaded rod**. The outer diameters and engraved labels are unchanged.

---

## How it works

One M8 rod passes through the hub, with a printed drift on each side. Each end of the rod has a washer and a star knob. Tightening the knobs pulls the drifts together and presses the bearing into its seat.

```
  Knob → Washer → Drift → [Hub] → Drift → Washer → Knob
            ↑_______________ M8 rod _______________↑
```

---

## Files

| Folder                | Contents                                     | Hole                          |
| --------------------- | -------------------------------------------- | ----------------------------- |
| `bearing-drifts/`     | 21 drifts for common bearings                | 8.5 mm (fits rod)             |
| `over-axle-adapters/` | 10 adapters that slide over the axle         | 10–20 mm (fits axle, not rod) |
| `spacers/`            | Rod spacers and axle spacers                 | Mixed, see below              |

### Rod spacers (8.5 mm hole)

- `spacers/speed-spacer-30mm.obj`
- `spacers/linkage-standoff-20mm.obj`
- `spacers/linkage-standoff-30mm.obj`

### Axle spacers (axle-size hole, too loose for the rod)

- `spacers/speed-spacer-15x*.obj` (15 mm hole)
- `spacers/speed-spacer-17x*.obj` (17 mm hole)
- `spacers/speed-spacer-20x*.obj` (20 mm hole)

---

## Printing parts on demand

You don't need to print every adapter upfront. Print only the drift for the bearing you're pressing.

**Match the file name to the bearing:**

- `6000.obj` → 6000 bearing; `6802.obj` → 6802 bearing
- `1526.obj` → 15 × 26 mm bearing; `27537.obj` → 27.5 × 37 mm bearing
- `dub.obj` → SRAM DUB; `gxp-left.obj` → SRAM GXP, left side

### 3D-print settings

- **Material:** PETG
- **Infill:** 50 %
- **Perimeters:** 3–4
- **Layer height:** 0.2 mm
- **Orientation:** Flat on the bed

## Replacing metal hardware

If you lose or bend the rod, a knob, a washer, or a nut, buy a replacement. The parts, specs, and example product links are in [BUILD.md](./BUILD.md).

---

## Safety

- Print in **PETG with 50 % infill**.
- Don't overtighten. Stop if the knobs get hard to turn.
- Support the back of the hub so the load stays along the axle.
- Grease the M8 threads.
- Check the adapters for cracks before each use.

---

## License

Original models by **Jurre Vijn**, licensed under **CC BY-NC 4.0**.  
Original: [Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)

Changes: the holes in the drifts and rod spacers were resized from 10 mm to 8.5 mm for M8 rod.
