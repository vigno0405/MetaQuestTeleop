# Changelog

## 1.0.3 (2026-12-07)

- The documentation, the help texts and the 3D view are impersonal: they describe the package
  instead of addressing the reader. In the 3D view, "Your hand" is now "Human hand".
- Nothing changes in what the code computes, and all the names stay the same.

## 1.0.2 (2026-12-07)

- The documentation and the README are rewritten, to be easier to read and to follow step by step.
  The page on the ADAPT hand is now three: how to use it, how to calibrate it, and how the
  conversion works.
- Nothing changes in the code.

## 1.0.1 (2026-12-07)

- The ADAPT fingertips are at the end of their last bones (`adapt.TIP_OFFSETS`), as in
  `virtualmodelcontrol` 2.5.1. They were 17.5 mm along the hand's +z, 6 to 10 mm to the side of the
  bones, and the fit, which puts them on the human ones, bent the fingers to make up for it. For the
  same human hand, the ADAPT's PIP and DIP now bend about 4 to 7° less on average (up to 9°) and its
  index, middle and ring MCP 1 to 2° more; an open hand stays open. The 3D view draws the fingers
  straight. The thumb, its calibration, and the hand joint for joint (`fit=False`) do not change.

## 1.0.0 (2026-11-17)

The first stable release: the stream, the 3D view, the teleoperation, ROS 2 and the ADAPT hand, with
its calibration, as in 0.13.1.

- The code is cleaned up, with no change in what it computes: `metaquest_teleop.adapt` is in
  sections (the hand, motors and limits, the human angles, the calibration, the fit, joints and
  wrist), and the 3D view's copy of it follows the same order. The fit no longer computes the
  thumb's shape, which it never used: the thumb follows the calibration.
- `adapt.TIP_OFFSET` is gone: `adapt.TIP_OFFSETS["index"]` is the fingers' tip.
- `metaquest_teleop.adapt` is in the package's `__all__`.

## 0.13.1 (2026-11-17)

- The library's calibration: the thumb's CMC2 and IP take the points of a calibration made with
  `metaquest-teleop --calibration` (two more CMC2 points, one more IP point). With least squares,
  the ADAPT thumb's IP now turns about one and a half times as far as the human one (it was twice),
  and its CMC2 follows the plane closest to the five points.

## 0.13.0 (2026-11-17)

