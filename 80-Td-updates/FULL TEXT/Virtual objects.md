---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: virtual_object.tox
readme: "[[virtual_object-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
---
## virtual_object.tox
**Layer:** spatial logic
**In:** position (CHOP, optional)
**Out:** shape (POP, blue), position + size (CHOP, green)

A virtual object is an invisible geometric volume (a sphere, box or cylinder) that you place in the physical room for other components to interact with. It does not draw anything itself. It is a spatial definition that other components can measure against, listen to or display. It is the basic building block of the lab's interaction logic: zones, triggers, attractors and sound sources are all made from virtual objects.

## Role in the setup

Virtual objects connect the tracked body to the content. A tracked hand has no meaning until it can be related to something. The virtual object provides that "something" in the shared room frame. Its shape output feeds [[Calculations]]; the [[Virtual object viewer]] in the same network picks the object up by itself. Its position output can place a sound source in [[Ambisonics sound control]].

## Technical specification

- **Primitives.** You can choose a sphere (radius), a box (width X, height Y, depth Z) or a cylinder. Only the size fields that belong to the current shape are active.
- **Transform.** *Position XYZ* and *Rotate XYZ* place the object in the room frame (metres; X = width, Y = height, Z = depth). If you wire a CHOP into the optional input, it drives the position, so an object can follow a tracked joint or an animated path.
- **Soft boundary.** For spheres, *Outer shell* adds a second, larger radius around the core. The space between the two radii is a transition zone that CALC uses for its *Fade to sphere* calculation.
- **GPU geometry.** Since the October 2026 revision, the shape is a **POP** (point operator), so geometry is processed on the GPU. Scenes with many objects stay responsive. Each object gets its own colour from the number at the end of its name (no number counts as 0); the component and the viewer follow it, also after a rename.
- **Closed volumes.** Distances and inside/outside tests only make sense for closed shapes. All built-in primitives are closed.
- **Position capture.** *Get pos* (shift + M) captures a position interactively instead of typing it.

## Parameters

| Parameter | Function |
|---|---|
| Virtual Object | shape: sphere, box or cylinder |
| Width X, Height Y, Depth Z, Radius | size. Only the fields for the current shape are active. |
| Position XYZ, Rotate XYZ | placement in the room frame |
| Get pos (shift + M) | captures a position instead of typing it |
| Outer shell + Radius | sphere only. Adds an outer sphere for a soft edge, used by Fade to sphere. |
| Viewport | camera for the node preview only, also as tabs in the viewer (choosing one resets that camera) |
| Hide in viewer | leaves the object out of the [[Virtual object viewer]], also as the *Hide* tab |

## Outputs

- **Blue (POP):** the shape geometry, for CALC and the viewer.
- **Green (CHOP):** centre position `tx ty tz` and a size value taken from the radius. In [[Ambisonics sound control]], this size value sets the source's *Rangegain*.

## Limitations and expected behaviour

- **Size fields greyed out:** they belong to another shape.
- **Outer shell greyed out:** the shape is not a sphere.
- **Preview looks squashed or off-centre:** this is the preview viewport. Switch viewports.
- **Nothing visible in the room:** this is expected. The component only defines the shape. To see it, use the viewer or render it into a projection.
- **Not shown in the viewer:** the object and the viewer have to sit in the same network, and the object's name has to start with `virtual_object`.

## Relations

- → [[Calculations]] (input 2, typically)
- → [[Virtual object viewer]]
- → [[Ambisonics sound control]] (position and size of a sound source)
- ← [[Azure Kinect sensors]] (optional: the object follows a joint)

## References

- User README: [[virtual_object-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
