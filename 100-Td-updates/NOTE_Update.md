# Update 100: paths, 360 navigation, simulator, sound

**Status:** prepared December 11, 2026; re-exported December 16, 2026 with two fixes and December 18, 2026 with the examples brought up to date (see Fixed and Changed below). Compared with update 75; updates 80 to 120 are folded into this one. The projection changes were tested on the lab projectors; the rest is not yet tested in the lab.

# New since update 75

## New components

- **`nav360`**: look around in a 360 video by turning your body, on one screen or on the walls and floor. Wire a body into its input: `CALC_direction`, `path_recorder` or `lab_simulator`. A second input takes your own 2:1 image. Tabs Film, Body, Feel and Room; a test signal shows direction, eye height, floor front and stutter.
- **`CALC_direction`** (work in progress): the direction a body faces. Two points (the shoulders) give left/right; a third (the head) adds up/down, so `nav360` can also look up and down with the body (Enable Pitch). Gives `degrees` and `pitch`, the same turn as `rx ry` in the lab frame, and the centre `cx cy cz`. Simulates a body without points, so you can work at home.
- **`audio_analysis_ctrl`**: plays or listens to up to 18 tracks (files, microphones, CHOPs) and gives low, mid, high and total per track, 0 to 1, to drive visuals. A loudness curve you drag on its panel. For a presentation: one **Global** copy leads student copies (**Followers**), which take its sound and inputs, and the settings it shares (Global page).
- **`path_recorder`** (work in progress): records where an object goes, point by point or continuously, and plays it back as a smooth timed path that another object follows. Saves and loads paths as `.tsv`.
  - **Sources**: drag in as many CHOPs and objects as you like (a wired CHOP is added by itself). Channels are read in threes as `<source>:tx ty tz`.
  - **Orientation Sources**: records turns too, e.g. the heading and tilt of `CALC_direction`. **Orientation** on the Play page turns the follower: Off, Along Path or Recorded.
  - Panel tabs **Live**, **Transition** and **Edit**. In Edit you change a recording by hand: in the top view drag a point to move it and its tick to turn it, an arc beside it tilts it, double-click resets a point; below, in height over time, drag a point up or down for its height or sideways for when it is reached. Undo and Revert top right.
  - **Open Viewer** opens the panel in its own window, beside the parameter panel. The window has its own tab and 3D view, so you can compare two views.
  - Every point can have its own interpolation and ease (`interp`, `ease` columns). Attach also binds the rotation and refuses an object another recorder drives. Shift+M belongs to one recorder at a time.
- **`CALC_xyz_to_uv`** (work in progress): where a point in the room lands in the 360 panorama and on the floor image, to place a spot or mask exactly where an object is. In `collection_base.toe` it is wired after `path_recorder`: `circle1` follows the object on the floor image, `circle2` in the panorama. **Centre UV** is on, so the values go straight into Circle and Transform TOPs.
- **`geo360`**: draws 3D geometry into the 360 image, from where the nav360 viewer stands, so virtual objects appear in the film on the walls and floor. Wire it into nav360's second input. **Use Viewer Objects** takes the objects of `virtual_object_viewer`; otherwise your own Geometry COMP or an example torus. **Move**, **Turn** and **Spin** place it without changing the geometry.
- **`lab_simulator`** (work in progress): rehearse a piece as a visitor at a desk, the lab room with your walls and floor on it and a plan from above. The visitor follows its input (a sensor, a CALC, or `path_recorder` replaying a walk); with nothing wired in you steer it with the mouse.
- **`video_recorder`** (test): records up to three of four sources at once, live, and saves stills: a panel such as `lab_simulator`, what `nav360` shows (its view, walls, floor, the 360 film, or the 360 film turned with the viewer: a 360 montage of the walk), a projection COMP or any TOP. Apple ProRes, H.264 (the 360 film marked as 360), Hap or PNG images, with sound if you give it a sound CHOP, at the frame rate you choose. Files are never overwritten.
- **`surface_to_360`** (work in progress): lays an image (a circle, a shape, a picture) on the walls and floor, on the surface nearest a point, folding round corners onto the next surface. **Touch** fades it out as the point leaves the surface. Its outputs match nav360's walls and floor; its panel shows the room unfolded.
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
- **`Azure_Kinect_sensor`**: a panel (800 x 1280) with a row per joint: x, y and z over the last 5 s, the values, and faint dots of the joints seen from the front. Click Live or Mouse on the panel. A **Transform** page moves and turns all joints of one copy, so one mouse can play two people. The mouse now reaches 1 m past the side walls and up to 6.5 m deep.
- **`CALC_normal_and_angle` is gone**: `CALC_direction` also works with two points (the shoulders) and gives `rx ry` in the lab frame. Replace it in older patches.
- **`CALC`**: also takes two CHOPs with `tx ty tz` (switch **Chop/Pop**). Then only Distance between points runs.
- **`projection_wall`** and **`projection_floor`** (renamed from `wall_projection` and `floor_projection`, so they sit together in the list; nav360 still finds the old names in older projects): the resolution CHOP also gives the wall or floor size in metres and pixels per metre; switching windows with License is fixed.
- **Colours**: components and their notes are coloured by layer, as in the research catalogue: green sensing, blue spatial logic, cyan 360 video, yellow video output, red sound.
- **Example project**: `toxes_example.toe` is now **`collection_base.toe`**. A smaller example sits in `example/Audio analysis 8channels`.

## Fixed (16 December)

- **`audio_analysis_ctrl`**: every track now carries its own sound. Before, all tracks played a copy of track 1, so muting one track left its sound audible through the others in `Ambisonics_sound_ctrl`. Mute now silences a track in the data and in the sound.
- **`Ambisonics_sound_ctrl`**: each sound object has Audio input, Channel, Gain and Range again. The Listener header is no longer inside the list but its own section, above Listener Position.

## Changed (18 December)

- **Audio analysis example** (`audio_analysis_8ch.toe`): uses the `audio_analysis_ctrl` and `Ambisonics_sound_ctrl` of this update, with both fixes above. Ranges are set by Math CHOPs (`math_radius` for the circle; `math_r`, `math_g`, `math_b` for the colour) instead of sums in parameter expressions: change **To Range** there.
- **`collection_base.toe`**: a circle marks the visitor on the walls and on the floor, placed with `CALC_xyz_to_uv`.

## What you need to do

- **Virtual objects:** `virtual_object` and `virtual_object_viewer` are now containers, so replacing the file is not enough in an older patch. Use `upgrade_virtual_objects`: save a copy of your project, drag it into the network with your virtual objects, press **Check**, then **Upgrade**. Drag the new viewer in by hand.
- **Ambisonics:** check your sound sources after updating. Source 1 is now block 1 (block 0 is a locked example), so settings saved in an older patch may shift. Re-enter Audio CHOP and Range if needed. The spheres in the old 3D view are replaced by the markers.
- Keep virtual objects and the viewer in the same network.
- **Audio analysis example:** keep the `Audio` folder (with the eight-channel cello recording) next to `audio_analysis_8ch.toe`. The recording is for students of the lab only; do not pass it on.

## Planned

- `CALC_direction`, second phase: a direction in any plane (XY, XZ or YZ), not only the floor plane.

## Documentation

- Every component in the toxes folder has a README next to it with the same name: `<tox name>-README.md`, e.g. `nav360-README.md`.
- The same READMEs are referenced inside the `.toe`, so you can also read them there.
- `FULL TEXT` holds the longer descriptions from the research catalogue.
