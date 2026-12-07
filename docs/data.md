# The data

This page explains what the numbers mean. To see it, open the [3D view](view.md#try-it-here), pause
it and move one joint at a time.

## Units and axes

Positions are in meters, angles in radians, and quaternions are ordered as (x, y, z, w).

The origin is on the floor, below the place where the headset was when Start was pressed. From
there:

- **x** points to the right,
- **y** points up,
- **−z** points forward, where the headset was facing.

This means that the axes depend on how the user stands when pressing Start. To move a robot, face it
before starting.

## Joints

Each hand has 25 joints. They go finger by finger, from the base to the tip:

| Joints | |
|---|---|
| 0 | wrist |
| 1 to 4 | thumb |
| 5 to 9 | index |
| 10 to 14 | middle |
| 15 to 19 | ring |
| 20 to 24 | pinky |

So the fingertips are 4, 9, 14, 19 and 24. `metaquest_teleop.JOINTS` has all the names.

Each joint also has an orientation. Its −z axis points along the bone towards the fingertip, and its
−y axis points out of the palm.

## Angles

`hand.angles` has one row for each finger, from the thumb to the pinky, and four columns:

| Column | Angle |
|---|---|
| 0 | How much the finger bends at its base |
| 1 | How much it spreads sideways, also at its base |
| 2 | How much it bends at the middle joint |
| 3 | How much it bends at the last joint |

For example, `hand.angles[1, 2]` is the middle joint of the index. Angles are positive when a finger
bends towards the palm or spreads towards the thumb, on both hands. When the hand is open and flat
they are all about zero, except at the base of the thumb.

To use names instead of numbers, read `hand.angle_dict`. The names come from anatomy: *flex* is a
bend and *abd* a spread. The joints of the fingers are called MCP, PIP and DIP, from the base to the
tip, and those of the thumb CMC, MCP and IP. The middle joint of the index is then `index_pip_flex`.
