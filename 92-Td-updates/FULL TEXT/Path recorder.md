---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: path_recorder.tox
readme: "[[path_recorder-README]]"
status: work in progress
repository: https://github.com/SpatialComputingL/Td-updates
software: TouchDesigner 2025.33230
updated: 2026-12-04
---
## path_recorder.tox
**Layer:** spatial logic
**In:** an object (*Source*), or up to four [CHOPs](https://docs.derivative.ca/CHOP) with `tx ty tz`, or many points (`p1/head:tx` …)
**Out:** every recorded channel and `progress` (CHOP, lab space, metres)

The path recorder records where something goes in the room and plays it back as a smooth, timed path that another object can follow. Recording works point by point (waypoints, placed by hand with a chosen travel time) or continuously at a chosen sample rate while something moves, such as a tracked body or a dragged virtual object. Playback interpolates between the points (step, linear or spline), with an adjustable ease into and out of every point, and can loop, ping-pong or close the path into a circuit. A path is a plain text table, so it can be saved, edited by hand and reused. This lets a choreography of objects, a walk through the room or a sound's trajectory be designed once and repeated exactly.

## Role in the setup

The recorder sits between anything that has a position and anything that takes one. Typical uses: a [[Virtual objects]] that follows a designed route; a sound source in [[Ambisonics sound control]] that travels round the audience; a recorded visitor walk replayed for rehearsal (the [[Simulator]] uses its own copy for that). Its output can also go to `CALC_xyz_to_uv` (see [[Calculations]]) to place content in the 360 panorama or on the floor image where the object is.

## Technical specification

- **Frame.** Positions are world space in the lab frame (metres; 0 at the front screen, floor level, middle of its width; X right, Y up, Z into the room). An object inside a moved or rotated parent records where it really is.
- **Waypoints.** *Add Point* (or Shift+M) stores the current position with a *Point Time*: the travel time from the previous point. The same spot twice makes the path wait there.
- **Continuous.** With *Record* on, a point every 1 / *Samples per Second* (0.1–60). One per second is usually enough, because the spline smooths between points. *Start After 1 s* gives a second to get in place.
- **Several points.** Every channel is recorded; a point is any `…tx` with `…ty` and `…tz` beside it, so a full skeleton records at once. With more than one input each name gets its source in front (`null1:tx`, `null2/p1/head:tx`). *Show Point* chooses the point the viewer draws and the Follower follows. A few dozen joints at 30 samples a second is fine; a point cloud is not, because the table is text.
- **Interpolation.** Step (jump), Linear (straight lines) or Spline (a smooth curve through every point, which overshoots a little at sharp corners). *Ease In/Out* reshapes time within each stretch, from steady speed (0) to a strong S (1), without changing the path. Headings (`degrees`, `ry`) take the short way round.
- **Trim and cut.** *Trim Start* and *Trim End* choose the part that plays; *Cut To Trim* deletes the rest, after which the path starts at 0 s.
- **Transform.** Translate, Rotate and Scale round a Pivot move the whole output; the recording stays as it was.
- **Following.** *Attach* writes expressions into the Follower's position (Position XYZ or `tx ty tz`) that read the output; *Detach* turns them back into numbers where it stands. The virtual object itself is not changed.
- **Viewer** (800 × 800, two tabs). *Live*: the input of the last seconds (x red, y green, z blue) with a tick per stored point, and below it the whole recording with two blue trim handles and the playhead. *Transition*: the path in 3D, from above at first (front screen at the top, floor grid, blue points, green playhead), turnable by dragging round its centre; beside it the ease of one stretch, dragged along a grey band. A red dot records or adds a point, a green dot plays. [[Virtual object viewer]] shows the played path in the same style unless *Hide in viewer* is on.
- **Files.** *Save* and *Load* use a `.tsv` table (default `path_recorder.tsv` beside the project). A [[Simulator]] recording loads too.

## Parameters

| Page | Parameter | Function |
|---|---|---|
| Record | Source | object whose position is recorded (or wire a CHOP in) |
| Record | Mode | Waypoints or Continuous |
| Record | Add Point, Point Time, Shift+M Adds Point | waypoints |
| Record | Record, Samples per Second, Start After 1 s | continuous |
| Record | Delete Last, Clear, Trim Start / End, Cut To Trim | editing |
| Record | Path File, Save, Load, Status | the table on disk |
| Play | Play, Rewind, Play Mode, Speed | Once, Loop or Ping-Pong |
| Play | Interpolation, Loop Path, Show Point, Ease In/Out | the shape and timing of playback |
| Play | Follower, Attach, Detach, Hide in viewer | following and display |
| Transform | Translate, Rotate, Scale, Pivot, Reset Transform | moves the output |

## Outputs

- `tx ty tz`, or every recorded channel (`p1/head:tx` …): the position on the path in the lab frame, after the Transform page.
- `progress`: 0 at the start of the trim, 1 at its end.

## Limitations and expected behaviour

- **Work in progress:** in the release since December 2026, not yet tested in the lab.
- **Paused, the output holds where it was;** Rewind goes back to the first point.
- **An object records itself while it replays:** remove the wire from the object into the recorder (or clear *Source*) before playing back onto it.
- **Shift+M adds points in several recorders:** turn *Shift+M Adds Point* off in all but one.
- **The Simulator's recorder is a copy** inside it and can differ from this component.

## Relations

- ← [[Virtual objects]], [[Azure Kinect sensors]] (positions to record)
- → [[Virtual objects]] (Follower), [[Ambisonics sound control]] (a moving source)
- → [[Calculations]] (`CALC_xyz_to_uv`: where the path lands in the panorama and on the floor)
- ↔ [[Virtual object viewer]] (shows the path), [[Simulator]] (records the visitor with a copy)

## References

- User README: [[path_recorder-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
