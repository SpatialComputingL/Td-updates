# path recorder (work in progress)

Records where an object goes, then plays it back as a smooth timed path that another object can follow.
Point by point (waypoints) or continuously at a sample rate you choose.

In: CHOPs and objects on **Sources** (and one wired CHOP), headings on **Orientation Sources** · Out: every recorded point as `tx ty tz`, turns as `rx ry rz` when asked, and `progress` (CHOP, lab space, metres)

Last updated: 2026-12-11

## How to use

1. Drag a virtual_object, any Geometry COMP or a CHOP onto **Sources** (several at once is fine), or wire a CHOP into the input: it is added to Sources by itself.
   To record turns too, drag their source onto **Orientation Sources** (see below).
2. Waypoints: move the object, press **Add Point** (or Shift+M), move it again, add again.
   **Point Time** is how long the trip from the previous point takes. Add the same spot twice to wait there.
3. Continuous: set **Mode** to Continuous, pick **Samples per Second** (0.1 to 60; 1 is plenty, the spline smooths it) and switch **Record** on while the object moves. **Start After 1 s** gives you a second to get in place.
4. Play page: drop the object that should move on **Follower**, press **Attach**, switch **Play** on. Set **Orientation** to turn it as well.
5. **Save** and **Load** keep a path as a `.tsv` file, so a route can be reused.

## The viewer (800 x 800)

**Open Viewer** (top of the Record page) opens the panel in its own window, so it can sit beside the parameters.

- Red dot: Record (Continuous) or Add Point (Waypoints). Filled while recording, blinking while it waits the 1 s, a flash for every waypoint. Click it.
- Green dot: Play. Click it.
- Live, top: the input of the last seconds (tx red, ty green, tz blue) and a red tick for every stored point, at most 25 a second.
- Live, bottom: the whole recording. Drag the two blue handles to trim its start and end; only the part between them plays (the green line is where it plays now). Click **Cut** to delete the rest for good.
- Step, Linear or Spline: on Live and Transition.
- Edit (was path_transformer): change the recorded points by hand, for the shown point.
  - **Top view**: drag a dot to move that point over the floor; drag its short tick sideways to turn it.
  - **Tilt**: the flat arc on the right tilts the selected (white) point up or down; the blue wedge shows the angle. Double-click its dot: level again.
  - **Height over time** (bottom): drag a dot up or down for its height, or sideways for when it is reached (closer dots are passed faster).
  - Double-click a dot: that point back to how it was recorded. Undo (open arrow) and Revert (full circle) top right.
- Transition: the path in 3D, from above at first (front screen at the top, a faint floor grid, blue dots are the points, the green dot is where it plays now, x y z marked bottom left). With Orientation on, a short tick on every point shows where it faces: the recorded turn, or the way to the next point with Along Path. Drag in it to turn it round its centre; double-click for above again. Right: the ease within one stretch: drag in the grey band along the blue curve.
- In virtual_object_viewer the played part shows the same way: a light line, blue dots, a green dot. **Hide in viewer** on the Play page hides it.

## Settings

- Mode: Waypoints (one point per press) or Continuous (a point every 1 / Samples per Second while Record is on)
- Start After 1 s: Continuous only, the first point 1 s after Record goes on
- Point Time: seconds from the previous waypoint to the new one
- Shift+M Adds Point: only one recorder at a time; switching it on here switches it off in the others
- Delete Last, Clear: remove points
- Trim Start / End: the played part, as fractions of the recording (0 and 1 = all). A new recording resets it
- Cut To Trim: delete the points outside the trim; the path then starts at 0 s
- Path File, Save, Load: empty file name means `path_recorder.tsv` beside the project. A lab_simulator recording loads too
- Status: number of points and length
- Play, Rewind, Play Mode (Once, Loop, Ping-Pong), Speed
- Interpolation: Step (jump), Linear (straight lines), Spline (a smooth curve through every point)
- Loop Path: one more stretch from the last point back to the first; with Play Mode Loop it goes round without a jump
- Show Point: with several points recorded (joints), the one the viewer draws and the Follower follows
- Ease In/Out: 0 steady speed; higher values slow down more into and out of every point and rush in between (a strong S at 1); the path itself stays the same
- Orientation: Off (positions only), Along Path (each point faces where it goes, tilted with the slope of the path: rx) or Recorded (the turns recorded from Orientation Sources)
- Follower, Attach, Detach: the object that moves along the path. Attach writes expressions into its Position XYZ (or tx ty tz), and into its rotation when Orientation is not Off; Detach turns them back into numbers where it stands. Attach refuses an object another recorder already drives
- Hide in viewer: hide the path in virtual_object_viewer
- Transform page: Translate, Rotate, Scale round a Pivot (lab metres, degrees). Moves every point of the output, and Rotate also turns the recorded turns; the recording itself stays. Reset Transform puts it back

## Outputs

- `tx ty tz` with a single point, `<source>:tx ty tz` with several: the position on the path in lab coordinates (metres; 0 at the front screen, floor level, middle of its width; z into the room), after the Transform page
- `rx ry rz` (or `<source>:rx ry rz`) with Orientation on: the turn in degrees; 0 faces the front screen, rx is the tilt (up positive)
- `progress`: 0 at the start of the trim, 1 at its end

## Normal, not bugs

- The table is plain text: edit the `time` column to change timing, or a position by hand.
- Positions are world space: an object inside a moved or rotated parent records where it really is.
- The path overshoots a little at sharp corners with Spline: that is how it passes smoothly through every point. Use Linear for straight lines.
- Paused, the output holds where it was. Rewind goes back to the first point.
- Headings (`degrees`, `ry` and the like) take the short way round: 179 to -179 turns 2 degrees, not 358.
- To replay a walk in lab_simulator, wire path_recorder into the simulator's input.

## Sources: one input, many points

- One input only: merge CHOPs first (Merge CHOP) if you have several, or drag them all onto **Sources**.
- A CHOP's channels are taken in threes, in order, as `tx ty tz`, whatever they are called. With one point the channels are plain `tx ty tz`; with several, each point is named after its source: `constant5:tx`. Several points from one CHOP become `null1/1:tx`, `null1/2:tx` ...
- A virtual_object gives where it is (also when a hand or another input moves it), an Object COMP where it really is (world space), a CALC component its centre (`cx cy cz`).
- Channels left over (not a full three) are named in Status and not recorded.
- Show Point picks the point the viewer draws and the Follower follows. A few dozen points at 30 samples a second is fine. A point cloud is not: the table is text.

## Orientation Sources: recording turns

- Drag the source of the turns onto **Orientation Sources**: CALC_direction_3d (heading, and tilt with three points; while it loses the body it keeps the last turn), a virtual_object (its Rotate), an Object COMP (its world rotation) or a CHOP whose channels are `rx ry rz` in threes.
- Turns pair with points in order: the first turn with the first point. One turn for several points: every point gets it.
- On the Play page, **Orientation** Recorded plays them back; Along Path makes the object face where it goes instead.
- Every point in the table can have its own `interp` (step, linear, spline) and `ease`; empty uses the Play page.
- If the Follower turns in another order than x y z, Attach warns: the turn may look different.

## Replay on a virtual_object

Rewire: take away the wire from the object into path_recorder (or remove it from Sources), or it records itself while it moves. Then wire path_recorder's output into the object's green position input, or drop it on Follower and Attach. Switch Play on.
