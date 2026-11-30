# Assemble a New Press from K-Rauta

Build a replacement **WheelsMFG-style hub bearing press** from off-the-shelf parts.

---

## Parts

| #   | Part                   | Qty | Recommended product                           | Price   | Link                                                                                         |
| --- | ---------------------- | --- | --------------------------------------------- | ------- | -------------------------------------------------------------------------------------------- |
| 1   | Threaded rod M8        | 1 m | Motonet Kierretanko 8.8 M8 1 m                | 2,99 €  | [Link](https://www.motonet.fi/tuote/kierretanko-88-m8-1-m?product=40-11892&variant=88-0078)  |
| 2   | Star knobs M8          | 4   | K-Rauta Tähtinuppi mutteri Suki Zn M8         | 15,80 € | [Link](https://www.k-rauta.fi/tuote/tahtinuppi-mutteri-suki-zn-m8-musta/4032526742788)       |
| 3   | Large washers M8       | 8   | K-Rauta Korilaatta DIN 9021 A2 M8 10 kpl      | 3,49 €  | [Link](https://www.k-rauta.fi/tuote/korilaatta-din-9021-a2-m8-10kpl/6438313204985)           |
| 4   | Hex nuts M8 (optional) | 8   | K-Rauta Kuusiomutteri DIN 934 A2-70 M8 10 kpl | 2,99 €  | [Link](https://www.k-rauta.fi/tuote/kuusiomutteri-prof-din-934-a2-70-m8-10kpl/6438313204817) |

**Total with optional nuts: ~22 €**

---

## Tools

- Hacksaw / angle grinder (only to cut the rod)
- File / deburring tool
- 13 mm wrenches

---

## Assembly

### 1. Print adapters

Print only the resized `.obj` files you need for the current job.

Files that can be used in the press stack:

- The bearing drift matching your bearing size (from `bearing-drifts/`)
- `spacers/speed-spacer-30mm.obj`
- `spacers/linkage-standoff-20mm.obj`
- `spacers/linkage-standoff-30mm.obj`

### 2. Cut rod

Cut the M8 rod into **two pieces of 300–350 mm**.

### 3. Assemble the press

For each of the two rods, build both ends the same way:

```
Knob → Washer → Adapter/Spacer → [Hub] → Adapter/Spacer → Washer → Knob
```

1. Thread a knob onto each end of both rods.
2. Slide on a large washer.
3. Push the rod through the printed adapters and the hub/frame.
4. Add a washer and a knob on the other side.
5. Tighten the four knobs evenly until the bearing seats.

### Optional lock nuts

If the knobs loosen during use, add an M8 nut behind each knob and tighten it against the knob as a lock nut.

---
