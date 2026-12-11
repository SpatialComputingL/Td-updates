# nav360

Looks around in a 360 video by turning your body: on one screen, or across the lab's walls and floor.

In: a 360 movie (2:1) and a body (CHOP input: `degrees`, or `ry` `rx` `tx ty tz` from path_recorder or lab_simulator) · Out: view (TOP), walls (TOP), floor (TOP)

Last updated: 2026-12-10

## How to use

1. Choose your film in **Movie File**, or wire a 2:1 video (a TOP) into the video input, for example your own composite. A wired video wins over the film; **Force Test Pattern** wins over both. Empty shows a test pattern.
2. Wire the body into the input of `nav360`: `CALC_direction_3d`, `path_recorder` or `lab_simulator`. Without a sensor, use lab_simulator, or set **Yaw Source** to Manual here and drag on the viewer.
3. With a sensor: wire the shoulders and head into `CALC_direction_3d`, then press **Calibrate** while facing forward.
4. A recording or the simulator: wire path_recorder or lab_simulator into the input. The heading comes from `degrees`, else from `ry`; tilt from `pitch` or `rx` (with Enable Pitch on and Pitch Source Body). Set **Eye Position** on the Room tab to Input to let the viewer walk.
5. One screen: use output 1. In the lab: wire the walls output into `projection_wall` (Panoramic on) and the floor output into `projection_floor`.

## Settings

| Tab | Section | What you set |
|---|---|---|
| Film | Source, Playback | your film, test pattern, play, loop, speed |
| Film | View, Output | field of view, straightening, pitch, resolution of the single view |
| Body | Heading source | Yaw Source: follow the body, your Manual Yaw, or Auto (the body, manual while tracking is lost). The body is what is wired into the input; Tracking CHOP is used only while nothing is (it greys out then). **Body In Use** shows which one is used |
| Body | Rotation | **View Gain (out1)**: how far the single view turns for each degree you turn (2: a quarter turn shows behind you). **Room Gain (walls, floor)**: how far the film on the walls turns along (1: the film stands still; 1.333: the three walls cover all 360). Invert Direction |
| Body | Calibration | Calibrate: where you face now becomes forward (Yaw Offset) |
| Body | Manual | heading by hand, and how fast dragging turns |
| Feel | Smoothing | calmness and top speed |
| Feel | When tracking is lost | what happens when the sensor loses you |
| Room | | projection sizes, room size, viewer position (Eye Position: fixed, or the input with a fixed or a followed height), floor |

Inside `tracking`: input mode (a heading, or two shoulder positions) and channel names.

## Outputs

- out1: the view for one screen
- Walls: left, front and right wall as one strip, sized by `projection_wall`
- Floor: sized by `projection_floor`

## Test signal

What you see without a film. Use it to check that the room is the right way round.

- Words and degrees: front, right, back, left
- Thick horizontal line: eye height. Heavy vertical lines: every 90 degrees, the room corners when you face forward
- Floor arrow: points forward
- A marker circles the room once in 20 seconds and a dot under FRONT blinks every second: if either stutters, your machine is not keeping up

## Normal, not bugs

- The view stands still: the test body is Still. Switch it to Spin, or wire in the shoulders.
- The view does not follow the body: nothing is wired in and Tracking CHOP is empty, or Yaw Source is Manual.
- Tracking counts as lost although the sensor runs: its value is exactly constant (Freeze Timeout).
- Without the projection components beside it, walls and floor use the lab resolution.
- The film does not play: the TouchDesigner timeline is paused, or the file path is wrong. Keep films inside your project folder.
