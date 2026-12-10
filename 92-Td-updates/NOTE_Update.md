# Update 92: 360 navigation, audio analysis, paths, projection preview

**Status:** prepared December 4, 2026, extended December 10. Compared with update 75 (October 2, 2026). The projection changes were tested on the lab projectors; the rest is not yet tested in the lab.

## New components

- **`nav360`**: look around in a 360 video by turning your body, on one screen or on the walls and floor. Wire a heading into its input, e.g. from `CALC_normal_and_angle`. A second input takes your own 2:1 image. Tabs Film, Body, Feel and Room; a test signal shows direction, eye height, floor front and stutter.
- **`CALC_normal_and_angle`**: the direction a body faces (0 to 360 degrees) from two points, e.g. the shoulders. With nothing wired in it simulates a body, so you can work at home.
- **`CALC_direction_3d`** (work in progress): heading and tilt from three points (shoulders and head), so `nav360` can also look up and down with the body (Enable Pitch). Simulates a body without points.
- **`audio_analysis_ctrl`**: plays or listens to up to 18 tracks (files, microphones, CHOPs) and gives low, mid, high and total per track, 0 to 1, to drive visuals. A loudness curve you drag on its panel. For a presentation: one **Global** copy leads student copies (**Followers**), which take its sound and inputs, and the settings it shares (Global page).
- **`path_recorder`** (work in progress): records where an object goes, point by point or continuously, and plays it back as a smooth timed path that another object follows. Saves and loads paths as `.tsv`.
  - **Sources**: drag in as many CHOPs and objects as you like (a wired CHOP is added by itself). Channels are read in threes as `<source>:tx ty tz`.
  - **Orientation**: records turns too, e.g. the heading of `CALC_normal_and_angle` or heading and tilt of `CALC_direction_3d`. **Orient** on the Play page turns the follower: Off, Along Path or Recorded.
  - Every point can have its own interpolation and ease (`interp`, `ease` columns). Attach also binds the rotation and refuses an object another recorder drives. Shift+M belongs to one recorder at a time.
- **`CALC_xyz_to_uv`** (work in progress): where a point in the room lands in the 360 panorama and on the floor image, to place a spot or mask exactly where an object is. In `collection_base.toe` it is wired after `path_recorder`: `circle1` follows the object on the floor image, `circle2` in the panorama. **Centre UV** is on, so the values go straight into Circle and Transform TOPs.
- **`geo360`**: draws 3D geometry into the 360 image, from where the nav360 viewer stands, so virtual objects appear in the film on the walls and floor. Wire it into nav360's second input. **Use Viewer Objects** takes the objects of `virtual_object_viewer`; otherwise your own Geometry COMP or an example torus. **Move**, **Turn** and **Spin** place it without changing the geometry.
- **`lab_simulator`** (work in progress): rehearse a piece as a visitor at a desk, the lab room with your walls and floor on it and a plan from above. The visitor follows its input (a sensor, a CALC, or `path_recorder` replaying a walk); with nothing wired in you steer it with the mouse.
- **`upgrade_virtual_objects`**: swaps the old virtual objects in a patch for the new ones and keeps names, settings and wires.

## What changed

- **`virtual_object`**: now a container with its own viewer: tabs Perspective, Top, Front and Right (drag the object in the flat views) and a **Hide** tab. Its colour follows the number in its name, also after renaming.
- **`virtual_object_viewer`**: view tabs, and a **Projection** preview that draws your wall and floor images on the room, to scale. New style **None** shows only the images. It also shows paths from `path_recorder`. No more error when all objects are hidden.
- **`Ambisonics_sound_ctrl`**:
  - Each source is a dot with rays (its range) that glows with loudness.
  - Per source: channel choice and gain. Falloff curves, shared or per source, in the Falloff view.
  - **Link audio analysis**: plays the tracks of `audio_analysis_ctrl` beside it, track 1 on source 1 and so on.
  - Dante always plays when it is there. **Monitor** (Auto, On, Off) adds a stereo mix to listen at your desk, or to listen in beside Dante.
  - Viewer tabs: Perspective, Falloff, Channels.
  - `Rangegain` is now **Range**. A source no longer has a Position field: its position is what you wire in.
  - The Max patch is unchanged.
- **`CALC_normal_and_angle`**: also gives the centre between its two points, `cx cy cz`, so `path_recorder` can record where the body is and where it faces.
- **`CALC`**: also takes two CHOPs with `tx ty tz` (switch **Chop/Pop**). Then only Distance between points runs.
- **`projection_wall`** and **`projection_floor`** (renamed from `wall_projection` and `floor_projection`, so they sit together in the list; nav360 still finds the old names in older projects): the resolution CHOP also gives the wall or floor size in metres and pixels per metre; switching windows with License is fixed.
- **Colours**: components and their notes are coloured by layer, as in the research catalogue: green sensing, blue spatial logic, cyan 360 video, yellow video output, red sound.
- **Example project**: `toxes_example.toe` is now **`collection_base.toe`**. A smaller example sits in `example/Audio analysis 8channels`.

## What you need to do

- **Virtual objects:** `virtual_object` and `virtual_object_viewer` are now containers, so replacing the file is not enough in an older patch. Use `upgrade_virtual_objects`: save a copy of your project, drag it into the network with your virtual objects, press **Check**, then **Upgrade**. Drag the new viewer in by hand.
- **Ambisonics:** check your sound sources after updating. Source 1 is now block 1 (block 0 is a locked example), so settings saved in an older patch may shift. Re-enter Audio CHOP and Range if needed. The spheres in the old 3D view are replaced by the markers.
- Keep virtual objects and the viewer in the same network.
- **Audio analysis example:** keep the `Audio` folder (with the eight-channel cello recording) next to `audio_analysis_8ch.toe`. The recording is for students of the lab only; do not pass it on.

## Planned

- `CALC_normal_and_angle`, second phase: choose the plane (XY, XZ or YZ) or combine them. Up and down with the body now comes from `CALC_direction_3d`.

## Documentation

- Every component in the toxes folder has a README next to it with the same name: `<tox name>-README.md`, e.g. `nav360-README.md`.
- The same READMEs are referenced inside the `.toe`, so you can also read them there.
- `FULL TEXT` holds the longer descriptions from the research catalogue.
