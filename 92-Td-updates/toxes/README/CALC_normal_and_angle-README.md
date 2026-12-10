# CALC normal and angle

Turns two points, e.g. the left and right shoulder, into the direction a body faces (degrees).
Without points it simulates a turning body, to test at home.

In: two points (POPs, or CHOPs with `tx ty tz`) · Out: `degrees`, 0 to 360, and the centre `cx cy cz`

Last updated: 2026-12-10

## How to use

1. Wire one point into input 1 and the other into input 2, e.g. two shoulder joints.
   For CHOPs, turn **Chop/Pop** on first.
2. Check **Source in use** on the Test page: it shows `sensor`.
3. If forward is not 0, shift it with **Rotate starting point**.
4. No sensor: wire nothing and choose a **Mode** on the Test page.

## Settings

- Chop/Pop: off, both inputs are POPs (the center of each is used). On, both are CHOPs with `tx ty tz`
- Rotate starting point: added to the angle
- Source in use: `sensor` with two points wired in, otherwise `test`
- Mode: Still (faces Angle) or Spin (turns at Spin Speed)
- Angle, Spin Speed: the simulated body
- Jitter: noise like a live sensor
- Drop-out: freezes the value, like a sensor that lost the body

## Outputs

- `degrees`: direction in the XZ plane, at right angles to the line between the two points
- `cx cy cz`: the point halfway between the two points (0 while the test body is used), e.g. for `path_recorder`: drag this CALC into Sources for the position and into Orientation for the heading

## Normal, not bugs

- The node shows whole degrees; the output carries the exact value.
- The value does not change: the test body is Still, or Drop-out is on.
- Test values although one point is wired: both inputs need a point.
- Forward and backward swapped: swap the two inputs, or add 180.
