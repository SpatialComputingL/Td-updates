# Calculations

Measures how a point or shape relates to another point or shape:
distance, inside or outside, or a fade.
Typical use: a tracked hand and a virtual object.

In: 2 POPs (point or shape), or CHOPs (points) · Out: 1 CHOP

Last updated: 2026-12-01

## How to use

1. Connect a point or shape to input 1, e.g. a tracked joint.
2. Connect a point or shape to input 2, e.g. a virtual object.
3. Turn on one calculation.
4. Read the result from the output CHOP.

## Settings

- Chop/Pop: off, both inputs are POPs. On, both are CHOPs with `tx ty tz`, read as points. A wire moves to the matching output of its source if there is one, as on a virtual object; otherwise wire it again. Points have no shape, so with CHOPs only **Distance between points** runs: the calculations grey out, and your choice returns when you switch back.
- Distance between points: distance between the centers of both inputs
- Distance between shapes: distance to the surface of the shape(s)
- In or outside of a shape: is input 1 inside input 2
- Fade to sphere: soft value between the inner sphere and the outer shell

Only one can be on. The others grey out until you turn it off.

## Outputs

- center_dist: meters between the centers
- shell_dist: meters to the surface, negative = inside
- inside: 1 inside, 0 outside
- fade: 1 inside the inner sphere, 0 outside the outer shell, smooth in between

## Normal, not bugs

- Fade to sphere greyed out: input 2 is not a sphere with Outer shell on.
- Wrong distances: the shape is not closed (open side).
- Box or cylinder distances a bit large near edges and corners: measured from the center outward.
- Yellow warning inside the component with a point on input 1: harmless.
