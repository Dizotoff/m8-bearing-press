# Instructions for AI assistants

This repo is a DIY bicycle bearing/bushing press built from M8 threaded rod and
3D-printed drifts. If the user needs a part that is not in the repo, your job is to turn
their measurements into a printable OBJ with `tools/make_drift.py`, not to model by hand.

## How the press works

```
Knob → Washer → Part A → [workpiece] → Part B → Washer → Nut
 ↑_______________________ M8 rod _______________________↑
```

Hold the knob and turn the nut with a 13 mm spanner. This pulls Part A and Part B together.
Every job uses one of three setups. Identify which one the user needs before designing anything.

| Job                               | Part A (push side)                                                     | Part B (support side)                                                                       |
| --------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Press in** a bearing or bushing | **Drift**, see [Press-in drift](#press-in-drift)                       | Washer or drift supporting the workpiece                                                    |
| **Press out** a bushing/bearing   | **Pusher**: pilot step that enters the bore and pushes the part's wall | **Receiver cup**: tube whose bore is larger than the part's OD so the part can exit into it |
| **Seat** on an axle or shaft      | Over-axle adapter (see `over-axle-adapters/`)                          | Drift or washer                                                                             |

## Ask the user for these measurements (calipers, mm)

Do not guess dimensions. Get:

1. **Part OD** (bearing or bushing outer diameter)
2. **Part ID** (inner diameter)
3. **Part width/length**
4. **Housing bore** (the hole the part sits in; often equal to the part OD)
5. **Outside diameter of the housing face** around the bore (what a cup sits on)

If they have a part number (e.g. bearing `6902` = 15 × 28 × 7 mm), look up the
nominal size, but still ask them to confirm with calipers. Worn parts measure
differently from new ones.

## Design rules

### Press-in drift

Same design as the drifts in `bearing-drifts/`:

- **Face**: Ø = part OD − 0.2 mm, 7 mm tall. It presses both races evenly. Never push
  only on the inner race when pressing into a housing.
- **Centring pilot**: Ø = part ID − 0.2 mm, 5 mm tall (no taller than the part width).
  Steps: `--step FACE_D:7 --step PILOT_D:5`.
- If the part ID is under 12 mm, the pilot wall would be under 1.5 mm. Skip the pilot
  and use one flat 8 mm step, like `bearing-drifts/6000.obj`.
- To install flush with the housing face, use a flat face **larger** than the bore,
  so it stops on the housing.

### Pusher (press-out, push side)

- **Pilot diameter** = housing bore − 0.6 to 0.8 mm. It must enter the bore freely
  but cover as much of the part's wall as possible. It must be larger than the part ID.
- **Pilot height** = part width + 1 to 2 mm, so the part is pushed fully out. If the
  part sits below the housing face, add that depth.
- **Flange**: diameter ≥ pilot + 6 mm, height 5–6 mm. It spreads the washer load.
- Steps: `--step FLANGE_D:FLANGE_H --step PILOT_D:PILOT_H`.

### Receiver cup (press-out, support side)

- **Bore** = part OD + 1.5 to 2 mm (the part must drop through freely).
- **OD** = at least the housing face diameter, so it sits flat on the face, not on an edge.
- **Height** = part width + 8 mm or more (room for the part plus margin).
- Single step with a custom bore: `--step OD:HEIGHT --bore BORE`.
- Check the existing axle spacers first. `spacers/speed-spacer-15x*`, `-17x*` and `-20x*`
  have 15, 17 and 20 mm bores, a 23.8–25.8 mm OD and are 25 or 35 mm tall. By the bore
  rule they take parts up to 13.5, 15.5 and 18.5 mm OD.

### General

- Default bore is 8.5 mm (M8 rod clearance). Use a larger bore only for receiver cups
  and parts that slide over an axle.
- Walls (step radius − bore radius) should be ≥ 2 mm. A press-in drift's centring pilot
  carries no load and can go down to 1.5 mm. The script warns below 1 mm.
- Print settings for pushers and cups: PETG, **100% infill**, 4 perimeters, 0.2 mm layers.
  Press-in drifts use the README settings (50% infill).

## Generate the file

```bash
python3 tools/make_drift.py --step <D>:<H> [--step <D>:<H> ...] [--bore <mm>] \
    --name "<what it is for>" -o custom/<descriptive-name>.obj
```

- Steps are `DIAMETER:HEIGHT` in mm, listed from the bed up. Put the largest step first.
- Needs only Python 3.8+. The script prints height, max diameter, bore and volume.
  Check these against the user's measurements before handing the file over.
- Save parts in `custom/` (the script creates the folder). Name files by what they fit,
  e.g. `du-bushing-pusher.obj`, `receiver-17x26x25.obj`.
- If the part is generally useful and the user has confirmed it fits a real part, list it
  under "Custom parts" in README.md.

## Safety notes to pass on to the user

- Keep the press square. Check that the cup is centred on the housing face before tightening.
- Do not clamp suspension parts by the air can or damper body.
- If the nut gets very hard to turn, stop.
- A new bushing should need real force to press in. If it slides in easily, the housing
  is worn and needs professional repair.
