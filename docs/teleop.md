# Teleoperation

Moving a robot by hand sounds easy until the arm gets tired, or reaches the edge of the table while
the robot still has to go further. There has to be a way to say "wait, hold still during this
movement". Here the right hand drives the robot, and the left hand does that:

| The left hand | The robot |
|---|---|
| is open | follows the right hand |
| pinches | holds still, while the right hand can move freely |
| opens again | follows the right hand from where it stopped, without jumping |
| is not visible | holds still, to be safe |

The robot also holds when the headset doesn't see the right hand, and when no frame has arrived for
0.1 s. The **robot** line in the terminal and in the [3D view](view.md) always shows whether the
robot would move, and if not, why.

## In Python

`Teleop` applies these rules. It can be asked for a command at any rate, and the command goes to the
robot:

```python
import time

from metaquest_teleop import QuestHands, Teleop

with QuestHands() as quest:
    teleop = Teleop(quest)
    while True:
        command = teleop.command()
        if command.hold:
            pass  # keep the robot where it is
        else:
            pass  # send command.wrist to the arm and command.motors to the hand
        time.sleep(0.01)
```

A command contains:

| | |
|---|---|
| `hold` | True when the robot has to stay where it is |
| `reason` | Why it holds, such as `left hand pinching` |
| `wrist` | Where the wrist of the robot should go, in the coordinates of the room. It starts at the human wrist, and from then on it moves as the hand moves, except while holding. |
| `joints`, `motors` | The 20 joint angles and 13 motor angles of the [ADAPT hand](adapt.md), within its limits |

:::{note}
`wrist` is in the room, not in the base of the robot. Take the motion since the start and apply it
to the pose the robot started from, and it won't jump at the beginning.
:::

### With another robot hand

`Teleop(quest, adapt=False)` leaves out the ADAPT hand. `command.joints` then contains the human
joint angles, `command.wrist` has the axes of the human wrist, and there are no motors.

### Adjusting the pinch

The pinch starts when the thumb and the index are closer than 2 cm and ends when they are more than
4 cm apart. The two values are different on purpose, because with a single one a half-open pinch
would flicker. Both can be changed, in meters:

```python
teleop = Teleop(quest, pinch_on=0.02, pinch_off=0.04)
```

## With ROS 2

This doesn't need any Python. `metaquest-teleop` publishes the same command on three topics:
`/metaquest/teleop/hold`, `/metaquest/teleop/state`, which says why the robot holds, and
`/metaquest/teleop/wrist`. The joints and the motors of the ADAPT hand have their own topics, and
they stay still while the robot holds. [ROS 2](ros.md) has the complete list and an example.
