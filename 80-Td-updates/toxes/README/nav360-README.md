# nav360

Looks around in a 360 video by turning your body: on one screen, or across the lab's walls and floor.

In: a 360 movie (2:1) and a body heading (CHOP input, degrees) · Out: view (TOP), walls (TOP), floor (TOP)

## How to use

1. Choose your film in **Movie File**. Empty shows a test pattern.
2. Wire `CALC_normal_and_angle` into the input of `nav360`. Without a sensor, set its Test **Mode** to Spin, or set **Yaw Source** to Manual here and drag on the viewer.
3. With a sensor: wire the two shoulder points into `CALC_normal_and_angle`, then press **Calibrate** while facing forward.
4. One screen: use output 1. In the lab: wire the walls output into `wall_projection` (Panoramic on) and the floor output into `floor_projection`.

## Settings

- Movie File, Force Test Pattern, Play, Loop, Playback Speed
- FOV, Output Resolution: the single view
- Footage Heading, Horizon Roll, Enable Pitch: straighten your footage
- Yaw Source: body, manual, or auto (manual while tracking is lost)
- Tracking CHOP: only used while nothing is wired in. Default `CALC_normal_and_angle/out1`
- Gain, Invert, Calibrate: how your turning moves the view
- Smoothing, Responsiveness, Deadzone, Max View Speed: calmness
- Tracking Lost, Lost Timeout, Ease Time: what happens when the sensor loses you
- Room page: room size, eye position, Room Gain, floor options
- Inside `tracking`: input mode (a heading, or two shoulder positions) and channel names

## Outputs

- out1: the view for one screen
- Walls: left, front and right wall as one strip, sized by `wall_projection`
- Floor: sized by `floor_projection`

## Normal, not bugs

- The view stands still: the test body is Still. Switch it to Spin, or wire in the shoulders.
- A warning about Tracking CHOP: nothing is wired in, and no `CALC_normal_and_angle` sits beside `nav360`.
- Tracking counts as lost although the sensor runs: its value is exactly constant (Freeze Timeout).
- Without the projection components beside it, walls and floor use the lab resolution.
- The film does not play: the TouchDesigner timeline is paused, or the file path is wrong. Keep films inside your project folder.
