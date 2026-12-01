---
tags:
  - lab-tools/full-text
  - lab-tools/projection
component: nav360.tox
readme: "[[nav360-README]]"
software: TouchDesigner 2025.33230
---
## nav360.tox
**Layer:** content (360 video)
**In:** equirectangular 360 movie; body heading on the CHOP input (without a wire: the *Tracking CHOP* parameter)
**Out:** view TOP, walls TOP, floor TOP

This component lets a person look around inside a 360 film by turning their body. On a single screen it shows a perspective view that follows the body. In the lab it spreads the film over the three walls and the floor, so that the visitor stands inside the recording.

## Role in the setup

It sits between a tracked body ([[Azure Kinect sensors]]) and the image outputs ([[Wall projection]], [[Floor projection]]). It takes its wall and floor resolutions from those components.

## Technical specification

- **Tracking stage** (`tracking`): turns the sensor value into a continuous heading. Two input modes: a heading in degrees (wrapped or not), or two shoulder positions. A value that stays exactly constant counts as lost. Another sensor can be used by replacing this part, as long as it outputs `yaw_raw`, `pitch_raw` and `tracked`.
- **View control:** calibration, gain, deadzone, smoothing (One Euro filter), a speed limit, and a choice of what happens when tracking is lost.
- **Rendering:** one shader maps the equirectangular film to the perspective view. In room mode every projected pixel is mapped from its physical point through the viewer's eye into the film. With *Room Gain* 1 the world stands still while you turn; 1.333 lets 270 degrees of walls cover the full circle.
- **Heading source** (`CALC_normal_and_angle`, a separate component beside it): the direction at right angles to the line between two points, such as the shoulders. With no points wired in it simulates a body (still or spinning, with noise and drop-outs), so the navigator works without a sensor.

## Parameters

| Page | Parameters |
|---|---|
| Nav360 | film and playback, view, yaw source and Tracking CHOP, gain and calibration, feel, manual control, behaviour on lost tracking |
| Room | wall and floor resolution CHOPs, room size, eye position, Room Gain, floor options |
| Status | view yaw, body yaw, tracked, lost (read-only) |

## Outputs

- View (1920 x 1080 by default), walls strip, floor image.

## Limitations and expected behaviour

- Pitch comes from the slider; a shoulder line gives no tilt.
- The room mapping is exact for one eye position; others see it distorted.
- Keep films inside the project folder.

## Test status

Developed on 26 November 2026 on macOS: test pattern and 5.7K footage at 60 fps on an M-series Mac, with a simulated body. The projection components were tested on the lab projectors. **Not yet tested:** a live sensor driving the view in the lab.

## Planned

- **Second phase:** the normal calculation (`CALC_normal_and_angle`) should give a direction in any field, not only the heading in the horizontal (XZ) plane.

## Relations

- ← [[Azure Kinect sensors]] (shoulders, through `CALC_normal_and_angle`)
- → [[Wall projection]], [[Floor projection]]

## References

- User README: [[nav360-README]]
- Overview: [[Lab Tools]]
