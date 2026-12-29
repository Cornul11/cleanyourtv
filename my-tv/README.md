# My TV: TCL 55Q6C

This branch (`my-tv`) holds what runs on my own TV. It is not meant for upstream.

TCL 55Q6C (2025), device `G08`, product `G08_4K_GB`, Google TV 14, firmware `UTT2.250416.001 AU02`.
Set up on 27 October 2026. The report is upstream, in `examples/tcl-55c7k-uk/README.md` (PR #2866).

## What differs from upstream

| File | Change |
|---|---|
| `launcher/app/src/main/res/values/config.xml` | dock, 6 columns, remote buttons, `nav_tick` on |
| `NavTick.java`, its test, small hooks in `Config.java` and `MainActivity.java` | the `nav_tick` switch: a soft tick on each focus move |
| `launcher/app/src/main/res/raw/nav_tick.wav` | the tick itself, an original sound |
| `my-tv/debloat.txt` | the packages disabled on this TV |

Upstream closed `nav_tick` (PR #2865) to save launcher size, so it lives only in this fork.

## Remote buttons

| Button | Keycode | Opens |
|---|---|---|
| Netflix | 4062 | Netflix |
| Prime Video | 4099 | Prime Video |
| YouTube | 190 | SmartTube |
| Settings | 83 | TV Settings |
| Media player | 4057 | TCL's own player, no entry needed |
| TCL Channel, Disney+ | 4020, 4141 | nothing, their apps are disabled |

The buttons need `INPUT_KEY_SERVICE=1` at install. The price: holding volume moves one step per press. Install
without it to get the volume ramp back and lose the Netflix, YouTube and Settings buttons.

## Install or update the launcher

On the TV, turn on Wireless debugging and note the address and port. The port changes after each reboot.

```sh
adb connect <tv ip>:<port>
export TV_HOST=<tv ip>:<port> TV_ADB_BINARY="$(which adb)" JAVA_HOME=/opt/homebrew/opt/openjdk@17
INPUT_KEY_SERVICE=1 launcher/build-and-install.sh
```

The scripts look for Python in `tools/venv`; on my Mac that is a link to `tools/.venv`.

Afterwards turn Wireless debugging off and check it: `tools/venv/bin/python tools/adb-closed.py <tv ip> <port>`.

## Settings changed on the TV

- Android's own click is off, or each move would click twice: `settings put system sound_effects_enabled 0`.
  Set it to `1` to undo.
- The Wi-Fi network was forgotten and joined again in Settings before the setup wizard was disabled. The wizard
  owned it, and Android deletes an app's saved networks when the app is disabled.

## Undo

```sh
tools/restore.sh my-tv/debloat.txt com.google.android.apps.tv.launcherx
```

## The local tick sound

On my Mac `nav_tick.wav` is a different, private file that must never be committed. Git ignores the change through
`skip-worktree`. A fresh clone builds with the original tick. To go back to it here:

```sh
git update-index --no-skip-worktree launcher/app/src/main/res/raw/nav_tick.wav
git checkout -- launcher/app/src/main/res/raw/nav_tick.wav
```
