---
hide-navigation: true
---

# metaquest-teleop

Hand tracking from a Meta Quest to Python, over a USB cable. The package is made for the
teleoperation of robot hands and arms, and works for anything else that needs hand tracking.

![The 3D view: a right hand on its forearm, with its joint angles](_static/view-hand.png)

## How it works

No app has to be installed on the headset. The headset opens a web page in its own browser, and the
page sends the hands to the computer through the USB cable, up to 120 times per second.

<img class="diagram" src="_static/data-path.svg" alt="The Quest's browser page sends every frame over the USB cable to the computer, where a Python program, the dashboard and other programs receive it">

Each hand consists of the pose of the wrist, the position of 25 joints and 20 joint angles. They can
be read in Python, received on ROS 2 topics, or just displayed.

## Try it

[The 3D view](view.md#try-it-here) also works in the browser, without a headset.

With a headset, it takes three steps:

1. Install the package with `pip install metaquest-teleop`.
2. Connect the headset and run `metaquest-teleop`.
3. In the headset, open the browser, go to `http://localhost:8012` and press **Start**.

The first time there are also two settings to change in the headset. [Get started](start.md) goes
through everything step by step.

## A first program

This prints where the right wrist is, and how far the thumb is from the index:

```python
from metaquest_teleop import QuestHands

with QuestHands() as quest:
    while True:
        frame = quest.wait()  # the next frame from the headset
        if frame.right is not None:
            print(frame.right.wrist.position, frame.right.pinch)
```

## Where to go next

- [Use it in Python](python.md) shows everything that a frame contains.
- [Teleoperation](teleop.md) is about moving a robot: the right hand drives it, the left hand pauses
  it.
- [ROS 2](ros.md) lists the topics.
- [ADAPT hand](adapt.md) is about using this robot hand.

## Authors

metaquest-teleop was written by Gregorio Valenti and Lorenzo Vignoli. The source is on
[GitHub](https://github.com/vigno0405/MetaQuestTeleop), under the MIT license. Problems can be
reported there as issues.

```{toctree}
:hidden:
:caption: Getting started

start
view
troubleshooting
```

```{toctree}
:hidden:
:caption: Using it

python
teleop
ros
data
```

```{toctree}
:hidden:
:caption: ADAPT Hand

adapt
calibrate
retargeting
```

```{toctree}
:hidden:
:caption: Reference

api/index
changelog
```
