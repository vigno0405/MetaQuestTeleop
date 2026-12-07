# MetaQuestTeleop

[![Documentation](https://img.shields.io/badge/Documentation-guides%20%C2%B7%20API-3c5488?labelColor=13294b)](https://vigno0405.github.io/MetaQuestTeleop/)
[![PyPI](https://img.shields.io/pypi/v/metaquest-teleop?color=3c5488&labelColor=13294b)](https://pypi.org/project/metaquest-teleop/)
[![CI](https://github.com/vigno0405/MetaQuestTeleop/actions/workflows/ci.yml/badge.svg)](https://github.com/vigno0405/MetaQuestTeleop/actions/workflows/ci.yml)

Hand tracking from a Meta Quest to Python, over a USB cable. The package is made for the
teleoperation of robot hands and arms, and works for anything else that needs hand tracking.

<p align="center">
  <img src="https://raw.githubusercontent.com/vigno0405/MetaQuestTeleop/main/docs/_static/view-hand.png" width="720" alt="The 3D view: a right hand on its forearm, with its joint angles">
</p>

No app has to be installed on the headset. The headset opens a web page in its own browser, and the
page sends the hands to the computer through the USB cable, up to 120 times per second. Each hand
consists of the pose of the wrist, the position of 25 joints and 20 joint angles.

**[Read the documentation](https://vigno0405.github.io/MetaQuestTeleop/)**, or [try the 3D view in
the browser](https://vigno0405.github.io/MetaQuestTeleop/view.html#try-it-here) without a headset.

## Installation

```bash
pip install metaquest-teleop
```

The package also needs `adb`, the Android tool that talks to the headset over USB. On Ubuntu:

```bash
sudo apt install adb
```

On macOS:

```bash
brew install --cask android-platform-tools
```

The first time, developer mode and hand tracking have to be turned on in the headset. [Get
started](https://vigno0405.github.io/MetaQuestTeleop/start.html) shows where.

## Quick start

1. Connect the headset with a USB cable and run `metaquest-teleop` on the computer.
2. In the headset, open the browser, go to `http://localhost:8012` and press **Start**.
3. Put the controllers down and move both hands. Their motion should appear in the terminal. To see
   them in 3D, open http://localhost:8012/view on the computer.

Everything can also be tried without a headset. Run `metaquest-teleop --no-adb`, and in a second
terminal `metaquest-teleop-fake`, which sends two hands that open and close.

## Use it in Python

```python
from metaquest_teleop import QuestHands

with QuestHands() as quest:
    while True:
        frame = quest.wait()  # the next frame from the headset
        if frame.right is not None:
            print(frame.right.wrist.position, frame.right.pinch)
```

`frame.right` is `None` when the headset doesn't see the right hand, so always check it.

## Teleoperate a robot

The right hand moves the robot and the left hand pauses it. While the left hand pinches, the robot
holds still and the right hand can move to a more comfortable position. The robot also holds when
the headset loses one of the hands.
[Teleoperation](https://vigno0405.github.io/MetaQuestTeleop/teleop.html) explains how to use this in
a program.

With ROS 2 (Humble or Jazzy), `metaquest-teleop` publishes everything on [ROS
topics](https://vigno0405.github.io/MetaQuestTeleop/ros.html) as soon as ROS is sourced.

The package also knows one robot hand in detail, the ADAPT hand. It converts the human hand into the
angles of the robot's joints and motors, and the conversion can be calibrated to each user. This is
explained in [ADAPT hand](https://vigno0405.github.io/MetaQuestTeleop/adapt.html).

## Authors

Written by Gregorio Valenti and Lorenzo Vignoli. If something doesn't work, have a look at
[Troubleshooting](https://vigno0405.github.io/MetaQuestTeleop/troubleshooting.html), and if that
doesn't help, please [open an issue](https://github.com/vigno0405/MetaQuestTeleop/issues). The code
is released under the MIT license.
