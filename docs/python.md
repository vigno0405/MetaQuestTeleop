# Use it in Python

Everything starts from `QuestHands`. It waits for the headset, receives the frames and returns them:

```python
from metaquest_teleop import QuestHands

with QuestHands() as quest:
    while True:
        frame = quest.wait()  # the next frame from the headset
        hand = frame.right    # None when the headset doesn't see it
        if hand is not None:
            print(hand.wrist.position, hand.pinch)
```

The program takes the place of the `metaquest-teleop` command, so don't run both. They would use the
same port. In the headset nothing changes: open the page and press Start. The [3D view](view.md)
works too.

By default only the right hand is streamed. Use `QuestHands(hands="both")` for both, or
`hands="left"` for the left one.

## Three ways to get a frame

**Wait for the next one.** `quest.wait()` returns as soon as a new frame arrives. This is the
simplest choice for a program that only reacts to the hands.

**Take the newest one.** `quest.latest()` returns immediately. Use it in a control loop that runs at
its own rate.

**Get a call for each one.** After `quest.on_frame(f)`, the function `f(frame)` is called for every
frame.

## What is in a frame

```python
hand = frame.right              # or frame.left
hand.wrist.position             # (3,) in meters
hand.wrist.quaternion           # (4,) as x, y, z, w
hand.wrist.rotation             # (3, 3) rotation matrix
hand.positions                  # (25, 3) all the joints, in meters
hand.joint("index-finger-tip")  # the pose of one joint
hand.angles                     # (5, 4) joint angles, in radians
hand.pinch                      # from the tip of the thumb to the tip of the index, in meters
frame.received                  # when the frame arrived, as time.time()
```

[The data](data.md) explains which joint is which, where the axes point and how the angles are
defined.

## Move a robot

A controller could be built on these numbers directly, but it would also have to decide what happens
when a hand disappears or when the operator needs a break. [Teleoperation](teleop.md) already does
this.

## From another language

With `metaquest-teleop --udp 127.0.0.1:9000`, every frame is also sent over UDP as a JSON message,
which any language can read. This is how it looks in Python:

```python
import json
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("127.0.0.1", 9000))
while True:
    frame = json.loads(sock.recv(65536))
    if frame["right"] is not None:
        print(frame["right"]["wrist"]["position"])
```

A message contains `left`, `right` and `received`, the time at which the frame arrived. Each hand is
`null` while it is not visible. Otherwise it has the `wrist`, the `angles` by name, the `pinch`, and
the 25 `joints`, each with a position (x, y, z) and an orientation (qx, qy, qz, qw).
