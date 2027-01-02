# Optional AI add-ons — separate installation guide

Audio Mixer PRO itself (which **includes the TinyASR transcription engine**
for the live voice changer) is the only thing the mixer installer installs.
The AI features otherwise use **three independent add-ons** that are installed
and updated separately (plus separately downloaded TinyASR model files via
the in-app button):

| Add-on | Licence | Needed for |
|---|---|---|
| **StyleTTS2.rs** helper (`styletts2-rs.exe` 0.2.3+) | GPL-3.0 | StyleTTS2 voices, Whisper microphone input (AI Assistant mic, Gem mic routing), the **Whisper + StyleTTS2** live AI VOICE CHANGER pipeline, auto-filling clone transcripts |
| **NeuTTS Mini 1** (native runtime + GGUF models) | NeuTTS Open License 1.1 | NeuTTS voices in AI Assistant and AI VOICE CHANGER, and speech output of the **TinyASR + NeuTTS Mini 1** live pipeline |
| **obs-mcp** + Node.js | GPL-2.0 (obs-mcp), MIT (Node.js) | Letting the AI Assistant control OBS Studio |

You only install the pieces you use. The mixer works without any of them.

## Which pieces do I need?

| Feature | Needs |
|---|---|
| AI Assistant typing + **Speak replies** / **Test voice** with NeuTTS | NeuTTS runtime + NeuTTS models |
| AI VOICE CHANGER **Speak line** with NeuTTS | NeuTTS runtime + NeuTTS models |
| NeuTTS **cloning** with your own typed transcript | NeuTTS runtime + model files (encoder GGUF only for WAV references) |
| Clone transcript **Transcribe** button | StyleTTS2.rs 0.2.3+ + Whisper model |
| AI Assistant **Talk / Hands-free mic** | StyleTTS2.rs 0.2.3+ + Whisper model |
| AI VOICE CHANGER live mic mode (**Whisper + StyleTTS2** pipeline) | StyleTTS2.rs 0.2.3+ + Whisper model |
| AI VOICE CHANGER live mic mode (**TinyASR + NeuTTS Mini 1** pipeline) | Bundled TinyASR engine + TinyASR models (in-app **Install TinyASR Models** button); NeuTTS runtime/models from section 2. **No StyleTTS2.rs or Whisper needed.** |
| OBS control from the assistant | Node.js + obs-mcp + OBS WebSocket enabled |
| OBS **webcam sync delay readout** | Native NeuTTS + live AI VOICE CHANGER (no extra component) |

**Python is not required** when the native NeuTTS runtime is installed.

---

## 1. StyleTTS2.rs helper + Whisper model

