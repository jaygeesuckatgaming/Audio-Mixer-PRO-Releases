# Audio dropouts that start after a couple of hours? Check your virtual camera driver

I spent an evening debugging my own audio mixer for clicks, crackles and dropped
syllables. The mixer was innocent. The culprit was a 6.4 ms DPC coming from a
virtual camera driver that came along with a capture-card vendor's software.

If you stream with a USB audio interface, a virtual mixer, or anything that
promises low-latency audio, this is worth ten minutes of checking.

## The symptom

Audio was fine for the first hour or two of a session, then started ticking. Not
constantly — a burst every so often, worse when I opened a browser tab, started an
OBS recording, or did anything at all. Classic "my PC can't handle audio" behaviour,
except:

- the CPU was at 17 % of 12 cores,
- the audio thread's own work was using 0.6 ms of a 5.3 ms budget,
- and a restart made it perfect again for another couple of hours.

That combination — idle CPU, cheap DSP, cured by a reboot — says the audio thread
is not being *scheduled* in time. Something is holding the CPU above it.

## What was actually happening

A **DPC** (Deferred Procedure Call) is kernel work that runs at a priority above
every user-mode thread. When a driver's DPC runs long, nothing else on that core
runs, including your audio thread. Its buffer then drains and you hear it.

LatencyMon, 27 seconds after starting it:

```
Highest measured interrupt to process latency: 8082.50 µs
Highest reported DPC routine execution time:    6430.06 µs
    (ElgatoVirtualCamera.sys - Elgato Virtual Camera)
```

6.4 milliseconds in a single DPC, and the audio thread was being woken 5–9 ms late
about forty times a second. Those numbers are the same size, which is not a
coincidence.

## The trap: averages hide this

System-wide "DPC time" on the same machine was **2.2 %**, which looks fine. A 6.4 ms
spike that happens occasionally disappears completely into an average.

Judge by the **maximum per driver**, which is what LatencyMon's Drivers tab reports.
Anything over roughly half a millisecond deserves a look; several milliseconds is a
guaranteed dropout.

The other trap is that the driver is resident whenever the vendor's service is
running, so the problem appears the first time something actually *uses* the virtual
camera — which is why it looked like "my machine gets worse over time" instead of
"this driver is broken".

## The fix

In an **administrator** PowerShell:

```powershell
sc.exe config ElgatoVirtualCamera start= disabled
sc.exe stop ElgatoVirtualCamera      # may fail with error 1052; harmless
```

Then **restart Windows**, and confirm:

```powershell
sc.exe query ElgatoVirtualCamera     # STATE : 1  STOPPED
```

For reference, `pnputil /disable-device "ROOT\MEDIA\0001"` does **not** work for
this device — it is a root-enumerated MEDIA device and the command returns "not
supported on this OS product".

To undo it:

```powershell
sc.exe config ElgatoVirtualCamera start= demand
```

Measured effect on the audio thread:

| | driver loaded | driver disabled |
|---|---:|---:|
| audio thread wake, worst | 5–9 ms, ~40/s | **0.7–1.7 ms, 0** |
| total DPC time (system) | 2.20 % | **0.93 %** |

**The trade-off:** "Elgato Virtual Camera" disappears as a source in OBS, Teams,
Discord and Zoom. Add your camera directly instead, or keep the virtual camera and
accept the dropouts until the driver is fixed.

**What it does not touch:** this is `ElgatoVirtualCamera.sys`, not
`ElgatoUsbAudio`. Wave Link's audio endpoints — System, Stream Mix, Chat Mix — are
unaffected. If your goal is audio, you are disabling the camera half only.

**Not everyone will have this.** It depends on the driver version and on whether
the virtual camera is in use. The test is not "do I own Elgato hardware", it is
"does LatencyMon name that driver".

## How to check your own machine

1. Install **LatencyMon** (free, from Resplendence). It is portable and installs no
   driver of its own.
2. Reproduce the problem — leave your audio running, open a browser, start a
   recording.
3. Let it sample for a minute or two, then read:
   - **Highest DPC routine execution time** — the name in brackets is your culprit.
   - **Highest measured interrupt to process latency** — same scale.
   - **Drivers tab**, sorted by highest execution time.

If it is not the virtual camera, it will be something else on that list. On a typical
streaming PC the usual suspects are:

| driver | usually means |
|---|---|
| `ElgatoVirtualCamera.sys` | Elgato Camera Hub / Wave Link virtual camera |
| `nvlddmkm.sys` | NVIDIA GPU driver, often alongside OBS or a GPU capture hook |
| `ndis.sys` | network stack — usually the adapter driver version |
| `usbxhci.sys` | USB controller, often a hub or a device in a bad state |
| `RTKVHD64.sys` | Realtek audio |
| `Wdf01000.sys` | the framework other drivers run through — the messenger, not the cause |

## Two things to do differently from me

**Capture before you reboot.** A restart unloads the offending driver and takes the
evidence with it. I rebooted twice and lost the answer both times. Run LatencyMon
first, note the driver name, *then* reboot.

**Do not "optimise" MMCSS priorities.** While chasing this I found guides saying to
set the `Pro Audio` task `Priority` to 26 in the registry. Do not. That value is an
index from 1 to 8, and 26 makes Windows reject the task entirely — it gets dropped
at boot and every audio app that asks for it is refused from then on. The Windows
defaults are `Priority` 1, `Scheduling Category` High for Pro Audio, and they are
correct as shipped.

---

If this saves someone an evening, good. If you have the same driver and it *is* not
causing problems for you, that is useful to know too — the more data points, the
easier it is for the vendor to find the condition that triggers it.
