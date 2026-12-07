# Troubleshooting

Look for the message in the tables below. The first table is about the computer, the second about
the headset.

## On the computer

| Message or symptom | What to do |
|---|---|
| `adb not found` | Install adb, as in [Get started](start.md#1-install) |
| `no headset on USB` | Wake up the headset, check that developer mode is on, and try another cable. Some cables only charge. |
| `headset not authorised` | Put on the headset and accept *Allow USB debugging* |
| `waiting for the page` | Open http://localhost:8012 in the browser of the headset |
| `page open: press Start` | Press Start on that page |
| `Could not serve on port 8012` | Another copy is already running. Stop it, or choose another port with `--port 8013`. |
| `ROS 2 not found` | Source ROS in the same terminal, as in [ROS 2](ros.md#run-it). Without ROS, `--no-ros` hides the message. |

It may start to stream before Start is pressed, and this is fine. The headset was still running from
the last time and has reconnected.

## In the headset

| Message or symptom | What to do |
|---|---|
| *This site can't provide a secure connection* | Type the whole address, with `http://` in front: **http://localhost:8012** |
| *WebXR is not available* | Use exactly `http://localhost:8012`, not the address of the computer |
| *Hand tracking is unavailable* | Turn on hand tracking in the settings and put the controllers down |
| Everything is black after Start | Update the package with `pip install --upgrade metaquest-teleop` |

## The headset never asks to allow USB debugging

First check that developer mode is on and that the cable can transfer data. On Linux this should
print a line when the headset is connected:

```bash
lsusb | grep 2833
```

If it does, the question may be waiting in the notifications of the headset. To make it ask again,
run:

```bash
adb kill-server
adb devices
```

## `adb devices` says `no permissions`

This happens on Linux when the rules for Android devices are missing. Install them, then unplug the
headset and plug it in again:

```bash
sudo apt install android-sdk-platform-tools-common
```

## Something else

[Open an issue](https://github.com/vigno0405/MetaQuestTeleop/issues), with the output of the
terminal and the model of the headset.
