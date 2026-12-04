---
tags:
  - lab-tools/full-text
  - lab-tools/overview
repository: https://github.com/SpatialComputingL/Td-updates
software: TouchDesigner 2025.33230, Max 9.1.5
license: Apache-2.0
updated: 2026-12-04
---
## Info 
The Spatial Computing Lab (LUCAscl\*) gives artists, students and researchers a shared set of custom [TouchDesigner](https://derivative.ca/) components ("toxes"). These components hide the lab's specific hardware behind a small number of stable interfaces. There are fourteen components and one upgrade helper, grouped into these layers:

- **Sensing:** body tracking and camera images from [Azure Kinect](https://learn.microsoft.com/en-us/previous-versions/azure/kinect-dk/) sensors.
- **Spatial logic:** virtual objects and their viewer, recorded paths, and calculations between bodies, objects and images.
- **360 video input:** a 360 film navigated by turning the body, sent to the walls and floor.
- **Sound analysis:** sound turned into control values.
- **Output:** wall projection, floor projection and [third-order ambisonic](https://en.wikipedia.org/wiki/Ambisonics) sound.

Together they let a user go from a tracked body in the room to an image or sound that responds to it, without rebuilding the lab's signal chain. The components are meant to be used both at home and in the lab. Projects can be prepared and simulated remotely, and then run at full resolution and with live sensor data on site. On the sound side, the components are complemented by a rendering patch in [Max/MSP](https://cycling74.com/products/max). This note describes the system the components belong to, the conventions they share and how the other notes in this collection fit together.

## System overview
The components are tied to one physical space and its hardware:

| Subsystem | Configuration |
|---|---|
| Room | approx. 5 × 5 × 3.5 m (width × depth × height). The entrance (the "gap") is on the south side. |
| Rigging | a grid of scaffold pipes suspended below the concrete ceiling. It carries the sensors (on drop rods), the elevated loudspeakers and the projectors |
| Sensing | three Azure Kinect sensors (depth + RGB) mounted on the ceiling grid, used as cameras and for skeleton tracking of several people at once, fused into one skeleton per person |
| Image | three fixed projection walls: left, centre and right as seen from the entrance (west, north and east). They can be used as three channels or one panoramic image. There is also a floor projection. A fourth (south) wall is mobile and is not installed by default. |
| Sound | 16 full-range loudspeakers in a third-order ambisonic layout, plus one subwoofer |
| Computing | an [HP Z8](https://www.hp.com/us-en/workstations/z8.html) workstation running TouchDesigner 2025.33230 with an [Educational licence](https://docs.derivative.ca/Licensing) (content, tracking, control), and a Windows NUC running Max 9.1.5 (ambisonic rendering, see [[Max-MSP ambisonic renderer]]). The Kinects are connected to a separate [Intel NUC](https://en.wikipedia.org/wiki/Intel_NUC), the [[Azure Kinects calibration]], which calibrates and fuses the sensors and streams skeletons ([OSC](https://opensoundcontrol.stanford.edu/)) and images ([NDI](https://ndi.video/)). |
| Transport | [Dante](https://www.getdante.com/) audio network at 48 kHz (Dante Via on the workstation, Dante Virtual Soundcard on the NUC). OSC carries positions. |

## Shared conventions

All components follow the same conventions. Once you know them for one component, you know them for the rest.

- **Units and axes.** Positions are in metres. **X** = width, **Y** = height, **Z** = depth. The sound system uses the same frame: Z = 0 is the north wall, Z increases towards the entrance, and the reference listening point is at X = 0, Y = 1.5 m (ear height), Z = 2.5 m (room centre).
- **Data types.** Each component uses the native TouchDesigner family that fits the data:
  - images are **[TOPs](https://docs.derivative.ca/TOP)**
  - positions, distances and control values are **[CHOPs](https://docs.derivative.ca/CHOP)**
  - geometry is **[POPs](https://docs.derivative.ca/POP)**, the GPU-based point operators that replaced [SOPs](https://docs.derivative.ca/SOP) in October 2026
- **Configure pattern.** Components that build their own outlets or windows (camera, projections) rebuild only when you press *Configure*. This keeps a running performance from being rebuilt by accident. The skeleton sensor is the exception: its outlets follow the joint list by themselves, and its *Configure* re-initialises the sensors on the Kinect host.
- **Named nulls.** Users attach a named `null` to each outlet (`null_head`, `null_cam_left`, …) and work from those. If a component is reconfigured or updated, references to the nulls still work.
- **Home/lab parity.** Every component that depends on the lab can run without it:
  - the skeleton sensor can follow the mouse instead of a body
  - the projection components have a *License* switch that changes between home resolution, which stays within the 1280 × 1280 limit of TouchDesigner's free Non-Commercial licence, and full lab resolution, which the lab's Educational licence allows.
  - all components behave the same either way, so a patch built at home runs unchanged in the lab.
- **"Normal, not bugs".** Each component documents behaviour that looks like a fault but is expected, such as empty outputs outside the lab or a source that takes a moment to appear. This saves time when troubleshooting on site.

## Architecture

The tools fall into three stages, and data moves from sensing through spatial logic to output.

- **Sensing.** The Azure Kinect sensor delivers joints (CHOP). The Azure Kinect camera delivers images (TOP).
- **Spatial logic.** Calculations (CALC) works out distance, inside and fade. The Virtual object viewer is for verification only. The Virtual object provides a shape (POP) and a position (CHOP).
- **Output.** Ambisonics sound control (Max/MSP, 16 + 1 channels), Wall projection (left / centre / right, panoramic) and Floor projection.

The sensor's joints go to Calculations and to the Virtual object viewer. Calculations passes its control value on to the outputs, and the Virtual object's position can also go to the outputs directly.

A typical interaction chain:

1. A tracked joint (for example the right hand) comes from the **sensor**.
2. A **virtual object** (for example a sphere with a soft outer shell) is placed in the room.
3. **CALC** turns their spatial relation into one control value.
4. That value drives the content, which reaches the audience through the **wall and floor projections** and through **ambisonics sound control**. The sound component can also take the virtual object's position directly, so the object can be heard in the room.

## Reading guide

| Note | Layer | In | Out |
|---|---|---|---|
| [[Azure Kinects calibration]] | Sensing (back end) | 3 × Azure Kinect | fused skeletons (OSC), images (NDI) |
| [[Azure Kinect sensors]] | Sensing | none | one CHOP per joint (tx ty tz) |
| [[Azure Kinect cameras]] | Sensing | none | one TOP per sensor |
| [[Virtual objects]] | Spatial logic | optional position (CHOP) | shape (POP), position + size (CHOP) |
| [[Calculations]] | Spatial logic | 2 POPs (or CHOPs); joints; a position | 1 CHOP; body heading; panorama and floor UV |
| [[Path recorder]] | Spatial logic (work in progress) | an object or position CHOPs | a timed path (CHOP) |
| [[360 navigation]] | Video input | 360 film or 2:1 TOP (e.g. geo360, research), body heading (CHOP) | view, walls, floor (TOP) |
| [[Virtual object viewer]] | Spatial logic | positions (CHOP), shapes (POP) | 3D preview |
| [[Ambisonics sound control]] | Output | one position per source (CHOP) + audio | ambisonic mix on the speaker array |
| [[Max-MSP ambisonic renderer]] | Output (back end) | OSC positions + 16 Dante audio channels | 16 + 1 loudspeaker feeds |
| [[Wall projection]] | Output | 1–3 TOPs | projection window, resolution CHOP |
| [[Floor projection]] | Output | 1 TOP | projection window, resolution CHOP |
| [[Audio analysis]] | Sound (analysis) | files, devices, CHOPs | levels per track (CHOP), audio per track for Ambisonics |
| [[Simulator]] | Simulation (research) | nav360 outputs, mouse / recording / sensor | rehearsal view |

Each note follows the same structure: an opening summary, role in the setup, technical specification, parameters, outputs, limitations and relations to the other components. The shorter user READMEs are stored next to each `.tox` and inside the example `.toe`. Other equipment in the lab (alternative sensors, controllers, software) and learning resources are listed in [[Inventory]].

## Project structure and updates

The components are distributed as one folder: an example `.toe` project file (`collection_base.toe`, which shows every component at work), a `toxes` folder that holds each `.tox` and its README, and an `example` folder with smaller projects (since December 2026: *Audio analysis 8channels*).

- Keep the `.toe` and the `toxes` folder together in one project folder with a name of your choice. This makes it easy to move the project between your own computer and the lab workstation.
- You can rename the `.toe` freely. Do **not** rename the `.tox` files or their READMEs, because updates replace them by name.
- To update a component, download the new `.tox` and replace the old one in the `toxes` folder. Components are built so that the parameter values stored in your project survive the update.
- TouchDesigner does not autosave. Save often with Cmd/Ctrl + S. TouchDesigner keeps the numbered backups itself.

**Revision, 2 October 2026 (SOP → POP).**
- `virtual_object` and `virtual_object_viewer` now output POPs, which run on the GPU, so scenes with many objects are noticeably faster.
- Each virtual object has its own colour.
- Four separate calculation components (`DIST_between_points`, `DIST_to_object`, `IN_or_OUT_object`, `FADE_to_sphere`) were replaced by one component, CALC. Its output channels are `center_dist`, `shell_dist`, `inside` and `fade`.
- Patches made before this revision need to:
  - swap the old calculators for CALC
  - update their channel references
  - give a POP to anything that expected a SOP

**Revision, 4 December 2026.**
- New: `nav360` (360 film navigated by the body, onto walls and floor), `path_recorder` (record and replay paths), `CALC_xyz_to_uv` (room position to panorama and floor image), `CALC_normal_and_angle` (body heading, with a simulated body at home), `CALC_direction_3d` (heading and tilt from three points, work in progress), `audio_analysis_ctrl` (sound to control values) and `upgrade_virtual_objects`.
- `virtual_object` and `virtual_object_viewer` are containers with view tabs; the viewer previews the wall and floor projections on the room, to scale.
- `Ambisonics_sound_ctrl`: markers, channel and gain per source, falloff curves, *Link audio analysis* and a stereo monitor. *Rangegain* is now *Range*; source 1 is block 1.
- `CALC` takes CHOPs as well as POPs (*Chop/Pop*).
- The example project is now `collection_base.toe`; components and annotations are coloured by layer, as in the research catalogue.
- Patches made before this revision need to:
  - run `upgrade_virtual_objects` and replace the viewer by hand
  - check their Ambisonics sources (block numbers shifted) and re-enter Audio CHOP and Range if needed

## Design rationale

The components follow one lesson from running the lab: visiting researchers have limited time on site, and that time should go to the parts of the work that need the physical room. Interfaces stay stable and the lab can be simulated, so most of the setup can be done remotely. Users can work with the lab at different depths:

- treat each component as a black box
- open it up and adapt it
- skip it entirely and work with the raw data streams

## Source and licence

- Component repository: <https://github.com/SpatialComputingL/Td-updates>
- The components are released under the **[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)**. You may use, modify and redistribute them, including commercially, as long as you keep the licence and copyright notice and state any changes.
- Context: [[Abstract Spatial Computing Lab]]
