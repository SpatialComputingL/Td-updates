---
tags:
  - lab-tools/full-text
  - lab-tools/sound
component: audio_analysis_up18.tox
readme: "[[audio_analysis_up18-README]]"
software: TouchDesigner 2025.33230
---
## audio_analysis_up18.tox
**Layer:** sound (analysis)
**In:** none (files and audio devices are chosen in the component; CHOPs are dragged onto an input)
**Out:** one CHOP per track (`low mid high total`, 0–1) + `out_all` + `out_audio`

This component turns sound into control values for live visuals. It plays or listens to up to eighteen tracks and describes each one with four numbers between 0 and 1: the level of its low, mid and high frequencies and its total level. Tracks can come from sound files, from microphones or audio interfaces, or from another operator in a [TouchDesigner](https://derivative.ca/) project. A loudness curve decides how loud a sound has to be to reach 0 or 1, and the panel shows that curve over the levels the material actually used, so it can be fitted without knowledge of audio. For a presentation, one Global copy can hand its sound to student copies and scale them together. It was made for a student assignment working from eight-channel recordings and live audio.

## Role in the setup

The component is the way sound enters a visual project. Its level outputs can drive any parameter, for example content shown through [[Wall projection]] or [[Floor projection]]. `out_audio` carries the clean sound of each track for components that need audio. [[Ambisonics sound control]] takes it with its *Link audio analysis* switch: one source per track, with the markers following each track's total.

## Technical specification

### Inside the component

```
sources/slot1…18 ─► merge (18 ch, 48 kHz) ─┬─► out_audio (clean)
 (file | device | CHOP | Global | silent)  ├─► sensitivity × mute ─► gate ─┐
                                           └─► monitor mix                 │
                                                                           ▼
 low / band / high-pass / unfiltered ─► RMS ─► dB ─► start–end to 0–1 ─► bend ─► response ─► intensity ─► out1…outN, out_all, panel
```

- **`sources`** holds eighteen track readers. `slot1` is the original and the others are clones of it, so changes are made in `slot1` only. The Global's sound is `sources/raw_feed`.
- **The analysis chain exists once.** All tracks pass through it as channels of the same operators.
- **`AudioAnalysisExt`** (extension) builds the track list from the inputs, translates parameters into the tables `sources/rows` and `sources/meta`, handles the role, keeps wires with track names, lays out the panel and handles dragging on it. `exec_tick` runs it every frame, `parexec_settings` forwards parameter changes and `panelexec_view` forwards the mouse.
- **`meters`** draws the panel with one GLSL TOP and Text TOPs.

The audio runs in CHOPs. Python only sets up what the CHOPs do.

### Inputs and tracks

Parameter sequences with a locked example as block 0. TouchDesigner cannot hide parameters, so the component adds and removes them when *Split Channels* is switched.

| Split Channels | Audio Inputs | Audio Tracks |
|---|---|---|
| off | Name, File or CHOP, Device, Sensitivity, Mute | absent |
| on | Name, File or CHOP, Device | Name, Sensitivity, Mute, one block per channel |

Empty names are filled in (`input1`); split tracks are `input1_chan1`, `input1_chan2`. The component keeps *Audio Tracks* in step with the inputs, and levels carry over when the toggle is switched. *File or CHOP* and *Device* exclude each other: the unused one is greyed. The field is read by its result, so a dragged operator (stored as an expression) works.

| Source | What a track receives |
|---|---|
| File, Split off | all channels mixed to mono |
| File, Split on | one channel per track |
| Audio File In CHOP | its file, played by the component (the operator's own cue and trim settings are ignored) |
| Other CHOP | like a file. It must run at audio rate (at least 8000 samples per second) |
| Device | the whole device (mixed, or split), or one chosen input |

The Device list is read from the system; each device is opened once, briefly, to count its inputs.

### Playback

All sound files share *Play*, *Restart*, *Loop* and *Position*, so they stay sample-aligned. Files of equal length loop seamlessly; files of different length play once and restart together when the longest ends. *Position* shows and sets the playhead as a fraction of the first file track. Microphones and CHOPs are live and unaffected.

### Level analysis

1. **Sensitivity** scales each track from −24 dB (0) through unchanged (0.5) to +24 dB (1).
2. **Gate.** The overall level of the track decides whether it passes: above *Quiet Limit* (when *Remove Quieter Than* is on) and below *Loud Limit* (when *Remove Louder Than* is on). It opens over about 5 ms and closes over about 80 ms. It is a volume gate, not noise reduction.
3. **Bands.** [Audio Filter CHOPs](https://docs.derivative.ca/Audio_Filter_CHOP) with 24 dB per octave: low below 200 Hz, mid between 200 and 2000 Hz, high above.
4. **Loudness** is the RMS level per frame, in decibels.
5. **Curve.** *Curve Start* (default −60 dB) reads 0 and *Curve End* (−6 dB) reads 1. *Curve Bend* raises the result to the power 2^(−2 × bend): above 0 lifts quiet sounds, below 0 holds them down. One curve serves all tracks and bands, and it never adapts by itself.
6. **Response** smooths each band, for all tracks: rise time is *Slowest Attack* × *r*², fall time runs from 0.03 s to *Slowest Release*, also following *r*².

### Panel

The panel fills the component and shows **Meters**, the **Curve** or **Both** (default), chosen by clicking those words.

- **Meters:** per track a thin white centre line to 100 %, the total as a black box with a white border, high (hatched), mid (grey) and low (white) side by side from left to right, a heavy peak stroke, a red mark at 1, a large track number and the name. A red word appears only for a problem.
- **Curve:** loudness from quiet (−80 dB) to loud (0 dB) horizontally, output vertically. A faint band covers the loudness *Curve Track* used in the last 10 s (5th to 98th percentile, silence ignored), and a dot shows its loudness now.

| Drag | Changes |
|---|---|
| Start or End line | that value, kept at least 1 dB apart |
| Grey band | Start and End together |
| The curve | Bend |
| Double-click the band | Start and End fit the band |

The viewer must be active for the mouse to reach the panel.

### Roles

| | Standalone | Global | Follower with a Global |
|---|---|---|---|
| Curve, response, limits, advanced | own | own | own |
| Track names, Sensitivity, Mute | own | own | own |
| Sound | own sources | own sources | the Global's while *Use Global Sound* is on |
| Transport | own | own | greyed while following the Global's sound |
| Monitor | own | own | off |
| Intensity, Smoothing | — | set here | applied to its outputs and times |

- One Global per project; it takes the global operator shortcut `AudioMaster`. A second one switches back to Standalone.
- *Use Global Sound* (default on) matches each Follower track to the Global track with the same name (not case-sensitive), otherwise the same number. It changes nothing in the Follower's inputs, tracks or settings.
- **Intensity** (0–2) multiplies every Follower output, clamped to 1. **Smoothing** (0.25–4) multiplies every Follower rise and fall time.
- **Copy Settings to Global** (Follower) writes its curve, response, limits and advanced values into the Global, only on the press.
- Without a Global a Follower behaves like a Standalone copy, with trims of 1.
- Nothing is sent over the network. Copies on inactive projects should have cooking turned off.

### Monitor

A mono mix of the unmuted tracks, sent to both channels of the *Output Device*. It stays off in a Follower of a Global, and while a component named `Ambisonics_sound_ctrl` in the same network is *Active*.

## Parameters

| Page | Parameter | Function |
|---|---|---|
| Main | Role, Status | role and messages |
| Main | Use Global Sound, Copy Settings to Global | Follower |
| Main | Intensity, Smoothing | Global |
| Main | Play, Restart, Position, Loop | transport for sound files |
| Main | Monitor On, Output Device, Monitor Volume | listening |
| Main | Curve Track, Curve Start, Curve End, Curve Bend | loudness curve |
| Main | Low, Mid, High, Total Response | 0 snappy – 1 smooth |
| Main | Remove Quieter Than, Quiet Limit (dB) | lower gate, on at −60 dB |
| Main | Remove Louder Than, Loud Limit (dB) | upper gate, off at −6 dB |
| Main | Reset | curve, response and limits to defaults |
| Inputs | Split Channels | one mixed track per input, or one per channel |
| Inputs | Audio Inputs (+/−) | Name, File or CHOP, Device (+ Sensitivity, Mute when split is off) |
| Inputs | Audio Tracks (+/−) | Name, Sensitivity, Mute (split on) |
| Advanced | Low / Mid Split, Mid / High Split | 200 Hz and 2000 Hz |
| Advanced | Slowest Attack, Slowest Release | 0.5 s and 2 s |
| Advanced | Reset | advanced values to defaults |

## Outputs

- `out1` … `outN`: one per track, channels `low mid high total`. Wires stay with the track name; wires of a removed track return if the name returns in the same session.
- `out_all`: every track in one CHOP, channels `<Name>_low`, `_mid`, `_high`, `_total`.
- `out_audio`: one clean mono channel per track, named after it.

## Starting point

The distributed `.tox` opens with two inputs: `music`, TouchDesigner's bundled sample track, and `mic`, the system default input. Monitor is off.

## Test status

Tested on 30 November 2026 on macOS with TouchDesigner 2025.33230.

**Confirmed**
- Silence reads 0; stepped test levels climb to 1 only at or above Curve End.
- Intensity 0.5 halved a Follower's outputs exactly; trims of 1 made no difference.
- Switching a copy to Follower and back, with *Use Global Sound* toggled, left its inputs, tracks, settings and a wire unchanged.
- A Follower with no Global ran without errors.
- Every drag and the double-click, through the click handler.
- The exported `.tox` loads without errors.
- Eight-channel and stereo files, eighteen tracks, a CHOP, the built-in microphone and a virtual two-input device (earlier versions of the same day).

**Not yet tested**
- All drags with a real mouse after the final build
- Audible monitor output
- A physical multichannel interface
- Windows and ASIO
- A second computer

**Performance** (one Mac): a Global and two Followers with eight tracks each held 60 fps for 90 s and dropped 22 of 5,386 frames, all in the first two seconds.

## Limitations and expected behaviour

- At most 18 tracks and 18 inputs.
- A parameter cannot be hidden in one block only: a field that does not apply is greyed.
- A loaded copy costs about 2 ms per frame while it cooks.
- With many tracks the *Both* view gets narrow.
- File paths are resolved from the project folder. Keep sound files inside it.

## Relations

- → [[Wall projection]], [[Floor projection]] (values driving the content)
- → [[Ambisonics sound control]] (`out_audio` and track totals, through *Link audio analysis*)
- ↔ other copies of this component (Global and Followers)
- Hardware: [[Inventory]] (audio interfaces and microphones)

## References

- User README: [[audio_analysis_up18-README]]
- Overview: [[Lab Tools]]
