# Build the Press

Build a hub bearing press from off-the-shelf parts. You need one M8 rod with a star knob on each end.

The example products are from Finnish stores (K-Rauta, Motonet). Any parts that match the spec column will work.

---

## Parts

| #   | Part                   | Qty needed | Spec                          | Example product (Finland)                     | Price               | Link                                                                                         |
| --- | ---------------------- | ---------- | ----------------------------- | --------------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------- |
| 1   | Threaded rod           | 1 × 1 m    | M8, steel, class 8.8          | Motonet Kierretanko 8.8 M8 1 m                | 2,99 €              | [Link](https://www.motonet.fi/tuote/kierretanko-88-m8-1-m?product=40-11892&variant=88-0078)  |
| 2   | Star knob nuts         | 2          | M8 internal thread            | K-Rauta Tähtinuppi mutteri Suki Zn M8         | 7,90 € (2 × 3,95 €) | [Link](https://www.k-rauta.fi/tuote/tahtinuppi-mutteri-suki-zn-m8-musta/4032526742788)       |
| 3   | Large washers          | 2          | M8, DIN 9021 (8.4 × 24 mm)    | K-Rauta Korilaatta DIN 9021 A2 M8 10 kpl      | 3,49 €              | [Link](https://www.k-rauta.fi/tuote/korilaatta-din-9021-a2-m8-10kpl/6438313204985)           |
| 4   | Hex nuts (optional)    | 2          | M8, DIN 934                   | K-Rauta Kuusiomutteri DIN 934 A2-70 M8 10 kpl | 2,99 €              | [Link](https://www.k-rauta.fi/tuote/kuusiomutteri-prof-din-934-a2-70-m8-10kpl/6438313204817) |

**Total: ~14 € (~17 € with the optional lock nuts).**

Washers and nuts come in packs of 10, so you'll have spares. The 1 m rod gives you a spare piece too.

---

## Tools

- Hacksaw or angle grinder (only to cut the rod)
- File or deburring tool
- 13 mm wrench (only for the optional lock nuts)

---

## Assembly

### 1. Print adapters

Print only the parts you need for the current job. These parts have an 8.5 mm hole and fit on the rod:

- The bearing drift for your bearing (from `bearing-drifts/`)
- `spacers/speed-spacer-30mm.obj`
- `spacers/linkage-standoff-20mm.obj`
- `spacers/linkage-standoff-30mm.obj`

### 2. Cut the rod

Cut two pieces of **300–350 mm**: one for the press and one spare.

Tip: thread a nut onto the rod before you cut. After cutting, unscrew the nut over the cut end to clean up the thread. Then file the end smooth.

### 3. Assemble the press

```
Knob → Washer → Drift/Spacer → [Hub] → Drift/Spacer → Washer → Knob
                  ↑_______________ M8 rod _______________↑
```

1. Thread a knob onto one end of the rod and slide on a washer.
2. Slide on the drift or spacer for the far side, then push the rod through the hub or frame.
3. On the near side, add the second drift or spacer, a washer, and the second knob.
4. Check that each drift sits square on its bearing.
5. Tighten the knobs evenly until the bearing seats.

### Optional lock nut

Want to turn only one knob? Thread an M8 nut onto the rod behind the other knob and tighten it against the knob. This locks that knob in place.
