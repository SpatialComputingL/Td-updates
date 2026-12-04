# CALC direction 3d (research)

Turns three points, e.g. the left and right shoulder and the head, into the direction a body faces: left/right and up/down, in degrees.
Without points it simulates a body, to test at home. Work in progress, not in the lab release.

In: three points (POPs, or CHOPs with `tx ty tz`) · Out: `degrees`, `pitch` and more

Last updated: 2026-12-03

## How to use

1. Wire the left shoulder into input 1, the right shoulder into input 2 and the head into input 3.
   For CHOPs, turn **Chop/Pop** on first.
2. Check **Source in use** on the Test page: it shows `sensor`. **Status** says what is missing.
3. If forward is not 0, shift it with **Rotate starting point**; if level is not 0, with **Tilt starting point**.
4. Facing the wrong way: turn **Flip Facing** on.
5. No sensor: wire nothing and choose a **Test Body**.
6. For looking up and down in a 360 film: wire it into nav360 and turn Enable Pitch on.

## Settings

- Chop/Pop: off, the three inputs are POPs (the center of each is used). On, CHOPs with `tx ty tz`
- Flip Facing: turns the direction round, e.g. when point 3 is below the pair or left and right are swapped
- Rotate starting point: degrees added to left/right
- Tilt starting point: degrees added to up/down, e.g. when the third point sits in front of the body
- Status: what is missing, or ok
- Test Body: Off, Mouse (left/right turns, up/down tilts), Sliders, Slow spin
- Left/Right, Up/Down: the Sliders body
- Spin Speed: the Slow spin body
- Mouse Turn Range, Mouse Tilt Range: how far the mouse turns and tilts from edge to edge
- Source in use: `sensor` with three points wired in, otherwise `test`

## Outputs

- `degrees`: left/right, same convention as CALC_normal_and_angle
- `pitch`: up/down, -90 to 90
- `nx ny nz`: the facing direction as a vector
- `cx cy cz`: the centre of the three points
- `valid`, `tracked`: 1 while a direction is measured; 0 holds the last value
- `simulated`: 1 while the test body is used

## Normal, not bugs

- Test values although points are wired: all three inputs need a point.
- No change while the head is straight above or below the pair: up or down has no left/right; the last left/right is held.
- The three points are on one line: no plane, so no direction.
- Mouse not available: the test body needs the mouse over TouchDesigner; use Sliders instead.
