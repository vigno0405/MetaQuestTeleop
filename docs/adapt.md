---
hide-toc: true
---

# ADAPT hand

The ADAPT hand is a tendon-driven robot hand with five fingers, 20 joints and 13 motors.
`metaquest_teleop.adapt` converts your hand into angles for its joints or its motors, always within
the limits of the robot.

This is less obvious than it sounds, because the robot is not shaped like you. Its bones have other
lengths and its thumb sits in another place. If you simply copied your joint angles, a pinch of
yours would not be a pinch of the robot. So the fingers are *fitted*: they take the pose that brings
their joints and tips closest to yours. The thumb is too different for that, and follows a
calibration.

## Try it

Your hand is on the left, and on the right is the ADAPT hand as its motors would place it. Angles in
amber are at a limit of the robot.

<iframe class="demo" src="_static/view.html?demo&mode=adapt&hand=right" title="Your hand next to the ADAPT hand it drives" loading="lazy"></iframe>

While `metaquest-teleop` is running, you find the same view with your real hand at
**http://localhost:8012/view?mode=adapt**. The **Room** view can show the robot at your wrist, in
place of your own hand:

<iframe class="demo" src="_static/view.html?demo&mode=room&hand=right&show=adapt" title="The ADAPT hand where the robot goes, in the room" loading="lazy"></iframe>

These pictures follow your hand all the time, also while the robot holds. To know what the robot
really gets, look at the **robot** line or at the ROS topics.

## In Python

```python
from metaquest_teleop import QuestHands, adapt

with QuestHands() as quest:
    while True:
        hand = quest.wait().right
        if hand is None:
            continue
        joints = adapt.joint_angles(hand)  # (20,) rad, in adapt.JOINTS order
        motors = adapt.motor_angles(hand)  # (13,) rad, in adapt.MOTORS order
        wrist = adapt.wrist_pose(hand)     # where your wrist is, and how it faces
```

Which one should you use? If your controller works with joints, as Virtual Model Control does, take
`joints`. If you have a PID on each motor, take `motors`. They describe the same pose.

For a real robot, [Teleop](teleop.md) is usually a better choice than these functions, because it
also takes care of the pauses and of the moments in which a hand is not visible. Its commands
contain the same joints and motors.

## With ROS 2

`metaquest-teleop` publishes the joints on `/metaquest/adapt/joint_states` and the motors on
`/metaquest/adapt/motors`. They stay still while the robot holds. See [ROS 2](ros.md).

## The wrist

`adapt.wrist_pose(hand)` gives you the position of your wrist in the room, in meters, and its
orientation with the axes of the ADAPT hand:

- **+z** points to the fingertips,
- **+y** points out on the side of the palm,
- **−x** points to the thumb.

If a robot arm brings the base of the ADAPT hand to this pose, the robot faces the same way as your
hand.

The ADAPT hand also has a wrist of its own, with two motors. We don't use it: the arm turns the
whole hand, and the wrist stays at zero. The topic `/metaquest/adapt/motors` ends with these two
motors at 0, so that a controller which moves every motor of the list also keeps the wrist in place.

## Limits

No joint ever leaves its range:

| Joint | Range |
|---|---|
| thumb CMC1 and MCP, and the MCP of each finger | 0 to 86° |
| thumb CMC2 | −70 to 30° |
| thumb IP | 0 to 90° |
| PIP and DIP of each finger | 0 to 69° |
| spread of the index | −17 to 0° |
| spread of the ring and the pinky | 0 to 17° |

The middle finger doesn't spread. `adapt.JOINT_LIMITS` contains the same values in radians. The
geometry, the limits and the order of the motors are those of `virtualmodelcontrol.robots.adapt`.

## Where to go next

- If the thumb of the robot doesn't follow yours well, [calibrate it](calibrate.md).
- If you want to know how the fingers are fitted, read [how the conversion works](retargeting.md).
