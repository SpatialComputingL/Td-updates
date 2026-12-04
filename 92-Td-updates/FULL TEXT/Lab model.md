---
tags:
  - lab-tools/full-text
  - lab-tools/overview
viewer: "Knowledge/LUCA/Tools/Research Catalogue/3D/lab-3d-viewer.html"
updated: 2026-10-10
---
## Info
This 3D model is an interactive spatial reference for the Spatial Computing Lab. It shows the three fixed projection walls, the floor projection, the mobile fourth wall, the ceiling grid, the sixteen loudspeakers, the [Azure Kinect](https://learn.microsoft.com/en-us/previous-versions/azure/kinect-dk/) sensors and the reference listening point, all in the room coordinate frame used by every lab component. It is meant to answer *where is what?* before a visit: to plan where zones and virtual objects go relative to the walls and the entrance, to understand the speaker layout behind [[Max-MSP ambisonic renderer]], and to compare positions in [TouchDesigner](https://derivative.ca/) with the physical room.

## Contents and sources

| Element | Source | Status |
|---|---|---|
| Room volume 5 × 5 × 3.5 m, three fixed walls, floor | lab documentation | measured |
| Mobile fourth wall (south) | lab documentation | shown on demand; not installed by default |
| 16 loudspeakers | speaker calibration (iteration 22) | measured |
| Reference listening point (0, 1.5, 2.5) | [ambisonic](https://en.wikipedia.org/wiki/Ambisonics) renderer | defined |
| Ceiling grid (scaffold pipes below the concrete ceiling) | photo | **schematic**: height and spacing not measured |
| 3 Azure Kinect sensors (position and tilt) | sensor Transform [CHOPs](https://docs.derivative.ca/CHOP) in TouchDesigner | calibrated |

Approximate elements are drawn faded and labelled *approx.* in the viewer. The subwoofer is not drawn: it radiates omnidirectionally and its position has no effect on decoding.

## Coordinate frame

Metres. **X** = width (west −, east +), **Y** = height, **Z** = depth. The origin is on the floor at the middle of the north (centre) wall. Z increases towards the entrance (south). This is the same frame used by [[Azure Kinect sensors]], [[Virtual objects]] and the sound system, so a position read in the viewer can be typed straight into a component.

## Using the viewer

- **Views:**
  - *3D* overview
  - *Floor plan*: top-down, with north at the top
  - *From entrance*: what a visitor sees on entering
  - *Listener*: from the reference listening point, looking north
- **Layers:** walls and floor, mobile wall, loudspeakers, sensors, ceiling grid, helpers and labels can each be switched on or off.
- **Details:** click any object to see its coordinates. For speakers this includes azimuth, elevation and distance to the listening point.
- **Download .glb:** exports the geometry as a standard [glTF](https://www.khronos.org/gltf/) binary, for use in [Blender](https://www.blender.org/), game engines or other 3D tools.
- Add `?view=top` (or `entrance`, `listener`) to the URL to open the viewer on a specific view.

## Technical notes

- **One small file.** The model is not a stored mesh. It is built in the browser from a short data block at the top of the HTML file, with [three.js](https://threejs.org/) loaded from a CDN. The file is about 15 KB, so it hardly uses any of the website's storage. To update a position, edit the numbers in that data block. Nothing else needs to change.
- **Not a scan.** The model is schematic. A [photogrammetric](https://en.wikipedia.org/wiki/Photogrammetry) or [LiDAR](https://en.wikipedia.org/wiki/Lidar) scan of the room can be added later as a `.glb` and loaded into the same viewer.

## Viewer

The interactive viewer is next to this note on the map.

## Relations

- [[Lab Tools]] (system overview)
- [[Max-MSP ambisonic renderer]] (speaker table)
- [[Azure Kinect sensors]], [[Wall projection]], [[Floor projection]]
