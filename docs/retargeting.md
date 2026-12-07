# How the conversion works

You don't need this page to use the ADAPT hand. It is for those who want to know how we go from a
human hand to the angles of the robot, or who want to change it.

## What the robot can do

The ADAPT hand has 20 joints but only 13 motors, so some of its joints always move together:

- In each finger, **one motor bends the PIP and the DIP** through the same cable, by the same angle.
- **One motor spreads the index, the ring and the pinky.** The middle finger doesn't spread.
- Each joint of the thumb and the MCP of each finger have their own motor.

Every pose that we compute respects this. `adapt.joint_angles(hand)` is always a pose that the robot
can really take, and `adapt.COUPLING @ motors` gives exactly the same angles.

## The fingers

The fingers are fitted with the forward kinematics of the robot. First we scale and move your hand
so that your knuckles, from the index to the pinky, lie on those of the robot. Then we look for the
angles of the finger motors that bring the PIP, the DIP and the tip of each finger closest to yours.
The tips count most.

A pinch needs special care, because a small error is enough to miss it. So when the tip of your
thumb comes close to a fingertip, the finger of the robot goes to the tip of *its* thumb, and this
becomes the most important goal.

If a joint reaches its limit, the others compensate as well as they can.

The fit is a least-squares problem, solved with the Levenberg-Marquardt method in a few
milliseconds. It starts from the joint-by-joint pose below. It is also pulled very weakly towards
that pose, so that it always finds the same solution when several are equally good.

## The thumb

We don't fit the thumb. Yours and the one of the robot are so different that matching their shapes
doesn't give a useful pose. It follows the [calibration](calibrate.md) instead, like all the joints
in the next section.

You should know one limit of the robot. The tip of its thumb reaches the tip of the index only when
CMC1 is above about 60° and CMC2 above about 0°. In other poses a pinch doesn't close completely.

## Joint by joint

This is the simpler way. Each joint of the robot follows one of your angles, through the straight
line closest to its calibration points. With the fit on, it is used only for the thumb. You can use
it for the whole hand with `metaquest-teleop --no-adapt-fit`, with
`adapt.joint_angles(hand, fit=False)`, or with `adapt.FIT = False`.

| Joint of the robot | Follows your | Range |
|---|---|---|
| thumb CMC1 | thumb **turn** | 0 to 86° |
| thumb CMC2 | thumb **base** and **spread** | −70 to 30° |
| thumb MCP | thumb **middle** | 0 to 86° |
| thumb IP | thumb **tip** | 0 to 90° |
| MCP of each finger | **base** of that finger | 0 to 86° |
| PIP of each finger | **middle** | 0 to 69° |
| DIP of each finger | **tip** | 0 to 69° |
| spread of the index | **spread**, towards the thumb | −17 to 0° |
| spread of the ring and the pinky | **spread** | 0 to 17° |

These are the names that you see in the 3D view and in the terminal, and `adapt.FOLLOWS` contains
the same table.

The thumb **turn** is how far its first bone has turned about the long axis of the hand, from
pointing sideways to pointing out of the palm. We measure it like this because the base of the
robot's thumb is built the same way: CMC2 swings the first bone from the side towards the fingers,
and then CMC1 turns it towards the front of the palm.

The CMC2 is the only joint that depends on two of your angles, so it follows a plane instead of a
line.

Since the PIP and the DIP of the robot are equal, both take the mean of yours. In this way the
fingertip still points in the same direction as your own. The spreads take the best common value.

### Where the original points come from

We started from typical ranges of the human hand and adjusted them on three poses. An open hand
gives the home pose of the robot, with all the joints at zero. A power grasp and a pinch give the
two main postures that Santello et al. (1998) found in human grasps: the power grasp gives 65° at
the CMC1 and 50° at the MCP of the thumb, and 55° and 65° at the fingers, and the pinch 50° and 35°
at the thumb, and 25° and 40° at the index. The CMC2 and the IP of the thumb come from a calibration
made with the headset.

## Switching parts off

When you want to understand what happens, these options of `adapt.joint_angles` are useful:

- `fit=False` goes joint by joint.
- `coupled=False` gives the joint-by-joint angles before the joints are coupled, with the PIP and
  the DIP apart.
- `clip=False` fits without the limits, as if the joints of the robot could go anywhere.
