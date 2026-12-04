# Virtual object viewer

Shows tracked points and virtual objects together in one 3D scene,
with the wall and floor projections drawn on the room if you want.
Use it to check where everything is, and to rehearse at your desk what the room will look like.
It only displays, it changes no data.

In: positions (CHOP) and shapes (POP) · Out: preview

Last updated: 2026-12-01

## How to use

1. Wire joint outlets of Sensor - Azure skeleton into the green inputs. Each becomes a sphere.
2. Virtual objects in the same network appear with their own colour.
3. Pick a view with the tabs: Perspective, Top, Front, Right.
4. To see your projections, click **Projection**. `wall_projection`, `floor_projection` or both: one is enough.

## Settings

- Viewport: the same as the tabs. Clicking a tab also puts that camera back in place.
- Projection preview: draws the projections on the walls and floor. Off by default; off costs nothing.
- Detail: Preview (default, small images), Half (half your resolution) or Full (its own resolution).
- Showing: what is drawn, and from which component.
- Style: Grey (default), Color, Wireframe or None. None shows only the projected images, without room, shapes, points or grid. You can't turn that picture with the mouse; use the tabs.
- Floor: shows or hides the plain floor

## To scale

The projection preview is to scale: walls of 5 x 3.3 m and a floor of 5 x 5 m, which your images fill completely. The top of the floor image meets the centre wall, its left side the left wall. It shows your images after the projection component's Fit, before they are split over the projectors; blending, brightness and shadows are not simulated. In Single projection mode the image is on the centre wall.

## Outputs

- Preview: 3D scene, the wireframe box is the room

## Normal, not bugs

- A wall or the floor stays empty: that projection component is missing, or nothing is wired into that input.
- Panoramic: only input 1 is used. A narrower image with Fit on Native Resolution covers only the middle, as in the lab.
- "no projection component found": put `wall_projection` or `floor_projection` beside the viewer, or one network above it.
- A cook loop warning: do not feed a render of this viewer back into a projection component while the preview is on.
- Empty picture with Style None: the projection preview is off.
- Everything in one spot: nothing wired, or the sensor isn't running.
- A virtual object is missing: it is hidden, or not in the same network as the viewer.
- All objects hidden: an empty room.
- Spheres frozen: the source is frozen. Check the sensor.
- A sphere outside the box: position out of range, or outside the sensor's field.
- Low-resolution preview: it's a node preview. Open a bigger viewer.
