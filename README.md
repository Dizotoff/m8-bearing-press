# DIY Bearing Press

A press for fitting bearings and bushings in hubs, bottom brackets, frames and suspension,
and for pushing out bushings. It's an M8 threaded rod with a knob, a nut and 3D-printed
adapters.

**The box holds the press (two rods, a knob, two washers and a nut) and the adapters people
have used so far.** If the part you need isn't there, [print it](#print-a-missing-part).
After the job, put it in the box if it's still in good shape.

You also need a **13 mm spanner**. Use one from the workshop; it's not in the box.

---

## Safety

- Check that the parts are square and centred before you tighten.
- If the nut gets very hard to turn before the part is in place, stop and check the alignment.
- Don't clamp suspension parts by the air can or damper body.
- Don't use cracked or squashed printed parts. Print a new one.

---

## Press a bearing in

1. **Identify the bearing.** Read the number on its seal: `6902-2RS` → drift `6902`,
   `15267` (15 × 26 × 7 mm) → drift `1526`. `61902` is the same as `6902`. Ignore letters
   like MR, 2RS and LLU. No number? Measure the inner and outer diameter and look it up in
   [Drift sizes](#drift-sizes).
2. **Get the drift** with that number engraved on it.
3. **Pick the rod**: 300 mm for hubs and bottom brackets, 150 mm for shocks and linkages.
   Put the knob and one washer on one end, nothing else.
4. **Slide the drift onto the rod**, narrow step facing away from the knob, and put the
   bearing on it.
5. **Push the rod through the hub or frame.** On the other side, add the drift for the
   bearing there, then the washer and nut. If that seat is still empty, put its new bearing
   on the drift and press both at once. If there's no bearing on that side, use any part
   that sits flat on it.

   ```
   Knob → Washer → Drift → Bearing → [Hub] → Drift → Washer → Nut
   ```

6. **Check** that the bearing sits straight in its seat.
7. **Hold the knob and turn the nut** with the spanner. Stop as soon as the nut suddenly gets
   hard to turn: the bearing is seated, and more force damages it.
8. **Put the press back together** (knob, two washers, nut). Put adapters that are still in
   good shape in the box.

**Bushing:** same steps, but use a flat part wider than the bore on both sides (a washer or
`speed-spacer-30mm`), so the bushing stops flush with the housing.

---

## Press a part out

This works when the part can be pushed straight through its housing, like a bushing in a
shock eyelet. Hub and bottom bracket bearings that sit against a shoulder can't be pressed
out with this press. A bearing that has been pressed out is scrap.

1. **Measure** the part (outer diameter, inner diameter, width), the housing bore, and the
   outer diameter of the flat face around the bore (the cup has to sit flat on it).
2. **Get a pusher and a receiver cup.** The pusher's narrow step goes into the housing and
   pushes the part. The cup sits flat on the other side and catches the part. An axle spacer
   with a hole at least 1.5 mm larger than the part works as a cup. Make anything missing
   with the [part generator](#make-a-new-part).
3. **Build the stack:**

   ```
   Knob → Washer → Pusher → [Housing] → Cup → Washer → Nut
   ```

4. **Hold the knob and turn the nut** until the part drops into the cup.

---

## Which part do I need?

- **Drift** (`bearing-drifts/`): presses a bearing in by its whole face. Most have a narrow
  step that centres the bearing; `6000` and `6900` are flat.
- **Over-axle adapter** (`over-axle-adapters/`): presses a bearing in when an axle already
  goes through it. It slides over the axle. Made for 6000–6003, 6802–6804 and 6901–6903.
- **Rod spacer** (`spacers/speed-spacer-30mm`, `spacers/linkage-standoff-*`): a tube on the
  rod. Use it to fill rod length or to reach a bearing deep in a frame. Put it behind a
  drift, never directly on a bearing.
- **Axle spacer** (`spacers/speed-spacer-15x*`, `-17x*`, `-20x*`): a tube with a 15, 17 or
  20 mm hole that fits over an axle. Also works as a receiver cup.
- **Pusher** and **receiver cup**: for pressing parts out. Not in the repo; make them with
  the [part generator](#make-a-new-part).

### Drift sizes

Find the bearing's inner diameter, then its outer diameter (in brackets), in mm:

| Inner Ø | Drift (outer Ø)                                    |
| ------- | -------------------------------------------------- |
| 10      | `6900` (22), `6000` (26)                           |
| 12      | `6801` (21), `6901` (24), `6001` (28)              |
| 15      | `6802` (24), `1526` (26), `6902` (28), `6002` (32) |
| 17      | `6803` (26), `1728` (28), `6903` (30), `6003` (35) |
| 20      | `6804` (32), `6904` (37)                           |
| 24      | `2437` (37)                                        |
| 25      | `6805` (37)                                        |
| 27.5    | `27537` (37)                                       |
| 30      | `6806` (42)                                        |

SRAM bottom brackets: `dub` (DUB) and `gxp-left` (GXP, left side).

---

## Print a missing part

1. Find the file in this repo (see [Which part do I need?](#which-part-do-i-need)).
2. Open it on GitHub and click **Download raw file**.
3. Print in PETG with 0.2 mm layers, largest face down:
   - drifts, adapters and spacers: 3–4 perimeters, 50 % infill
   - pushers and receiver cups: 4 perimeters, 100 % infill

### Make a new part

`tools/make_drift.py` turns caliper measurements into a printable OBJ. On a computer,
download the repo (**Code → Download ZIP** on GitHub) and run it from the unzipped folder.
It needs only Python 3.8+. For example, this pusher has a 22 mm wide, 6 mm tall flange on
the bed and a 14.2 mm wide, 14 mm tall step on top:

```bash
python3 tools/make_drift.py --step 22:6 --step 14.2:14 --name "DU bushing pusher" -o custom/du-bushing-pusher.obj
```

Each `--step` is `DIAMETER:HEIGHT` in mm, from the bed up. The hole is 8.5 mm for the rod
unless you set `--bore`. Design rules are in [AGENTS.md](./AGENTS.md). You can also give an
AI assistant this repo and your measurements.

Generated parts have no engraved label. Write the size on them with a marker before you put
them in the box.

---

## About this design

- A DIY alternative to the [WheelsMFG Hub Bearing Press Essential Kit](https://www.wheelsmfg.com/products/hub-bearing-press-essential-kit).
- The printed parts are a modified version of the
  [Printables bicycle bearing press set](https://printables.com/model/609419-bicycle-bearing-press-set)
  by Jurre Vijn. The originals have a 10 mm hole for the WheelsMFG press. We rebuilt the hole
  in the drifts and rod spacers as a clean 8.5 mm cylinder for M8 rod. Outer diameters and
  engraved labels are unchanged.
- To build the press or replace lost hardware, see [BUILD.md](./BUILD.md).

## License

Original models by **Jurre Vijn**, licensed under **CC BY-NC 4.0**.
