# VIctory xmem

VIctory on Linux with an AMD card.
A patched RADV maps the title's memory straight into the GPU, the way the
console shares it, so nothing is copied back and forth every frame.

This repository contains source code only. Use only a lawfully obtained copy of
the game; the project does not help obtain it and does not support unlawfully
obtained copies.

**Status:** VIctory xmem is maintained. A rewrite is being developed in a
separate private repository.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [VIctory-xmem-Windows-x64.exe](../../releases) | Run installer → launch VIctory xmem |
| **Linux x64** | [VIctory-xmem-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [VIctory-xmem-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Quick start

- The first run asks for your game folder and writes `run.conf`. You can instead
  set `GAME=/path/to/your/dump` in it.
- The first `play` opens the game once to learn its pipelines: it presses
  Enter by itself, closes, prepares them all and opens again. Leave it alone
  until then: several minutes and roughly 8 GiB of cache (empirical). If
  interrupted, run `play` again to resume.
- With `VICTORY_WARM=0`, the game opens at once and builds pipelines at first
  use: missing geometry and stutter at first, improving as the cache fills.

## Requirements

Linux and an AMD GPU.

`wine` is required when Proton is not used. Proton is auto-detected unless
`USE_SYSTEM_WINE=1`; `PROTON=` overrides the detection.

## Running

The launcher warns when GPU-accessible memory (GTT) is below 10240 MiB.
`KEEP_FREE` leaves 8192 MiB of RAM to the system by default, or 2048 MiB on
hosts with 18 GiB or less. Below 12288 MiB available for the game, it may swap
and stutter. A `systemd-inhibit sleep:idle` lock is held while the game runs.

### 16 GB of RAM

The title allocates a fixed amount of memory at start: about 12 GB on Series X
and 7.8 GB on Series S, the same on every preset. Here it is pinned RAM unless
it is paged to the card, so presets lower detail and card memory but not this.
It fits in 16 GB, but tightly:

- Raise the GPU's memory limit: `amdgpu.gttsize=11264 ttm.pages_limit=3145728`
  on the kernel command line (the launcher warns below 10240 MiB).
- Close what you can. Browsers and launchers come out of the same RAM.
- **Series S is the more stable choice**: it fits with room to spare. It uses
  the title's own upscaler and 1920x1080 output by default. Larger outputs stop
  it while it starts, and render scales above 2/3 once gameplay starts.
- **Series X needs `VICTORY_TILE_HEAP_MB=3977`.** Its streaming heap is
  6236 MiB against Series S's 3977 MiB, and the title fills it once the world
  loads. With Series S's size Series X fits, but it is still tighter and slower
  than Series S, and it may stream more than the smaller heap holds. It is the
  only profile with FSR 4 output and frame generation.
- Frame generation and ray tracing add to memory use: turn them off first when
  it is too tight.

### SteamOS game mode

Launching from a Steam library shortcut in game mode needs Steam's Vulkan and
overlay environment cleaned out, and the display left as Steam passes it, or the
swap chain never builds — the window stays black with audio playing. Steps and an
example wrapper: docs/STEAMOS.md.

## Configuration

Put settings in `run.conf`, or after the mode.

Precedence, from lowest to highest:

1. Preset files
2. `run.conf`
3. `NAME=value` arguments after the mode

`F1` opens the in-game menu. It is on by default; `VICTORY_MENU=0` disables it.
In it, `F10` saves and restarts the game.
The menu edits `run.conf` directly, keeps comments and unknown lines, and saves
at once. Changes apply at the next start, except `VICTORY_PANEL`, which applies
immediately. Choosing a preset writes its name and clears explicit overrides
for the settings it owns; preset values are not copied into the file. An
existing `local/menu.conf` is migrated once, with a backup at
`local/run.conf.before-menu`.

> Settings without an explicit choices list only cycle `0|1` in the menu,
> including numeric ones. Edit `run.conf` for other values.

### Common settings

| Setting | Default | Effect |
|---|---|---|
| `CONSOLE` | `series-x` | `series-x` or `series-s` |
| `VICTORY_PRESET` | unset | `potato`, `low`, `medium`, `high`, `ultra` |
| `VICTORY_OUTPUT` | `2560x1440` | Output size; with FSR 4, 3840x2160 unless set; Series S: 1920x1080 unless set, and no larger |
| `VICTORY_FULLSCREEN` | unset | `1`: borderless fullscreen |
| `VICTORY_FRAME_INTERVAL_MS` | unset | 16.667 is 60 fps, 33.333 is 30 fps, 0 is no wait |
| `VICTORY_FSR_4K` | unset | FSR 4 (or FSR 3.1 fallback on RDNA 2/3) to the output size; requires `CONSOLE=series-x` |
| `VICTORY_FIDELITYFX_FRAMEGEN` | unset | AMD frame generation over FSR 4 (or FSR 3.1 fallback on RDNA 2/3); `4`: experimental ML frame generation (FSR FG 4.x from the driver, direct path only; RDNA 4, needs a Windows 11 prefix, and an amdxc64.dll shim with MLFG support from GE-Proton 11, Proton-EM 10.0-33+ or proton-cachyos; without it, falls back to the built-in 3.x generator on the direct path, never the proxy) |
| `VICTORY_BVH_BUILDER` | `1` | `0`: no ray tracing |
| `VICTORY_BENCH_ROUTE` | unset | `downtown`, or the experimental `drive`; see [Benchmark routes](#benchmark-routes) |
| `VICTORY_CARD_PULL` | unset | `0`: CPU reads GPU memory; `1`: GPU copies; unset auto |
| `VICTORY_PANEL` | `full` | `full`, `compact`, `fps`, `off`; `F3` hides, `Shift+F3` steps |
| `VICTORY_LOG` | `info` | `info`, `warn`, `error`, `off` |
| `VICTORY_KBM_PC` | unset | `1`: PC-style keyboard and mouse |
| `VICTORY_DUALSENSE` | unset | `1`: DualSense light bar, triggers and haptics |
| `VICTORY_DUALSHOCK` | unset | `1`: DualShock 4 light bar only |
| `VICTORY_WARM` | unset | `0`: no pipeline preparation |
| `KEEP_FREE` | `8192` | MiB of RAM left to the system; 2048 on hosts with 18 GiB or less |

The full reference, including ranges, defaults and diagnostics-only switches, is
in docs/SETTINGS.md. `run.conf.default` is the source for
the menu: its sections, names and descriptions.

## Presets

Preset files are in `presets/`. Select one with `VICTORY_PRESET` or in the `F1`
menu. Individual settings override it. Presets do not set the output resolution.

| Preset | Intended hardware | Ray tracing | FSR 4 |
|---|---|---|---|
| `potato` | 8 GB cards, slow CPUs | off | performance |
| `low` | 8-12 GB cards | off | performance |
| `medium` | 12-16 GB cards | off | balanced |
| `high` | 16 GB cards | off | quality |
| `ultra` | 16 GB+ cards | on | quality |

Every preset sets `VICTORY_FSR_4K`, which requires `CONSOLE=series-x`. Exact values are in the preset files.

Measured on a 16 GB AMD GPU, 8-core AMD CPU, 32 GB RAM at 1080p, runs of 3-5
minutes (empirical):

| Preset | Avg FPS | Median | Min 5 s |
|---|---:|---:|---:|
| potato | 45.0 | 45.0 | 15.7 |
| low | 39.5 | 40.9 | 23.2 |
| medium | 35.8 | 36.1 | 14.9 |
| high | 34.8 | 34.8 | 21.2 |
| ultra | 28.5 | 27.4 | 15.8 |

The route and sample count varied. "Min 5 s" is the worst 5-second window, not a
per-frame 1% low.

## Controls

A controller works, as does the keyboard while the window has focus.

| Keys | Controller |
|---|---|
| W/A/S/D, I/J/K/L | Left stick, right stick |
| Arrows | D-pad |
| Enter, Backspace, X, Y | A, B, X, Y |
| Q/E, Z/C | Shoulders, triggers |
| F/H | Stick clicks |
| Esc, Tab | Menu, View |

`VICTORY_KBM_PC=1` adds a PC-style keyboard and mouse layout. The full layout,
mouse-lock keys, DualSense/DualShock details and controller settings are in
docs/CONTROLS.md.

## Benchmark

`rt` runs with ray tracing on, `nort` with it off. `VICTORY_BENCH_MINUTES` sets
the length: 1 to 240, default 5. The run uses Series X, FSR 4 Quality to
3840x2160, no frame generation, intro skipped and the full panel.
The `F1` menu's benchmark rows start the same run. Benchmark runs force
`VICTORY_FRAME_INTERVAL_MS=0`, so a play cap in `run.conf` or the title's
settings does not limit the measured frame rate.

Enter (and the first controller's A) is pressed once a second from 5 to 65
seconds. The game closes after the requested time. For runs of 2 minutes or
more, stats leave out the first 60 seconds.

`screenshot.png`, `bench_stats.txt` and `bench_results.txt` are saved under
`local/benchmark/<date>-rt|nort/`. Reported figures are average, slowest and
quickest whole second, 1% low, peak video memory and working set; no frame-time
log is made. The game restarts with your settings; a crash also writes results
and restarts. Uploading to the [PortWatch](https://portwatch-vi.xyz/lab/#report)
form is manual.

### Benchmark routes

`VICTORY_BENCH_ROUTE` takes the player along a fixed route, built into
VIctory (no mods needed). Downtown aims to show runs on different machines the
same places; drive is an experimental demo. Coordinates are fixed in the code,
not taken from your save.
After a 15 second settle, each route waits for the ground at its start to
stream in (downtown at the corner, drive over the start) and for the car to be
made; the route clock starts after that setup, so its start is about 15
seconds plus load time after the player appears. It sets the time to 12:00 with
the clock paused and the weather to clear (`sunny`, held), allows no wanted
level (a police chase would make runs differ), and makes the player invincible.
Use downtown against downtown for comparable figures; the drive route is an
experimental demo whose path and scenes vary from run to run.

- `downtown`: a noclip flight around a 2400 m square over the city (corner
  -2600, -1000), at 30 m/s, 40 m above the ground (following it, smoothed),
  in a Dinka Blista with collision off, the camera sweeping 60 degrees each
  way every 6 seconds. One lap is about 5 min 20 s; the default 5 minute run
  stops before the lap ends, so set `VICTORY_BENCH_MINUTES=6` for a full lap.
- `drive`: **experimental, not comparable.** The player is put at -2556,
  6948 in a Dinka Blista, and the game's own AI drives to -2405, 6862.5, a
  vehicle-node point, turns around and comes back, with traffic on. The AI
  may take a different road each time: in the six-minute gate run, legs took
  111, 31 and 63 seconds, and another leg had passed 155 seconds when the run
  ended; the first lap took 142 seconds, and the next was not finished after
  more than 218 seconds. The earlier -2399, 7172 to -2566, 7202 leg left the
  road network and drove into trees; the vehicle-node query found no road at
  either point. A leg not done in 600 seconds stops the route instead of
  skipping it, but a normal 6-minute run ends well before that, so a stuck
  experimental-drive run can still report `ran`; use downtown for gate
  comparisons. Each leg's log line has its time and distance; keep those lines
  with the result, and do not compare drive figures across machines.
With `VICTORY_BENCH`, the run's time and its figures start when the route
starts; the first 30 seconds of the route are left out, and
`bench_stats.txt` names the route and says whether it ran or stopped. The game
log has a `bench route:` line for the start, each lap or leg, and anything that
stops the route. A route that cannot start (another game build, a fault in a
game call, a failed spawn) is not recorded as a route: the benchmark is timed
and skipped as a normal run. A failure after setup has begun to change the
world (a ground or spawn timeout, a refused car) is marked
`route_status=failed_after_setup`; that run is not comparable and should not
be submitted. A route that stops after starting is recorded as
`route_status=stopped`; the game may then be in an inconsistent state, so
restart it.
The routes need game build 1.0.2.1 (Xbox Series) and do not mix with ViceHook,
which hooks the same game function.

## Troubleshooting: Wine crashes and freezes

A crash in `ntdll.dll` (`RtlWakeAddressSingle`, a read near null) or a random
freeze, minutes or hours in, points to a known Wine wait-on-address race. It is
fixed by Wine commit `81e52628b` (2026-10-14).

## Repacks and third-party distributions

This project does not collaborate with, endorse or support repacks that include
proprietary code, assets, keys or cracks. Such a package is not this project,
and problems it causes are out of scope. Do not ask for, link to or distribute
them.

If you share a build, share this repository's source only and let each user
supply their own copy. Do not put proprietary files in a release archive.

## License

GPL-3.0-or-later. See LICENSE. Third-party notices are in
THIRD-PARTY.md.
