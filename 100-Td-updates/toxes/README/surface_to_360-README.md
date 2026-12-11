# surface_to_360 (work in progress)

Lays an image on the walls and floor of the room, on the surface nearest to a point. Near a corner the image folds onto the next surface, so it flows from the floor up a wall or from one wall onto the next.
Use it to show something where an object is: a spot, a shape, a picture, a mask.

In 1: a CHOP with `tx ty tz`, e.g. a virtual_object or path_recorder (one sample per stamp, lab coordinates: 0 at the front screen, floor level, middle of its width; z into the room) · In 2: the image (any TOP; nothing wired: a soft white circle) · Out 1: wall strip · Out 2: floor (TOPs, transparent where there is no image)

Last updated: 2026-12-11

## How to use

1. Wire a position into input 1: a virtual_object, path_recorder, a tracked joint as a CHOP.
2. Wire any image into input 2, or keep the circle.
3. Leave **Navigator** on nav360: the outputs then have exactly the size and layout of nav360's walls and floor.
4. Put out 1 over nav360's walls and out 2 over its floor (Over TOP), or use them alone on black, and send them to `projection_wall` and `projection_floor`.

## Settings

- Navigator: the nav360 whose Room tab sets the room size and the floor's turn and mirror
- Mode: **Nearest** (always on the nearest surface) or **Touch** (the same, but it fades out as the point moves away from the surface)
- Reach: Touch only, the distance in metres at which the image is gone
- Size: width of the image in metres, the same on every surface; the height follows the image
- Rotate: turns the image on its surface. On the floor, up is towards the front wall
- Position, Room Width, Depth, Height: used only without an input or a Navigator

## Normal, not bugs

- The wall strip is left wall, front wall, right wall side by side, as in nav360; there is no back wall or ceiling, so nothing lands there.
- Where three surfaces meet in one corner the image is cut a little.
- An image without alpha (a photo) shows as a full rectangle.
- Several stamps (several samples) use the same image; up to 32.
