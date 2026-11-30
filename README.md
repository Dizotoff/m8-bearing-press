# DIY Bearing Press Kit

3D-printable adapters and build instructions for a **DIY bicycle hub bearing press**.

---

## What it is

A bearing press installs/removes cartridge bearings in hubs, bottom brackets, and suspension linkages.

This is a workshop-built alternative to the **[WheelsMFG Hub Bearing Press Essential Kit](https://www.wheelsmfg.com/products/hub-bearing-press-essential-kit)**.

The printed parts are a **modified version** of:  
**[Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)** by Jurre Vijn (CC BY-NC 4.0).

### Why this design?

**Print only what you need, when you need it.**

- The repo contains adapters for many common bearings, but you only print the ones required for your current job.
- Broken or worn adapter? **Print a replacement** on demand.
- Lost or bent metal hardware? **Buy replacements from K-Rauta** — see [ASSEMBLE_FROM_KRAUTA.md](./ASSEMBLE_FROM_KRAUTA.md).
- No need to stock a full commercial kit. No proprietary parts.

### Modification

Original files are sized for a **3/8" rod (9.525 mm)**. We resized the rod holes from **10.0 mm to ~8.5 mm** so the press uses standard European **M8 threaded rod** while keeping the adapters strong.

---

## How it works

Two M8 rods pass through the hub/frame and printed adapters. Star knobs on each end press against washers, which press against the adapters. Tightening the four knobs evenly pushes the bearing in or out.

```
  Knob → Washer → Adapter → [Hub] → Adapter → Washer → Knob
            ↑__________ Rod __________↑
```

---

## Files

| Folder                | Contents                          | Resized?              |
| --------------------- | --------------------------------- | --------------------- |
| `bearing-drifts/`     | 21 adapters for common bearings   | ✅ 8.5 mm rod hole    |
| `over-axle-adapters/` | Adapters that slide over the axle | ❌ Axle-side holes    |
| `spacers/`            | Rod spacers + hub/axle spacers    | Partially (see below) |

### Rod-ready spacers (resized)

- `spacers/speed-spacer-30mm.obj`
- `spacers/linkage-standoff-20mm.obj`
- `spacers/linkage-standoff-30mm.obj`

### Axle spacers (NOT resized — do not use on rod)

- `spacers/speed-spacer-15x*.obj` (15 mm bore)
- `spacers/speed-spacer-17x*.obj` (17 mm bore)
- `spacers/speed-spacer-20x*.obj` (20 mm bore)

---

## Printing parts on demand

You don't need to print all adapters upfront. Print only the adapter(s) needed for the specific bearing you're pressing.

**Match file name to bearing:** `6000.obj` → 6000-series bearing, `6802.obj` → 6802-series, `dub.obj` → SRAM DUB, etc.

### 3D-print settings

- **Material:** PETG
- **Infill:** 50 %
- **Perimeters:** 3–4
- **Layer height:** 0.2 mm
- **Orientation:** Flat on the bed

## Replacing metal hardware

If you lose or bend a rod, nut, washer, or knob, buy replacements from K-Rauta — exact parts and links are in [ASSEMBLE_FROM_KRAUTA.md](./ASSEMBLE_FROM_KRAUTA.md).

---

## Safety

- Print in **PETG with 50 % infill**.
- Do not overtighten — stop if it becomes hard to turn.
- Support the back side of the hub so load is axial.
- Grease the M8 threads.
- Inspect adapters for cracks before use.

---

## License

Original models by **Jurre Vijn**, licensed under **CC BY-NC 4.0**.  
Original: [Printables — Bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)
