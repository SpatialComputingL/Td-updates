---
tags:
  - lab-tools/full-text
  - lab-tools/sensing
component: Azure_Kinect_sensor.tox
readme: "[[Azure_Kinect_sensor-README]]"
repository: https://github.com/SpatialComputingL/Td-updates
updated: 2026-11-12
---
## Azure_Kinect_sensor.tox
**Layer:** sensing
**In:** none
**Out:** one [CHOP](https://docs.derivative.ca/CHOP) per selected joint (`tx ty tz`, metres)

This component gives live three-dimensional positions of human body joints, measured by the lab's [Azure Kinect](https://learn.microsoft.com/en-us/previous-versions/azure/kinect-dk/) sensors. You choose which joints you need, and each one gets its own outlet as a CHOP with the position in room coordinates. Several people can be tracked at the same time (active since the first week of October 2026): each copy of the component follows one person. When you are away from the lab, a mouse mode stands in for the tracked body. This lets you develop and test interaction logic without sensors, and the patch keeps the same structure in the lab.

## Role in the setup

The component is the main way bodies enter the system. Its outputs feed:

- [[Calculations]], to relate a body to a virtual object
- [[Virtual object viewer]], to check the tracking
- [[Ambisonics sound control]], to place sound sources on a moving body

It is the client of the [[Azure Kinects calibration|Kinect host]]. The host decides *who* is in the room and sends every joint of every person. This component decides *what this project uses*: which person, which joints, and what to output when there is no usable data. It covers position only. For images from the same sensors, use [[Azure Kinect cameras]].

## Technical specification

### Inside the component

1. **Stream in.** `all_oscin1` (OSC In) receives the host's stream and passes it through `null1`. In a copy of the component, `shared_stream` (Select) takes its place and reads the stream of the receiving copy instead.
2. **Resolve.** `joints_resolved` ([Script CHOP](https://docs.derivative.ca/Script_CHOP)) takes that stream as its first input and `Mouse_base` (`tx ty tz`) as input 1.
3. **Outlets.** For each joint in the list, a `joint_sel_N` selects its channels and sends them to the outlet `out_N`: `joint_sel_0` to `out_0`, `joint_sel_1` to `out_1`, and so on.
4. **Alongside the chain** sit `joint_utils` (shared code) and `joint_watch` ([Execute DAT](https://docs.derivative.ca/Execute_DAT), runs every frame). `fps_oscin` feeds `merge_view`.

- **`joints_resolved`** (Script CHOP, code in `joints_resolved_callbacks`) makes every per-frame decision about values: live, mouse or fallback, and smoothing.
- **`joint_watch`** (Execute [DAT](https://docs.derivative.ca/DAT)) maintains the structure: it builds the outlets from the joint list and decides which copy is the receiver.
- **`joint_utils`** holds the code both share: reading the joint list and the parameters, and finding the receiver.

The joint list on the component (*Add joints*) is the **single source of truth**. It is saved with the project, and nothing that arrives from the host can change it. That is what keeps the list editable without a connection, and what keeps the outlets from disappearing when the connection drops.

### Source data

The host sends every joint of every tracked person over [OSC](https://opensoundcontrol.stanford.edu/) ([UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) 1030), named `p{N}/{joint}:tx/ty/tz`, plus `p{N}/present` and a `heartbeat` (see [[Azure Kinects calibration]]). Joints are matched **by name**, never by position in the stream, so the order of joints on the host and in the component never has to agree.

### Coordinate frame

Output values are in metres in the lab's room frame: X = width, Y = height, Z = depth. This is the same frame used by [[Virtual objects]] and the sound system, so you can compare joint and object positions directly without converting.

## Decision making

### Per joint, every frame

`joints_resolved` cooks every frame (it reads the clock on purpose, so it also notices when the stream stops). For each joint in the list it goes through these rules in order:

1. **Mouse on?** Use the mouse position, the same value for every joint.
2. **Usable live data for this person?** Use the tracked value, with One Euro smoothing.
3. **Fallback origin on?** Use *Position*.
4. **Otherwise** output `0 0 0`.

The first rule that applies wins.

### What counts as "usable live data"

OSC has one property that drives most of this design: **a channel that stops arriving keeps showing its last value forever.** A person who left, a frozen host and a dropped network all look like someone standing perfectly still. The component therefore treats live data as unusable when any of these is true:

1. **No stream** is connected.
2. **The person is absent:** the host's `p{N}/present` for this component's Person number is 0.
3. **This person's values have stopped changing** for **0.5 s** (`STALE_SEC`). Real tracking always jitters by a fraction of a millimetre, so values that are exactly constant mean the data has stopped. This check works even with an older host that sends no presence flags or heartbeat.
4. **The host's `heartbeat`** hasn't changed for 0.5 s: the host has stopped, frozen or lost the connection.
5. **None of the chosen joints** exist in the stream for this person.

If live data is unusable, every joint of this component goes to the fallback at once. The outlets themselves never change; only their values do.

### Smoothing

Live values pass through a **[One Euro filter](https://gery.casiez.net/1euro/)** (Casiez et al., CHI 2012), per channel. It is an adaptive low-pass filter whose cut-off frequency rises with the speed of the joint:

- When a joint is (nearly) still, the cut-off is low (*MIN_CUTOFF*), so sensor jitter disappears.
- When it moves fast, the cut-off rises by *BETA* × speed, so the filter hardly smooths and adds almost no delay.

A [Lag CHOP](https://docs.derivative.ca/Lag_CHOP) smooths everything equally, so it always trails behind fast movement. In a simulation with 1 cm sensor noise and a fast 1 m hand swing, both reduced jitter at rest from 8.6 mm to about 2 mm, but the lag trailed by 133 ms and the One Euro filter by 50 ms. There are no Lag CHOPs left in the chain, on the host or in this component.

Two details matter in practice:

- **The filter only updates when a new sample arrives.** The sensors deliver 15–30 samples per second while [TouchDesigner](https://derivative.ca/) runs at 60 fps. Repeated values between samples would otherwise read as "standing still" and distort the speed estimate.
- **The filter resets whenever live data stops.** A person who comes back snaps to their real position instead of gliding in from the fallback origin.

The constants are at the top of `joints_resolved_callbacks`: `MIN_CUTOFF` (Hz), `BETA` and `D_CUTOFF`. Tune in this order: stand still and lower `MIN_CUTOFF` until the jitter is gone, then move fast and raise `BETA` until the lag is gone. `SMOOTHING = False` switches the filter off for comparison. Mouse mode and the fallback are never smoothed.

### Outlets: when the structure changes

`joint_watch` compares the joint list and the Person number with the previous frame. Only when one of them changes does it rebuild:

- one [Select CHOP](https://docs.derivative.ca/Select_CHOP) (`joint_sel_i`) per slot, picking `p{Person}/{joint}:tx/ty/tz` and renaming it to `tx ty tz`
- one Out CHOP (`out_i`) per slot, labelled with the joint name

Existing Out CHOPs are reused, never recreated, and only outlets beyond the end of the list are removed. Wires from a student's patch therefore stay connected when the list changes, and nothing that arrives from the host (people entering or leaving, a dropped connection) can ever change the outlets. A joint chosen twice gets one channel in the viewer, but each slot keeps its own outlet. *Configure* has nothing to do with this: it only re-initialises the sensors on the host.

### Several people: one receiver, many copies

Each copy of the component follows one person, set with *Person*. The copies share one network connection, because two OSC In CHOPs can't listen on the same port. The decision is made automatically by `joint_watch`, about once per second:

1. **Find all copies** of the component in the project (every component with a `joints_resolved` and an OSC In).
2. **The oldest copy is the receiver:** the one with the lowest operator ID, normally the original.
3. **The receiver** keeps its OSC In, OSC Out and *Configure* active, and its `fps_oscin` plugged into the view.
4. **Every other copy:**
   - switches its OSC In and OSC Out off;
   - greys out *Configure*, because only one component should be able to re-initialise the host's sensors;
   - unplugs `fps_oscin` from `merge_view`;
   - creates a blue Select CHOP, `shared_stream`, that reads the receiver's stream, and wires it into `joints_resolved`. Its comment says which component it reads from.
5. **If the receiver is deleted,** the next oldest copy becomes the receiver within a second: it removes its `shared_stream`, reconnects its own stream and switches everything back on.

Nothing is deleted in a copy, so every copy stays a complete component. Settings are found by their label in the panel, not by their internal name (*Mouse* is internally `Sensor`, *Joint* is `Skeleton`, *Fallback origin* is `Index`, *Position* is `Posu/Posv/Posw`).

### Simulation

With *Mouse* on, every joint follows the mouse in a chosen plane (*Mouse orientation*, for example XZ = across the floor), already mapped to room metres by `Mouse_base`. This lets you test downstream logic without the lab. The mouse is never used as a fallback when *Mouse* is off.

## Parameters

| Parameter | Function |
|---|---|
| Mouse | off = sensor data. On = every joint follows the mouse. |
| Mouse orientation | the plane the mouse moves in (e.g. XZ = floor plane). Only active when Mouse is on. |
| Person | which tracked person (1–8, i.e. `p1` … `p8`) this copy outputs. For several people, use one copy per person. |
| Add joints (+/−) | adds or removes joint slots. Each slot has a joint selector. Outlets follow automatically. |
| Configure | re-initialises the sensors on the Kinect host. Only active in the receiving copy. |
| Fallback origin / Position | where joints rest when there is no usable data. Off = 0 0 0. |

## Outputs

- One outlet per slot, in slot order, each with channels `tx ty tz` in metres.
- The component's viewer shows the chosen joints with their full names (`p1/head:tx`, …).
- Recommended convention: attach a `null` named after the joint (`null_head`, `null_handl`, …) to each outlet and reference that null downstream.

## Limitations and expected behaviour

- **Values at 0 or at Position:** you are outside the lab, nobody with that Person number is in the room, or no new data has arrived for 0.5 s. Turn on Mouse to keep working.
- **Numbers are tracks, not individuals:** someone who leaves and comes back may get a different number. When person 1 leaves, person 2 keeps their number and `p1` stays empty until someone new arrives. How numbers are assigned is explained in [[Azure Kinects calibration]].
- **Hands are less steady than head and pelvis:** the sensors rate hands as uncertain most of the time. Wrists are steadier and move almost the same.
- **Left/right swaps** when someone turns their back to the sensors, and **less reliable tracking** for dark or long hair, darker skin and dark clothing: limitations of the sensors, see [[Azure Kinects calibration]].
- **External .tox:** the component is loaded from `Azure_Kinect_sensor.tox`, and copies are loaded from that file. After changing the component, save it back to the .tox from the **original**, never from a copy, and make new copies.
- **Hardware lifecycle:** Microsoft stopped producing the Azure Kinect DK in 2023. In the long run the lab will need a successor sensor. Because the component's output is a sensor-independent CHOP interface, patches built on it should keep working when the hardware changes.

## Relations

- → [[Calculations]] (input 1, as a point)
- → [[Virtual object viewer]] (green inputs)
- → [[Ambisonics sound control]] (source position)
- ← [[Azure Kinects calibration]] (OSC skeletons)
- ↔ [[Azure Kinect cameras]] (same sensors, image stream)
- Hardware: [[Inventory]] (the installed sensors, and other sensors available in the lab)

## References

- User README: [[Azure_Kinect_sensor-README]]
- Repository: <https://github.com/SpatialComputingL/Td-updates>
- Overview: [[Lab Tools]]
