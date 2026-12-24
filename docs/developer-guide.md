# Eco Stopwatch developer guide

How to build, change, debug and release Eco Stopwatch. To use the app, see the [user guide](user-guide.md).

- [Overview](#overview)
- [Getting started](#getting-started)
- [Repository layout](#repository-layout)
- [Architecture](#architecture)
- [How to make changes](#how-to-make-changes)
- [Testing](#testing)
- [Code conventions](#code-conventions)
- [Build and release](#build-and-release)
- [Debugging](#debugging)
- [Gotchas](#gotchas)
- [LLM prompts](#llm-prompts)

## Overview

Eco Stopwatch is a Pebble watchapp whose first priority is low battery use. It is written in C with the [Pebble SDK](https://developer.repebble.com/sdk/), has a small JavaScript settings page built with [`@rebble/clay`](https://github.com/pebble-dev/clay), and targets aplite, basalt, chalk, diorite, emery, flint and gabbro.

## Getting started

Prerequisites: the `pebble` command-line tool with an SDK installed (see the [SDK instructions](https://developer.repebble.com/sdk/)), and [clang-format](https://clang.llvm.org/docs/ClangFormat.html) 11 or later.

```sh
git clone https://github.com/1npo/pebble-eco-stopwatch.git
cd pebble-eco-stopwatch
pebble build                      # builds all platforms and installs @rebble/clay
pebble install --emulator emery
pebble emu-app-config --emulator emery   # opens the settings page in a browser
```

A successful build ends with `'build' finished successfully` and writes `build/<directory name>.pbw`. The linker's `LOAD segment with RWX permissions` warning is expected.

> [!IMPORTANT]
> If your shell exports `CFLAGS` for your own machine (such as `-march=native`), the ARM compiler rejects them. Run `unset CFLAGS` before `pebble build`.

To install on a real watch through your phone:

```sh
pebble login                  # once
pebble install --cloudpebble
```

## Repository layout

```text
package.json          app metadata, platforms, message keys, font resources
wscript               SDK build script
.clang-format         Linux kernel style
src/c/                watch app
  main.c              startup and shutdown
  controller.{c,h}    state machine and buttons
  timer_model.{c,h}   timer state, elapsed time, laps
  refresh.{c,h}       the one app_timer
  ui.{c,h}            layers, drawing, fonts
  anim.{c,h}          lap list slide
  icons.{c,h}         icons drawn from shapes
  theme.{c,h}         colors
  settings.{c,h}      settings and phone messages
  persist.{c,h}       saving the timer and laps
  format.{c,h}        hh:mm:ss text
  config.h            per-platform layout and limits
src/pkjs/             phone side: settings page
resources/fonts/      bundled Iosevka fonts and their license
docs/                 guides, screenshots, store listing
docs/plans/           historical plans, not current guidance
build/, node_modules/ generated; don't edit
```

## Architecture

```mermaid
flowchart LR
    phone["Phone: src/pkjs (Clay page)"] -->|AppMessage| settings[settings.c]
    buttons[Buttons] --> controller[controller.c]
    settings --> controller
    controller --> model[timer_model.c]
    controller --> refresh[refresh.c]
    controller --> ui["ui.c + anim.c"]
    refresh -->|app_timer| ui
    ui -->|reads| model
    persist[persist.c] <--> model
    persist <--> flash[(Watch storage)]
```

`main.c` loads settings and the saved timer, creates the window and saves the timer on exit.

### State machine

`timer_model.c` holds the timer state: `TS_STOPPED`, `TS_RUNNING`, `TS_PAUSED` or `TS_TERMINATED` (halted by the safeguard). `controller_mode()` turns it into a **UI mode**, which decides what the buttons and icon bar do:

| UI mode | Timer state |
|---|---|
| `UI_STOPPED` | stopped |
| `UI_RUNNING` | running |
| `UI_PAUSED` | paused or terminated |
| `UI_PAUSED_SCROLL` | paused or terminated, with more laps than rows |

Behavior that differs between paused and terminated has to check `model_state()`, because the UI mode doesn't tell them apart.

### Where code goes

| File | Holds | Rule |
|---|---|---|
| `timer_model.c` | Timer arithmetic and laps | No drawing, storage or settings |
| `controller.c` | What happens on a press, focus change or settings change | The only place that decides transitions |
| `ui.c`, `anim.c`, `icons.c`, `theme.c` | Drawing | Read the model; don't change it |
| `settings.c`, `persist.c` | Watch storage | Validate everything read |
| `config.h` | Sizes, positions, limits | Platform differences go here where possible |

### Inputs and storage

Settings come from the phone as AppMessage keys declared in `package.json` (`RefreshInterval`, `Theme`, `Safeguard`, `Font`). Clay sends `select` values as strings, so `settings.c` parses both strings and integers. Each value is checked against the allowed list, saved on receipt and applied through `controller_on_settings_changed()`.

Storage keys are in [`persist.h`](../src/c/persist.h). The timer and laps are written once, on exit. Laps are split over two keys so that each write stays within the SDK's per-key size limit.

### Design decisions

- **One `app_timer`, not the tick service.** It fires on the next multiple of the refresh interval in elapsed time. A second tick would wake the watch far more often, and a minute tick follows the wall clock, not elapsed time.
- **No timer while stopped, paused or covered.** There is nothing new to draw.
- **Elapsed time comes from timestamps.** It doesn't drift with the refresh interval and it survives the app closing, without a background worker or wakeups.
- **The timer is saved only on exit**, to limit flash writes. A crash loses the current session's changes.
- **Icons are drawn from shapes**, so themes apply without separate bitmaps.
- **`@rebble/clay`, not `pebble-clay`**, which doesn't build for flint or gabbro.

### Fonts

| File in `resources/fonts/` | Used for | Characters |
|---|---|---|
| `IosevkaCustomForPebble-Heavy.ttf` | Timer | `[0-9:]` |
| `IosevkaCustomForPebbleNarrow-Bold.ttf` | Labels and lap rows | `[ 0-9:A-Zsmh]` |

The character sets are `characterRegex` entries in `package.json` and keep the resources small. emery and gabbro load the larger sizes (56 and 18); the others load 38 and 14. A resource's size is the number at the end of its name.

## How to make changes

Read [Testing](#testing) after any recipe: there are no automated tests.

### Add a setting

1. `package.json`: add the name to `messageKeys`.
2. `src/pkjs/config.js`: add the item, with string values.
3. `src/c/persist.h`: add a new `PKEY_` number.
4. `src/c/settings.h` and `settings.c`: add the getter, validator, default, load and inbox handling.
5. `src/c/controller.c`: apply it in `controller_on_settings_changed()` if a redraw isn't enough.
6. Update the [settings table](user-guide.md#settings) and [store description](store/description.md).

Copy the `Font` setting. Don't reuse or renumber a `PKEY_` value: watches still hold data under the old one.

### Add a font choice

1. `src/c/settings.h`: add to `FontChoice` before `FONT_COUNT`. Don't reorder; the number is saved on the watch.
2. `src/c/ui.c`: add the small and large system fonts to `SYS_TIMER_FONTS`.
3. `src/pkjs/config.js`: add the option with the matching number.
4. Check the layout on a small and a large platform, since digit widths differ.

### Add a safeguard or refresh interval value

Change the list in `src/pkjs/config.js` and the matching `ok[]` list in `src/c/settings.c`. A value missing from `ok[]` silently becomes the default. A safeguard that isn't a whole number of hours is labeled in minutes.

### Change what a button does

1. `src/c/controller.c`: `prv_up`, `prv_select` or `prv_down`.
2. `src/c/ui.c`: update `prv_bar_update` so the icons match.
3. Check every UI mode, both paused and halted.
4. Update the [controls table](user-guide.md#controls) and the README.

### Change the layout

Edit the block for the platform in `src/c/config.h`. Check rectangular, round and large screens: there are separate blocks for 144-pixel-wide watches, chalk, emery and gabbro.

### Change what is saved

`PersistTimer` in `persist.h` is written as raw bytes. If you change its layout, increase `PERSIST_SCHEMA_VERSION`, or old data is read wrongly. A new version discards the saved timer unless you convert it in `persist_load_all()`.

### Add a platform

1. Add it to `targetPlatforms` in `package.json` and to each font's `targetPlatforms`.
2. Add a layout block in `config.h` if none matches; the build fails with `unsupported platform` otherwise.

## Testing

There are no automated tests. Build for all platforms, check formatting, then try the change in the emulator.

```sh
pebble build
clang-format --dry-run --Werror $(git ls-files '*.c' '*.h')   # silent when correct
pebble install --emulator emery
pebble emu-button --emulator emery click select   # also: up, down, back
pebble screenshot --emulator emery --no-open shot.png
pebble kill                                       # stops all running emulators
```

Check the platforms your change can affect: emery (large color), basalt (small color), aplite (black and white, least memory), and chalk or gabbro (round).

| Check by hand | How |
|---|---|
| Hours past 99 | While running: `pebble emu-set-time --emulator emery $(( $(date +%s) + 360000 ))` |
| 99 laps | While running: `pebble emu-button --emulator emery click up --repeat 99 --interval 50` |
| Safeguard | Set 5 minutes on the settings page and wait, or set the clock forward as above |
| Saved state | Exit with `click back`, open the app again |
| Notification covering the app | On a real watch |

## Code conventions

- C follows the Linux kernel style in `.clang-format`. Format with `clang-format -i $(git ls-files '*.c' '*.h')`.
- File-local functions start with `prv_`, static variables with `s_`.
- State stays `static` in its `.c` file and is reached through functions.
- Don't add `tick_timer_service`, `light_*`, `wakeup_*`, extra timers or extra redraws without weighing the battery cost. The one vibration is the safeguard buzz.

Nothing but clang-format enforces these.

## Build and release

`pebble build` produces the `.pbw` for all platforms. There is no CI and no release workflow.

The version is `version` in `package.json`, also recorded in `package-lock.json` and the [store listing draft](store/description.md). There is no version bump tool for this project yet.

The Appstore listing text, icons and screenshot list are in [`docs/store/`](store/description.md). `pebble publish` builds and uploads a release (see `pebble publish --help`); log in with `pebble login` first.

> [!IMPORTANT]
> `pebble publish` changes the public store. `--replace-screenshots` can't be undone from the command line.

## Debugging

```sh
pebble logs --emulator emery    # or --cloudpebble for your watch
```

To log each timed redraw, set `ECO_DEBUG_LOG` to `1` in `src/c/config.h`, rebuild and install. While running you see one `refresh` line per interval, and none while stopped or paused. Set it back to `0` before committing. Use `ECO_LOG()` for your own temporary messages.

| Problem | Cause and fix |
|---|---|
| `unrecognized -march target: native` | Your shell exports `CFLAGS`. Run `unset CFLAGS` |
| `libpebble2.exceptions.TimeoutError` on an emulator command | The first emulator boot is slow. Run the command again. A sandbox that blocks localhost also causes it |
| `#error "unsupported platform"` | `config.h` has no layout block for the platform |

## Gotchas

- **A halted timer with more laps than rows can't be reset.** `controller_mode()` returns `UI_PAUSED_SCROLL`, where Down only scrolls and Select ignores a terminated timer. Not yet fixed.
- **Scrolling rebinds the buttons.** `prv_sync_click_config()` switches Up and Down to repeating clicks. Call it (through `prv_after_transition()`) after anything that can change the mode.
- **Animation duration and curve go on each child.** Values set on the spawned animation are ignored. Don't destroy finished animations; they free themselves.
- **Some clocks fire the refresh timer early**, seen on the basalt emulator. `prv_fire` skips the redraw and arms again.
- **`model_now_ms()` never goes backwards** while the app runs, because emulator time can step back slightly.
- **`SHRINK_AT_S` in `config.h` is unused.** Past 99 hours the font stays the same size.
- **The `.pbw` is named after the checkout directory.**

## LLM prompts

These prompts haven't been tried.

**Investigate a bug**

```text
Read docs/developer-guide.md, then src/c/controller.c and src/c/timer_model.c. Bug: <symptom, platform, steps>. Find the cause and show the code path before changing anything. Keep battery use unchanged. Done means `pebble build` and `clang-format --dry-run --Werror $(git ls-files '*.c' '*.h')` pass and you have reproduced and re-checked it in the emulator.
```

**Add a feature**

```text
Read docs/developer-guide.md (Architecture, How to make changes, Code conventions) and docs/user-guide.md. Add <feature>. Put code where the "Where code goes" table says, add no timers or redraws without telling me the battery cost, and update both guides. Done means `pebble build` passes for all platforms and you show emulator screenshots from emery and aplite.
```

**Review a change**

```text
Review `git diff main` against docs/developer-guide.md. Look for broken saved data (persist.h), icons that don't match button behavior in any UI mode, extra wakeups, and docs that are now wrong. Report findings with file and line.
```
