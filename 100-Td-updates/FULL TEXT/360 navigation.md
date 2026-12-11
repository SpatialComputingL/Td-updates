---
tags:
  - lab-tools/full-text
  - lab-tools/video-input
component: nav360.tox
readme: "[[nav360-README]]"
status: draft
software: TouchDesigner 2025.33230
updated: 2026-12-03
---
## nav360.tox
**Layer:** video input (360)
**In:** a 360 film (2:1) or a wired 2:1 [TOP](https://docs.derivative.ca/TOP), and a body heading ([CHOP](https://docs.derivative.ca/CHOP), degrees)
**Out:** view (TOP), walls (TOP), floor (TOP)

nav360 lets a visitor look around inside a 360 film by turning their body. The film can come from a file or from any 2:1 image in the project, for example a geo360 render (see below) or one's own composite. The component turns the picture with the body heading from [[Calculations]] and draws it three ways: one view for a single screen, one strip for the lab's three walls, and one image for the floor. Without a sensor, a test body or a dragged mouse turns the view, so a project can be prepared at home.

## Role in the setup

nav360 is a video *input*: it brings an existing image world into the room, where [[Wall projection]] and [[Floor projection]] bring generated content out of it. The heading comes from two or three tracked joints (shoulders, head) through `CALC_normal_and_angle` or, in research, `CALC_direction_3d`. The outputs go straight into the projection components, and the [[Simulator]] uses the same outputs to rehearse at a desk.

## Technical specification

- **Source order.** A wired TOP wins over the *Movie File*; *Force Test Pattern* wins over both. With neither, a test pattern shows the room's directions (front, right, back, left), eye height, the corners at every 90 degrees, and a marker that circles once in 20 s to reveal stutter.
- **Heading.** *Yaw Source* is body, manual (drag on the viewer) or auto (manual while tracking is lost). *Calibrate* sets the current body direction as forward. *Gain* and *Invert Direction* shape how turning maps to the view.
- **Pitch** (work in progress): follows the body when *Enable Pitch* is on and *Pitch Source* is Body, using the up/down output of `CALC_direction_3d`.
- **Feel.** Smoothing, responsiveness, a deadzone and a maximum view speed keep the image calm. When tracking is lost the view holds, eases or returns after a timeout, and blends back on reacquire.
- **Room.** Room size (5 × 5 × 3.3 m by default), eye position and *Room Gain* define how the 360 image wraps the walls and floor. Wall and floor resolutions follow the resolution CHOPs of the projection components when they sit beside nav360; otherwise the lab resolution is used.

## Parameters

| Page | Function |
|---|---|
| Film | source, playback, field of view, footage heading, horizon roll, pitch, output resolution |
| Body | heading source, gain, calibration, manual heading |
| Feel | smoothing, speed limit, behaviour when tracking is lost |
| Room | projection resolution CHOPs, room size, viewer position, room gain, floor image |
| Status | view yaw, body yaw, tracked, lost (readouts) |

## Outputs

- `out1`: the view for one screen
- Walls: left, front and right wall as one strip, sized by [[Wall projection]] (Panoramic on)
- Floor: sized by [[Floor projection]]

## Limitations and expected behaviour

- **The view stands still:** the test body is Still; switch it to Spin or wire in the shoulders.
- **Tracking counts as lost although the sensor runs:** its value is exactly constant (Freeze Timeout).
- **The film does not play:** the [TouchDesigner](https://derivative.ca/) timeline is paused, or the file is outside the project folder.
- **Heavy:** a 4096 × 2048 film costs about 15 ms GPU per frame on the test Mac; the walls image is 5400 × 1200.
- The room size is not yet measured against the real lab.

## Geometry in the 360 (research)

`geo360` is a helper in the research file, not a separate lab component. It renders 3D geometry (a [POP](https://docs.derivative.ca/POP) such as a [[Virtual objects]] shape, a [SOP](https://docs.derivative.ca/SOP) or a [Geometry COMP](https://docs.derivative.ca/Geometry_COMP)) as a [cube map](https://en.wikipedia.org/wiki/Cube_mapping) around the viewer and lays it over a 2:1 background, so generated objects appear around the visitor in the same frame as a filmed 360 world. A Placement page sets sideways, height, distance forward, spin and scale; *Follow Viewer* takes the eye position from nav360. It renders six views per frame, the heaviest part of the 360 chain: lower *Cube Face Size* when the frame rate drops.

## Relations

- ← [[Calculations]] (body heading in degrees)
- ← geo360 or any 2:1 TOP (picture)
- ← [[Virtual objects]] (geometry, through geo360)
- → [[Wall projection]], [[Floor projection]]
- → [[Simulator]] (rehearsal at a desk)

## References

- User README: [[nav360-README]] (in `collection_base.toe`: `info_nav360`)
- Overview: [[Lab Tools]]
