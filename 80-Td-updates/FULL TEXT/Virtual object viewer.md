---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: virtual_object_viewer.tox
readme: "[[virtual_object_viewer-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
---
## virtual_object_viewer.tox
**Layer:** spatial logic (verification)
**In:** positions (CHOP), shapes (POP)
**Out:** 3D preview, optionally with the projections on the room

The viewer shows tracked points and virtual objects together in one 3D scene of the lab. Its only job is to check that everything is where you expect it to be. It does not change any data. The physical room is otherwise blind to what the system "thinks", and the viewer makes that state visible. Most spatial interaction design depends on this view for debugging and for explaining a setup.

## Role in the setup

Interaction logic in the lab is invisible: virtual objects have no physical form, and tracking errors cannot be seen in the room. The viewer is where the sensor layer and the spatial-logic layer can be checked together before content is connected to the outputs.

## Technical specification

- **Scene.** A wireframe box shows the physical room. Inside it, every tracked point wired into the green inputs is drawn as a sphere, and every [[Virtual objects]] in the same network is drawn in its own colour.
- **Automatic discovery.** Virtual objects beside the viewer (same network, names starting `virtual_object`) are found automatically. They do not need to be wired one by one. When all of them are hidden the viewer shows an empty room.
- **Viewports.** Tabs in the viewer switch between perspective, top, front and right; choosing one also resets that camera. The perspective view gives a quick overall check. The top view works as a live floor plan, which is useful for placing zones relative to the entrance and the projection surfaces.
- **Projection preview.** The images that [[Wall projection]] and [[Floor projection]] receive are drawn on the room's three walls and floor, to scale (walls 5 x 3.3 m, floor 5 x 5 m), following panoramic and single mode (single on the centre wall). The components are found beside the viewer or in a network above it; either one is enough. Images are shown at 128 px on the long side, at half resolution or at full resolution. With the preview off nothing extra is processed. Projector blending, brightness and shadows are not simulated, and a render of the viewer must not be fed back into a projection.
- **Read-only.** The component has no side effects. You can add or remove it at any time without changing a patch's behaviour.

## Parameters

| Parameter | Function |
|---|---|
| Viewport | perspective, top, front, right (also as tabs) |
| Projection preview, Detail, Showing | projections on the room: on or off; preview, half or full images; what is shown |
| Style | grey (default), one colour per object, wireframe, or none (projected images only, a render without grid) |
| Floor | shows or hides the plain floor |

## Outputs

- Preview: a 3D render of the scene. The node preview is low resolution; open a larger viewer when you need detail.

## Limitations and expected behaviour

- **Everything in one spot:** nothing is wired, or the sensor isn't running.
- **Spheres frozen:** the source is frozen. Check the sensor.
- **A sphere outside the box:** the position is out of range, or outside the sensor's field of view.
- **Low-resolution preview:** this is a node preview. Open a bigger viewer.

## Relations

- ← [[Azure Kinect sensors]] (green inputs)
- ← [[Virtual objects]] (automatic)
- ↔ [[Calculations]] (the viewer shows the geometry that CALC measures)
- ← [[Wall projection]], [[Floor projection]] (projection preview)

## References

- User README: [[virtual_object_viewer-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
