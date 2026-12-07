---
hide-toc: true
---

# 3D view

The 3D view shows the hands live in a browser on the computer. It is the quickest way to check that
everything works, and to understand what the numbers mean. While `metaquest-teleop` or another
program with `QuestHands` is running, open **http://localhost:8012/view**.

## Try it here

This one doesn't need a headset. It is the same page, with a fake hand:

<iframe class="demo" src="_static/view.html?demo&mode=hand&hand=right" title="The 3D view, with a fake right hand that can be moved" loading="lazy"></iframe>

Try this:

1. Press **Pause** and select **index**.
2. Move **middle**. Only the middle joint of the index bends, and the *middle* column of the table
   changes with it. This is the same number as `hand.angles[1, 2]`.
3. Move **spread**, and the finger moves sideways.
4. Click **Room** to see the hands where they really are, above the floor.

For more space, <a href="_static/view.html?demo&mode=hand&hand=right" target="_blank">open it in its
own tab</a>.

## What it shows

There are two ways to look at the hands. **Hand** keeps the hand in the middle and shows only how
the fingers move. **Room** shows the hands where they are, seen from about where the eyes are.

Each finger has its color: the thumb is red, the index yellow, the middle green, the ring blue and
the pinky violet. The grey sleeve is the beginning of the forearm, and its blue side is the side of
the palm. The dashed line between the thumb and the index is the pinch, in millimeters. The axes are
red for x, green for y and blue for z.

The table lists the angles of each finger: how much it bends at its base, middle and tip, and how
much it spreads. [The data](data.md#angles) explains them.

The **robot** line says whether a robot would move or hold at this moment, following the rules of
[teleoperation](teleop.md). It appears while `metaquest-teleop` is running.

In **Room**, the switch from **Human hand** to **ADAPT hand** shows the [robot hand](adapt.md) at
the wrist in place of the human one. The panel then shows its joints and motors.

With `--hands both`, the view can show either hand.

## Controls

| | |
|---|---|
| Drag | Turn the view |
| Shift-drag or right-drag | Move it |
| Scroll | Zoom (Ctrl + scroll in the demo above) |
| Double-click | Reset it |
