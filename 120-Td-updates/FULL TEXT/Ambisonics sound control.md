---
tags:
  - lab-tools/full-text
  - lab-tools/sound
component: Ambisonics_sound_ctrl.tox
readme: "[[Ambisonics_sound_ctrl-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
software: TouchDesigner 2025.33230, Max/MSP (ICST Ambisonics), Dante
updated: 2026-12-04
---
## Ambisonics_sound_ctrl.tox
**Layer:** output (sound)
**In:** one position per source ([CHOP](https://docs.derivative.ca/CHOP)) + audio (CHOP)
**Out:** [third-order ambisonic](https://en.wikipedia.org/wiki/Ambisonics) mix on the lab's 16 + 1 loudspeaker array; a stereo monitor at a desk

This component places sound sources in the three-dimensional space of the lab. Each source has its own position, range, audio input, channel and gain, and the component renders them through the lab's third-order ambisonic loudspeaker system. The user works only in [TouchDesigner](https://derivative.ca/): wire in a position (for example a [[Virtual objects]] or a tracked joint), point to an audio signal or link [[Audio analysis]], and set a range. Encoding, decoding to the irregular speaker layout and transport over the [Dante](https://www.getdante.com/) network are handled by a dedicated rendering chain in [Max/MSP](https://cycling74.com/products/max). This gives everyday users of the lab position-driven spatial sound, which would otherwise require specialist knowledge of ambisonics. At a desk, a stereo monitor gives a rough version of the same mix.

## Role in the setup

This is the sound counterpart of [[Wall projection]] and [[Floor projection]]. It is where the spatial logic of a project becomes audible. A virtual object wired into a source makes that object *heard* at its location. A tracked joint makes a sound follow a body. It is also where [[Audio analysis]] is listened to: that component plays no sound itself.

## Technical specification

### Signal chain

1. **TouchDesigner ([HP Z8](https://www.hp.com/us-en/workstations/z8.html) workstation).** Sources are a parameter sequence (block 0 is a locked example; sources are blocks 1 to 16). Each source has an inlet for its position, an *Audio CHOP*, a *Channel* (0 averages all channels), a *Gain* in dB and a *Range*. Each source is processed in a clone of `source_master`; audio is resampled automatically to the Dante network rate of **48 kHz**. The internal network is rebuilt only when sources or inputs change.
2. **Transport.** Listener position, source positions and ranges are sent over **[OSC](https://opensoundcontrol.stanford.edu/)**. Source audio goes over **Dante**, source 1 to output 1 and so on (Dante Via on the workstation, Dante Virtual Soundcard in [ASIO](https://en.wikipedia.org/wiki/Audio_Stream_Input/Output) mode on the rendering machine). Dante plays whenever its device is present; there is no switch for it.
3. **Rendering (Windows [NUC](https://en.wikipedia.org/wiki/Intel_NUC), Max/MSP).** Described in full in [[Max-MSP ambisonic renderer]].
   - Each position is converted to azimuth, elevation and distance relative to a listening reference point.
   - Up to **16 sources** are encoded into a **third-order [AmbiX](https://en.wikipedia.org/wiki/Ambisonic_data_exchange_formats)** sound field (ACN channel order, SN3D normalisation, 16 channels) with the [ICST](https://www.zhdk.ch/en/research/icst) `ambiencode~` object.
   - The field is decoded to the measured loudspeaker positions with ICST `ambidecode~`.
4. **Output.** There are 16 discrete speaker feeds plus a subwoofer feed. The subwoofer feed is taken from the omnidirectional (W) component and low-pass filtered.

### Loudspeaker layout

Room frame: metres. X = width, Y = height, Z = depth. Z = 0 is the north wall, and Z increases towards the entrance. The reference listening point is X = 0, Y = 1.5, Z = 2.5. Azimuth 0° points north, and positive azimuth turns towards +X.

| Ring | Speakers | Height (Y) | Azimuths (°) | Elevation (°) |
|---|---|---|---|---|
| Ground | 1–7 | 0.5 m | −127.6, −90, −47.3, 0, 47.3, 90, 127.6 | −16 … −21 |
| Elevated | 9–16 | 3.7 m | ±26.6, ±73.3, ±106.7, ±153.4 | 38 … 40 |
| Rear | 8 | 3.0 m | 180 | 17.9 |
| Sub | — | — | (omnidirectional, LP-filtered W) | — |

The layout is irregular: it is set by the room and the entrance gap. Positions were measured with a purpose-built calibration tool and entered into the decoder as azimuth, elevation and distance per speaker. They can be recalibrated live without rebuilding the patch.

### Range and falloff

*Range* sets how far a source reaches. If a virtual object is wired in, Range follows that object's *Radius* (shown as a bind), so a source's acoustic size matches its spatial size. The level of a source falls off with the listener's distance to it, up to the edge of its range. The **falloff** curve says how: one shared curve, or a curve of its own per source (*Source curves* on the Falloff page, *Own curve*). In the Falloff view the curve is bent by dragging; one handle sets where the source falls silent and an **S** handle gives an S shape. A dashed line shows what Max does on its own (it needs *GAIN ACTIVE* on in Max). Distance affects **loudness only**: direction always comes from the source position, never from the listener, because listener orientation cannot be tracked reliably.

### Link audio analysis

With *Link audio analysis* on, source 1 plays track 1 of the [[Audio analysis]] component beside it, source 2 track 2, and so on; sources are added when there are more tracks, and the markers glow with those tracks. Audio and channel fields are locked while linked; switching off brings the user's own settings back. *Linked to* shows what is in use. With several copies of the analysis it plays the Global; with none, the original Standalone copy (`audio_analysis_ctrl`, not its numbered copies); never a Follower.

### Monitor (listen in)

A stereo mix on *Monitor Device* at *Monitor Volume*, for listening at a desk: sources are panned left or right of the listener (facing the front screen) and fade with distance. It is not for judging the spatial image. *Monitor* **Auto** plays only when there is no Dante (a personal computer), **On** also beside Dante, to listen in while the room plays, **Off** never.

### Viewer

Tabs choose **Perspective** (the room with a marker per source; clicking it resets the camera), **Falloff** (the curve editor, with a source list on the left) and **Channels** (the Dante channels, with a frequency view).

**Markers.** A dot at the position with rays that end where the range ends. A glow from the centre shows loudness; the size never changes with loudness. The part near the listener is brighter; dark night blue means the listener cannot hear the source; thick white rays mean clipping, which only the source's Gain can repair.

### Test and development modes (Max)

- **Direction mode:** live tracked position, or a fixed default that matches each speaker (for calibration).
- **Test audio:** a looped voice recording replaces the live input, for testing without performers.
- **Ambisonic file input:** two players for pre-encoded 16-channel third-order B-format WAV files, mixed into the decoder alongside the live sources (in development).

## Parameters (TouchDesigner component)

| Parameter | Function |
|---|---|
| Active | audio output on or off (on by default) |
| Monitor | Auto, On or Off: the stereo monitor |
| Monitor Device, Monitor Volume | where and how loud the monitor plays |
| Link audio analysis, Linked to | play the tracks of the audio analysis beside it |
| Add (+/−) | adds or removes sources; each gets an inlet, top to bottom in source order |
| Audio CHOP | the source's sound, resampled to 48 kHz |
| Channel (0 = all) | which channel of that CHOP; 0 averages all |
| Gain (dB) | level change for this source |
| Range | how far the source reaches; bound to a wired virtual object's Radius, otherwise typed in |
| Listener Position | read-only: the incoming listener position, else the default |
| Source curves, Own curve, Reset to straight line | Falloff page |

## Outputs

- Audio: source 1 to Dante output 1, and so on up to 16 (the order Max expects); the stereo monitor.
- OSC to Max: listener position, source positions and ranges.
- Viewer: the room with markers, the falloff editor or the Dante channels.

## Limitations and expected behaviour

- **A source has no marker:** it has no sound (no Audio CHOP, or a channel that does not exist).
- **A source sits in the middle of the room and Max does not follow it:** nothing is wired into its inlet.
- **Range is a plain number instead of a bind:** nothing is wired in, or the input is not a virtual object.
- **A new source or cable takes up to a second to take effect.**
- **Nothing updates:** the TouchDesigner timeline is paused.
- **Edits inside `source1`, `source2`, … disappear** when a source or cable changes: they are copies of `source_master`.
- **While linked, sources beyond the number of tracks are silent.**
- **Single listening reference:** the decoder is optimised for one central listening area. Listeners far from the centre will hear the spatial image less precisely, which is normal for loudspeaker-based ambisonics on an irregular layout. Checking directional rendering on this layout is ongoing work.

## History

- **November–December 2026.** Markers with rays and glow replace the spheres; channel choice and gain per source; falloff curves per source; *Link audio analysis*; viewer tabs; the stereo monitor (Monitor Auto/On/Off; Dante always on when present). *Rangegain* is now *Range*; a source no longer has a Position field (its position is what is wired in). Block 0 of the source list is a locked example, so source 1 is block 1.

## Outlook

Planned work includes:

- a TouchDesigner control interface for the renderer
- a direct Dante input for B-format audio rendered in TouchDesigner
- per-speaker aiming data
- a headphone-based, head-tracked "Augmented Audio Reality" mode alongside the loudspeaker system

## Relations

- → [[Max-MSP ambisonic renderer]] (OSC positions + Dante audio)
- ← [[Virtual objects]] (position + size, via the green output)
- ← [[Azure Kinect sensors]] (position)
- ← [[Audio analysis]] (`out_audio`, through *Link audio analysis*)
- ← [[Calculations]] (control values, e.g. to drive audio parameters)
- Hardware: [[Inventory]] (loudspeakers, Dante network)

## References

- User README: [[Ambisonics_sound_ctrl-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- ICST Ambisonics externals for Max (Zurich University of the Arts)
- Overview: [[Lab Tools]]
