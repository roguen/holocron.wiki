> **Scope.** This page describes the physical system Holocron was designed for. None
> of it is implemented — see [Current status](https://github.com/roguen/holocron#current-status).
> It is written down because it is the kind of context that is obvious to the person
> standing in the room and completely invisible six months later, and because several
> decisions in the code only make sense once you know what is on the other end of the
> cable.

---

## The room, in one diagram

```mermaid
flowchart LR
    NAS["QNAP NAS<br/>Plex Media Server<br/>mostly FLAC / ALAC, some lossy"]
    PC["Holocron PC<br/>x86-64 + Radeon RX 6800<br/>Windows 10 Pro, in the rack"]
    AVR["Onkyo TX-RZ720<br/>AV receiver"]
    PROJ["Projector"]
    SPK["Speakers"]

    SHIELD["NVIDIA Shield<br/>Android TV Pro<br/><i>the M8 target</i>"]

    NAS -->|"LAN — HTTP, still-encoded file (M5)"| PC
    NAS -.->|"LAN (M8)"| SHIELD
    PC -->|"HDMI — LPCM audio + rendered video"| AVR
    SHIELD -.->|"HDMI — a DIFFERENT input, the SAME receiver"| AVR
    AVR -->|"HDMI Monitor Out — video"| PROJ
    AVR -->|"amplified analogue"| SPK
    PC -.->|"eISCP, TCP 60128 (M7)"| AVR
```

**The Shield is drawn in because it changes only one box of the four**, and that
matters more than it looks — see [the trim's two halves](#the-trim-has-two-halves-and-the-shield-changes-only-one-of-them).

One HDMI cable leaves the PC carrying both halves of the experience: the rendered
facet stack as video, and the decoded track as LPCM audio. The receiver splits them
back apart — audio to the amplifier section and the speakers, video straight back out
of Monitor Out to the projector. The dotted line is the only control path, and it is
optional.

Inside the PC, the shape is the one already drawn in
[`docs/audio-frame.md` §1](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md),
redrawn here with the wall at the right-hand edge:

```
 network              decode              output                 the room
 ───────              ──────              ──────                 ────────
 Plex ──► encoded ──► FFmpeg ──► ring ──► AudioSink ──► HDMI ──► AVR ──► speakers
          bytes                  buffer   (native rate,
                                   │       bit-perfect)
                                   │
                                   └─tap──► analysis ──► AudioFrame ──► GL ──► HDMI ──► AVR ──► projector
                                     ▲     (fixed 48 kHz, 93.75 Hz)
                                     │
                            playback point minus
                              device latency
```

The tap is the whole point of owning the player, and everything below is an
explanation of why there is no way to get that tap without owning the player.

---

## What each box does

| Box | Role | Milestone that touches it |
|---|---|---|
| **QNAP NAS** | Stores the library and runs Plex Media Server. Holocron talks to it over the LAN and never touches the filesystem directly. | M5 |
| **Holocron PC** | Dedicated x86-64 machine (i3-9100F, 16 GB, Radeon RX 6800) running **Windows 10 Pro** — see D-022. Browses Plex, fetches the encoded file, decodes it with FFmpeg, plays it, analyses it, and renders from it. One process owns the whole path. | M1, M5 |
| **Onkyo TX-RZ720** | Receives one HDMI stream. Amplifies the audio to the speakers. Passes the video through to Monitor Out. Also the target of the optional control channel. | M7 |
| **Projector** | Fed from the receiver's Monitor Out, not from the PC. It never sees the PC directly. | — |

Two properties of the receiver drive the entire architecture, and they are worth
stating as properties rather than as complaints, because they are normal AV receiver
behaviour and are not going to change:

1. **It decodes compressed audio internally.** That is what it is for.
2. **It passes video only from the currently selected input.** Also what it is for.

---

## Why the app has to be the player

This was evaluated and settled before any code was written. The obvious alternative —
a small visualizer box that listens to whatever the theatre is already playing — does
not work here, for two independent reasons. Either one alone would be fatal.

### There is nothing to capture

In the theatre as it stands, every normal source *bitstreams* compressed audio to the
receiver: Dolby, DTS, or a compressed stereo format, handed over as an encoded
bitstream that the receiver decodes with its own DSP. Decoded PCM samples exist only
inside the receiver, downstream of anything a computer on the LAN could reach.

There is consequently no loopback device to capture, because there is nothing on it.
A visualizer box plugged into that chain would find silence. This is not a driver
problem or a routing problem that a better capture card fixes; the samples are not in
the building's digital path at all until they are already inside the amplifier.

### The receiver shows video only from the selected input

Suppose the capture problem were solved anyway. A second box playing audio and a first
box rendering visuals means two HDMI inputs active at once — and the receiver will only
show you the video from the input it is currently switched to. Selecting the visualizer's
input to see the picture deselects the player's input. There is no split-brain mode.

Local decode collapses both problems into nothing. One input, one box, one stream that
already contains the picture and the sound.

### Owning the clock makes sync structural rather than heuristic

A visualizer listening to someone else's output is always estimating the offset between
what it hears and what the listener hears, and it re-estimates it per source, per format,
per session. When the same process decodes, plays, and analyses, the analysis tap is
placed at *the playback point minus the output device's latency* — one measured offset
for the whole system, trimmed once in `gatekeeper.toml`. That is the premise the whole
`AudioFrame` design rests on, and it is only available to the process that owns the
output device.

### The trim has two halves, and the Shield changes only one of them

Noted by the owner 2026-08-09, and it is the most useful thing anyone has said
about M8's risk.

**Both sources go through the same receiver to the same projector, over HDMI. Only
the source box differs — a different input on the same Onkyo.**

That matters because the trim is a *difference*, not a latency:

```
trim = audio latency after the device clock  −  display latency
```

The display half is receiver processing plus projector processing, and **it is
entirely downstream of the input selector**. Swapping the PC for a Shield does not
touch it, and that half is the dominant one: the BenQ TK800's rated input lag is
44 ms and the real figure is about double.

**The rack reads −30, measured 2026-08-10 at 4K 60 Hz RGB 8-bit.** It read −90
until the projector evening changed the link from 4K 29 Hz RGB 10-bit, and that
60 ms move is the whole reason the format caveat below is load-bearing rather
than a footnote. Both numbers were right for the link they were measured on.

So at M8:

- **Do not throw the trim away and start from nothing.** −30 ms is the right
  starting point, not a PC-specific number — provided the Shield negotiates the
  same 4K 60 Hz 8-bit link. If it does not, the display half is not shared and
  none of this argument applies.
- **Re-measure because the audio half changed** — WASAPI exclusive mode at a
  160-frame period becomes whatever Android's audio path does, and that is the
  only term in the subtraction that should have moved.
- **Treat a large departure from −30 as evidence about the Shield's audio
  latency** rather than as a fresh calibration. If it comes back at, say, −80,
  that is a claim that the Shield's output path sits ~50 ms further behind its
  own clock than WASAPI does — a specific, checkable statement rather than a
  mystery.

The 4K 29 Hz breakdown that used to sit here — roughly −88 ms of the −90 being
display — was derived from the rated-lag arithmetic at that link and is not
carried forward. The 60 ms move was only partly accounted for (two refreshes of
present pipeline went from 69 ms to 33 ms, about 36 ms of it) and **the remainder
was never separately measured**, so there is no honest split to quote at the
current format. See D-061 and D-064.

Two caveats worth keeping, because neither is settled:

- The receiver *can* apply different processing per input — lip-sync offsets are
  usually per-input on Onkyo, and a listening mode is sticky per input (see
  [LPCM over HDMI](#lpcm-over-hdmi-and-why-m7-exists)). Direct on both inputs is
  the assumption; it has not been verified that they are configured identically.
- 4K/HDR handling can differ by input if the two boxes negotiate different
  formats, and the projector's processing is format-dependent. Same resolution
  and same colour depth on both, or the display half is not actually shared.

Both are checkable in the receiver's menus in a couple of minutes, and both are
worth checking *before* re-measuring at M8 rather than after — a per-input
lip-sync offset nobody knew about would otherwise show up as an inexplicable trim.

### Nothing is given up on fidelity

Decoded FLAC sent as LPCM over HDMI is bit-identical to what the receiver would have
produced by decoding the FLAC itself. The bits arriving at the DAC are the same bits.
What changes is only *where* the decode happens — and moving it to the PC is what makes
the samples reachable.

---

## LPCM over HDMI, and why M7 exists

There is one real cost to sending LPCM instead of a compressed bitstream, and it is
ergonomic rather than sonic.

When a receiver is handed a compressed bitstream, the stream announces itself. A Dolby
or DTS stream carries format and channel metadata, and the receiver reacts: it picks a
decoder, selects a matching listening mode, and lights up the speakers the stream says
to use. The user does nothing.

LPCM announces almost nothing. It is a channel count, a sample rate, and a word length.
A stereo LPCM stream is stereo — the receiver has no format flag to act on, so it falls
back to whatever listening mode is currently sticky for that input, which may be
"Stereo", may be some upmixer left on from last time, and may not be what you want in a
theatre with a full speaker set. This is worth internalising: **LPCM will not
auto-select a listening mode the way a bitstream does.**

**M7 is the answer to that.** The TX-RZ720 speaks eISCP — Onkyo/Integra Serial Control
Protocol over Ethernet, TCP port 60128 — so Holocron can, on start, tell the receiver to
power on, select its input, and set a listening mode, then get out of the way. The
command families involved are the familiar ISCP set (power, input selector, listening
mode, master volume); the exact codes and, in particular, *which listening-mode values a
given model and firmware accepts* vary, so that has to be confirmed against the model's
own command list rather than assumed from another Onkyo.

Three design constraints for M7, all of which follow from it being a convenience layer:

- **It must be optional.** Holocron has to work correctly with the receiver driven
  entirely by its own remote. eISCP off is a supported configuration.
- **It must fail soft.** Receiver asleep, cable out, port refused, firmware changed —
  none of that may stop playback. Log it and continue.
- **It is unauthenticated LAN control.** Anything on the network segment can send the
  same commands. That is a property of the protocol, not something Holocron introduces,
  but it belongs in the notes.

There is also a second, less obvious argument for M7, developed under
[Latency](#latency-is-a-property-of-this-chain-not-of-the-sink) below.

---

## Sample rates, and why the device is reconfigured on track change

The library is mostly lossless rips and downloads, which in practice means six rates
across two families that share no integer relationship:

| Rate | Family | Typical source |
|---|---|---|
| 44.1 kHz | 44.1 | CD rips — the bulk of the library |
| 48 kHz | 48 | video-adjacent material, some downloads |
| 88.2 kHz | 44.1 | hi-res downloads mastered from 44.1-family work |
| 96 kHz | 48 | the most common hi-res download rate |
| 176.4 kHz | 44.1 | hi-res, less common |
| 192 kHz | 48 | hi-res, less common |

The output policy is *bit-perfect at the file's native rate* — the device is opened at
whatever the track is, and no sample rate conversion happens on the output path
([`audio-frame.md` §2](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md)).
A 44.1 kHz rip goes out at 44.1 kHz.

That is why **the output device is reconfigured whenever the next track's rate differs
from the current one**: drain, close, reopen at the new rate. The alternative — pick one
output rate and resample everything to it — would put a sample rate converter in front
of the majority of the library, since a 44.1-family file cannot be turned into a
48-family one by any cheap integer operation. The whole point of local decode is that
the bits reaching the DAC are the original bits.

The cost is real and should be expected, not debugged:

- Reopening at a new rate changes the HDMI audio format, and the receiver re-locks. A
  brief mute across the transition is normal receiver behaviour.
- **Gapless playback across a rate change is therefore not free.** Gapless *within* a
  rate is achievable; a playlist that alternates 44.1 and 96 will gap at every boundary.
  A reasonable mitigation is to order queues by rate where the user has not asked for a
  specific order, and to offer a "fixed output rate" mode in `gatekeeper.toml` for people
  who would rather have seamless transitions than bit-exactness. That mode is **not
  decided** — it is written here because the same switch also covers the Windows problem
  below, which makes it better value than it looks.

### The Windows wrinkle — now the live problem, not a future one

**Windows is the platform (D-022), so this is the output policy's actual constraint.**

Some Windows HDMI and onboard endpoints refuse rates in exclusive mode. Where an
endpoint refuses the file's native rate, the unconditional bit-perfect-at-native-rate
promise is **not keepable**: the choices are shared mode, or resampling and no longer
calling it bit-perfect. That choice is open as
[#32](https://github.com/roguen/holocron/issues/32) / O-003.

Measured on this machine, and narrower than the original prediction: on the
`Realtek Digital Output` endpoint, **44.1, 48, 96 and 192 kHz are accepted while 88.2
and 176.4 are refused.** So CD rips — the bulk of the library — play bit-perfect, and
it is the 44.1-*family* hi-res rates that fall back.

**That endpoint is not in the signal chain.** The theater HDMI path could not be probed
at all: every rate returned `AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED`, because exclusive
mode is disabled on that endpoint. Do not generalise the numbers above to the Onkyo.

### What this does *not* affect

Nothing above reaches the visuals. The analysis tap is resampled to a fixed 48 kHz
regardless of the file, so a crystal behaves identically on a CD rip and a 192 kHz
master, and `AudioFrame::sample_rate` reports the source rate **for display only**. If
you find yourself using `sample_rate` to interpret an array, that is a bug — the
constants (`kAnalysisRate`, `kBinHz`, `kFrameRateHz`) are the ones that describe the
data.

### DSD

The media patterns in `.gitattributes` and `.gitignore` include `.dsf` and `.dff`
because they are formats that could land in the tree, not because a DSD path is planned.
HDMI LPCM carries PCM; anything DSD would have to be converted on the way through. Out
of scope until someone actually has such a file.

---

## Latency is a property of this chain, not of the sink

`docs/audio-frame.md` §1 treats output device latency as a measurable constant, reported
by the driver and hand-trimmed once in `gatekeeper.toml`. In this room that constant is
carrying more than the driver knows about:

- **The sink can measure its own part.** Buffer depth plus HDMI transport is what
  `IAudioClient::GetStreamLatency` and `IAudioClock::GetPosition` report, and on a
  pull/callback interface it is a stable number. Measured here: both active endpoints
  give a 10 ms default and 3 ms minimum device period.
- **The receiver's DSP delay is invisible to it.** Whatever processing the receiver does
  between HDMI input and speaker output is downstream of everything the PC can see. It
  is real, it is tens of milliseconds in the wrong listening mode, and no API on the PC
  will tell you about it.
- **The video path has its own delay, pointing the other way.** The picture also goes
  through the receiver and then through a projector, and projector input lag is
  substantial. What the trim in `gatekeeper.toml` really expresses is the *net* offset
  between what is heard and what is seen.

Two consequences worth holding on to:

1. **The trim is tuned by eye in the room, not computed.** It is a single number that
   absorbs several delays nobody can enumerate, which is exactly why it is a config knob
   and not a constant in the source.
2. **The trim is only stable if the receiver's configuration is stable.** Listening mode
   and any A/V sync offset on the receiver change the delay. A receiver left on whatever
   mode the last source selected will therefore appear to make Holocron's sync drift
   between sessions — with no change on the PC side at all. Pinning the listening mode
   at start is what makes one trimmed number keep meaning the same thing tomorrow. That
   is the second argument for M7, and it is a correctness argument rather than a
   convenience one.

This also reinforces the finding recorded in the README about the shape of `AudioSink`:
a push interface with an interposed ring buffer makes the sink's own contribution
*variable*, and no hand-trim can cancel a delay that moves.

---

## Stereo now, multichannel later

**Stereo LPCM 2.0 is the target for M1 and for the foreseeable milestones.** It is what
the analysis contract is built around, it is what the library overwhelmingly contains,
and it is the configuration least likely to run into an EDID limit.

Multichannel LPCM over HDMI — 5.1 or 7.1 as 6 or 8 channels of PCM — is a later
possibility, and it has consequences beyond opening the device with more channels:

- **The contract has no channel count.** `AudioFrame` carries `sample_rate` and a stereo
  pair (`rms_left`, `rms_right`, `stereo_correlation`, `stereo_width`) plus a mono-sum
  waveform. There is no `channels` field. A multichannel path therefore has to decide
  what the analysis tap *sees* — almost certainly a defined downmix, so that a crystal
  written against `stereo_width` keeps meaning something — and that decision has to be
  made deliberately, because **adding fields to `AudioFrame` is safe and changing the
  meaning of existing ones is not**.
- **Multichannel and high rates compete for HDMI bandwidth.** Eight channels at the top
  rates is the demanding corner of the spec and is exactly where a sink is most likely to
  advertise a lower limit. Read the limit rather than assume it.
- **The receiver can already spread stereo across every speaker** using its own
  upmixers. That is a listening-mode choice, entirely independent of how many channels
  Holocron sends, and for a stereo music library it is frequently the better answer than
  actually sourcing multichannel content. Worth trying before building anything.

---

## What still has to be verified against the real hardware

Someone has now sat down at the rack machine (2026-08-01). Confirmed there: the GPU
exposes GL 4.6 core, the connected display's EDID reads **`ONK` / `AV Receiver`**, and
the HDMI audio endpoint is present and is the system default.

**Most of this list is still unverified**, because exclusive mode is disabled on the
theater endpoint and every rate probe against it returned
`AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED`. Enabling that checkbox is the prerequisite for
the first item.

- **Which LPCM rates and channel counts the receiver actually advertises.** The sink
  publishes this in its EDID. On Windows, query it with
  `IAudioClient::IsFormatSupported` in `AUDCLNT_SHAREMODE_EXCLUSIVE` against the HDMI
  endpoint, one `WAVEFORMATEXTENSIBLE` per candidate rate — the same method that
  produced the numbers in the Windows-wrinkle section above, **which came from the
  S/PDIF endpoint and not from this one.** Nothing whatsoever is yet known about what
  the Onkyo accepts: every rate probed against the HDMI endpoint returned
  `AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED`. Enable the exclusive-mode policy, re-run the
  matrix, and only then decide whether the bit-perfect policy holds across the
  library. Do not assume 176.4 or 192 kHz stereo are accepted — on the one endpoint
  ever measured here, 176.4 was **refused**.
- **The receiver must be on, and on the right input, for its EDID to be the one the PC
  sees.** A rack machine that boots before the receiver may come up believing its only
  option is 2-channel 48 kHz. This interacts directly with M7: powering on and selecting
  the input may need to happen *before* the audio device is opened, not after.
- **What happens when the receiver is switched to another input mid-playback.** Hotplug
  and EDID changes can make the audio device reconfigure or disappear underneath a
  running stream. Decide whether that is recoverable or fatal.
- **The measured round trip**, so the `gatekeeper.toml` trim starts from a real number.
- **Which listening modes are worth pinning**, and what each one does to the delay —
  which is what makes the trim stable.

---

## Where this shows up in the code

Nothing here is implemented; the repository is pre-M1 and contains a contract, its
reasoning, and repository hygiene. The chain above is the reason for several things that
will otherwise look arbitrary when they land:

| In the code | Because of |
|---|---|
| `AudioSink` owning device enumeration, format negotiation, and latency reporting rather than assuming WASAPI | reopening at six different rates against a sink whose limits are discovered, not assumed — and on this machine two of the six are refused |
| The latency trim in `gatekeeper.toml` | delays in the receiver and projector that no API on the PC exposes |
| The fixed 48 kHz analysis tap | six output rates that must not change how a crystal behaves |
| `AudioFrame::sample_rate` being display-only | the same |
| M7 existing at all | LPCM carrying no format flag for the receiver to act on, and a trim that only stays valid if the listening mode does |

**Related:** [Preset-Packs](Preset-Packs) ·
[`docs/audio-frame.md`](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md)

> Onkyo and Integra are trademarks of their respective owners. Plex is a trademark of
> Plex GmbH. Holocron is an independent project and is not affiliated with, endorsed by,
> or sponsored by any of them.
