# geo360

Turns 3D geometry into a 360 image, seen from where the nav360 viewer stands, so virtual objects show up in the 360 film on the walls and floor.

In: an optional background image (2:1) · Out: a 2:1 equirectangular image, geometry over the background, for nav360's second input

Last updated: 2026-12-10

## How to use

1. Wire the output of geo360 into the second input of nav360, and set **Navigator** to that nav360.
2. **Use Viewer Objects** is on: the virtual objects of virtual_object_viewer appear in the 360, where they stand in the room.
3. Your own object: turn **Use Viewer Objects** off and drop a Geometry COMP on **Geometry**. Empty: an example torus.
4. To move or turn it without changing it, use **Move**, **Turn** and **Spin** (Placement).
5. Don't want to see it: take away the wire into nav360.

## Where things are

Everything uses the lab frame, like the rest of the collection: 0 is on the floor, in the middle of the front screen; x goes to the right, y up, z into the room. A virtual object 2 m into the room and 1.5 m high stands at x 0, y 1.5, z 2.

## Settings

- Use Viewer Objects: the virtual objects of virtual_object_viewer. Not the room box, paths or the projection preview: those would show up twice
- Geometry: your own Geometry COMP, used while Use Viewer Objects is off. Empty: the example torus
- Cube Face Size: pixels per face; the output is 4 x 2 faces (1024 gives 4096 x 2048). Larger is sharper and heavier
- Navigator: the nav360 to follow. Its eye height, room turn and room depth are used
- Follow Viewer: on, the 360 is rendered from where the nav360 viewer stands (its Eye Position), so an object near you looks bigger and shifts as you walk; off, always from the room centre at the viewer's eye height. Leave on unless the position jumps around
- Move (m): moves the geometry, x to the right, y up, z into the room. 0 0 0 leaves it where it is
- Turn (deg): turns the geometry round its own middle, seen from above. Positive turns it to the left
- Spin (deg/s): keeps turning it round its own middle. 360 is one full turn a second, negative turns the other way, 0 is still
- Status: what it renders and from where

## Normal, not bugs

- Move, Turn and Spin do not change your geometry or its parameters: geo360 moves its own camera the other way, which looks the same.
- With Use Viewer Objects, "its own middle" is the middle of all virtual objects together, so they turn as a group.
- Status says Navigator not found: the camera stands in the room centre, 1.6 m high, facing the front screen.
- The output is mostly transparent: only the geometry is drawn, over the background input (black when nothing is wired in).
