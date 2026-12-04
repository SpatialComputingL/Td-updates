# path recorder (work in progress)

Records where an object goes, then plays it back as a smooth timed path that another object can follow.
Point by point (waypoints) or continuously at a sample rate you choose.

In: an object (Source) or up to four CHOPs with `tx ty tz`, or many points (`p1/head:tx` ...) · Out: every recorded channel and `progress` (CHOP, lab space, metres)

Last updated: 2026-12-04

## How to use

1. Drop a virtual_object (or any Geometry COMP) on **Source**, or wire a CHOP with `tx ty tz` into the input.
2. Waypoints: move the object, press **Add Point** (or Shift+M), move it again, add again.
   **Point Time** is how long the trip from the previous point takes. Add the same spot twice to wait there.
3. Continuous: set **Mode** to Continuous, pick **Samples per Second** (0.1 to 60; 1 is plenty, the spline smooths it) and switch **Record** on while the object moves. **Start After 1 s** gives you a second to get in place.
4. Play page: drop the object that should move on **Follower**, press **Attach**, switch **Play** on.
5. **Save** and **Load** keep a path as a `.tsv` file, so a route can be reused.

## The viewer (800 x 800)

- Red dot: Record (Continuous) or Add Point (Waypoints). Filled while recording, blinking while it waits the 1 s, a flash for every waypoint. Click it.
- Green dot: Play. Click it.
- Live, top: the input of the last seconds (tx red, ty green, tz blue) and a red tick for every stored point, at most 25 a second.
- Live, bottom: the whole recording. Drag the two blue handles to trim its start and end; only the part between them plays (the green line is where it plays now). Click **Cut** to delete the rest for good.
- Step, Linear or Spline: on both tabs.
- Transition: the path in 3D, from above at first (front screen at the top, a faint floor grid, blue dots are the points, the green dot is where it plays now, x y z marked bottom left). Drag in it to turn it round its centre; double-click for above again. Right: the ease within one stretch: drag in the grey band along the blue curve.
- In virtual_object_viewer the played part shows the same way: a light line, blue dots, a green dot. **Hide in viewer** on the Play page hides it.

## Settings

- Mode: Waypoints (one point per press) or Continuous (a point every 1 / Samples per Second while Record is on)
- Start After 1 s: Continuous only, the first point 1 s after Record goes on
- Point Time: seconds from the previous waypoint to the new one
- Shift+M Adds Point: turn off when you use several recorders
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
- Follower, Attach, Detach: the object that moves along the path. Attach writes expressions into its Position XYZ (or tx ty tz) that read out1; Detach turns them back into numbers where it stands
- Hide in viewer: hide the path in virtual_object_viewer
- Transform page: Translate, Rotate, Scale round a Pivot (lab metres, degrees). Moves every point of the output; the recording itself stays. Reset Transform puts it back

## Outputs

- `tx ty tz` (or every recorded channel, `p1/head:tx` ...): the position on the path in lab coordinates (metres; 0 at the front screen, floor level, middle of its width; z into the room), after the Transform page
- `progress`: 0 at the start of the trim, 1 at its end

## Normal, not bugs

- The table is plain text: edit the `time` column to change timing, or a position by hand.
- Positions are world space: an object inside a moved or rotated parent records where it really is.
- The path overshoots a little at sharp corners with Spline: that is how it passes smoothly through every point. Use Linear for straight lines.
- Paused, the output holds where it was. Rewind goes back to the first point.
- Headings (`degrees`, `ry` and the like) take the short way round: 179 to -179 turns 2 degrees, not 358.
- The lab simulator has its own path_recorder inside: its Record and Recording File drive it.

## Several inputs and many points

- Wire up to four CHOPs. One input keeps its channel names. With more than one, each name gets its source in front so all stay unique: `tx` from null1 becomes `null1:tx`, `p1/head:tx` from null2 becomes `null2/p1/head:tx`.
- Every channel is recorded and played; a point is any `...tx` with `...ty` and `...tz` beside it. Show Point picks the one the viewer draws.
- A few dozen joints at 30 samples a second is fine. A point cloud is not: the table is text.

## Replay on a virtual_object

Rewire: take away the wire from the object into path_recorder (or clear Source), or it records itself while it moves. Then wire path_recorder's output into the object's green position input, or drop it on Follower and Attach. Switch Play on.
