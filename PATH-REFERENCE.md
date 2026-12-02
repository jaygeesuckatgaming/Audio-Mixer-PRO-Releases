# Control paths: the full list

Everything that accepts a path uses this one vocabulary: macros, hotkeys, the
Stream Deck Readout and Command actions, `GET /get` and `POST /set`. A path is
`<target>.<field>`; indices are **0-based** and match the `index` values
`GET /state` publishes.

## Fields

| path | type | read | write | values | notes |
|---|---|---|---|---|---|
| `strip[n].gain` | number (dB) | yes | yes | `-60 .. +12` | clamped to the console's own range |
| `strip[n].mute` | bool | yes | yes | `true` / `false` | |
| `strip[n].solo` | bool | yes | yes | `true` / `false` | |
| `strip[n].mono` | bool | yes | yes | `true` / `false` | |
| `strip[n].device` | text | yes | yes | a device name | reopens the capture; a bad name shows as no input |
| `strip[n].bus[m]` | bool | yes | yes | `true` / `false` | the routing pill to bus `m` |
| `bus[n].gain` | number (dB) | yes | yes | `-60 .. +12` | |
| `bus[n].mute` | bool | yes | yes | `true` / `false` | |
| `bus[n].mono` | bool | yes | yes | `true` / `false` | |
| `bus[n].device` | text | yes | **no** | - | changing a bus output is UI-only today |
| `mixer.mirror` | bool | yes | yes | `true` / `false` | player mirror |
| `mixer.streamer` | bool | yes | yes | `true` / `false` | streamer mode |
| `player.transport` | text | yes | yes | `play` / `pause` / `stop` / `toggle` | reads `playing` / `paused` / `stopped` |
| `player.track` | text | yes | **no** | - | current title |
| `player.next` | - | no | action | ignored | |
| `player.previous` | - | no | action | ignored | |
| `macro[n].run` | - | no | action | ignored | starts a stored macro |
| `macro[n].stop` | - | no | action | ignored | stops the running macro |

Ranges: `n` for strips is `0..15` (16 strips), for buses `0..5` (6 buses), for
macros `0..63` (64 max). Only the active strips/buses do anything; higher
indices parse but are ignored by the console.

## Operators

| op | meaning | example |
|---|---|---|
| `set` | absolute | `strip[3].gain` = `-6` |
| `add` | relative, clamped | `strip[3].gain` += `-1` |
| `toggle` | invert a bool (ignores the value) | `strip[3].mute` |
| `fade` | ramp to an absolute value over `ms` | `strip[3].gain` = `-20`, `ms` = `150` |

For `player.transport`, `op: toggle` is the same as the value `toggle`: pause
when playing, otherwise play.

`fade` only applies to a gain (`strip[n].gain`, `bus[n].gain`) and requires
`ms` (1..60000). The ramp runs on the audio thread and continues after a macro
step or an API call returns. The fader and `gain_db` in `/state` move to the
destination immediately; the audio follows over `ms`.

## Values

- Booleans: `true` / `false` (the API also accepts `0` / `1`).
- Numbers: dB for gains; `add` needs a number.
- Text: device names and the transport verbs.

## In each client

| client | what it may use |
|---|---|
| **Readout** (deck) | any row with **read = yes** |
| **Command** (deck) / **hotkey** | any row with **write = yes**, exactly **one** write per press |
| **macro step** | any row with **write = yes**, except `macro[n].*` (no nesting) |
| **`GET /get?path=...`** | any row with **read = yes** |
| **`POST /set`** | any row with **write = yes**, one or an `ops` array |

A hotkey is deliberately one write. For a sequence, bind it to `macro[n].run`.

## Limits

- 64 macros, 32 steps each, 5000 ms per wait, 10 s total run time.
- One macro runs at a time; starting another cancels the first.
- A fade is a gain ramp only; `ms` is required and capped at 60 s.
- A device name should be one the console enumerates: use exactly what
  `GET /state` shows in `strips[].device` / `buses[].device`.

## Examples

```text
# mute every strip except Chrome (strip index 3)
strip[0].mute = true
strip[1].mute = true
strip[2].mute = true
strip[4].mute = true
strip[3].mute = false

# pause, wait 2 s, resume
player.transport = pause
player.transport = play          delay_ms 2000

# a Command or hotkey
strip[3].gain    add       -1
strip[3].mute    toggle
player.transport toggle
macro[0].run

# duck Chrome by 20 dB over 150 ms, then bring it back over 300 ms
strip[3].gain    fade      -20     ms 150
strip[3].gain    fade      -0.2    ms 300   delay_ms 2000
```

The same values in the two example packs are in `examples/macros/`.
