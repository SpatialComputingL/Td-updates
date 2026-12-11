---
tags:
  - lab-tools/full-text
  - lab-tools/spatial-logic
component: virtual_object_viewer.tox
readme: "[[virtual_object_viewer-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
updated: 2026-12-04
---
## virtual_object_viewer.tox
**Layer:** spatial logic (verification)
**In:** positions ([CHOP](https://docs.derivative.ca/CHOP)), shapes ([POP](https://docs.derivative.ca/POP))
**Out:** 3D preview

The viewer shows tracked points and virtual objects together in one 3D scene of the lab. Its only job is to check that everything is where you expect it to be. It does not change any data. The physical room is otherwise blind to what the system "thinks", and the viewer makes that state visible. Most spatial interaction design depends on this view for debugging and for explaining a setup.

## Role in the setup

Interaction logic in the lab is invisible: virtual objects have no physical form, and tracking errors cannot be seen in the room. The viewer is where the sensor layer and the spatial-logic layer can be checked together before content is connected to the outputs.

## Technical specification

- **Scene.** A wireframe box shows the physical room. Inside it, every tracked point wired into the green inputs is drawn as a sphere, and every [[Virtual objects]] in the project is drawn in its own colour.
- **Automatic discovery.** Virtual objects in the project are found automatically. They do not need to be wired one by one.
- **Views.** Tabs choose *Perspective*, *Top*, *Front* and *Right*; clicking a tab also puts that camera back in place. The perspective view gives a quick overall check. The top view works as a live floor plan, which is useful for placing zones relative to the entrance and the projection surfaces.
- **Projection preview** (December 2026). The *Projection* tab draws the images of [[Wall projection]] and [[Floor projection]] on the room, to scale: walls of 5 × 3.3 m and a floor of 5 × 5 m, which the images fill completely. The top of the floor image meets the centre wall, its left side the left wall. It shows the images after the projection component's Fit, before they are split over the projectors; blending, brightness and shadows are not simulated. In Single projection mode the image is on the centre wall. *Detail* sets the preview size (Preview, Half or Full resolution); off, it costs nothing. One projection component beside the viewer, or one network above it, is enough.
- **Styles.** Grey (default), Color, Wireframe, or None, which shows only the projected images without room, shapes, points or grid: a quick rehearsal of what the room will look like.
- **Paths.** A [[Path recorder]] beside the viewer shows its played path in the recorder's style (a light line, blue points, a green playhead), unless its *Hide in viewer* is on.
- **Hidden objects.** Objects with *Hide in viewer* (or their Hide tab) on are left out; with all hidden the room is empty.
- **Read-only.** The component has no side effects. You can add or remove it at any time without changing a patch's behaviour.

## Parameters

| Parameter | Function |
|---|---|
| Viewport | Perspective, Top, Front or Right, as the tabs |
| Projection preview, Detail, Showing | draws the wall and floor projections on the room |
| Style | Grey, Color, Wireframe or None |
| Floor | shows or hides the plain floor |

## Outputs

- Preview: a 3D render of the scene. The node preview is low resolution; open a larger viewer when you need detail.

## Limitations and expected behaviour

- **Everything in one spot:** nothing is wired, or the sensor isn't running.
- **Spheres frozen:** the source is frozen. Check the sensor.
- **A sphere outside the box:** the position is out of range, or outside the sensor's field of view.
- **Low-resolution preview:** this is a node preview. Open a bigger viewer.
- **A wall or the floor stays empty:** that projection component is missing, or nothing is wired into that input. *No projection component found:* put one beside the viewer or one network above it.
- **Panoramic:** only input 1 is used; a narrower image with Fit on Native Resolution covers only the middle, as in the lab.
- **Cook loop warning:** a render of this viewer is fed back into a projection component while the preview is on.
- **Empty picture with Style None:** the projection preview is off.

## Relations

- ← [[Azure Kinect sensors]] (green inputs)
- ← [[Virtual objects]] (automatic)
- ← [[Wall projection]], [[Floor projection]] (projection preview)
- ← [[Path recorder]] (path display)
- ↔ [[Calculations]] (the viewer shows the geometry that CALC measures)

## References

- User README: [[virtual_object_viewer-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
