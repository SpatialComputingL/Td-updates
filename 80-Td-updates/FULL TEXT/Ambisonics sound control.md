---
tags:
  - lab-tools/full-text
  - lab-tools/sound
component: Ambisonics_sound_ctrl.tox
readme: "[[Ambisonics_sound_ctrl-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
software: TouchDesigner, Max/MSP (ICST Ambisonics), Dante
---
## Ambisonics_sound_ctrl.tox
**Layer:** output (sound)
**In:** one position per source (CHOP) + audio (CHOP)
**Out:** [third-order ambisonic](https://en.wikipedia.org/wiki/Ambisonics) mix on the lab's 16 + 1 loudspeaker array, or a stereo monitor at a desk

This component places sound sources in the three-dimensional space of the lab. Each source has its own position, size and audio input, and the system renders them through the lab's third-order ambisonic loudspeaker system. The user works only in [TouchDesigner](https://derivative.ca/): wire in a position (for example a [[Virtual objects]] or a tracked joint), point to an audio signal, and set a range. A 3D view shows where each source is, how far it reaches and how loud it is. Encoding, decoding to the irregular speaker layout and transport over the [Dante](https://www.getdante.com/) network are handled by a dedicated rendering chain in [Max/MSP](https://cycling74.com/products/max). This gives everyday users of the lab position-driven spatial sound, which would otherwise require specialist knowledge of ambisonics.

## Role in the setup

This is the sound counterpart of [[Wall projection]] and [[Floor projection]]. It is where the spatial logic of a project becomes audible. A virtual object wired into a source makes that object *heard* at its location. A tracked joint makes a sound follow a body.

## Technical specification

### Signal chain

1. **TouchDesigner ([HP Z8](https://www.hp.com/us-en/workstations/z8.html) workstation).** The component holds up to 16 sources. Each has a position (CHOP inlet), an audio input (a CHOP, with a channel choice and a gain in dB) and a *Range*. Audio is resampled automatically to the Dante network rate of **48 kHz**. Each source is a clone of one `source_master` component. A script connects clones, inlets and outputs, and rebuilds only when the number of sources or a connection changes. Which source reaches which output is set in a `routing` table.
2. **Transport.** Listener position, source positions and ranges are sent over **[OSC](https://opensoundcontrol.stanford.edu/)**. Source audio is sent over **Dante** (Dante Via on the workstation, Dante Virtual Soundcard in ASIO mode on the rendering machine).
3. **Rendering (Windows NUC, Max/MSP).** Described in full in [[Max-MSP ambisonic renderer]].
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

### Gain model

*Range* sets each source's size. If a virtual object is wired in, Range follows that object's *Radius* (shown as a bind). In the renderer, volume falls in a straight line from the listening reference to the source's range: `volume = 1 − distance / range`, silent beyond it (with *GAIN ACTIVE* on). Distance affects **loudness only**: direction always comes from the source position, never from the listener. This is because listener orientation cannot be tracked reliably. A global bypass forces all sources to full gain, so direction can be tested without level changes.

Each source also has a *Gain* in dB, applied in TouchDesigner before anything else, to balance sources against each other. The signal clips at full scale before it reaches Max, so Max's volume cannot repair a source that is too loud.

### Falloff

The component can reshape Max's straight line without any change to the Max patch: TouchDesigner multiplies the source audio by a second, distance-dependent gain. With *t* = distance / (range × *Silent at*):

`volume = (1 − ease) × (1 − t)^(1 + 4 × bend) + ease × (1 − 3t² + 2t³)`

The multiplier never exceeds 1.125 (about +1 dB, only for the S shape close to the listener). With *Silent at* 1, bend 0 and ease 0 the audio is untouched. One curve is shared by all sources; each source can have its own. The listener position in TouchDesigner has to match the one Max uses.

### Markers

Each source is drawn as a dot with rays that end at its range, all instanced from one CHOP. A glow from the centre follows loudness (RMS in dB with a fast attack and a release of about 250 ms) and its reach follows the falloff curve. The part near the listener is brighter, a source the listener cannot hear turns dark night blue, and clipping (held for one second) thickens the rays. A source without audio has no marker.

### Link to audio analysis

With *Link audio analysis* on, source *N* plays track *N* of an [[Audio analysis]] component in the same network, and its marker glows with that track's total. Sources are added when there are more tracks. Switching it off restores the earlier audio settings.

### Stereo monitor

Without Dante the component plays a stereo mix on the default audio device: equal-power panning from the horizontal direction (the listener faces the screen), the renderer's distance falloff and the component's own curve. It is for checking at a desk, not for judging the spatial image.

### Test and development modes

- **Direction mode:** live tracked position, or a fixed default that matches each speaker (for calibration).
- **Test audio:** a looped voice recording replaces the live input, for testing without performers (in the renderer).
- **Ambisonic file input:** two players for pre-encoded 16-channel third-order B-format WAV files, mixed into the decoder alongside the live sources (in development).

## Parameters (TouchDesigner component)

| Parameter | Function |
|---|---|
| Active | audio output on or off, on by default |
| Audio output | Automatic (Dante on Windows, monitor elsewhere), Dante, Stereo monitor |
| Viewport | Perspective view (choosing it resets the camera), Falloff, Channel viewer |
| Link audio analysis, Linked to | take audio and glow from Audio analysis |
| Add (+/−) | adds or removes sources. Block 0 is a locked example; source *N* is block *N* with its own inlet |
| Audio CHOP, Channel (0 = all), Gain (dB) | the source's sound; a new source is silent |
| Range | size of the source. Bound to a wired virtual object's Radius, otherwise typed in |
| Position | read-only, shows the incoming position (sources and listener) |
| Falloff page | shared curve (Silent at, Bend, S-ease, Reset) and Source curves with *Own curve* |

## Outputs

- Source audio on Dante, one channel per source, for the ambisonic mix on the speaker array (16 + 1 channels), or the stereo monitor.
- OSC: listener position, source positions and ranges.
- Viewer: 3D room with markers, falloff editor, or channel viewer.

## Limitations and expected behaviour

- **A source without a marker:** it has no audio.
- **A source stays in the middle of the room:** nothing is wired into its inlet. No position is sent to Max for it.
- **Range is a plain number instead of a bind:** nothing is wired in, or the input is not a virtual object.
- **A new source or cable takes a moment:** the script checks about once a second.
- **Nothing updates:** the timeline is paused.
- **Edits inside a source clone disappear:** change `source_master`; clones are refreshed when sources or connections change.
- **Windows without Dante:** *Automatic* selects Dante; choose *Stereo monitor*.
- **Sample-rate mismatch:** 44.1 kHz material has to be resampled to 48 kHz before it reaches Dante. The component does this for its own inputs.
- **Single listening reference:** the decoder is optimised for one central listening area. Listeners far from the centre will hear the spatial image less precisely, which is normal for loudspeaker-based ambisonics on an irregular layout. Checking directional rendering on this layout is ongoing work.

## Test status

Tested on 30 November 2026 on macOS with TouchDesigner 2025.33230. With two wired sources and a straight falloff, audio and OSC matched the previous component. **Not yet tested:** Dante and Max in the lab, listening checks of the falloff and monitor, updating an existing project, and long runs.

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
- ← [[Calculations]] (control values, e.g. to drive audio parameters)
- ← [[Audio analysis]] (audio and loudness, through *Link audio analysis*)
- Hardware: [[Inventory]] (loudspeakers, Dante network)

## References

- User README: [[Ambisonics_sound_ctrl-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- ICST Ambisonics externals for Max (Zurich University of the Arts)
- Overview: [[Lab Tools]]
