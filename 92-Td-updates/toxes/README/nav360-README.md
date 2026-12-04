# nav360

Looks around in a 360 video by turning your body: on one screen, or across the lab's walls and floor.

In: a 360 movie (2:1) and a body heading (CHOP input, degrees) · Out: view (TOP), walls (TOP), floor (TOP)

Last updated: 2026-12-01

## How to use

1. Choose your film in **Movie File**, or wire a 2:1 video (a TOP) into the video input, for example your own composite. A wired video wins over the film; **Force Test Pattern** wins over both. Empty shows a test pattern.
2. Wire `CALC_normal_and_angle` into the input of `nav360`. Without a sensor, set its Test **Mode** to Spin, or set **Yaw Source** to Manual here and drag on the viewer.
3. With a sensor: wire the two shoulder points into `CALC_normal_and_angle`, then press **Calibrate** while facing forward.
4. One screen: use output 1. In the lab: wire the walls output into `wall_projection` (Panoramic on) and the floor output into `floor_projection`.

## Settings

| Tab | Section | What you set |
|---|---|---|
| Film | Source, Playback | your film, test pattern, play, loop, speed |
| Film | View, Output | field of view, straightening, pitch, resolution of the single view |
| Body | Heading source | body, manual, or auto (manual while tracking is lost). Tracking CHOP is only used while nothing is wired in |
| Body | Rotation, Calibration | how your turning moves the view |
| Body | Manual | heading by hand, and how fast dragging turns |
| Feel | Smoothing | calmness and top speed |
| Feel | When tracking is lost | what happens when the sensor loses you |
| Room | | projection sizes, room size, viewer position, Room Gain, floor |

Inside `tracking`: input mode (a heading, or two shoulder positions) and channel names.

## Outputs

- out1: the view for one screen
- Walls: left, front and right wall as one strip, sized by `wall_projection`
- Floor: sized by `floor_projection`

## Test signal

What you see without a film. Use it to check that the room is the right way round.

- Words and degrees: front, right, back, left
- Thick horizontal line: eye height. Heavy vertical lines: every 90 degrees, the room corners when you face forward
- Floor arrow: points forward
- A marker circles the room once in 20 seconds and a dot under FRONT blinks every second: if either stutters, your machine is not keeping up

## Normal, not bugs

- The view stands still: the test body is Still. Switch it to Spin, or wire in the shoulders.
- A warning about Tracking CHOP: nothing is wired in, and no `CALC_normal_and_angle` sits beside `nav360`.
- Tracking counts as lost although the sensor runs: its value is exactly constant (Freeze Timeout).
- Without the projection components beside it, walls and floor use the lab resolution.
- The film does not play: the TouchDesigner timeline is paused, or the file path is wrong. Keep films inside your project folder.
