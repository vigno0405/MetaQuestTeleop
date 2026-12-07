# Get started

In this guide we install the package, prepare the headset and look at your hands on the computer. It
takes about ten minutes, and most of it you do only once.

## 1. Install

```bash
pip install metaquest-teleop
```

If pip refuses with `externally-managed-environment`, your system protects its own Python. Use a
separate environment instead, for example with conda:

```bash
conda create -n quest -c conda-forge --override-channels python=3.12 -y
conda activate quest
pip install metaquest-teleop
```

You also need `adb`, the Android tool that talks to the headset over the USB cable:

| System | How to install it |
|---|---|
| Ubuntu, Debian | `sudo apt install adb` |
| macOS | `brew install --cask android-platform-tools` |
| Windows | Download the [Platform-Tools](https://developer.android.com/tools/releases/platform-tools), unzip them and add the folder to your `PATH` |

## 2. Prepare the headset

You do this only once.

1. **Turn on developer mode.** Open the Meta Horizon app on your phone, select your headset, then go
   to Headset settings → Developer mode.
2. **Turn on hand tracking.** In the headset, go to Settings → Movement tracking.
3. **Allow the computer.** Connect the headset to the computer, put it on and accept **Allow USB
   debugging**. Tick *always allow*, so that it doesn't ask again.

:::{tip}
Many USB-C cables only charge. If the question never appears, try another cable first.
:::

## 3. See your hands

On the computer, run:

```bash
metaquest-teleop
```

It tells you what it is waiting for. Now put on the headset, open the **Browser** and go to
**http://localhost:8012**. Type the `http://` too, because otherwise the browser looks for a secure
page and finds nothing. Press **Start**, and you should see your room.

Put the controllers down and hold your hands in front of you. The terminal shows them live. Next to
them, in yellow, is the [ADAPT hand](adapt.md), the robot hand we use. The **robot** line says
whether a robot would move at this moment, which is explained in [Teleoperation](teleop.md).

To see your hands in 3D, open **http://localhost:8012/view** on the computer, or start the program
with `metaquest-teleop --view`.

The Meta button on the headset pauses the stream, and `Ctrl-C` stops the program. If you run it
again, the headset reconnects by itself and you don't need to press Start.

If you get stuck somewhere, look for what you see in [Troubleshooting](troubleshooting.md).

## Without a headset

You can develop your program without wearing the headset all the time. Start the stream without USB:

```bash
metaquest-teleop --no-adb
```

Then, in a second terminal, start a fake headset. It sends two hands that open and close:

```bash
metaquest-teleop-fake
```

With `--hands right` it sends only the right hand. The robot then holds, because the left hand is
missing.

## Options

These are all the options of `metaquest-teleop`. You can combine them.

| Option | What it does |
|---|---|
| `--view` | Opens the 3D view too |
| `--hands both` | Streams both hands to your program. By default it is only the right one. |
| `--print_joints` | Prints all the joint angles, yours and those of the ADAPT hand, ten times per second |
| `--plain` | Prints one line per second instead of the dashboard |
| `--port 8013` | Uses another port |
| `--no-adb` | Doesn't set up the USB connection |
| `--udp 127.0.0.1:9000` | Also sends every frame as JSON over UDP, for [programs in other languages](python.md#from-another-language) |
| `--ros`, `--no-ros` | By default it publishes on [ROS 2](ros.md) if it finds it. With `--ros` it refuses to start without ROS, and with `--no-ros` it never uses it. |
| `--no-adapt` | Leaves out the [ADAPT hand](adapt.md) |
| `--no-adapt-fit` | Maps the fingers of the ADAPT hand [joint by joint](retargeting.md#joint-by-joint) |
| `--calibration` | [Calibrates](calibrate.md) the ADAPT hand to your hand |
| `--calibration-file FILE` | Uses your own calibration |
