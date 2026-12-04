---
tags:
  - lab-tools/full-text
  - lab-tools/sound
component: audio_analysis_ctrl.tox
readme: "[[audio_analysis_ctrl-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
software: TouchDesigner 2025.33230
updated: 2026-12-04
---
## audio_analysis_ctrl.tox
**Layer:** sound (analysis)
**In:** none (files and audio devices are chosen in the component; [CHOPs](https://docs.derivative.ca/CHOP) are dragged onto an input)
**Out:** one CHOP per track (`low mid high total`, 0–1) + `out_all` + `out_audio`

This component turns sound into control values for live visuals. It plays or listens to up to eighteen tracks and describes each one with four numbers between 0 and 1: the level of its low, mid and high frequencies and its total level. Tracks can come from sound files, from microphones or audio interfaces, or from another operator in a [TouchDesigner](https://derivative.ca/) project. A loudness curve decides how loud a sound has to be to reach 0 or 1, and the panel shows that curve over the levels the material actually used, so it can be fitted without knowledge of audio. For a presentation, one Global copy leads any number of student copies (Followers): they take its sound and inputs, and the settings it shares. It was made for a student assignment working from eight-channel recordings and live audio. Until December 2026 it was called `audio_analysis_up18`.

## Role in the setup

The component is the way sound enters a visual project. Its level outputs can drive any parameter, for example content shown through [[Wall projection]] or [[Floor projection]]. It plays no sound itself: `out_audio` carries the sound of each track, and [[Ambisonics sound control]] plays it in the room when its *Link audio analysis* is on (track 1 on source 1, and so on), on Dante in the lab and on a stereo monitor at a desk.

## Technical specification

### Inside the component

The signal passes through the component in this order:

1. **sources** (`slot1` to `slot18`) reads each track from a file, a device, a CHOP, the Global or silence.
2. **merge** combines the tracks into 18 channels at 48 kHz. From there the signal splits two ways:
   - `out_audio`, the sound per track (muted tracks silent);
   - **sensitivity × mute**, then a **gate**, which feeds the analysis.
3. The **analysis** filters each track (low-, band- or high-pass, or unfiltered), measures its **[RMS](https://en.wikipedia.org/wiki/Root_mean_square)**, converts that to **[dB](https://en.wikipedia.org/wiki/Decibel)** and maps the start–end range to 0–1. It then applies **bend**, **response** and, in a Follower, the Global's **intensity**.
4. The results leave as `out1` to `outN`, `out_all` and the **panel**.

- **sources** holds eighteen track readers. `slot1` is the original and the others are clones of it, so changes are made in `slot1` only. The Global's sound is `sources/raw_feed`.
- **The analysis chain exists once.** All tracks pass through it as channels of the same operators.
- **AudioAnalysisExt** (extension) builds the track list from the inputs, translates parameters into the tables `sources/rows` and `sources/meta`, handles the role and what a Follower takes from the Global, keeps wires with track names, lays out the panel and handles dragging on it. `exec_tick` runs it every frame, `parexec_settings` forwards parameter changes and `panelexec_view` forwards the mouse.
- **meters** draws the panel with one [GLSL TOP](https://docs.derivative.ca/GLSL_TOP) and Text [TOPs](https://docs.derivative.ca/TOP).

The audio runs in CHOPs. [Python](https://www.python.org/) only sets up what the CHOPs do.

### Inputs and tracks

Two parameter sequences, each with a locked example as block 0. *Audio Tracks* is filled only while *Split Channels* is on.

| Split Channels | Audio Inputs                                  | Audio Tracks                                   |
| -------------- | --------------------------------------------- | ---------------------------------------------- |
| off            | Name, File or CHOP, Device, Sensitivity, Mute | example block only                             |
| on             | Name, File or CHOP, Device (levels greyed)    | Name, Sensitivity, Mute, one block per channel |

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

### Audio out

`out_audio` holds one mono channel per track, named after it. *Mute* always silences a track there. With *Apply Settings to Audio Out* off (default) the sound is otherwise clean; switched on, it is the sound as it is measured, with Sensitivity and the level limits applied, so the effect of a limit can be heard through Ambisonics.

### Panel

The panel fills the component and shows **Meters**, the **Curve** or **Both** (default), chosen by clicking those words.

- **Meters:** per track a thin white centre line to 100 %, the total as a black box with a white border, high (hatched), mid (grey) and low (white) side by side from left to right, a heavy peak stroke, a solid red cap when the value reaches 1, a large track number and the name. A red word appears only for a problem.
- **Curve:** loudness from quiet (−80 dB) to loud (0 dB) horizontally, output vertically. A faint band covers the loudness *Curve Track* used in the last 10 s (5th to 98th percentile, silence ignored), and a dot shows its loudness now.

| Drag | Changes |
|---|---|
| Start or End line | that value, kept at least 1 dB apart |
| Grey band | Start and End together |
| The curve | Bend |
| Double-click the band | Start and End fit the band |

The viewer must be active for the mouse to reach the panel.

### Roles

Copies are made by dropping the `.tox` again, or by dragging it in several times; TouchDesigner names them `audio_analysis_ctrl1`, `audio_analysis_ctrl2`. Every copy carries the same code, and each keeps its own inputs and settings.

| | Standalone | Global | Follower with a Global |
|---|---|---|---|
| Inputs, Split, track names | own | own | the Global's, greyed |
| Sound | own sources | own sources | the Global's |
| Sensitivity, Mute, Level Limits, Advanced | own | own | the Global's when shared (default), greyed |
| Level Curve, Response | own | own | own (the Global's when shared) |
| Intensity, Smoothing | — | set here | applied to its outputs and times |
| Heard through Ambisonics | if it is the original | yes | never |

- **One Global per project.** It takes the global operator shortcut `AudioMaster`. A second one switches back to Standalone and says so in *Status*.
- **Global page** (enabled on the Global only): *Followers take from this Global*: Sensitivity, Mute, Level Limits, Advanced on by default, because they belong to the sound, so every copy measures it the same way; Level Curve and Response off by default, because shaping them is the student's own design choice. A shared setting follows the Global live and is greyed on the Follower; its Reset is greyed too.
- **A Follower** mirrors the Global's *Split Channels*, inputs and track names. Its own inputs are kept aside and come back, expressions included, when it is set back to Standalone.
- **Intensity** (0–2) multiplies every Follower output, clamped to 1. **Smoothing** (0.25–4) multiplies every Follower rise and fall time.
- **Copy Settings to Global** (Follower) writes its curve, response, limits and advanced values into the Global, only on the press.
- Without a Global a Follower works on its own, with trims of 1, and is never heard.
- **What Ambisonics plays:** the Global; with no Global, the original Standalone copy (the shortest name, `audio_analysis_ctrl` before `audio_analysis_ctrl1`); never a Follower.
- Nothing is sent over the network. Copies on inactive projects should have cooking turned off.

## Parameters

| Page | Parameter | Function |
|---|---|---|
| Main | Role, Status | role and messages |
| Main | Copy Settings to Global | Follower |
| Main | Intensity, Smoothing | Global |
| Main | Play, Restart, Position, Loop | transport for sound files |
| Main | Curve Track, Curve Start, Curve End, Curve Bend | loudness curve |
| Main | Low, Mid, High, Total Response | 0 snappy – 1 smooth |
| Main | Remove Quieter Than, Quiet Limit (dB) | lower gate, on at −60 dB |
| Main | Remove Louder Than, Loud Limit (dB) | upper gate, off at −6 dB |
| Main | Apply Settings to Audio Out | `out_audio` with Sensitivity and limits applied |
| Main | Reset | curve, response and limits to defaults |
| Inputs | Split Channels | one mixed track per input, or one per channel |
| Inputs | Audio Inputs (+/−) | Name, File or CHOP, Device, Sensitivity, Mute |
| Inputs | Audio Tracks (+/−) | Name, Sensitivity, Mute (split on) |
| Global | Sensitivity, Mute, Level Limits, Advanced, Level Curve, Response | what Followers take from the Global |
| Advanced | Low / Mid Split, Mid / High Split | 200 Hz and 2000 Hz |
| Advanced | Slowest Attack, Slowest Release | 0.5 s and 2 s |
| Advanced | Reset | advanced values to defaults |

## Outputs

- `out1` … `outN`: one per track, channels `low mid high total`. Wires stay with the track name; wires of a removed track return if the name returns.
- `out_all`: every track in one CHOP, channels `<Name>_low`, `_mid`, `_high`, `_total`.
- `out_audio`: one mono channel per track, named after it (see Audio out).

## Starting point

The distributed `.tox` opens with two inputs: `music`, TouchDesigner's bundled sample track, and `input2`, the built-in microphone. The example project `Audio analysis 8channels` (`audio_analysis_8ch.toe`) holds a Global on an eight-channel cello recording, with `Ambisonics_sound_ctrl` beside it to listen; the recording is included for students of the lab only.

## Test status

Tested on 30 November and 4 December 2026 on macOS with TouchDesigner 2025.33230.

**Confirmed**
- Silence reads 0; stepped test levels climb to 1 only at or above Curve End.
- Intensity 0.5 halved a Follower's outputs exactly; trims of 1 made no difference.
- Ambisonics played the Global; with only Standalone copies the original; never a Follower.
- A Follower took the Global's Split, inputs (greyed), track names and sound. A mute and a Quiet Limit change on the Global reached it live and reverted with it.
- Set back to Standalone, a Follower got its own inputs back, including a file given as an expression.
- A Follower with no Global ran without errors.
- Mute silenced a track in `out_audio`, with *Apply Settings to Audio Out* on and off.
- Every drag and the double-click, through the click handler.
- The exported `.tox` loads without errors, also dropped several times.
- Eight-channel and stereo files, eighteen tracks, a CHOP, the built-in microphone and a virtual two-input device.

**Not yet tested**
- All drags with a real mouse after the final build
- A physical multichannel interface
- Windows and [ASIO](https://en.wikipedia.org/wiki/Audio_Stream_Input/Output)
- A second computer

**Performance** (one Mac, 30 November): a Global and two Followers with eight tracks each held 60 fps for 90 s and dropped 22 of 5,386 frames, all in the first two seconds.

## Limitations and expected behaviour

- At most 18 tracks and 18 inputs.
- A parameter cannot be hidden in one block only: a field that does not apply is greyed.
- A loaded copy costs about 2 ms per frame while it cooks.
- With many tracks the *Both* view gets narrow.
- File paths are resolved from the project folder. Keep sound files inside it.
- No sound from the component itself: listen through [[Ambisonics sound control]].

## Relations

- → [[Wall projection]], [[Floor projection]] (values driving the content)
- → [[Ambisonics sound control]] (`out_audio`, through *Link audio analysis*)
- ↔ other copies of this component (Global and Followers)
- Hardware: [[Inventory]] (audio interfaces and microphones)

## References

- User README: [[audio_analysis_ctrl-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
