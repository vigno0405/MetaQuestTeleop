# ROS 2

If you use ROS 2, you can receive your hands on topics without writing any Python. There is nothing
to build, because all the messages are standard ones. We test it with Humble and Jazzy.

## Run it

Source ROS, then start the program in the same terminal:

```bash
source /opt/ros/jazzy/setup.bash          # or humble
metaquest-teleop
```

It should say `publishing on ROS 2`. In another terminal, `ros2 topic list` shows the topics that
start with `/metaquest`.

You can run it from any Python environment, also from conda. ROS works only with its own version of
Python, 3.10 for Humble and 3.12 for Jazzy. If your environment has another one, `metaquest-teleop`
starts a small helper with the Python of ROS and tells you so.

If ROS is not sourced, the program works as usual and says that it is not publishing. Add `--ros` if
you want it to stop with an error instead.

## Topics

**Your hand.** With `--hands both`, the same topics exist for `left`.

| Topic | Message | Content |
|---|---|---|
| `/metaquest/right/joint_states` | `sensor_msgs/JointState` | Your 20 joint angles, in radians |
| `/metaquest/right/wrist` | `geometry_msgs/PoseStamped` | Your wrist |
| `/metaquest/right/joints` | `geometry_msgs/PoseArray` | Your 25 joints |
| `/metaquest/right/pinch` | `std_msgs/Float64` | From the tip of the thumb to the tip of the index, in meters |

**The command for the robot**, as explained in [Teleoperation](teleop.md).

| Topic | Message | Content |
|---|---|---|
| `/metaquest/teleop/hold` | `std_msgs/Bool` | True when the robot has to stay where it is |
| `/metaquest/teleop/state` | `std_msgs/String` | `moving`, or the reason why it holds |
| `/metaquest/teleop/wrist` | `geometry_msgs/PoseStamped` | Where the wrist of the robot should go |

**The ADAPT hand.** These stay still while the robot holds, and `--no-adapt` leaves them out.

| Topic | Message | Content |
|---|---|---|
| `/metaquest/adapt/joint_states` | `sensor_msgs/JointState` | Its 20 joint angles |
| `/metaquest/adapt/motors` | `sensor_msgs/JointState` | Its 13 motor angles, then the 2 motors of its wrist, which [stay at 0](adapt.md#the-wrist) |
| `/metaquest/adapt/wrist` | `geometry_msgs/PoseStamped` | Your wrist, with the axes of the ADAPT hand |

Every frame is published, up to 120 per second. If the frames stop, `hold` and `state` still arrive
ten times per second, so your robot always knows that it has to hold. The poses are in the frame
`metaquest_floor`, the [room of the headset](data.md#units-and-axes).

## A controller

This node moves the motors of the ADAPT hand, and respects the hold. It starts with `hold = True`,
so that nothing moves until the first message has arrived:

```python
import rclpy
from sensor_msgs.msg import JointState
from std_msgs.msg import Bool

rclpy.init()
node = rclpy.create_node("adapt_controller")
hold = True


def on_hold(msg):
    global hold
    hold = msg.data


def on_motors(msg):
    if not hold:
        targets = dict(zip(msg.name, msg.position))  # motor name -> angle, radians
        # your PID: drive each motor towards targets[name]


node.create_subscription(Bool, "/metaquest/teleop/hold", on_hold, 10)
node.create_subscription(JointState, "/metaquest/adapt/motors", on_motors, 10)
rclpy.spin(node)
```

## Publish from your own program

If you already use `QuestHands` in Python, you can publish from there too:

```python
from metaquest_teleop import QuestHands, Teleop
from metaquest_teleop.ros import RosPublisher

with QuestHands() as quest:
    ros = RosPublisher(quest, teleop=Teleop(quest))  # publishes every frame
    ...
    ros.close()
```

This also works from any Python. Only if you want to publish from an existing `rclpy` node, with
`node=`, do you need the Python of ROS.
