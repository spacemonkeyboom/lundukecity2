# Lunduke City 2 for Haiku

A port of Bryan Lunduke's city builder **Lunduke City 2** to
[Haiku](https://www.haiku-os.org/) x86_64 and to Beacon, a Haiku-based system
for RISC-V boards (riscv64). The game itself is unchanged; only the platform
code was added. This is an unofficial port, not an upstream release.

**[Download the latest release](https://github.com/spacemonkeyboom/lundukecity2/releases/latest)**

![Lunduke City 2 on Beacon (riscv64, Orange Pi RV): Tokyo scenario](docs/screenshots/beacon-tokyo.jpg)

| Haiku x86_64 | Beacon riscv64 |
|---|---|
| ![A city running on Haiku x86_64](docs/screenshots/haiku-bern.png) | ![The title screen on Beacon](docs/screenshots/beacon-title.jpg) |
| ![The year-in-review digest on Haiku x86_64](docs/screenshots/haiku-year-in-review.png) | |

## Install

1. Download the zip for your system from the
   [latest release](https://github.com/spacemonkeyboom/lundukecity2/releases/latest):
   - `lunduke-city-2-haiku-x86_64.zip` for Haiku x86_64
   - `lunduke-city-2-haiku-riscv64.zip` for Beacon on RISC-V boards
2. Unzip it anywhere (for example in `~/apps`).
3. Double-click `lunduke-city-2` in the folder.

Each zip holds a self-contained folder: libraries the base system lacks are in
`lib/`, their licences in `share/licenses/`. Nothing is installed system-wide.

## On Haiku

- Settings, recent cities and crash-recovery saves are in
  `~/config/settings/lunduke-city-2`.
- Load and Save use the native Haiku file panel; the in-window file list still
  works too.
- The program has its own icon, signature (`application/x-vnd.lunduke-city-2`)
  and the `.cty` file type, so saved cities show up as Lunduke City files in
  Tracker.
- Saved games are `.cty` files and load cities saved by Lunduke City on other
  systems.

## Controls

| Input | Action |
|---|---|
| Left button | Select a tool, or build on the map. Hold, then drag, to paint a line |
| Wheel | Scroll the map. Ctrl+wheel zooms |
| Arrow keys | Pan |
| Space | Pause / resume |
| Ctrl+N / O / S / Shift+S / Q | New, Load, Save, Save As, Quit |
| Ctrl+1 / 2 / 3 | Slow, Medium, Fast |
| Ctrl+= / Ctrl+minus | Zoom (keypad plus and minus too) |
| Alt+letter, F10 | Open a menu. Arrows move, Enter activates, Esc closes |

## What has been tested

- **Haiku x86_64** (hrev60625, 1280×800): new city, roads, zones, power, the
  simulation, Save through the Haiku file panel and Load of that file,
  scenarios, menus, About and licences, Quit; the headless self-checks pass.
- **Beacon riscv64** (Orange Pi RV, 1920×1080): the game runs at full
  resolution, loads a saved city, starts a new one, builds roads, zones and a
  power plant, and runs the simulation; the headless self-checks pass.

Not tested yet: a native build on Haiku (the zips are cross-built from
Linux), sound effects by ear, gamepads, touch, fullscreen, and `meson install`.

## Building

Native and cross builds for Haiku x86_64 and riscv64 are described in
[HAIKU.md](HAIKU.md).

## The game and its other versions

Lunduke City 2 is Bryan Lunduke's; this repository only adds Haiku support.
For the game on other systems, see
[Bryan Lunduke's repository](https://github.com/BryanLunduke/lundukecity2).
Its original README, with the full controls and menu reference, is kept here as
[README-upstream.md](README-upstream.md).

## Licence

GPL-3.0-or-later together with the Electronic Arts additional terms in
[NOTICE](NOTICE). The simulation is the Micropolis engine. This project does
not use the SimCity name and is not affiliated with or endorsed by Electronic
Arts.
