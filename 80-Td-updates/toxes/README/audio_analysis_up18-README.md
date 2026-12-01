# Audio analysis (audio_analysis_up18.tox)

Plays or listens to up to 18 tracks and gives each one four values between 0 and 1: low, mid, high and total.
Use them to drive visuals. The component is its own audio source, so you don't need to wire audio into it.

In: none (or a CHOP dragged onto an input) · Out: one CHOP per track (low mid high total) + `out_all` + `out_audio`

## How to use

1. On the Inputs page, press + under Audio Inputs for each sound.
2. Choose a file in "File or CHOP", drag a file or CHOP onto that field, or pick a Device.
3. For separate tracks per channel, switch Split Channels on.
4. Shape the curve (see below), then use Sensitivity to balance single tracks.
5. Hang a null named after the track off each outlet (null_drums, null_voice, ...) and work from those.

## Shape the curve

The curve decides how loud a sound has to be to reach 0 and 1.

1. The panel starts on BOTH. Click METERS, CURVE or BOTH on it to switch (make the viewer active first).
2. Play your material. The faint band shows the loudness your track used in the last 10 seconds; the dot is where it is now.
3. Move Curve Start to the left edge of the band and Curve End to its right edge: drag the dashed lines, or double-click the band.
4. Pull the curve up (Bend above 0) to lift quiet sounds, or down to hold them back so loud moments stand out.

| Drag on the panel | Changes |
|---|---|
| Left or right dashed line | Curve Start or Curve End |
| Grey band | both together (the band itself keeps showing what was measured) |
| The curve, up or down | Curve Bend |
| Double-click the band | Start and End fit it |

One curve counts for all tracks. Curve Track chooses which track the band and dot show.

## Inputs page

- Split Channels: off = each input is one mixed track. On = every channel is its own track. Applies to all inputs.

Audio Inputs, one block per sound (block 0 is a locked example):

- Name: names the track(s). Filled in as input1, input2, ...
- File or CHOP: a sound file, or a dragged CHOP carrying audio. An Audio File In CHOP is played as its file.
- Device: a microphone or audio interface, or one of its inputs. A file or CHOP greys this out; a device greys out the field above.
- Sensitivity, Mute: here while Split Channels is off

Audio Tracks appears only while Split Channels is on (input1_chan1, input1_chan2, ...):

- Name: used on the meters and in `out_all`. Clear it to get the automatic name back.
- Sensitivity: 0.5 = unchanged, 1 = much more sensitive, 0 = much less
- Mute: this track reads 0 and is not heard

Minus under Audio Inputs removes the last input and its tracks. Minus under Audio Tracks removes the whole input that the last track belongs to.

## Main page

- Role: Standalone, Global or Follower (see Presentation)
- Status: tells you what is wrong, if anything
- Use Global Sound, Copy Settings to Global: Follower only
- Intensity, Smoothing: Global only
- Play, Restart, Position, Loop: for sound files. Microphones and CHOPs are live.
- Monitor On, Output Device, Monitor Volume: hear your unmuted tracks (not while following a Global)
- Curve Track, Curve Start, Curve End, Curve Bend: see Shape the curve
- Low / Mid / High / Total Response: 0 = snappy, 1 = smooth
- Remove Quieter Than + Quiet Limit: a track reads 0 while it is quieter than the limit. Good against background noise.
- Remove Louder Than + Loud Limit: a track reads 0 while it is louder than the limit
- Reset: puts the curve, response and limits back

Advanced page: frequency splits and response times, with its own Reset. The defaults work.

## Presentation

1. One copy: Role = Global. Student copies: Role = Follower.
2. Your own settings always stay yours. The Global never overwrites them.
3. Use Global Sound (on by default): your tracks listen to the Global's tracks with the same name, otherwise the same number. Your inputs are greyed, not changed. Switch it off to use your own sound.
4. On the Global, Intensity scales every Follower's values (0.5 = half) and Smoothing scales how slowly they move (2 = twice as slow). At 1 nothing changes.
5. Copy Settings to Global puts your curve and response into the Global, only when you press it.

Without a Global a Follower simply works on its own.

## Spatial sound

Put `Ambisonics_sound_ctrl` beside this component and switch on its **Link audio analysis**: source 1 plays track 1, source 2 track 2, and so on. While that component is Active, listen through it; this component's monitor stays off.

## Several microphones

Separate USB microphones slowly drift apart. On a Mac, combine them into one Aggregate Device (Audio MIDI Setup) and pick its inputs in the Device menu.

## Outputs

- `out1`, `out2`, ...: one per track, channels `low mid high total`, 0 to 1
- `out_all`: all tracks, channels `<Name>_low`, `<Name>_mid`, `<Name>_high`, `<Name>_total`
- `out_audio`: the clean sound of each track, before Sensitivity, Mute and the limits
- Meters: the thin white middle line marks 100%. The total is the white-bordered black box; high, mid and low stand inside it, left to right (legend top left). The heavy horizontal stroke is the recent peak; red means the value reached 1. The panel fills the component at any size.

## Normal, not bugs

- Red "empty": the input has no file, CHOP or device yet.
- Play does nothing and is greyed out: no input is a sound file.
- A track reads 0: muted, no source, no matching Global track, or quieter than the Quiet Limit. Check Status.
- "only 18 tracks fit": later channels are left out.
- A greyed field: clear "File or CHOP", or set Device to none, to use the other one.
- Plus under Audio Tracks does nothing: add an input instead.
- An outlet disappeared: outlets follow the number of tracks. Wires follow the track name and come back if the name returns in the same session.
- No sound: switch Monitor On. A Follower of a Global stays silent, and so does any copy while an `Ambisonics_sound_ctrl` next to it is Active.
- Noise is still audible under speech or music: the limits cut by volume only, they don't clean the sound.
