# video_recorder (test)

Records up to three of four sources at once, live, while the project runs: the simulator, what nav360 shows, the 360 film turned with the viewer, the projections, or any image wired in. Also saves stills.
A test: it records in real time, so it shows what happened, not a perfect film. Work in progress.

In: up to four sources (a TOP, a panel COMP, nav360 or a projection COMP), and any TOP wired into its input (slot 4); optionally a sound CHOP · Out: one film per used slot, and stills, in the recordings folder beside the project

Last updated: 2026-12-11

## How to use

1. Drop a source on **Source 1** to **Source 4**, or wire any TOP into the recorder's input (it takes slot 4):
   - a panel COMP such as `lab_simulator` or `path_recorder`: recorded as its panel looks
   - `nav360`: choose **Part**: the single view, the walls, the floor, the 360 film, or the 360 film turned with the viewer
   - `projection_wall` or `projection_floor`: the image they send out
   - any TOP
2. Click a picture on the panel to use it or not (the same as **Use 1** to **Use 4**). At most three at once: a fourth is refused with a message. A slot switched on during a take joins it with a file of its own.
3. Click **Record** on the panel to start, and again to stop. Click **Still** to save one picture of every used slot.

The turned 360 film is a montage of the walk: its middle is always where the viewer looks. Recorded as H.264 it is marked as a 360 film, so 360 players turn it.

## Settings

- Use 1-4: which slots record and take stills; at most three
- Source 1-4: what each slot records. Something wired into the input wins over Source 4
- Part 1-4: for nav360 only: View (out1), Walls, Floor, 360 film, 360 film turned with the viewer
- Folder: where takes and stills go. The default, `recordings`, sits in the project folder beside the .toe; stills go into `recordings/stills`
- Format: Apple ProRes (any size, large files), H.264 (small, at most 4096 wide, so not the walls strip; marks the 360 film), Hap (plays back fast in TouchDesigner), PNG images (a folder per take)
- Fps: frames a second in the files. Lower than the project, TouchDesigner leaves frames out and the film still runs in real time
- Audio: a sound CHOP (time sliced, mono or stereo), recorded into every film: uncompressed in ProRes and Hap, MP3 in H.264. PNG images have no sound
- Record: on while recording
- Still: save one PNG of every used slot

## Files

Each take is named by its start time and source, such as `2026-12-11_094026_nav360_turned.mov`. A name that is already taken gets `_2`, `_3`: nothing is ever overwritten, not even two takes or stills in the same second.

## Normal, not bugs

- At 60 fps, about half a second is lost when a take starts: those frames count as dropped (written twice). At 30 fps the test takes dropped none. Start a moment before the part you need.
- A slot says "too wide for H.264": choose Apple ProRes or PNG for that source.
- A slot says "not written: ...": the writer refused (the reason follows). That slot has no file for this take.
- The 360 mark is only in H.264 films: a .mov cannot carry it.
- Takes are large (ProRes: about 20 MB a second for a 1920 x 1080 view). The project folder syncs to OneDrive: point Folder somewhere else for long takes.
- Recordings are not kept in git.