The standalone helper is the public
[StyleTTS2.rs](https://github.com/jaygeesuckatgaming/StyleTTS2.rs) project
(GPL-3.0). It provides both StyleTTS2 speech and the Whisper transcription used
for microphone input and the **Transcribe** button.

### Install the helper

**Easiest:** in Audio Mixer PRO open **AI VOICE CHANGER** and click
**Install StyleTTS2.rs**. It downloads the latest `styletts2-rs.exe` from the
[StyleTTS2.rs releases](https://github.com/jaygeesuckatgaming/StyleTTS2.rs/releases)
and verifies its SHA-256 digest against the GitHub release metadata before
keeping it (the download is discarded on a mismatch or when no digest is
published). The file is saved to:

```text
%LOCALAPPDATA%\Audio Mixer PRO\styletts2\styletts2-rs.exe
```

and fills in the Helper exe path. If you use the AI Assistant in a separate
window, set its own **Helper exe (styletts2-rs)** field to the same file.

**Manual:** download `styletts2-rs.exe` from the releases page (use **v0.2.3 or
newer** — 0.2.3 adds `transcribe --wav` for the Transcribe button), copy it to
the path above, and use **Browse...** in the AI VOICE CHANGER or AI Assistant
settings. If the releases page does not yet list v0.2.3, build it from the
StyleTTS2.rs source (`cargo build --release -p styletts2-cli`) or use the
helper already installed under `%LOCALAPPDATA%\Audio Mixer PRO\styletts2\`.

Verify in PowerShell:

```powershell
& "$env:LOCALAPPDATA\Audio Mixer PRO\styletts2\styletts2-rs.exe" --version
# should print: styletts2-rs 0.2.3 (or newer)
```

### Whisper model

Whisper is needed for microphone transcription and the Transcribe button; it is
not needed for plain NeuTTS speaking.

- In **AI VOICE CHANGER**, click **Install Models**. This downloads Whisper
  base.en (~290 MB) and the StyleTTS2 LibriTTS voice model (~770 MB) into:
  ```text
  %LOCALAPPDATA%\Audio Mixer PRO\styletts2\models\whisper-base.en\
  %LOCALAPPDATA%\Audio Mixer PRO\styletts2\models\styletts2-libritts\
  ```
  It can be reused for both the AI VOICE CHANGER and AI Assistant. The button
  downloads both models even if you only need Whisper for NeuTTS.
- Set **Whisper model dir** (AI Assistant → *AI Assistant voice & microphone*,
  and AI VOICE CHANGER) to the `whisper-base.en` folder.

Whisper `whisper-base.en` (or another Whisper folder containing `config.json`,
`tokenizer.json`, `model.safetensors`) can also be copied there manually.

For StyleTTS2 voices you also need a **Reference voice WAV** and the
`styletts2-libritts` model dir; for NeuTTS those StyleTTS2 fields are unused.

---

## 2. NeuTTS Mini 1 (native, no Python)

NeuTTS is separate from StyleTTS2.rs. It needs **two things**: a native runtime
folder and a model GGUF folder.

### 2a. Native runtime files

Install this folder layout:

```text
%LOCALAPPDATA%\Audio Mixer PRO\neutts\
  neutts.dll
  neutts-data\
  voices\
    voices.json
    amelia.mtv
    oscar.mtv
    ... (all 22 stock voices)
  licenses\
```

The mixer also accepts the same `neutts\` folder beside
`audio_mixer_pro.exe` (or one folder above it), or a custom path in the
`NEUTTS_NATIVE_DIR` environment variable.

**Option A — from a machine with Python (build/setup machine only):**

```powershell
python -m pip install neutts==2.0.1
powershell -ExecutionPolicy Bypass -File tools\install-neutts-native.ps1
```

`tools\install-neutts-native.ps1` copies `neutts.dll`, `neutts-data\`,
`voices\` and the licence files from the installed package into the folder
above. End users do not need Python after this copy.

**Option B — manual copy, no Python:** download the official
`neutts-2.0.1-py3-none-win_amd64.whl` from
[PyPI](https://pypi.org/project/neutts/#files), open it as a ZIP archive, and
copy:

- `neutts\neutts.dll`
- `neutts\neutts-data\` (whole folder)
- `neutts\voices\` (all `.mtv` files + `voices.json`)

into `%LOCALAPPDATA%\Audio Mixer PRO\neutts\`. Include the licence files from
the wheel's `dist-info\licenses\` folder as well.

### 2b. NeuTTS model folder

The GGUF models are a separate download because they are gated on Hugging Face.
1. Accept the terms at
   [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1).
2. Create a read token at <https://huggingface.co/settings/tokens> and run
   `hf auth login` once (or set `$env:HF_TOKEN` for the download only).
3. Download to any folder, for example:
   ```powershell
   hf download neuphonic/neutts-mini-1 --local-dir C:\Users\You\neutts-models
   ```
4. The folder must contain at least:
   ```text
   neutts-backbone-q8_0.gguf      (required)
   neutts-decoder-q8_0.gguf       (required)
   neutts-voice-encoder-q8_0.gguf (only needed to clone from a WAV)
   japanese\                      (optional, Japanese voices only)
   ```

Do not paste a Hugging Face token into the mixer — it only needs the local
folder path.

### Configure in the mixer

Set **NeuTTS model dir** to your model folder:

- **AI Assistant** → **AI Assistant voice & microphone** → *Spoken replies (TTS)*
- **AI VOICE CHANGER** → *Voice changer engine* → NeuTTS

You should see:

- **NeuTTS native engine: installed (no Python needed).**
- **NeuTTS models: found.**

### Optional Python fallback

Only if the native runtime folder is missing, the mixer can fall back to the
Python bridge:

```powershell
python -m pip install neutts numpy soundfile sounddevice
```

Set **Python exe** to `python` (or the full `python.exe` path). This is not
needed or recommended when the native runtime is installed. The native engine
is CPU-only on Windows; keep the model folder and runtime separate from the
mixer installer.

### TinyASR models (for the TinyASR + NeuTTS live voice changer)

The **TinyASR + NeuTTS Mini 1** pipeline uses **TinyASR built into the mixer**
(vendored Apache-2.0 Rust code — nothing extra to compile or install) for live
microphone transcription, and NeuTTS (section 2 above) to speak the results.
It does **not** need StyleTTS2.rs, Whisper, or Python (when the native NeuTTS
runtime is installed).

1. Install the **NeuTTS native runtime** and **NeuTTS model folder** as described
   in **2a** and **2b** above, and set **NeuTTS model dir** on the AI VOICE tab.
2. Open a strip's **VOICE** button → **AI VOICE** tab and set the engine dropdown
   to **TinyASR + NeuTTS Mini 1**.
3. Click **Install TinyASR Models**. The mixer downloads about **34 MB**
   (`en-es-it-pt.tzf` TinyASR model + `silero_vad.onnx` Silero VAD) from the
   upstream TinyASR repository at a pinned commit into:

   ```text
   %LOCALAPPDATA%\Audio Mixer PRO\tinyasr\
   ```

   Downloads are **SHA-256 verified** before use. No Hugging Face token or login
   is needed for TinyASR models.
4. Adjust if desired:
   - **TinyASR model folder**: defaults to the folder above if left empty.
   - **Language**: `en` (default), `es`, `it` or `pt` (matching the bundled
     multilingual model).
   - **Threads**: CPU worker threads for the TinyASR listener.

While running, switching the engine dropdown to **Whisper + StyleTTS2** or
**TinyASR + NeuTTS Mini 1** stops the old pipeline and starts the new one
automatically. Only finalized end-of-turn transcripts are spoken (partial
transcripts are not).

---

## 3. OBS control (`obs-mcp`)

The AI Assistant can control OBS Studio through the separate
[royshil/obs-mcp](https://github.com/royshil/obs-mcp) server.

### Requirements

- **OBS Studio 31+**
- **Node.js 16+** (LTS recommended) with `npx` — <https://nodejs.org/>
- **OBS WebSocket server enabled**

Check Node in PowerShell:

```powershell
node --version
npx --version
```

### Enable OBS WebSocket

In OBS: **Tools → WebSocket Server Settings**

1. Tick **Enable WebSocket server**.
2. Note the **Server Port** (default `4455`) and **Server Password** (use the
   eye button to show/copy it, or set your own password).
3. Click **Apply** / **OK**.

### Connect the mixer

1. In Audio Mixer PRO open **MENU → AI Assistant...**.
2. Expand **OBS control (obs-mcp)**.
3. Tick **Use OBS control (obs-mcp)**.
4. **OBS WebSocket URL:** `ws://localhost:4455` (match OBS port).
5. **OBS WebSocket password:** paste the OBS password.
6. Click **Reconnect OBS MCP**.
7. Wait until the header/status shows **connected — 125 tools**.

The first connection runs `npx -y obs-mcp@1.1.0` (a pinned release; saved
settings using `obs-mcp@latest` are automatically pinned to the same version),
which downloads `obs-mcp` into the npm cache (internet needed once). Later
starts are faster. The assistant only receives the OBS tools when **Allow mixer
control** is also on.

Optional offline/local install: run `npm install -g obs-mcp` on the machine,
or clone the repo and `npm install && npm run build`; then open **obs-mcp
command / args (advanced)** and set, for example:

```text
Command: node
Args:    C:\path\to\obs-mcp\build\index.js
```

### Using it

Try:

- “List my OBS scenes and sources.”
- “Add a camera source and add a Render Delay filter to it.”
- “Set my webcam’s Render Delay to the measured OBS delay.”

For the last one, start the live **AI VOICE CHANGER** with native NeuTTS, speak
a phrase, and the assistant uses the internal `get_voice_sync` tool to read
the measured **Suggested OBS Render Delay** from the AI VOICE CHANGER window.

### Troubleshooting OBS MCP

| Message | Fix |
|---|---|
| `Password required for authentication but not provided` | Paste the OBS WebSocket password into the mixer’s **OBS WebSocket password** field and click **Reconnect OBS MCP**. |
| `OBS MCP disconnected` / WebSocket error | Make sure OBS Studio is running, **Tools → WebSocket Server Settings → Enable WebSocket server** is on, and the port matches. Click **Reconnect OBS MCP**. |
| `starting OBS MCP (npx.cmd): ...` | Install Node.js LTS and reopen the mixer; check `npx --version` works in a new terminal. |
| Tools not available to the model | Tick **Use OBS control (obs-mcp)** and **Allow mixer control**; wait for **connected — 125 tools** before sending a message. |

Your OBS password is stored only in your local
`%APPDATA%\Audio Mixer Pro\ai_assistant.json` and is not logged.

---

## Where files live (summary)

| Item | Default location |
|---|---|
| StyleTTS2.rs helper | `%LOCALAPPDATA%\Audio Mixer PRO\styletts2\styletts2-rs.exe` |
| Whisper / StyleTTS2 models | `%LOCALAPPDATA%\Audio Mixer PRO\styletts2\models\...` |
| NeuTTS native runtime | `%LOCALAPPDATA%\Audio Mixer PRO\neutts\` (or `neutts\` beside exe) |
| NeuTTS cloned voice cache | `%LOCALAPPDATA%\Audio Mixer PRO\neutts\cloned_voices\` |
| NeuTTS GGUF models | Any folder you choose (set **NeuTTS model dir**) |
| TinyASR models + Silero VAD | `%LOCALAPPDATA%\Audio Mixer PRO\tinyasr\` (or custom TinyASR model folder) |
| AI Assistant/OBS settings | `%APPDATA%\Audio Mixer Pro\ai_assistant.json` |
| AI VOICE CHANGER settings | `%APPDATA%\Audio Mixer Pro\ai_voice.json` |

## Licensing / redistribution

Except for the **TinyASR transcription engine** (which **is bundled** inside
Audio Mixer PRO under Apache-2.0; its copyright and licence text are in
`THIRD-PARTY-NOTICES.txt`), these add-ons are **not bundled** with Audio Mixer
PRO and keep their own licences: StyleTTS2.rs is GPL-3.0, obs-mcp is GPL-2.0,
Node.js is MIT, and NeuTTS Mini 1 and its voices/models are under the NeuTTS
Open License 1.1. Install them separately and keep their licence/notice files
with them.

See also: [NeuTTS native setup details](neutts-native.md) and
[MCP / AI Assistant reference](mcp.md).
