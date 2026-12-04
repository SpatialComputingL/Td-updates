# Ambisonics sound control

Places sound sources in 3D space and sends them to the ambisonics speaker system.
Each source has its own position, size and audio input.

In: one position per source (CHOP) · Out: audio per source to Dante (and/or a stereo monitor), positions and ranges to Max

Last updated: 2026-12-01

## How to use

1. Add a source with **Add** (+/-). A new inlet appears on the left. Block 0 is a locked example; your sources are block 1, 2 and so on (up to 16).
2. Wire a position into that source's inlet, e.g. a virtual object. Inlets go top to bottom in the order of the sources.
3. Point **Audio CHOP** at the CHOP that carries the sound, or switch on **Link audio analysis**. A new source is silent until you do.
4. Set **Range**, or let a virtual object set it.

## Settings

- **Active**: audio output on or off. On by default.
- Dante always plays when its device is there (the lab). There is no setting for it.
- **Monitor (listen in)**: a stereo mix on Monitor Device. Auto: only when there is no Dante (your own computer). On: also beside Dante, to listen in while the room plays. Off: never.
- **Monitor Device**, **Monitor Volume**: where and how loud the stereo monitor plays. This is also where you listen to `audio_analysis`: it plays no sound itself.
- The viewer's tabs choose Perspective, Falloff or Channels; clicking Perspective resets the camera.
- **Link audio analysis**: source 1 plays track 1 of `audio_analysis` beside this component, source 2 track 2, and so on. Sources are added if there are more tracks, and the markers glow with those tracks. Audio and channel fields are locked while linked. Switching off brings your own settings back. **Linked to** shows what is in use. With several copies it plays the Global; without one, the original (`audio_analysis_ctrl`, not its numbered copies); never a Follower.
- **Audio CHOP**: the source's sound. Sample rates are matched to Dante (48 kHz) automatically.
- **Channel (0 = all)**: which channel of that CHOP (1 is the first). 0 averages all channels.
- **Gain (dB)**: level change for this source.
- **Range**: how far the source reaches. Follows the Radius of a wired virtual object (shown as a bind), otherwise type it in.
- **Listener Position**: read-only, shows the incoming position, else the default. A source takes its position from what is wired into it.

## Falloff

How the volume drops from the listener to the edge of a source's range.

- Choose **All** or a source in the list on the left of the Falloff view. A source gets its own curve as soon as you change it.
- Drag in the plot to bend the curve. Drag the square on the bottom axis to set where it falls silent. Drag the square marked **S** upward for an S shape.
- On the **Falloff** page, **Source curves** lists one block per source with an **Own curve** switch.
- **Reset to straight line**: with All, the shared curve; with a source, back to the shared curve.
- The dashed line is what Max does on its own. It needs **GAIN ACTIVE** on in Max.

## Markers

- Dot: the position. Rays: they end where the source's range ends.
- Glow from the centre: loudness. The size never changes with loudness.
- Brighter near the listener: that part reaches the listener.
- Dark night blue: the listener cannot hear this source.
- Thick white rays: clipping. Lower that source's Gain; Max's volume cannot repair it.

## Outputs

- Audio: source 1 to Dante output 1, and so on up to 16. Max expects this order.
- OSC to Max: listener position, source positions and ranges.
- Viewer: the room, the falloff editor or the Dante channels.

## Stereo monitor

For listening at a desk. Sources are panned left or right of the listener (facing the screen) and fade with distance. It is not for judging the spatial image.

## Normal, not bugs

- A source has no marker: it has no sound (no Audio CHOP, or a channel that does not exist).
- A source sits in the middle of the room and Max does not follow it: nothing is wired into its inlet.
- Range is a plain number instead of a bind: nothing wired in, or it isn't a virtual object.
- A new source or cable takes up to a second to take effect.
- Nothing updates: the TouchDesigner timeline is paused.
- Edits inside `source1`, `source2`, ... disappear when a source or cable changes: they are copies of `source_master`.
- While linked, sources beyond the number of tracks are silent.
