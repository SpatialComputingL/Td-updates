# Lab simulator (work in progress)

Rehearse a project as a visitor at a desk: the lab room with your walls and floor on it, a plan from above, and a visitor that moves and turns like a tracked body.
It shows whether a piece responds and roughly where content lands, not how bright, large or loud it feels in the room. Work in progress.

In: a nav360, or your own walls and floor images; a visitor from the input (path_recorder, a CALC, a virtual_object or a sensor), or the mouse when nothing is wired in · Out: a 1280 x 800 (16:10) rehearsal view, and the visitor as a CHOP

Last updated: 2026-12-11

## How to use

1. Drop what fills the room on **Walls** and **Floor**: a nav360, projection_wall / projection_floor, or any TOP. The nav360 behind them (dropped there, or feeding the projection COMP or TOP) sets the room size, eye height and field of view.
2. Wire the visitor into the input: path_recorder (plays a recording), CALC_direction_3d, or any CHOP with a direction (`degrees`, or `ry` in the lab frame) and/or a place (`tx ty tz`, a CALC's `cx cy cz`, or just three channels). Tilt (`pitch` or `rx`) tilts the view.
   Nothing wired in: make the viewer active and use the mouse. Room view: drag the figure to move it, anywhere else to turn it. Top view (top right): drag the figure to move it, anywhere else to turn it. The figure can walk up to 1 m out of the open back of the room, and a little wider there.
3. Pick one question at a time with the buttons (Interaction, Space, Technical) and tick its checklist.
4. To record a walk and play it back, use path_recorder: record the input there, then wire path_recorder into the simulator.
5. **Full Screen** (the button) shows it on your largest display; Escape closes it.

## Settings

- Walls: a TOP (left, front and right wall as one strip), projection_wall, or a nav360 (its walls output)
- Floor: a TOP (front edge at the top), projection_floor, or a nav360 (its floor output)
- Connect To nav360: wires the simulator's output into nav360's input, so nav360 turns, tilts and walks with the simulated visitor. A sensor or CALC that was wired into nav360 moves to the simulator's input, so it still drives the visitor
- Drop Out: pretend the sensor lost the visitor. The output then says `tracked` 0, as a real sensor would when someone walks out of view, so you see what your piece does then (nav360 holds or drifts back, by its "When tracking is lost" settings)
- Fixed Eye Height: on, the eyes stay at the navigator's Eye Height (1.6 m); off, they follow the input's height (`ty`)
- Show: Figure, Direction (the blue floor arrow), Field Of View (the grey cone), View Arrow (the thin arrow in the cone)

The buttons in the panel choose the view (Room, Viewer perspective), the question (Interaction, Space, Technical) and Full Screen.

## Outputs

The visitor now, in the lab frame (0 on the floor in the middle of the front wall, z into the room):

- `degrees`: where the body faces, 0 to 360. 0 is the front wall, positive turns right
- `rx ry`: the same tilt and turn as the rest of the collection uses (lab frame, `ry` positive turns left, -180 to 180). Readers that know both prefer `ry`
- `pitch`: looking up (positive) or down
- `tx ty tz`: where the visitor stands, in metres; `ty` is the eye height
- `tracked`: 1 while the visitor is seen, 0 with Drop Out on or when the input says so
- `simulated`: 1 when the mouse moves the visitor (nothing wired in) or with Drop Out on, 0 for real input

Connect To nav360 wires this output into nav360.

## In the views

- Grey cone: what the visitor sees, shaped like the navigator's view (its field of view across, its aspect ratio up, e.g. 90 degrees by 1920 x 1080), up to the walls, floor and ceiling (also the open fourth wall); in the top view up to the floor or a wall. Dashed corner edges, a thin arrow in the middle
- Blue arrow on the floor (room view): where the body faces

## Normal, not bugs

- Not shown: brightness, shadows, acoustics and the physical scale of the room.
- The visitor does not move: the viewer is not active (mouse), or the input sends nothing.
- The mouse does nothing: something is wired into the input; the input wins.
- Nothing moves at all: the TouchDesigner timeline is paused.
