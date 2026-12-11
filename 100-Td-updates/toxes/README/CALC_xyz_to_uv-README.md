# CALC xyz to uv (work in progress)

Tells you where a point in the room lands in the 360 panorama and on the floor projection, as 0 to 1 coordinates.
Use it to put a spot or a mask in the panorama or floor image exactly where an object is.

In: a CHOP with `tx ty tz`, or path_recorder's first named point (`object:tx ...`) (one sample per object, lab coordinates: 0 at the front screen, floor level, middle of its width; z into the room) · Out: `visitor_u visitor_v floor_u floor_v inside_floor distance` (CHOP)

Last updated: 2026-12-11

## How to use

1. Wire a position into the input: path_recorder, a virtual_object position, a tracked joint as a CHOP.
2. Leave **Navigator** on nav360: its Room tab gives the viewer's eye and the room size.
3. Use the outputs to place things, e.g. a Circle TOP centre at `visitor_u visitor_v` on the panorama. **Centre UV** is on by default, so they fit Circle and Transform TOPs straight away.

## Settings

- Navigator: the nav360 whose Room tab sets the viewer's eye position (the panorama is seen from there, so the same object lands elsewhere in it when the eye moves), room width and depth, Heading, Floor Rotate and Floor Mirror
- Eye X, Eye Height, Eye Z (distance from the front screen), Room Width, Room Depth: used only without a Navigator

## Outputs

- `visitor_u visitor_v`: equirectangular position. 0.5 0.5 straight ahead (the front wall), `visitor_u` 0.75 to the right, 0.25 to the left, 0 and 1 behind; `visitor_v` 1 straight up, 0 straight down
- `floor_u floor_v`: the point dropped straight down onto the floor image; 0 0 and 1 1 are its corners, oriented like nav360's floor (top edge at the front wall)
- `inside_floor`: 1 while the point is above the floor image
- `distance`: metres from the viewer's eye

## Normal, not bugs

- Centre UV (on by default): 0.5 is taken off every u and v, so 0 0 is the middle of the image. That is what Circle TOP Center and Transform TOP Translate (Fraction units) expect, as in the wall and floor projections. Turn it off for true UV (0 0 at the bottom left), which GLSL, Crop and sampling a texture use.
- The numbers above (0.5 straight ahead, 0.75 right ...) are true UV; with Centre UV on, read them minus 0.5.

- `visitor_u` jumps from 1 to 0 when an object passes behind the viewer: that is the seam of the panorama. Smooth the position before the mapper, never `visitor_u` after it.
- The panorama is fixed to the room: the visitor turning does not move `visitor_u`.
- Several objects: give the input CHOP one sample per object; every output gets the same number of samples.
