# path_transformer (work in progress)

Edits a path_recorder recording by hand: drag its points over the floor, turn them, raise or lower them, and change when each is reached.

In: nothing wired; it reads the path_recorder you set on **Recorder** · Out: none, it changes that recorder's points

Last updated: 2026-12-11

## How to use

1. Record a path with path_recorder.
2. Drop that path_recorder on **Recorder** (empty: the one next to it, `path_recorder`).
3. Open the viewer of path_transformer and drag:
   - **Top view**: a dot moves that point over the floor; its short tick turns it (drag sideways).
   - **Tilt**: the flat arc to the right tilts the selected point (the white one) up or down. The blue wedge from the small dot in its middle shows the angle as it is; the grey line is level, the arc's ends are straight up and down.
   - **Double-click** a dot: that point goes back to how it was recorded, its time too. Double-click the tilt dot: level again.
   - **Height over time** (bottom): left to right is time in seconds, up is height in metres (the scale on the left), the dashed line marked eye is 1.6 m. Drag a dot up or down to set how high that point is (the green line), or sideways to set when it is reached: dots closer together are passed faster, further apart slower. The first few pixels you drag decide which. A dot stays between its neighbours.
   - Pressing a dot in either view selects that point: it turns white in both.
4. Undo (the open arrow, top right) takes back the last drag; Revert (the full circle) goes back to the recording as it was.
5. Play the path in path_recorder to see the result.

## Where things are

The lab frame, like the rest of the collection: 0 on the floor, middle of the front screen; x to the right, y up, z into the room. In the top view the front screen is at the top. A heading of 0 faces the front screen, positive turns left.

## Settings

- Recorder: the path_recorder whose points you edit

## Normal, not bugs

- Retiming changes the shape of the path a little: the line between points takes their timing into account, so a very short stretch next to a long one bulges out. Space the points more evenly in time if a corner appears.
- The value bottom right is the selected point's height and its time from the start.

- The edits go straight into the recorder's points. Save them with path_recorder's Save, as always.
- With several points recorded at once, you edit the one in path_recorder's **Show Point**.
- The first time you turn or tilt a point, every point gets a turn, set to the way the path goes, level. Play with Orientation Recorded to use them.
- A new recording, or a Load, starts a new Undo history; Revert then goes back to that one.
- Tilt is `rx` in path_recorder's output (Orientation Recorded): a Follower tilts with it. Orientation Along Path works out its own tilt from the slope of the path and ignores these.
- path_recorder's Transform page is not shown here; it still moves the whole path when it plays.
