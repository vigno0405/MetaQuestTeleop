---
hide-toc: true
---

# 3D view

The 3D view shows your hands live in a browser on your computer. It is the quickest way to check
that everything works, and to understand what the numbers mean. While `metaquest-teleop` or your own
program is running, open **http://localhost:8012/view**.

## Try it here

You don't need a headset for this one. It is the same page, with a fake hand:

<iframe class="demo" src="_static/view.html?demo&mode=hand&hand=right" title="The 3D view, with a fake right hand you can move" loading="lazy"></iframe>

Try this:

1. Press **Pause** and select **index**.
2. Move **middle**. Only the middle joint of the index bends, and the *middle* column of the table
   changes with it. This is the number you get from `hand.angles[1, 2]`.
3. Move **spread**, and the finger moves sideways.
4. Click **Room** to see the hands where they really are, above the floor.

If you need more space, <a href="_static/view.html?demo&mode=hand&hand=right" target="_blank">open
it in its own tab</a>.

## What you see

There are two ways to look at your hands. **Hand** keeps the hand in the middle and shows only how
the fingers move. **Room** shows the hands where they are, seen from about where your eyes are.

Each finger has its color: the thumb is red, the index yellow, the middle green, the ring blue and
the pinky violet. The grey sleeve is the beginning of your forearm, and its blue side is the side of
the palm. The dashed line between the thumb and the index is the pinch, in millimeters. The axes are
red for x, green for y and blue for z.

The table lists the angles of each finger: how much it bends at its base, middle and tip, and how
much it spreads. [The data](data.md#angles) explains them.

The **robot** line says whether a robot would move or hold at this moment, following the rules of
[teleoperation](teleop.md). It appears while `metaquest-teleop` is running.

In **Room** you can also switch from **Your hand** to **ADAPT hand**, to see the [robot
hand](adapt.md) at your wrist in place of your own. The panel then shows its joints and motors.

If you stream both hands, with `--hands both`, you can choose which one to look at.

## Controls

| | |
|---|---|
| Drag | Turn the view |
| Shift-drag or right-drag | Move it |
| Scroll | Zoom (Ctrl + scroll in the demo above) |
| Double-click | Reset it |
