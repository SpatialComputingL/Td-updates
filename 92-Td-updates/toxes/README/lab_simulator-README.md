# Lab simulator (work in progress)

Rehearse a project as a visitor at a desk: the lab room with your walls and floor on it, a plan from above, and a visitor that moves and turns like a tracked body.
It shows whether a piece responds and roughly where content lands, not how bright, large or loud it feels in the room. Work in progress.

In: a nav360, or your own walls and floor images; a visitor from the input (a sensor, a CALC or a path_recorder replay), or the mouse when nothing is wired in · Out: a 1600 x 800 rehearsal view

Last updated: 2026-12-10

## How to use

1. Set **Navigator** to your nav360, or drop your own **Walls Image** and **Floor Image** on the parameters.
2. Wire the visitor into the input: a CHOP with `degrees` (and `tx tz` if you have them), e.g. CALC_direction_3d.
   Nothing wired in: make the viewer active and use the mouse. Room view: drag the figure to move it, anywhere else to turn it. Plan (top right): drag the figure to move it, the blue arrow to turn it.
3. Pick one **Question** at a time (Interaction, Space, Technical) and tick its checklist.
4. To record a walk and play it back, use path_recorder: record the input there, then wire path_recorder into the simulator.
5. **Full Screen** shows it on your largest display; Escape closes it.

## Settings

- Navigator: the nav360 that fills the room; its Room tab sets the room size
- Walls Image: left, front and right wall as one strip. Empty: the navigator's walls
- Floor Image: front edge at the top. Empty: the navigator's floor
- Connect To Navigator: wires the visitor into the navigator; a sensor already wired there moves to the simulator input
- Drop Out: lose the visitor, to see what your piece does then
- View: Room (from behind) or Viewer perspective (through the visitor's eyes)
- Question: Interaction (does it respond), Space (does it land well), Technical (will it run)

## Normal, not bugs

- Not shown: brightness, shadows, acoustics and the physical scale of the room.
- The visitor does not move: the viewer is not active (mouse), or the input sends nothing.
- The mouse does nothing: something is wired into the input; the input wins.
- Nothing moves at all: the TouchDesigner timeline is paused.
