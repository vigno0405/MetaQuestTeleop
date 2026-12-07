# Calibrate it to your hand

The thumb of the ADAPT hand follows yours through a calibration. The package comes with one, but
hands are different. If the robot doesn't close the way you like, you can make your own in a few
minutes. You do it by showing examples: "when my thumb is like this, the robot should be like that".

## Make a calibration

With the headset connected, run:

```bash
metaquest-teleop --calibration
```

The 3D view opens, with a **Calibrate** panel at the bottom right. Then repeat these steps for each
example:

1. **Choose a joint** in the panel, for instance *thumb IP*.
2. **Make a pose** with your hand and press **Space**. The view freezes, so you can relax your hand.
3. **Drag the ADAPT slider** until the robot looks right. Only this joint moves.
4. Press **Add point**. From now on the robot follows your example.
5. Press **Space** again to unfreeze the view, and continue with the next pose.

When you add a point, the fingers may move a little too. They are fitted around the thumb, so they
adapt to its new position, as they will on the robot.

The panel lists the points of the joint. Press **×** to remove one, or **Reset joint** to go back to
the points that come with the package. Every joint needs at least two points, and the CMC2 of the
thumb three.

### Some advice

**Start with the extremes.** Show the joint fully open and fully bent. Often these two points are
all you need.

**More points don't bend the curve.** Each joint follows the straight line closest to all its
points. An additional point pulls the whole line towards it, and doesn't change it only there.

**Remove the points you don't agree with.** The original points count as much as yours. If your
example says something else, delete the original one. Otherwise you get a compromise between the
two.

**The fingers don't need it.** They are fitted to your hand directly, so the panel shows only the
thumb. If you turn the fit off with `--no-adapt-fit`, you can calibrate the fingers too. Then use
this option also when you teleoperate.

## Use your calibration

Every time you calibrate, the result goes to a new file in
`~/.config/metaquest-teleop/calibrations/`, with a name like `adapt-2026-11-17-103000.json`. It is
saved at every point, so you can't lose it. To use it:

```bash
metaquest-teleop --calibration-file ~/.config/metaquest-teleop/calibrations/adapt-2026-11-17-103000.json
```

Without this option, `metaquest-teleop` always uses the calibration of the package. To improve an
existing file, use both options together. The result again goes to a new file:

```bash
metaquest-teleop --calibration --calibration-file FILE
```

## Change it by hand

The file is simple enough to edit yourself. Each point contains your angle and then the angle of the
robot, in degrees:

```json
{
  "thumb_CMC1": [[5, 0], [95, 86]],
  "thumb_CMC2": [[0, 30, 20], [20, 35, 0], [45, 25, -20], [70, 20, -60]],
  "thumb_MCP": [[0, 0], [65, 86]],
  "thumb_IP": [[0, 0], [20, 30], [45, 90]]
}
```

The CMC2 of the thumb depends on two of your angles, the base and the spread, so its points have
three numbers. If a joint is missing in the file, it uses the points of the package.

You can do the same in Python:

```python
from metaquest_teleop import adapt

adapt.CALIBRATION["thumb_IP"][30] = 50            # your IP at 30°: its IP at 50°
adapt.CALIBRATION["thumb_CMC2"][(45, 25)] = -20   # your base 45° and spread 25°: its CMC2 at -20°
adapt.save_calibration("mine.json")
adapt.load_calibration("mine.json")
adapt.reset_calibration()                         # back to the one of the package
```

Two functions help you to find good values. `adapt.your_angles(hand)` tells you your angles at this
moment, in degrees, and `adapt.calibrated("thumb_CMC2", 10, 40)` where the robot would go for a base
of 10° and a spread of 40°.

## Make it the default

This section is for those who maintain the package. When a calibration is better than the one of the
package, this writes it into the source code and into the 3D view, and lists the joints that
changed:

```bash
python scripts/set_calibration.py ~/.config/metaquest-teleop/calibrations/adapt-2026-11-17-103000.json
```

Then run the tests, describe the change in `CHANGELOG.md` and publish a new version.
