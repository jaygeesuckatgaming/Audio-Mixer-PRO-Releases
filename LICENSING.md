# Licensing

Audio Mixer PRO is proprietary software from 29 November 2026 onward. This page
records which versions are under which licence, so that old copies are not
misrepresented and third-party work is credited properly.

This is a plain technical record, not legal advice. Have a lawyer review it before
you rely on it or send a takedown notice.

## Version boundary

| versions | licence |
|---|---|
| `v1.1.0` and earlier, and every build shared before 29 November 2026 | MIT, as published |
| v1.2.0 and later, and every build shared from 29 November 2026 onward | [Proprietary](LICENSE) |

MIT grants already made are irrevocable for those versions: anyone who obtained
them may keep using, modify and redistribute them under MIT, with the copyright
notice. They cannot be pulled back, and trying to would not be enforceable.

What changes is that no further versions are published under MIT, and the source
repository is not publicly available.

## What is under what

| artefact | licence | notes |
|---|---|---|
| Audio Mixer PRO application (binary, installer) | Proprietary | see `LICENSE` |
| Audio Mixer PRO source | Proprietary, not published | private repository |
| CLAP plug-ins built here (Stereo Pilot, Leveler) | Proprietary | distributed as part of the product |
| Kernel virtual-cable driver (this repo's `Virtual-Cable`) | Proprietary as built; third-party parts stay MIT / MS-PL | see the driver's `VENDORED.md` |
| `latency-probe` (separate repository) | MIT | deliberately public: it is what makes the published latency table reproducible |

## Third-party components

These are **not** relicensed by `LICENSE` and their notices must stay in place,
including in anything you distribute:

- Microsoft Windows Driver Samples - MS-PL - `Virtual-Cable/driver/vendor/Windows-driver-samples-LICENSE.txt`
- DestinyObs/Virtual-Audio-Cable (MikeTheTech) - MIT - `Virtual-Cable/driver/vendor/virtual-audio-cable/LICENSE`
- The Rust crates listed in `THIRD-PARTY-NOTICES.txt`, each under its own licence
- Optional **VB-CABLE** package by VB-Audio (www.vb-cable.com), shipped
  unmodified and separately in the installer; the user opts in and its official
  setup runs silently (-i -h): donationware, all participations are welcome;
  see https://vb-audio.com/Services/licensing.htm and its `readme.txt`. Not
  linked into Audio Mixer PRO and not relicensed by `LICENSE`.
- Optional **StyleTTS2.rs** AI Voice helper (downloaded on demand through VOICE > AI
  VOICE, not bundled and not linked): GPL-3.0-or-later, source and releases at
  https://github.com/jaygeesuckatgaming/StyleTTS2.rs. It is a separate
  child process; Audio Mixer PRO itself stays proprietary. The optional Whisper
  base.en and StyleTTS2 LibriTTS model weights are downloaded separately from
  Hugging Face under their own terms.
- Vendored **tinyasr** library (`third_party/tinyasr`, linked into Audio Mixer PRO
  for the in-process TinyASR -> NeuTTS pipeline): Apache-2.0, source at
  https://github.com/dkaraush/tinyasr. Its licence text ships in
  `third_party/tinyasr/LICENSE`. The optional TinyASR model files and Silero VAD
  ONNX model are downloaded separately on user request from the same project
  (models Apache-2.0; Silero VAD MIT) and are not bundled.

Because the driver builds on MIT and MS-PL sources, its binaries may be
distributed closed, but the two licence files above and `VENDORED.md` must ship
with the binary and stay in the source tree.

## Distributing a build

Anything you hand out should carry:

1. `LICENSE` (this repository's proprietary terms)
2. `THIRD-PARTY-NOTICES.txt`
3. for a driver build, the two vendor licence files and `VENDORED.md`

## If you would rather use a public licence

A copyleft licence is the alternative if the goal is "anyone may use it, but
forks must stay open": replacing `LICENSE` with AGPL-3.0 achieves that and keeps
the source public, at the cost of letting others run and modify it. The MIT and
MS-PL components remain compatible with either choice. The proprietary text above
is the one that matches a closed-source product.
