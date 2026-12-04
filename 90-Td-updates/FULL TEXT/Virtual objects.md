---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: virtual_object.tox
readme: "[[virtual_object-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
updated: 2026-12-04
---
## virtual_object.tox
**Layer:** spatial logic
**In:** position ([CHOP](https://docs.derivative.ca/CHOP), optional)
**Out:** shape ([POP](https://docs.derivative.ca/POP), blue), position + size (CHOP, green)

A virtual object is an invisible geometric volume (a sphere, box or cylinder) that you place in the physical room for other components to interact with. It does not draw anything itself. It is a spatial definition that other components can measure against, listen to or display. It is the basic building block of the lab's interaction logic: zones, triggers, attractors and sound sources are all made from virtual objects.

## Role in the setup

Virtual objects connect the tracked body to the content. A tracked hand has no meaning until it can be related to something. The virtual object provides that "something" in the shared room frame. Its shape output feeds [[Calculations]] and the [[Virtual object viewer]]. Its position output can place a sound source in [[Ambisonics sound control]].

## Technical specification

- **Primitives.** You can choose a sphere (radius), a box (width X, height Y, depth Z) or a cylinder. Only the size fields that belong to the current shape are active.
- **Transform.** *Position XYZ* and *Rotate XYZ* place the object in the room frame (metres; X = width, Y = height, Z = depth). If you wire a CHOP into the optional input, it drives the position, so an object can follow a tracked joint or an animated path.
- **Soft boundary.** For spheres, *Outer shell* adds a second, larger radius around the core. The space between the two radii is a transition zone that CALC uses for its *Fade to sphere* calculation.
- **GPU geometry.** Since the October 2026 revision, the shape is a **POP** (point operator), so geometry is processed on the GPU. Scenes with many objects stay responsive. Each object gets its own colour, which the viewer picks up automatically.
- **Closed volumes.** Distances and inside/outside tests only make sense for closed shapes. All built-in primitives are closed.
- **Position capture.** *Get pos* (shift + M) captures a position interactively instead of typing it.
- **Viewer.** Since December 2026 the component is a container with its own viewer: tabs *Perspective*, *Top*, *Front* and *Right* (which also put that camera back in place); in Top, Front and Right the object can be dragged. A **Hide** tab, like *Hide in viewer*, leaves the object out of the [[Virtual object viewer]].
- **Colour.** Each object's colour follows the number at the end of its name (`virtual_object`, `virtual_object1`, …), also after renaming.
- **Following a path.** A [[Path recorder]] can record an object's route and make it, or another object, follow it (*Attach* writes expressions into Position XYZ; the object itself is unchanged).
- **Upgrading older patches.** Because the component changed from a null COMP to a container, replacing the `.tox` is not enough in an older patch: `upgrade_virtual_objects` swaps old objects for new ones and keeps names, settings (values, expressions, binds), placement and wires; with *Keep Old Versions* it first saves each old object to `Backup_virtual_objects/`. Its *Check* lists what would change, including what is not carried over (values on the old Xform page, 3D parent wires, parameters added by hand).

## Parameters

| Parameter | Function |
|---|---|
| Virtual Object | shape: sphere, box or cylinder |
| Width X, Height Y, Depth Z, Radius | size. Only the fields for the current shape are active. |
| Position XYZ, Rotate XYZ | placement in the room frame |
| Get pos (shift + M) | captures a position instead of typing it |
| Outer shell + Radius | sphere only. Adds an outer sphere for a soft edge, used by Fade to sphere. |
| Viewport | camera for the node preview only, as the viewer tabs. It does not move the object. |
| Hide in viewer | leaves the object out of the Virtual object viewer (also the Hide tab) |

## Outputs

- **Blue (POP):** the shape geometry, for CALC and the viewer.
- **Green (CHOP):** centre position `tx ty tz` and a size value taken from the radius. In [[Ambisonics sound control]], this size value sets the source's *Rangegain*.

## Limitations and expected behaviour

- **Size fields greyed out:** they belong to another shape.
- **Outer shell greyed out:** the shape is not a sphere.
- **Preview looks squashed or off-centre:** this is the preview viewport. Switch viewports.
- **Not in the viewer:** it is hidden, or not in the same network as the viewer, or its name does not start with `virtual_object`.
- **Nothing visible in the room:** this is expected. The component only defines the shape. To see it, use the viewer or render it into a projection.

## Relations

- → [[Calculations]] (input 2, typically)
- → [[Virtual object viewer]]
- → [[Ambisonics sound control]] (position and size of a sound source)
- ← [[Azure Kinect sensors]] (optional: the object follows a joint)
- ↔ [[Path recorder]] (records its route, or makes it follow one)

## References

- User README: [[virtual_object-README]]; upgrader: [[upgrade_virtual_objects-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
