# Audio Mixer PRO - releases

Downloads are under [Releases](../../releases). This repository holds the
published builds, the licence and the third-party notices. It does not contain
source code.

---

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

**Optional signed alternative:** the installer can include the official
**VB-CABLE** package by VB-Audio (www.vb-cable.com) unmodified in `VB-CABLE\`.
VB-CABLE is a donationware signed kernel virtual-audio driver; all participations
are welcome. It is separate from Audio Mixer PRO's own test-signed driver and is
opt-in: if you tick the VB-CABLE option, the installer runs its official
`VBCABLE_Setup_x64.exe -i -h` silently; **reboot Windows afterwards**. If you
leave it unticked, you can run the setup manually from `VB-CABLE\` later.

This limitation is why the 1.2.x releases are labelled **beta**.

## Requirements

- Windows 10 or 11, 64-bit
- One console sample rate, set in the scene: **48 kHz by default**, which is the
  tested configuration. The mixer will also run at 44.1, 88.2, 96, 176.4 or
  192 kHz if the devices support it, but a bus running at a different rate from
  the console is converted to it with sample-and-hold today, which is not clean for
  bright or high-rate material. Stay at 48 kHz unless you have a specific reason
  not to.
- Administrator rights to install
- Optional: Inno Setup is *not* required to install, only to build

## Installing

1. Download `Audio-Mixer-PRO-<version>-Setup.exe` from Releases.
2. Run it. It asks for elevation, installs to `Program Files\Audio Mixer PRO`, and
   adds Start Menu entries for both **Audio Mixer PRO** and **Audio Mixer PRO
   Sender**.
3. Optional: tick **Register the ASIO Insert driver** if an ASIO-capable app
   (for example a DAW or OBS Studio) should process a mixer strip over ASIO.
4. Read `INSTALL.txt` in the install folder for the virtual cable driver, if you
   want it. If you prefer a signed kernel driver, tick the optional VB-CABLE
   task (it installs silently; reboot afterwards) and see `VB-CABLE-NOTICE.txt`.
5. On another Windows PC, run **Audio Mixer PRO Sender** from Start Menu or copy
   `audio_mixer_sender.exe`; it sends that PC's system audio over VBAN without a
   driver or virtual cable. See `SENDER.txt`.
6. Optional AI features mostly use **separate add-ons** that are not bundled with
   the mixer: **StyleTTS2.rs + Whisper**, **NeuTTS Mini 1 native runtime + models**
   and **obs-mcp + Node.js** for OBS control. For the AI Voice Changer's live
   **TinyASR + NeuTTS** pipeline, TinyASR itself is bundled in the mixer and its
   models install with one button inside the AI VOICE tab (NeuTTS runtime/models
   are still installed separately). See [`AI-ADDONS.md`](AI-ADDONS.md)
   for per-component installation, verification and troubleshooting.

The portable `.zip` needs no install: unpack anywhere and run
`audio_mixer_pro.exe`. The same folder includes `audio_mixer_sender.exe` and
`SENDER.txt`. It will not have Start Menu entries, the ASIO helper, or the
uninstaller.

## Verifying a download

Every release includes `SHA256SUMS.txt`:

```powershell
Get-FileHash "Audio-Mixer-PRO-1.3.3-Setup.exe" -Algorithm SHA256
```

Compare against the line for that file. The installers are **not** code-signed
yet, so Windows SmartScreen will show "unrecognised app" — that is expected at
this stage, not a sign that something is wrong. Check the hash.

## Beta status

1.2.x is feature-complete and in daily use, but:

- the kernel driver is test-signed (see above);
- settings file layout and the control API may still change between betas;
- bug reports are welcome, and the most useful ones include the last 60 lines of
  `%APPDATA%\Audio Mixer Pro\startup.log`.

No telemetry, no network access except the optional VBAN audio streams you
configure yourself.

## Licence

The application, its installer, the virtual cable driver and the bundled CLAP
plug-ins (Stereo Pilot, Leveler) are proprietary. Installing or using them means
accepting [`LICENSE`](LICENSE). You may use them personally or commercially, and
everything you produce with them — streams, recordings, videos — is yours.

Versions up to and including v1.1.0 were published under the MIT License and remain
available under it; see `LICENSING.md`. Third-party components keep their own
licences: see `THIRD-PARTY-NOTICES.txt`.

## Found a bug, or a number that looks wrong?

Open an issue on this repository. Please include:

- the version from the title bar, or `VERSION.txt` in the install folder;
- Windows version;
- what you were doing when it went wrong;
- the last 60 lines of `%APPDATA%\Audio Mixer Pro\startup.log` — it records routing,
  device open failures and audio glitches with their cause.

If audio is glitching and you suspect the machine rather than the mixer, read
[AUDIO-GLITCHES.md](AUDIO-GLITCHES.md). It covers the one found on the development
machine — a virtual camera driver producing 6 ms DPCs — and how to check your own
system with LatencyMon.
