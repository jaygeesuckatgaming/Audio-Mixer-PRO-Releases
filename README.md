<div align="center">

# Audio Mixer PRO - releases

![Audio Mixer PRO](https://i.ibb.co/QvrzJy05/Main-Window.png)

<p align="center">
    <img src="https://i.ibb.co/fdR83GMS/latency-square-1080-0-3-0.png[/img][/url]" alt="Description" width="400">
</p>
[Latency Probe](https://github.com/jaygeesuckatgaming/latency-probe/releases)

</div>

Downloads are under [Releases](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/releases)
This repository holds the
published builds, the licence and the third-party notices. It does not contain
source code.

**New here? Start with [GETTING-STARTED.md](GETTING-STARTED.md).** It covers
install, the console, the virtual cables, the Stream Deck actions, macros and
hotkeys in about ten minutes. [PATH-REFERENCE.md](PATH-REFERENCE.md) has every
path, operator and value those features accept.


## The virtual cable driver is test-signed. Read this first.

Audio Mixer PRO's kernel virtual-cable driver is **test-signed**, not properly
signed. Windows will not load it without switching test-signing mode on, which is
a machine-wide developer setting:

```powershell
bcdedit /set testsigning on
```

then **restart**. Windows shows a "Test Mode" watermark in the bottom-right corner
while it is on, and some anti-cheat systems and security software dislike it.

To put it back afterwards:

```powershell
bcdedit /set testsigning off
```

and restart again. Uninstall the driver before doing that, or its devices will
show as errors.

**Setup does not install the driver.** It ships the driver in
`Virtual Cable Driver\` and leaves it to you, precisely because of the above. The
application itself installs and runs normally without it.

If you do not want to enable test signing, you do not have to: the mixer still works
with other virtual cables, but the built-in ones stay unavailable.

This limitation is why the 1.2.x releases are labelled **beta**.

## Requirements

- Windows 10 or 11, 64-bit
-  One console sample rate, set in the scene: 48 kHz by default, which is the tested configuration. The mixer will also run at 44.1, 88.2, 96, 176.4 or 192 kHz if the devices support it, but buses running at a different rate from the console are converted with sample-and-hold today, which is not clean for high-rate or bright material. Stay at 48 kHz unless you have a specific reason not to
- Administrator rights to install
- Optional: Inno Setup is *not* required to install, only to build

## Installing

1. Download `Audio-Mixer-PRO-<version>-Setup.exe` from [Releases](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/releases).
2. Run it. It asks for elevation, installs to `Program Files\Audio Mixer PRO`, and
   adds a Start Menu entry.
3. Optional: tick **Register the ASIO Insert driver** if a DAW should process a
   mixer strip over ASIO.
4. Read `INSTALL.txt` in the install folder for the virtual cable driver, if you
   want it.
5. Optional AI features (AI Assistant, AI VOICE CHANGER, OBS control) use
   **separate add-ons** that are not bundled with the mixer: **StyleTTS2.rs +
   Whisper**, **NeuTTS Mini 1 native runtime + models**, and **obs-mcp +
   Node.js** for OBS control. See [`AI-ADDONS.md`](AI-ADDONS.md) for exact
   download, installation, verification and troubleshooting steps.

The portable `.zip` needs no install: unpack anywhere and run
`audio_mixer_pro.exe`. It will not have the Start Menu entry, the ASIO helper, or
the uninstaller.

## Verifying a download

Every release includes `SHA256SUMS.txt`:

```powershell
Get-FileHash "Audio-Mixer-PRO-1.3.1-Setup.exe" -Algorithm SHA256
```

Compare against the line for that file. The installers are **not** code-signed
yet, so Windows SmartScreen will show "unrecognised app" â€” that is expected at
this stage, not a sign that something is wrong. Check the hash.

## Beta status

1.3.x is feature-complete and in daily use, but:

- the kernel driver is test-signed (see above);
- settings file layout and the control API may still change between betas;
- bug reports are welcome, and the most useful ones include the last 60 lines of
  `%APPDATA%\Audio Mixer Pro\startup.log`.
- Streamdeck support is there but not fully working

No telemetry, no network access except the optional VBAN audio streams you
configure yourself.

## Licence

The application, its installer, the virtual cable driver and the bundled CLAP
plug-ins (Stereo Pilot, Leveler) are proprietary. Installing or using them means
accepting [LICENSING.md](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/blob/main/LICENSING.md) .
You may use them personally or commercially, and
everything you produce with them â€” streams, recordings, videos â€” is yours.

Versions up to and including v1.1.0 were published under the MIT License and remain
available under it; see [LICENSING.md](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/blob/main/LICENSING.md). Third-party components keep their own
licences: see [THIRD-PARTY-NOTICES.txt](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/blob/main/THIRD-PARTY-NOTICES.txt) .




## Found a bug, or a number that looks wrong?

Open an issue on this repository. Please include:

- the version from the title bar, or `VERSION.txt` in the install folder;
- Windows version;
- what you were doing when it went wrong;
- the last 60 lines of `%APPDATA%\Audio Mixer Pro\startup.log` â€” it records routing,
  device open failures and audio glitches with their cause.

If audio is glitching and you suspect the machine rather than the mixer, read
[AUDIO-GLITCHES.md](https://github.com/jaygeesuckatgaming/Audio-Mixer-PRO-Releases/blob/main/AUDIO-GLITCHES.md).. It covers the one found on the development
machine â€” a virtual camera driver producing 6 ms DPCs â€” and how to check your own
system with [LatencyMon](https://www.resplendence.com/latencymon).



______________________________________

> Notes.
