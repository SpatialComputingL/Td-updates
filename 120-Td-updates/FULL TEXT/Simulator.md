---
tags:
  - lab-tools/full-text
  - lab-tools/simulation
  - lab-tools/research
component: lab_simulator
readme: "[[lab_simulator-README]]"
status: research, work in progress
software: TouchDesigner 2025.33230
updated: 2026-12-03
---
## lab_simulator
**Layer:** simulation
**In:** the outputs of [[360 navigation]] (walls, floor), a visitor from mouse, recording or sensor
**Out:** a 1600 × 800 rehearsal view

The simulator lets a project be rehearsed at a desk. It shows the lab room in perspective with the walls and floor images of [[360 navigation]] on them, a top-down plan beside it, and a visitor that moves and turns like a tracked body. It is meant to be honest about its limits: it shows whether a project responds and roughly where content lands, not how bright, large or loud it will feel in the room. The reasoning is in [[Simulation version]].

## Role in the setup

The simulator sits outside the lab's signal chain. It reads what the components produce and fakes what the room provides: the body (mouse, a recording made in the lab, or a live sensor) and the view from inside the room. It complements the [[Lab model]] and its 3D viewer, which show the physical room itself.

## Technical specification

- **Room view.** 1120 × 800 perspective of the room with the projections on its walls and floor; the visitor is a black stick figure with a white outline, always visible over the projections.
- **Plan view.** 296 × 296 top view, linked to the room view; a round head from above shows the heading.
- **Body source.** One switch: Mouse, Recording, Live.
- **Record.** Records the rehearsal view; *Full Screen* shows it on the largest display.
- **Design.** Text first, ink on dark, Arial, colour only as accent; choices are plain words with the active one bold.

## Views and interactions

- **Room view** (left): the room seen from behind the visitor, or through the visitor's eyes (*View*: Room, Visitor Eyes). Drag sideways in it to turn the visitor.
- **Plan** (top right): click or drag to move the visitor. Moving or turning by hand switches *Input* to Mouse.
- **Question** (right): one question at a time, Interaction (does it respond), Space (does it land well) or Technical (will it run), each with a checklist to tick.
- The viewer must be active for the mouse to reach the panel.

## Visitor input

- **Mouse:** steered by hand in the plan and the room view.
- **Recording:** replays a walk saved with *Record*, from Mouse or Live. Saved when *Record* goes off, to *Recording File* (empty: `nav360_recording.tsv` beside the project).
- **Live:** a CHOP wired into the simulator with `degrees`, and `tx tz` if available. *Connect To Navigator* wires the visitor into the navigator; a sensor already wired there moves to the simulator and is used on Live.
- **Drop Out** loses the visitor, to see what a piece does then; **Reset Visitor** returns to the middle, facing the front wall.

## Parameters

| Section | Parameters |
|---|---|
| Room content | Navigator, Walls Image, Floor Image, Connect To Navigator |
| Visitor | Input (Mouse, Recording, Live), Drop Out, Reset Visitor |
| Recording | Record, Recording File |
| View | Question, View, Full Screen |

## Limitations and expected behaviour

- Work in progress: kept out of the lab release.
- Not shown: brightness, shadows, acoustics, and the physical scale of the room.

## Relations

- ← [[360 navigation]] (walls and floor images)
- ↔ [[Lab model]] (the physical room)
- Proposal and principles: [[Simulation version]]

## References

- User README: [[lab_simulator-README]]
- In `collection_base.toe`: `lab_simulator`, group *LAB SIMULATOR*, README `info_lab_simulator`
- Research file: `research/research.toe`, annotation *Simulator*
- Overview: [[Lab Tools]]
