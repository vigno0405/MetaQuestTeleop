# MetaQuestTeleop

[![Documentation](https://img.shields.io/badge/Documentation-guides%20%C2%B7%20API-3c5488?labelColor=13294b)](https://vigno0405.github.io/MetaQuestTeleop/)
[![PyPI](https://img.shields.io/pypi/v/metaquest-teleop?color=3c5488&labelColor=13294b)](https://pypi.org/project/metaquest-teleop/)
[![CI](https://github.com/vigno0405/MetaQuestTeleop/actions/workflows/ci.yml/badge.svg)](https://github.com/vigno0405/MetaQuestTeleop/actions/workflows/ci.yml)

Put on a Meta Quest, plug it into your computer, and get your hands in Python. We wrote this package
to teleoperate robot hands and arms, but you can use it for anything that needs hand tracking.

<p align="center">
  <img src="https://raw.githubusercontent.com/vigno0405/MetaQuestTeleop/main/docs/_static/view-hand.png" width="720" alt="The 3D view: a right hand on its forearm, with its joint angles">
</p>

You don't have to install any app on the headset. It opens a web page in its own browser, and the
page sends your hands to the computer through the USB cable, up to 120 times per second. For each
hand you get the pose of the wrist, the position of 25 joints and 20 joint angles.

**[Read the documentation](https://vigno0405.github.io/MetaQuestTeleop/)**, or [try the 3D view in
your browser](https://vigno0405.github.io/MetaQuestTeleop/view.html#try-it-here) without a headset.

## Installation

```bash
pip install metaquest-teleop
```

You also need `adb`, the Android tool that talks to the headset over USB. On Ubuntu:

```bash
sudo apt install adb
```

On macOS:

```bash
brew install --cask android-platform-tools
```

The first time, you have to turn on developer mode and hand tracking in the headset. [Get
started](https://vigno0405.github.io/MetaQuestTeleop/start.html) shows you where.

## Quick start

1. Connect the headset with a USB cable and run `metaquest-teleop` on your computer.
2. In the headset, open the browser, go to `http://localhost:8012` and press **Start**.
3. Put the controllers down and move your hands. You should see them moving in the terminal. To see
   them in 3D, open http://localhost:8012/view on your computer.

If you don't have a headset at hand, you can still try everything. Run `metaquest-teleop --no-adb`,
and in a second terminal `metaquest-teleop-fake`, which sends two hands that open and close.

## Use it in Python

```python
from metaquest_teleop import QuestHands

with QuestHands() as quest:
    while True:
        frame = quest.wait()  # the next frame from the headset
        if frame.right is not None:
            print(frame.right.wrist.position, frame.right.pinch)
```

`frame.right` is `None` when the headset doesn't see your right hand, so always check it.

## Teleoperate a robot

Your right hand moves the robot and your left hand pauses it. Pinch with your left hand, and the
robot holds still while you move to a more comfortable position. The robot also holds when the
headset loses one of your hands.
[Teleoperation](https://vigno0405.github.io/MetaQuestTeleop/teleop.html) explains how to use this in
your code.

If you use ROS 2 (Humble or Jazzy), `metaquest-teleop` publishes everything on [ROS
topics](https://vigno0405.github.io/MetaQuestTeleop/ros.html) as soon as ROS is sourced.

The package also knows one robot hand in detail, the ADAPT hand. It converts your hand into the
angles of its joints and motors, and you can calibrate the conversion to your own hand. If this is
the robot you have, go to [ADAPT hand](https://vigno0405.github.io/MetaQuestTeleop/adapt.html).

## Authors

Written by Gregorio Valenti and Lorenzo Vignoli. If something doesn't work, have a look at
[Troubleshooting](https://vigno0405.github.io/MetaQuestTeleop/troubleshooting.html), and if that
doesn't help, please [open an issue](https://github.com/vigno0405/MetaQuestTeleop/issues). The code
is released under the MIT license.
