# Eco Stopwatch

A battery-first stopwatch for Pebble watches, with laps and an optional safeguard against forgotten timers. While it runs, the screen redraws only every few seconds (10 by default) and immediately on every button press.

[Get it from the Pebble Appstore](https://apps.repebble.com/eco-stopwatch_35c1226f5e45465ea288d76c).

| Stopped | Running, laps | Paused, scrolling |
|---|---|---|
| ![Stopped](docs/screenshots/emery-stopped.png) | ![Running with laps](docs/screenshots/emery-running-laps.png) | ![Paused, scrolling laps](docs/screenshots/emery-paused-scroll.png) |

## Usage

| To | Press |
|---|---|
| Start, pause or resume | Select |
| Record a lap while running | Up |
| Reset | Down |
| Scroll a long lap list while paused | Up and Down |

Settings (refresh interval, safeguard, font and color theme) are in the Pebble phone app.

## Install

Install it on your watch from the [Appstore listing](https://apps.repebble.com/eco-stopwatch_35c1226f5e45465ea288d76c). It runs on aplite, basalt, chalk, diorite, emery, flint and gabbro watches.

To build from source, install the [Pebble SDK](https://developer.repebble.com/sdk/), then:

```sh
git clone https://github.com/1npo/pebble-eco-stopwatch.git
cd pebble-eco-stopwatch
pebble build
pebble install --emulator emery
```

## Purpose

I use a stopwatch every time I make coffee or brush my teeth and sometimes forget to stop
it when I'm done. So the timer keeps running in the background and the seconds keep updating
on the screen, and my battery is half gone by the time I realize it.

I made this app to solve this problem. It only updates the screen every few seconds, and
the safeguard prevents it from running indefinitely.

## Documentation

For watch owners, in the [user guide](docs/user-guide.md):

- [Getting started](docs/user-guide.md#getting-started)
- [Usage by task](docs/user-guide.md#usage-by-task)
- [Settings](docs/user-guide.md#settings)
- [Troubleshooting](docs/user-guide.md#troubleshooting)
- [Known issues and limitations](docs/user-guide.md#known-issues-and-limitations)

For developers, in the [developer guide](docs/developer-guide.md):

- [Getting started](docs/developer-guide.md#getting-started)
- [Architecture](docs/developer-guide.md#architecture)
- [How to make changes](docs/developer-guide.md#how-to-make-changes)
- [Testing](docs/developer-guide.md#testing)
- [Build and release](docs/developer-guide.md#build-and-release)

## Acknowledgements

- The bundled fonts are custom builds of [Iosevka](https://github.com/be5invis/Iosevka) by Renzhi Li (aka. Belleve Invis), used under the [SIL Open Font License 1.1](resources/fonts/LICENSE-Iosevka-OFL.md).
- The "Stopwatch" app by Pebble and the "BIGSW" app by sethasaurus provided design inspiration.
- This project was built with assistance from Claude.

## License

MIT. See [LICENSE](LICENSE). The bundled fonts keep their own license, linked above.
