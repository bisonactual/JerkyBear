<img src="JerkyBear.png" width="96" alt="">

# JerkyBear

BearSender's screens in a program of their own, with jerk-limited jobs on grblHAL. For Windows and Linux.

You need a key to use this. Check the PrintNC discord. Its free

This repo has the downloads only: **[Releases](../../releases)**

![JerkyBear part way through a job, with the program on the left and the toolpath on the right](screenshot.png)

*Part way through a job, on a simulated controller.*

## What it does

- Runs G-code on a grblHAL controller, over USB or the network.
- Limits jerk as well as acceleration, when the controller's firmware can take it. With other grblHAL firmware the same jobs run without jerk limits.
- Shows how long the job really takes, and how long is left.
- Its screens are yours to change. Edit a file in the `screens` folder, save, and the window shows it. `screens/CHANGING.md` says how, and `screens/CLANKERS.md` is for your AI assistant.
  

## Windows

1. Download `JerkyBear-windows-x64.zip` and unzip it.
2. Start `JerkyBear.exe`. There's nothing to install.

It needs 64-bit Windows 11. Windows 10 may work, but hasn't been tried. The program isn't signed, so Windows may ask the first time: **More info**, then **Run anyway**.

## Linux

1. Download `JerkyBear-linux-x64.tar.xz` and unpack it: `tar -xf JerkyBear-linux-x64.tar.xz`
2. Start `JerkyBear` in the folder. There's nothing to install.

It needs a 64-bit PC with Ubuntu 24.04, Debian 13, Fedora 40 or newer. `README.txt` in the folder covers USB access and what to do if it doesn't start.

## The pass

Starting a job needs a pass: a small file, `JerkyBear.pass`, that lasts 30 days. Put it in the same folder as the program. Everything else works without one. The same pass works on Windows and Linux.

## Where it is now

Version 0.1, a test build. It has run whole jobs on a simulated controller and on a real one with no machine attached. It hasn't been on a machine yet, and the Linux one hasn't been tried with a USB controller.

## Other people's work in it

The `licences` folder in each download lists it, with the licences.
