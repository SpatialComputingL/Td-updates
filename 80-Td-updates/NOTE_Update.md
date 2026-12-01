# Update: sound sources, audio analysis, 360 navigator, projections

**Status:** prepared November 30, 2026. The projection changes were tested on the lab projectors; the rest is not yet tested in the lab.

## What changed

- **`virtual_object`**: view tabs in its viewer and a **Hide** tab.
- **`virtual_object_viewer`**: view tabs, and a **Projection** preview that draws your wall and floor images on the room, to scale. New style **None** shows only the images.
- New **`nav360`**: look around in a 360 video by turning your body, on one screen or on walls and floor. Wire the heading into its input, e.g. from `CALC_normal_and_angle`.
- **`CALC_normal_and_angle`**: simulates a body when no points are wired in, and no longer shows an error then.
- **`Ambisonics_sound_ctrl`**: each source is shown as a dot with rays (range) that glows with loudness. New: channel choice and gain per source, falloff curves, **Link audio analysis**, viewer tabs, and a stereo monitor for working without Dante. The Max patch is unchanged.
- **`audio_analysis_up18`**: clipping shows as a solid red cap on the meters.
- **`wall_projection`** and **`floor_projection`**: the resolution CHOP also gives wall or floor size in metres and pixels per metre; window switching with License is fixed.
- **`virtual_object`** and **`virtual_object_viewer`**: no more error when all objects are hidden. An object keeps the colour of its name after renaming.

## Planned

- Second phase: `CALC_normal_and_angle` should give a direction in any field, not only the horizontal heading.

## What you need to do

- **Check your sound sources after updating.** Source 1 is now block 1 (block 0 is a locked example), so settings saved in an older patch may shift. Re-enter Audio CHOP and Range if needed.
- `Rangegain` is now labelled **Range**. The spheres in the old 3D view are replaced by the markers.
- On your own Windows computer set **Audio output** to Stereo monitor.
- Keep virtual objects and the viewer in the same network.

## Documentation

- Every component has a README next to it with the same name: `<tox name>-README.md`.
