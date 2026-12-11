# Virtual object

Puts an invisible shape (sphere, box, cylinder) in the room for other components to interact with.

In: position (CHOP, optional) · Out: shape (POP) and position + size (CHOP)

Last updated: 2026-12-01

## How to use

1. Pick a shape in Virtual Object.
2. Set the size, Position XYZ and Rotate XYZ.
3. Wire the blue output into Calculations. The Virtual object viewer beside it shows the object by itself.
4. Wire the green output into anything that needs the position, e.g. a sound source.

## Settings

- Virtual Object: shape, sphere, box or cylinder
- Width X, Height Y, Depth Z, Radius: size. Only the fields for the current shape are active.
- Position XYZ, Rotate XYZ: place in the room (X = width, Y = height, Z = depth)
- Get pos (shift+m): grab a position instead of typing it
- Outer shell + Radius: sphere only, a larger outer sphere for a soft edge, used by Fade to sphere
- Viewport: preview camera only. The tabs in the viewer (Perspective, Top, Front, Right) do the same and put the camera back in place. In Top, Front and Right you can drag the object.
- Hide in viewer: leaves this object out of `virtual_object_viewer`. The **Hide** tab does the same; it is white while hidden.

## Outputs

- Blue: the shape as a POP
- Green: center position tx ty tz and a size value from the radius

## Normal, not bugs

- Size fields greyed out: they belong to another shape.
- Outer shell greyed out: not a sphere.
- Preview looks squashed or off-centre: that's the viewport. Switch it.
- Colour: it follows the number at the end of the name (`virtual_object`, `virtual_object1`, ...), also after renaming.
- Nothing visible in the room: this only makes the shape. Draw it with the viewer or a projection.
- Not in the viewer: keep virtual objects and the viewer in the same network, with names starting `virtual_object`.
