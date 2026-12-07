---
hide-navigation: true
---

# metaquest-teleop

Put on a Meta Quest, plug it into your computer, and get your hands in Python. We wrote this package
to teleoperate robot hands and arms, but you can use it for anything that needs hand tracking.

![The 3D view: a right hand on its forearm, with its joint angles](_static/view-hand.png)

## How it works

You don't have to install any app on the headset. It opens a web page in its own browser, and the
page sends your hands to the computer through the USB cable, up to 120 times per second.

<img class="diagram" src="_static/data-path.svg" alt="The Quest's browser page sends every frame over the USB cable to your computer, where your Python code, the dashboard and other programs receive it">

For each hand you get the pose of the wrist, the position of 25 joints and 20 joint angles. You can
read them in Python, receive them on ROS 2 topics, or just look at them.

## Try it

You can play with [the 3D view](view.md#try-it-here) right now, in your browser and without a
headset.

With a headset, it takes three steps:

1. Install the package with `pip install metaquest-teleop`.
2. Connect the headset and run `metaquest-teleop`.
3. In the headset, open the browser, go to `http://localhost:8012` and press **Start**.

The first time there are also two settings to change in the headset. [Get started](start.md) goes
through everything step by step.

## A first program

This prints where your right wrist is, and how far your thumb is from your index:

```python
from metaquest_teleop import QuestHands

with QuestHands() as quest:
    while True:
        frame = quest.wait()  # the next frame from the headset
        if frame.right is not None:
            print(frame.right.wrist.position, frame.right.pinch)
```

## Where to go next

- [Use it in Python](python.md) shows everything you can read from a frame.
- [Teleoperation](teleop.md) is for moving a robot: your right hand drives it, your left hand pauses
  it.
- [ROS 2](ros.md) lists the topics.
- [ADAPT hand](adapt.md) is for you if this is the robot hand you use.

## Authors

metaquest-teleop was written by Gregorio Valenti and Lorenzo Vignoli. The source is on
[GitHub](https://github.com/vigno0405/MetaQuestTeleop), under the MIT license. If you find a
problem, please open an issue there.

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
