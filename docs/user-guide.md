# Eco Stopwatch user guide

How to install and use Eco Stopwatch on a Pebble watch. To build or change the app, see the [developer guide](developer-guide.md).

- [Overview](#overview)
- [Install, update and remove](#install-update-and-remove)
- [Getting started](#getting-started)
- [Usage by task](#usage-by-task)
- [Settings](#settings)
- [Controls](#controls)
- [Screen layout](#screen-layout)
- [Troubleshooting](#troubleshooting)
- [Known issues and limitations](#known-issues-and-limitations)

## Overview

Eco Stopwatch is a stopwatch that saves battery by redrawing the screen only once per **refresh interval** (10 seconds by default) while it runs. Every button press redraws the screen immediately, so a paused time is exact to the second.

The elapsed time is calculated from the watch's clock, so it stays correct at any refresh interval and keeps counting while the app is closed.

The **safeguard** is an optional time limit. A running timer that reaches it stops at exactly that time and shows `HALTED`.

## Install, update and remove

Install Eco Stopwatch on your watch from the [Pebble Appstore](https://apps.repebble.com/eco-stopwatch_35c1226f5e45465ea288d76c), using the Pebble phone app. Update and remove it from the phone app too.

It runs on aplite, basalt, chalk, diorite, emery, flint and gabbro watches.

To install a build of your own, see [Getting started](developer-guide.md#getting-started) in the developer guide.

## Getting started

1. **Open Eco Stopwatch on your watch.** You see `00 00 00`, the word `STOPPED` and a ▶ icon beside the Select button.
2. **Press Select to start.** The word changes to `RUNNING`. The digits update every 10 seconds, so they appear to stand still in between.
3. **Press Up to record a lap.** The timer slides to the top and `LAP 01` appears beneath it with the time of the press.
4. **Press Select to pause.** The exact elapsed time appears, with `PAUSED`.
5. **Press Down to reset.** The timer returns to `00 00 00` and the laps are cleared.

## Usage by task

### Time something

Press Select to start, then Select again to pause. Press Select once more to resume, or Down to reset.

You can also reset a running timer with Down. There is no confirmation, and the time and laps can't be recovered.

### Record laps

Press Up while the timer runs. Each lap shows the total elapsed time at the press, not the time since the previous lap:

```text
LAP 01  00:00:12
LAP 02  00:00:31
```

- You can record up to 99 laps. After the 99th, the flag icon disappears.
- The newest lap is at the bottom. The screen shows three laps (four on gabbro), and older ones drop off the top.

### Review laps

1. Press Select to pause.
2. Press Up or Down to scroll. Hold a button to keep scrolling.
3. Press Select to resume.

The scroll arrows appear only when there are more laps than fit on the screen. While they show, Down scrolls instead of resetting. To reset, press Select to resume, then Down.

### Leave the app while timing

Press Back to exit. The timer, its state and its laps are saved. A running timer is still counting when you open the app again.

### Stop forgotten timers automatically

1. Open the app's settings in the Pebble phone app.
2. Choose a **Safeguard** time and save.

A shield and the limit, such as `15m` or `2h`, appear below the refresh interval.

| Stopped, 15 minute safeguard | Halted by the safeguard |
|---|---|
| ![Stopped with a safeguard set](screenshots/emery-stopped.png) | ![Halted](screenshots/emery-halted.png) |

When a running timer reaches the limit, it shows `HALTED` and only a reset (Down) leaves that state. Laps are kept, but see the [known issue](#known-issues-and-limitations) with long lap lists.

| When the limit is reached | Does the watch buzz? |
|---|---|
| While the app is on screen | Once |
| While a notification covers the app | Once, when you return to the app |
| While the app is closed | No. The timer shows `HALTED` at the limit when you next open it |
| Because you set a limit shorter than the running time | No |

The safeguard doesn't wake the watch or open the app, so it can't alert you while the app is closed.

## Settings

Open the app's settings from the Pebble phone app, change what you want and press **Save Settings**. Changes apply immediately, including to a running timer, and are stored on the watch.

| Setting | Choices | Default |
|---|---|---|
| Screen Refresh Interval | 1, 2, 5, 10, 15, 20, 30 or 60 seconds. Longer intervals save battery | 10 seconds |
| Safeguard | None; 5, 10, 15, 30 or 45 minutes; 1, 2, 3, 4, 6, 8, 12 or 24 hours | None |
| Font | Iosevka (bundled with the app), or the watch's Gothic, Leco, Bitham or Droid Serif | Iosevka |
| Color Theme | White on Black, Black on White, and Color on color watches | Color on color watches, White on Black otherwise |

With a system font, labels and lap rows use Gothic Bold.

The **Color** theme is Black on White with a colored state word: `STOPPED` red, `RUNNING` green, `PAUSED` yellow and `HALTED` orange, in shades dark enough to read on white.

| Black on White | White on Black | White on Black, black and white watch |
|---|---|---|
| ![Black on White](screenshots/emery-black-on-white.png) | ![White on Black](screenshots/emery-white-on-black.png) | ![aplite](screenshots/aplite-white-on-black.png) |

## Controls

The icon bar on the right shows what each button does at that moment. A blank space means the button does nothing.

| State | Up | Select | Down |
|---|---|---|---|
| Stopped | | ▶ Start | |
| Running | Flag: lap | ⏸ Pause | ⟲ Reset |
| Paused | | ▶ Resume | ⟲ Reset |
| Paused, more laps than fit | ▲ Scroll up | ▶ Resume | ▼ Scroll down |
| Halted | | | ⟲ Reset |
| Halted, more laps than fit | ▲ Scroll up | | ▼ Scroll down |

Back exits the app.

## Screen layout

- The time is stacked as hours, minutes and seconds, marked `H`, `M` and `S`.
- Beside the seconds are the state word, the refresh interval (such as `10s`) and, if set, the safeguard limit.
- Past 99 hours, the hours gain a third digit. The timer stops counting up at 999:59:59.

## Troubleshooting

| Message or symptom | Cause and fix |
|---|---|
| The seconds don't change while `RUNNING` | Expected: the screen redraws once per refresh interval. Choose a shorter interval, or pause to see the exact time |
| There is no ⟲ icon while paused | You have more laps than fit. Press Select to resume, then Down |
| `HALTED`, and Select does nothing | The safeguard stopped the timer. Press Down to reset |
| `HALTED` with ▲ and ▼, and no way to reset | See [known issues](#known-issues-and-limitations) |
| No buzz when the safeguard time passed | The app was closed. See [Stop forgotten timers automatically](#stop-forgotten-timers-automatically) |
| No Color theme choice | Black and white watches (aplite, diorite, flint) don't offer it |

## Known issues and limitations

- **A halted timer with more laps than fit can't be reset.** The arrows scroll the laps, Select does nothing, and the state is saved, so reopening the app doesn't help. Removing the app and installing it again should clear it (not tested). To avoid this, leave the safeguard off when you record more than three laps (four on gabbro).
- **Changing the watch's clock changes the elapsed time**, because the time is calculated from the clock.
- **Laps can't be deleted one at a time or exported.**
