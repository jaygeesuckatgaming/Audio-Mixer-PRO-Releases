# Getting started

Audio Mixer PRO is a Windows mixer for everything you listen to and everything
you send. Each input - a microphone, an application, a virtual cable, the built-in
player - becomes a **strip** with its own fader and routing. Strips feed **buses**,
and each bus goes to an output device. The same mix can also be exposed to other
programs through the virtual cables, driven from a Stream Deck, or run from a
hotkey.

This page is the first ten minutes. The deeper documents are linked at the end.

## 1. Install

Download the latest release from
[Releases](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/releases)
and run `Audio-Mixer-PRO-...-Setup.exe`, or unzip the portable zip anywhere.

The application works immediately. The **virtual cable driver** is optional and
test-signed: it needs `bcdedit /set testsigning on` and a restart, and it shows a
"Test Mode" watermark. If you do not want that, use the mixer's built-in USB
cables instead (they need no driver; see step 3).

## 2. The console in five minutes

- A **strip** is one input. Click its device box and pick a microphone, an
  application's audio, or a cable. The fader, pan, mute, solo and mono act on that
  input.
- A **bus** is a mix destination. Pick its output device (speakers, headphones,
  another cable). A strip is routed to a bus by its row of **routing pills**.
- **OUT1…OUT6** are just buses with names: the first three default to physical
  outputs, OUT4/OUT5 to the USB cables, and OUT6 is free. Any bus can take any
  device.
- The **player** at the bottom is the built-in music player. It feeds the strip
  you choose.

A first setup:

1. Microphone into strip 1, route it to **OUT1**, set OUT1 to your speakers.
2. Chrome into a cable (Speakers (Cable 01)), and the mixer's strip 4 to
   Microphone (Cable 01), routed to OUT1.
3. Set the Windows default output to OUT1's device, or to the cable if another
   program should receive the mix.

### Output names on the routing pills

The bus cards show **OUT1…OUT6** by default, and each strip's routing pills use
those same positions, so every strip's buttons line up. Renaming a bus changes
only its card title; the pills stay positional.

To show the actual bus names on the pills instead, open **Menu -> System
Settings** and tick **Routing buttons use output names**. Long names are
shortened with an ellipsis so they still fit three across. The choice is saved
with the scene and survives a restart.

### Arranging the strips

Banks hold five strips each. If an input you use often sits on a later bank,
open **Menu -> Strip Order...** and drag its card into Bank 1. The order is saved
with the scene and restored on restart, and a drop switches the console to the
bank you dropped into. Only the layout changes: MIDI, Stream Deck, macros and
the control API keep addressing the original strip numbers, so existing keys and
scenes do not need rebuilding. **Reset to input order** puts them back.

## 3. Virtual cables

The mixer can create cables two ways:

- **Kernel driver cables** - lowest latency. They need the test-signed driver
  from step 1.
- **USB cables** - no driver, work on any Windows install, and are what you use to
  send audio to another machine. They add a little latency and need a stable
  machine; see `AUDIO-GLITCHES.md` if they click.

A cable has two sides: an application **plays into** `Speakers (Cable NN)` and the
mixer **records from** `Microphone (Cable NN)`. Only one program can record a
given cable reliably; a second reader splits the stream and it drops.

## 4. Stream Deck

Install the **streamDeckPlugin** asset from the same release (double-click it with
the Stream Deck app running). Restart Stream Deck, then find the **Audio Mixer
PRO** category.

| action | what it does |
|---|---|
| **Strip Mute** | mute/unmute one strip; the key shows the strip's name and goes amber while muted |
| **Mute All** | mute every strip, or release them if any is muted |
| **Readout** | show a mixer value on the key, e.g. a strip's gain, with an optional heading |
| **Command** | change one value: toggle mute, add 1 dB, switch a routing pill |
| **Macro** | run a macro stored in the console; hold to stop it |

The plug-in needs the console running; keys show **OFFLINE** when it is closed,
which is designed behaviour.

## 5. Macros

A macro is a named list of changes with waits between them, stored in the scene
and run by the console.

**Menu -> Macros... -> New**, then edit a row: wait, path, operation, value.
**Apply** saves, **Run** tries it.

```text
0 ms      strip[3].mute        set    true
2000 ms   strip[3].mute        set    false
```

mutes strip 4, waits two seconds, unmutes it. A step can also run the player,
change a gain or a routing pill. The complete list is in `PATH-REFERENCE.md`.

A gain step can **fade** instead of jump: set the operation to `fade`, the
destination in the value column (`-20`) and the duration beside it (`150 ms`).
The ramp is done by the audio engine, so it is smooth and keeps going after the
macro ends.

Macros can be shared: **Export all** writes a `.ampmacro` file. **Import**
validates the pack and adds each macro **disabled**, showing its steps in plain
words; enable one only after reading it. A pack never carries the enabled state.

Coming from Voicemeeter? **Import Voicemeeter...** reads
`Documents\Voicemeeter\MacroButtonConfig.xml`. Each two-state button becomes
`Name (on)` and `Name (off)`, and the dialog asks which of your strips each
Voicemeeter strip means. Commands with no equivalent are listed with the reason,
not dropped.

## 6. Hotkeys

**Menu -> Hotkeys...** binds a key combination to one change while the console
runs:

| combo | path | op | value |
|---|---|---|---|
| `Ctrl+Alt+1` | `strip[3].mute` | toggle | |
| `Ctrl+Alt+2` | `macro[0].run` | set | |
| `MediaPlayPause` | `player.transport` | toggle | |

**Register** applies the rows; the status column says `registered`, `invalid:
...`, or `another application owns this combination`. A hotkey is one change; for
a sequence, run a macro.

## 7. If something is wrong

- **No sound**: check the strip's device, its mute/solo, its routing pills, the
  bus mute, and that the bus output is the device you are listening on.
- **A deck key says OFFLINE**: the console is not running.
- **A key does nothing**: for a Macro key, pick the macro in its settings; a
  disabled macro shows `off` and alerts on press.
- **Clicks and dropouts**: `AUDIO-GLITCHES.md` explains what the log can tell you.
- **Logs**: `%APPDATA%\Audio Mixer Pro\startup.log`. Stream Deck plug-in logs are
  under `%APPDATA%\Elgato\StreamDeck\logs\`.

## 8. Where settings live

- The scene: `%APPDATA%\Audio Mixer Pro\mixer_settings.xml`
- The control token: `%APPDATA%\Audio Mixer Pro\control.token`
- Exported macro packs: wherever you save them (`.ampmacro`)

## Going further

- `AI-ADDONS.md` - optional, separately installed AI add-ons: StyleTTS2.rs, NeuTTS native runtime/models and obs-mcp OBS control.
- `PATH-REFERENCE.md` - every path, operator and value; what each client may use.
- `AUDIO-GLITCHES.md` - reading the log when the audio is not clean.
- `ABOUT.md` - what the project is, and what it is not.
