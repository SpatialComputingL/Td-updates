---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: CALC.tox
readme: "[[CALC-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
updated: 2026-12-04
---
## CALC.tox
**Layer:** spatial logic
**In:** 2 [POPs](https://docs.derivative.ca/POP) (point or shape), or [CHOPs](https://docs.derivative.ca/CHOP) (points)
**Out:** 1 CHOP

Also in this note: the body-direction calculations `CALC_normal_and_angle` and `CALC_direction_3d`, and `CALC_xyz_to_uv`, which finds where a point in the room lands in the 360 panorama and on the floor image.

CALC measures how two spatial entities relate to each other: two points, a point and a shape, or two shapes. It reduces that relation to one control signal. Four measurements are available: centre-to-centre distance, signed distance to a surface, an inside/outside test, and a smooth fade between two concentric spheres. Together these are enough for most body-to-object interactions in the lab, such as proximity, entering a zone, and gradual transitions. They come from a single component with one predictable output.

## Role in the setup

CALC turns geometry into control data. A typical setup has a tracked joint from [[Azure Kinect sensors]] on input 1 and a [[Virtual objects]] on input 2. The resulting CHOP drives any parameter: the opacity of a projected layer, the gain of a sound, the state of a scene.

## Technical specification

Let *A* be input 1 and *B* be input 2.

- **Distance between points.** The [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between the centres of *A* and *B*:
  `center_dist = ‖c_A − c_B‖` (metres).
- **Distance between shapes.** The distance from *A* to the surface of *B*, or between the surfaces of *A* and *B*. The result is **signed**: positive outside, negative inside. This works for every closed shape. For boxes and cylinders, the distance is measured outward from the shape's centre, so values near edges and corners are slightly larger than the true Euclidean surface distance.
- **In or outside of a shape.** A binary containment test: `inside = 1` if *A* is inside *B*, otherwise `0`.
- **Fade to sphere.** A continuous value between the inner sphere (radius r_in) and the outer shell (radius r_out) of a sphere-type virtual object. It is `1` inside r_in, `0` beyond r_out, and changes smoothly in between. This makes a soft, non-binary interaction zone. It requires *B* to be a sphere with *Outer shell* turned on.
- **One calculation at a time.** Only one calculation can be on. The others are greyed out. This keeps the output unambiguous and keeps the GPU/CPU cost per instance predictable. For several measurements, use several CALC instances in parallel.
- **POP inputs.** Both inputs are POPs, so the calculations work directly on the GPU-side geometry from [[Virtual objects]]. A single tracked joint counts as a one-point POP.
- **CHOP inputs.** With *Chop/Pop* on, both inputs are CHOPs with `tx ty tz`, read as points. Points have no shape, so only *Distance between points* runs; the other calculations grey out and return when switched back.

## Parameters

| Parameter | Function |
|---|---|
| Distance between points | distance between the centres of both inputs |
| Distance between shapes | signed distance to the surface of the shape(s) |
| In or outside of a shape | containment test: is input 1 inside input 2 |
| Fade to sphere | smooth value between inner sphere and outer shell |

## Outputs

| Channel | Unit / range | Meaning |
|---|---|---|
| `center_dist` | metres, ≥ 0 | distance between the centres |
| `shell_dist` | metres; negative = inside | signed distance to the surface |
| `inside` | 0 / 1 | containment |
| `fade` | 0 … 1 | 1 inside the inner sphere, 0 outside the outer shell |

## Limitations and expected behaviour

- **Fade to sphere greyed out:** input 2 is not a sphere with Outer shell on.
- **Wrong distances:** the shape is not closed (it has an open side).
- **Box or cylinder distances slightly too large near edges and corners:** this comes from measuring outward from the centre (see above).
- **Yellow warning inside the component when a point is on input 1:** harmless.
- **Raw tracking noise passes straight through.** For stable triggers, smooth the joint input, or add [hysteresis](https://en.wikipedia.org/wiki/Hysteresis) to the `inside` output.

## Body direction

Two further calculations turn tracked joints into the direction a body faces. They feed [[360 navigation]].

### CALC_normal_and_angle (released)

**In:** two points (POPs, or CHOPs with `tx ty tz`), e.g. the left and right shoulder
**Out:** `degrees`, 0 to 360

The direction in the XZ plane at right angles to the line between the two points. *Rotate starting point* shifts forward. Without points it simulates a body (*Mode* Still or Spin, with *Jitter* and *Drop-out* like a live sensor), so it can be tested at home; *Source in use* shows `sensor` or `test`.

- **Forward and backward swapped:** swap the inputs, or add 180.
- **Test values although one point is wired:** both inputs need a point.

### CALC_direction_3d (released, work in progress)

**In:** three points (left, right, above)
**Out:** left/right and up/down in degrees

The three-point version adds tilt, which lets the view in [[360 navigation]] look up and down with the body (*Enable Pitch*). *Flip Facing* turns the direction round (third point below the pair, or left and right swapped), *Rotate starting point* and *Tilt starting point* add to left/right and up/down, and *Status* names what is missing. With nothing wired, a test body follows the mouse, two sliders or a slow spin. Outputs: `degrees`, `pitch`, the facing vector `nx ny nz`, the centre `cx cy cz`, and `valid`, `tracked`, `simulated`. In `collection_base.toe` beside CALC_normal_and_angle (README `info_CALC_direction_3d`). In the lab release since December 2026; not yet tested in the lab.

## Room to image: CALC_xyz_to_uv (work in progress)

**In:** a CHOP with `tx ty tz` (one sample per object, lab frame: 0 at the front screen, floor level, middle of its width; Z into the room)
**Out:** `pano_u pano_v floor_u floor_v inside_floor distance`

It tells where a point in the room lands in the 360 panorama of [[360 navigation]] and on the floor projection, so a spot, a mask or a highlight can be placed in those images exactly where an object, a path from [[Path recorder]] or a tracked joint is.

- **Panorama.** An [equirectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) position seen from the viewer's eye: (0.5, 0.5) straight ahead at the front wall, `pano_u` 0.75 to the right, 0.25 to the left, 0 and 1 behind; `pano_v` 1 straight up, 0 straight down. The panorama is fixed to the room: a visitor turning does not move it.
- **Floor.** The point dropped straight down onto the floor image, oriented like nav360's floor (top edge at the front wall), with `inside_floor` 1 while it is above the image. `distance` is metres from the eye.
- **Navigator.** With *Navigator* set to a nav360, its Room tab gives the eye position, room size, heading and the floor's rotation and mirroring; otherwise *Eye X*, *Eye Height*, *Eye Z*, *Room Width* and *Room Depth* are typed in.
- **Centre UV** (on by default) takes 0.5 off every value, so (0, 0) is the middle of the image: what a [Circle TOP](https://docs.derivative.ca/Circle_TOP) centre or a [Transform TOP](https://docs.derivative.ca/Transform_TOP) translate in fraction units expects, as in the wall and floor projections. Off gives true UV, for GLSL, cropping and texture sampling.
- **Seam.** `pano_u` jumps from 1 to 0 when an object passes behind the viewer. Smooth the position before the mapper, never `pano_u` after it.
- **Several objects:** one sample per object in, the same number of samples out.

## History

Since the October 2026 revision, CALC replaces four earlier components: `DIST_between_points`, `DIST_to_object`, `IN_or_OUT_object` and `FADE_to_sphere`. Distance to a shape now works for any closed shape and between two shapes.

## Relations

- ← [[Azure Kinect sensors]] (input 1)
- ← [[Virtual objects]] (input 2, or both inputs)
- → [[360 navigation]] (body heading, from the body-direction calculations); ← its Room tab (CALC_xyz_to_uv)
- ← [[Path recorder]] (positions for CALC_xyz_to_uv)
- → any parameter, e.g. in [[Ambisonics sound control]], [[Wall projection]] or [[Floor projection]] content

## References

- User README: [[CALC-README]]; body direction: [[CALC_normal_and_angle-README]], [[CALC_direction_3d-README]]; room to image: [[CALC_xyz_to_uv-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