- Each ADAPT joint takes the line closest to its calibration points, by least squares (the plane,
  for the thumb's CMC2): through them with two points (three for CMC2), their best fit with more. It
  no longer passes through every point, so two points close together average out instead of making
  the joint jump between them. The library's points give the same hand as before.

## 0.12.1 (2026-11-17)

- Calibrating: while a thumb joint is dragged, only that joint moves; the fit no longer moves the
  fingers after it (in a pinch it brought the ADAPT's index towards the thumb tip). Once the point
  is added, the fit places the fingers around the new thumb, as on the robot.
- The panel's "Library's points" button is now "Reset joint": it removes the added points for the
  joint, back to the points the library comes with.

## 0.12.0 (2026-11-17)

- The ADAPT hand uses the library's calibration, the same on every computer: `metaquest-teleop` no
  longer loads one from `~/.config` (`--no-calibration-file` and `adapt.CALIBRATION_FILE` are gone).
  `--calibration-file FILE` uses another one.
- `metaquest-teleop --calibration` saves each calibration to a new file, named by when it started,
  in `~/.config/metaquest-teleop/calibrations/` (`adapt.CALIBRATIONS`): all of it, at every point.
  The files stay as backups. With `--calibration-file FILE`, it starts from that one.
- `scripts/set_calibration.py FILE`, in the repository, makes a calibration the library's: it writes
  its points in `adapt.CALIBRATION` and in the 3D view, ready for a release.
- `adapt.load_calibration(path)` and `adapt.save_calibration(path)` take the file;
  `save_calibration` saves every joint.

## 0.11.0 (2026-11-17)

- Calibrate the ADAPT hand to the user's hand: `metaquest-teleop --calibration` opens the 3D view
  with a Calibrate panel. Freeze the hand in a pose (Space), drag an ADAPT joint to where it should
  be, and add the point. The points are saved to `~/.config/metaquest-teleop/adapt_calibration.json`
  and loaded every time `metaquest-teleop` starts (`--calibration-file FILE` for another,
  `--no-calibration-file` for the default one).
- One calibration for every joint, `adapt.CALIBRATION`: points of the human hand and the ADAPT angle
  there, in degrees, through which the joint goes (straight from point to point; for the thumb's
  CMC2, from the human base and spread, the thin-plate spline as before). It replaces
  `adapt.HUMAN_RANGES` (two points per joint) and `adapt.CMC2_POSES`; `adapt.calibrated()` replaces
  `adapt.cmc2()`. The defaults give the same hand as before.
- `adapt.load_calibration()`, `adapt.save_calibration()` and `adapt.reset_calibration()`;
  `adapt.your_angles(hand)` gives the human angles that the joints follow (`adapt.FOLLOWS`), by
  name.
- The ADAPT thumb's IP goes from 0 to 90°, as in VirtualModelControl (it was 0 to 69°), and turns
  twice as far as the human one: 0 to 45° of the human thumb gives its whole range (it was 0 to
  80°).

## 0.10.0 (2026-11-16)

- The ADAPT thumb follows the human one joint for joint, in the fit too: its CMC1, MCP and IP
  through `adapt.HUMAN_RANGES`, its CMC2 through `adapt.CMC2_POSES`. The fit places the fingers
  around it. Fitting the thumb's shape bent its MCP to its 86° limit in most grasps, whatever the
  human one did; now its MCP and IP follow the human ones.
- The thumb's CMC2 follows the smoothest surface through the given poses (a thin-plate spline):
  exactly each pose's CMC2, and with three poses the plane through them, as before.
  `adapt.cmc2(base, spread)` gives it; it replaces `adapt.cmc2_plane()`.
- A pinch brings the ADAPT's fingertip towards its thumb tip; the thumb stays as the human one.

## 0.9.0 (2026-11-16)

- The ADAPT thumb's CMC2 follows the human thumb's base and spread, as the dashboard shows them,
  through human poses that give a CMC2 (`adapt.CMC2_POSES`): base 20°, spread 35° gives 0°; 70°, 20°
  gives -60°; 0°, 30° gives 20°. It follows the plane through them (least squares with more than
  three; `adapt.cmc2_plane()`), in the fit as well as joint for joint: the fit holds CMC2 there and
  places the rest of the hand around it. Change the poses at any time; the 3D view follows them.
- The thumb's CMC2 goes from -70° to 30°, as in VirtualModelControl (the real hand turned it to -73°
  in HumanManipulationVMC's experiments); it was -29° to 29°.
- `adapt.HUMAN_RANGES` no longer has the thumb's CMC2.

## 0.8.0 (2026-11-16)

- The ADAPT hand takes the pose closest to the human one, through its forward kinematics, instead of
  copying the angles joint for joint: the human knuckles on its knuckles, its fingers' PIP, DIP and
  tips on the human ones, its thumb shaped as the human one from the thumb's base, and its thumb tip
  as near a fingertip as the human one in a pinch. Within its limits and its couplings (each DIP
  mimics its PIP, one motor spreads the fingers): where a limit stops a joint, such as the thumb's
  CMC2 at 29°, the others bring the hand as close as they can. A least-squares fit over the 13
  motors (Levenberg-Marquardt), from the joint-for-joint pose, in a few milliseconds per frame; the
  dashboard, `--print_joints`, ROS 2, the teleoperation and the 3D view all use it.
- `joint_angles(hand, fit=False)`, `motor_angles(hand, fit=False)`, `adapt.FIT = False` or
  `metaquest-teleop --no-adapt-fit`: the joint-for-joint mapping, as before (`adapt.HUMAN_RANGES`).
  `clip=False` fits without the joint limits.

## 0.7.1 (2026-11-16)

- The ADAPT thumb ends in its last bone: its tip 25 mm along it (-x), as HumanManipulationVMC draws
  it (`adapt.TIP_OFFSETS`). It was 17.5 mm along +z, as for the fingers, so the drawn thumb ended in
  a stub bent 90° towards the fingers.

## 0.7.0 (2026-11-16)

- The ADAPT hand follows the human hand joint for joint, the human range of motion stretched onto
  its own (`adapt.HUMAN_RANGES`, typical ranges that can be changed at any time): an open hand gives
  its home (all zeros), a power grasp about PC1 and a pinch about PC2, the real hand's poses of
  HumanManipulationVMC (Santello et al., 1998). Its thumb's CMC1 and CMC2 follow the human thumb's
  first bone, read as the ADAPT's gimbal turns its own. Before, the thumb stuck out sideways.
- Removed: `adapt.THUMB_REST`, `joint_angles(..., thumb_rest=...)` and `adapt.thumb_cmc`.
- The 3D view maps the human hand with the same ranges as the library, also once they are changed.

## 0.6.3 (2026-11-16)

- The ADAPT hand on the dashboard, in `--print_joints` and in the 3D view's Room follows the human
  hand as it is, as in the ADAPT view. It no longer freezes while the robot holds: in a test with
  the right hand only, the robot always holds (left hand not seen), and the ADAPT hand stood still
  at an old pose. It is not tracked when the human hand is not. Whether the robot moves or holds
  stays on the robot line, and ROS 2 still carries what the robot gets.

## 0.6.2 (2026-11-16)

- 3D view, Room: the human hand (the default) or the **ADAPT hand**, one at a time: the ADAPT hand
  alone, where the robot goes, drawn as the human hand is, with its joints and motors in the panel.
  It replaces the amber ADAPT hand drawn over the human one.
- Dashboard: while the robot holds, the ADAPT panel says it holds its last pose, greyed, so it does
  not look tracked when the human hand is not.

## 0.6.1 (2026-11-16)

- The ADAPT joint angles are a pose the ADAPT hand can take, as in its kinematics
  (VirtualModelControl, HumanManipulationVMC): each finger's DIP mimics its PIP, so both take the
  mean of the human ones, which keeps the fingertip's direction; one motor spreads the fingers, so
  the spreads take the best fit of the human ones. The dashboard, `--print_joints`, the 3D view and
  `/metaquest/adapt/joint_states` all show that pose. `joint_angles(hand, coupled=False)` gives the
  angles one by one, as before.
- Motor targets: each motor stays where all its joints are within their limits.
- 3D view: with one hand streamed (the default), it is the hand shown, with no hand to pick; in
  Room, a line says what the amber ADAPT hand is.

## 0.6.0 (2026-11-16)

- The dashboard shows the ADAPT hand next to the human one, in yellow: its joints as the robot gets
  them (still while it holds), and its wrist, fixed at (0, 0).
- The 3D view's **Room** shows the ADAPT hand where the robot goes (**Robot**): at the human wrist,
  its own wrist straight, still while the robot holds.
- The ADAPT wrist stays at (0, 0), held by a PID: `adapt.WRIST_MOTORS`, and
  `/metaquest/adapt/motors` ends with its two motors at 0. The docs say so.

## 0.5.3 (2026-11-16)

- ROS 2 from any Python: from one that cannot load ROS 2, such as a conda environment with Python
  3.10 and ROS 2 Jazzy on 3.12, `metaquest-teleop` now publishes anyway, through a small helper
  process with the Python ROS 2 runs on. `RosPublisher` does the same; its `python` names the Python
  to publish with.

## 0.5.2 (2026-11-16)

- Restart `metaquest-teleop` while the headset streams and it goes on without pressing Start again.
  The dashboard and the 3D view used to say "press Start" then; now they say "streaming", and the
  headset page tells the new one about its session again.
- Without a ROS 2 that this Python can load, the message says why in a few words, for example "ROS 2
  Jazzy runs on Python 3.12, and this is Python 3.10".

## 0.5.1 (2026-11-16)

- `metaquest-teleop --print_joints` prints all the human joint angles and, under them, the ADAPT
  hand's as the robot gets them (they hold still while the robot holds); with `--no-adapt`, the
  human ones only. `--print_joints adapt` is gone: plain `--print_joints` shows both.
- Docs: the title is just "metaquest-teleop", and the GitHub badge in the header no longer stays on
  an old release.

## 0.5.0 (2026-11-16)

- Teleoperation (`Teleop`): the right hand drives the robot; a pinch of the left hand holds it still
  while the right hand moves freely, and releasing it goes on from where it stopped. It holds when
  either hand is not seen or frames stop. The dashboard and the 3D view show it.
- ROS 2 (Humble and Jazzy): `metaquest-teleop` publishes the hand, the ADAPT hand and the
  teleoperation on `/metaquest/...` topics, with standard messages, whenever it finds ROS 2; `--ros`
  requires it, `--no-ros` turns it off. `metaquest_teleop.ros.RosPublisher` from Python.
- `--no-adapt` (`Teleop(quest, adapt=False)`): no ADAPT hand; the teleoperation gives the human
  joint angles and wrist, for any robot.
- `metaquest-teleop --print_joints` prints the joint angles, `--print_joints adapt` the ADAPT
  hand's, with the robot's state.
- `metaquest-teleop-fake` sends both hands again by default: the left one gives the gestures.
- Fix a black screen in the headset after Start: the page waited for the higher frame rate before
  drawing its first frame, and on the Quest that change only happens once frames are drawn. It now
  draws first and asks for the frame rate without waiting.
- After a frame-rate change the dashboard said "page open: press Start" while streaming: the session
  now stays "started", with the new rate.

## 0.4.0 (2026-11-16)

- The right hand only, by default: `QuestHands(hands="right")`, `metaquest-teleop` and
  `metaquest-teleop-fake`. `hands="both"` (`--hands both`) keeps both, `"left"` the left one.
- When `adb` is missing, the message says how to install it.

## 0.3.0 (2026-11-15)

- `metaquest_teleop.adapt`: the human hand on the ADAPT hand. `joint_angles` gives its 20 joint
  angles, with PIP and DIP apart; `motor_angles` its 13 motor angles, the closest fit through the
  couplings (PIP and DIP averaged, one spread for all fingers); `wrist_pose` the human wrist with
  the ADAPT hand's axes. Both keep every joint within the robot's limits, and the thumb's CMC2 is
  measured from a relaxed thumb (`THUMB_REST`). The geometry is that of
  `virtualmodelcontrol.robots.adapt`.
- The 3D view's ADAPT mode: the human hand next to the ADAPT hand its motors would make, with its
  joint and motor angles; also in the documentation, as a live demo.

## 0.2.0 (2026-11-15)

- 3D view of the hands in a browser, at http://localhost:8012/view while the stream runs: a hand
  view and a room view, with the forearm, joint angles and pinch.
- `metaquest-teleop --view` opens it; `QuestHands.view_url` gives its address.
- `metaquest-teleop-fake --hands right` (or `left`) fakes a single hand.
- Plain labels in the dashboard: joint angles as base, spread, middle and tip.
- `view?demo` runs the 3D view with fake hands made in the browser, no server needed; the
  documentation embeds it, with sliders to bend each finger.
- Documentation at https://vigno0405.github.io/MetaQuestTeleop/.

## 0.1.0 (2026-11-12)

First release.

- `QuestHands`: hand tracking from a Meta Quest over USB, in background threads, with `wait()`,
  `latest()` and `on_frame()`; wrist poses, 25 joints and 20 joint angles per hand.
- `metaquest-teleop`: the stream with a live terminal dashboard, `--plain` output and `--udp` JSON
  forwarding.
- `metaquest-teleop-fake`: a stand-in headset with synthetic hands.
- The server listens on 127.0.0.1 only.
