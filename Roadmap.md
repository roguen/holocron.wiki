The README lists M1–M7 in one line each. This page is the version with **exit
criteria** — what has to be true to call a milestone done — and what each one
assumes the previous one delivered.

Version mapping and the branch/PR rules are in [[Working-Agreement]].

---

## Current position

**`v0.1.16`. Holocron is a Plex cast target and it plays what it is sent.**

Confirmed on the phone 2026-08-04: it appears in Plexamp's device list, a play
command resolves against the media server, and a `PlaybackSession` starts from
the resulting URL. **241 tests**, green on Windows and Linux.

**What is deliberately NOT claimed: audible output from a real cast.** The cast
path has only been exercised with `--no-audio`; the file path is verified
bit-perfect, WASAPI exclusive, zero mid-track underruns. Closing that gap needs
the owner and a phone, and it tests three things at once — audio, a scrubber that
moves, and whether a queue advances.

**M1 and M2's plumbing are complete underneath it.** The contract is signed off
and every field populated; decode, analysis, the lock-free ring, the device, the
tap placed against the device clock, the window, crystals, hot reload and the
vault all exist and are tested. What M2 still owes is the **visual language**,
which is judgement and the owner's call — `crystals/pulse` is deliberately honest
rather than pretty, and it is contaminated as a judging surface by #94.

**M5 is where the work is**, out of order on purpose (D-029). What remains:

| | |
|---|---|
| `seekTo` | the only transport command not acted on. Deliberately not advertised, because `Decoder` cannot seek (#108) and a dead scrub bar is worse than no scrub bar |
| An artwork cache | art is fetched and decoded per track with no cache at all, so every track re-fetches its sleeve |
| Re-verification | queue advance, the queue-start fix and the palette against a real sleeve are all **implemented and unobserved** as of 2026-08-08 |

**Casting an album works and is audible.** Confirmed on the rack 2026-08-08:
bit-perfect through the Onkyo, a live scrubber in Plexamp, pause and both skip
directions driven from the phone.

**Open and deferred:** #94 (`beat_phase` phase varies >100 ms between tracks,
tagged `contract`), #108 (a start offset is reached by decoding and discarding
because `Decoder` has no seek), #116 (PNG art needs zlib, which the FFmpeg feature
list excludes), #11 (projectM, M4).

**The hard-won finding of M5 so far**, recorded as D-031: appearing in a cast
list takes four things and GDM is only the first. Plex Web cannot do multicast at
all, so a controller's device list is scoped to the *account*, not the LAN.

---

## M1 · Spine and audio → `v0.2.0`

The largest milestone by far, and the one most likely to sprawl. As written it is
**six subsystems with a circular dependency**: the debug facet is what proves the
analysis is correct, but it needs the window, the GL context and the compositor
path to draw anything, while the analysis needs the decoder and the sink to have
anything to analyze.

The way out is to break the circle with an offline path
([#3](https://github.com/roguen/holocron/issues/3)): decode → analyze → dump
`AudioFrame` to disk, with no window and no audio device. That makes the analysis
testable in CI, gives `tests/fixtures/` a purpose, and lets the numbers be trusted
*before* the renderer exists rather than because of it.

**Exit criteria**

- [x] `--file path.flac` plays a local file end to end, bit-perfect at its native rate where the endpoint accepts it — see the §2 platform qualifier and [#32](https://github.com/roguen/holocron/issues/32)
- [x] The `--file` path is permanent, not scaffolding — it is how every future crystal gets cut
- [x] `AudioFrame` is fully populated; no field is a stub
- [ ] Analysis runs headless against a fixture and produces output diffable against a golden file
- [x] Measured output latency, and a working manual trim in `gatekeeper.toml` -- *-90 ms, bracketed on the rack (D-028)*
- [x] The debug facet draws every field: FFT bars, waveform, onset flashes, numeric readout
- [ ] Zero allocation and zero locks in the audio callback, demonstrated not assumed
- [x] At least two `AudioSink` implementations exist, to prove the interface is not WASAPI-shaped

**Assumes:** nothing. This is the foundation.

---

## M2 · Crystals → `v0.3.0`

The milestone the whole project is really for. Success is measured by friction, not
features: **cutting a new crystal must be exactly two files dropped into the vault,
with no C++, no recompile, and no restart.**

**Exit criteria**

- [ ] `CrystalFacet` loads a `.frag` + `.toml` pair from the vault
- [ ] Manifest uniform binding resolves every `AudioFrame` and `TrackContext` field by name
- [ ] Per-uniform envelope overrides (`attack`, `decay`, `scale`, `mode = "accumulate"`) work
- [ ] Hot reload: saving the shader updates the running output, no restart
- [ ] A shader compile error shows on screen and does not take the app down
- [ ] Three visually distinct example crystals — geometric, feedback-based, particle-driven
- [ ] `docs/cutting-crystals.md`, written for someone who knows GLSL and nothing about this codebase
- [ ] Provenance keys reserved in the manifest schema ([#10](https://github.com/roguen/holocron/issues/10))

**Assumes:** M1's `AudioFrame` is real and trustworthy. A crystal authored against
wrong numbers is worse than no crystal, because it encodes the error.

---

## M3 · Compositor → `v0.4.0`

**Exit criteria**

- [ ] Facets render to their own FBO and composite in an ordered stack
- [ ] Blend modes: normal, add, screen, multiply, overlay, difference, alpha
- [ ] Opacity and blend parameters bindable to `AudioFrame` fields from the manifest
- [ ] Archives save and load a full stack; auto-advance on track change or timer, with crossfade
- [ ] Internal render resolution decoupled from output, with an upscale pass
- [ ] Final pass: bloom, chromatic aberration, grain, vignette, projector safe-area mask
- [ ] **The facet interface is expressible across a C ABI boundary** ([#11](https://github.com/roguen/holocron/issues/11)) — free now, expensive at M4

**Assumes:** M2 produced more than one thing worth layering.

---

## M4 · projectM → `v0.5.0`

**Exit criteria**

- [ ] libprojectM 4.x renders **to a texture**, not the default framebuffer, and composites like any other facet
- [ ] PCM fed from the ring buffer through its audio input API
- [ ] Preset selection, shuffle, lock and transition duration exposed as facet parameters
- [ ] Preset path is user-configurable and **separate from the vault**
- [ ] Dynamically linked, C API only, LGPL boundary intact
- [ ] `THIRD-PARTY-NOTICES.md` gains its libprojectM section ([#7](https://github.com/roguen/holocron/issues/7))
- [ ] A build with libprojectM absent still runs, one facet type short

**Assumes:** M3's compositor treats a facet as an opaque texture source, and the
GL profile chosen at [#12](https://github.com/roguen/holocron/issues/12) is one
libprojectM supports.

---

## M5 · Plex playback target → `v0.6.0`

**THE MILESTONE THAT MATTERS.** Confirmed as the primary use case on 2026-08-04:
the owner is in **Plexamp on a Pixel**, picks an album, and casts it to the
theater. Holocron is the thing he casts *to*. Everything before this is the
engine; this is what turns it from a thing you launch into a thing you cast to.

This page already described the cast-target model. The README and `CLAUDE.md` did
not — both said Holocron "browses Plex", which nobody wanted and which would have
meant building a worse Plexamp. Corrected in both.

**Started 2026-08-04**, and the riskiest half is answered. Discovery works: the
GDM announcement and the Companion `/resources` and timeline endpoints are in
(#102 / PR #103), verified on the rack with a real search answered from the LAN.
**Nothing plays over Plex yet** — every other `/player/...` path is logged and
acknowledged without acting, and the log is deliberate: the next deliverable gets
written against a transcript of what Plexamp actually sends rather than against
the prior art's account of it.

**Exit criteria**

- [x] Holocron appears as a cast target **in Plexamp on the phone** and plays what is sent to it -- *confirmed, and as of 2026-08-08 **audible on the rack from a real cast**, bit-perfect, with pause and both skip directions working from the phone*
- [x] GDM discovery over UDP, plus the local HTTP server for playback and timeline subscription — *discovery and the endpoint surface are done; every playback command is now acted on except `seekTo`*
- [x] Streams and decodes lossless without transcoding -- *FFmpeg opens the Plex URL directly over HTTPS; verified end to end on a 364-second track*
- [ ] Metadata and album art fetched and cached; cache path configurable and gitignored — *fetched and decoded 2026-08-08; **NOT cached**, so every track re-fetches its sleeve. Metadata is title/artist/album only — genre and year are not on a Plex `Track` element and would cost a second request per track*
- [x] Palette extraction fills `TrackContext` — five swatches, primary and accent — *D-032. Linear RGB, weighted so "dominant" is not "most common", accent chosen for contrast rather than by rank. **Not yet seen against a real sleeve on the rack.***
- [ ] Filenames derived from track metadata are sanitized for Windows before they ever hit disk — *nothing derived from metadata touches disk yet; blocked behind the cache above*

**Only `seekTo` is left of the transport surface**, and it is deliberately not
advertised in `controllable`: `Decoder` has no seek (#108), and a scrub bar that
does nothing is worse than one that is absent. Confirmed on the rack 2026-08-08 —
scrubbing in Plexamp sends `seekTo` and the player ignores it.

**Two bugs from the first full end-to-end cast, both fixed and neither yet
re-verified** (#114, #115). An album played one track and the executable quit,
because the render loop still carried the *one-file player's* exit condition — and
the auto-advance was gated on a transport state that nothing printed, so a shut
gate and an unnoticed track end produced identical logs. Separately, casting from
the middle of an album played track one, because the `playMedia` naming the tapped
track arrives *before* the `createPlayQueue` and no `skipTo` follows. That second
one is why no progress bar drew unless you started on track one: the controller was
following a track the player was not playing.

**Assumes:** `TrackContext` is stable, and the palette contract holds — including
the fallback ramp when a track has no art.

> The Companion protocol is not formally documented. Consult `plex-mpv-shim` and
> `plex-media-player` as prior art rather than guessing at endpoints.

---

## M6 · On-screen UI → `v0.7.0`

**Exit criteria**

- [ ] Now playing, and control of the facet stack — **not a library browser**
- [ ] Legible on a projector from a couch: this is the actual design constraint
- [ ] Deliberately sparse; the phone remains the primary interaction path
- [ ] An about panel surfacing `THIRD-PARTY-NOTICES.md`, since displaying copyright notices triggers the LGPL §6 credit duty

**Library browsing was removed from this milestone on 2026-08-04.** It used to
read "artists, albums, playlists, navigable by keyboard or HID remote". Plexamp
is a better browser than this project would build, it is the one already in use,
and it is where playback now starts. A second browser on the projector would be a
worse copy of the tool sitting in the owner's hand.

**Assumes:** M5 delivers a now-playing session to describe.

---

## M7 · eISCP receiver hook → `v0.8.0`

**Exit criteria**

- [ ] Onkyo eISCP over TCP 60128: power on, input select, listening mode
- [ ] Isolated and disable-able; a failure here never blocks playback
- [ ] Generalized as a run-on-start/stop facility, so a Home Assistant webhook can replace it without touching anything else

**Assumes:** nothing. Deliberately last and deliberately optional — it exists
because LPCM will not auto-select a listening mode the way a compressed bitstream
does. See [[Theater-and-Signal-Chain]].

---

## M8 · Android TV → `v0.9.0`

**Possible, not committed.** Holocron on the **NVIDIA Shield Android TV Pro**, so
the theater does not need the PC powered on.

**Exit criteria**

- [ ] Runs on the Shield as a Plex cast target, playing and drawing
- [ ] Crystals from the vault render unchanged, or the format's ES differences are documented
- [ ] Audio out at native rate without resampling by the OS

**Why it is after M5 and not instead of it.** The Plex Companion work is pure
networking — GDM on UDP 32410–32414, capability advertisement, an HTTP endpoint —
and **ports to Android unchanged**. The platform layer does not port at all: NDK
build, OpenGL **ES** rather than 4.5 core, and a different audio backend. Doing
the protocol on Windows first de-risks the unknown half without simultaneously
fighting a new platform, and the PC already drives the same Onkyo and the same
projector, so the whole use case works end to end before any porting begins.

**What ports and what does not.** The `AudioFrame` contract, the analysis stage,
the crystal format, the vault, hot reload and all of M5 carry over. `WasapiSink`,
the GL 4.5 core window and the CMake/vcpkg build do not.

**The ES question is the real unknown.** Crystals are `#version 450 core` GLSL
with no precision qualifiers. GLSL ES needs both changed. Whether that is a shim
at load time or a vault-wide edit is undecided, and it is the one thing here that
could reach back into the crystal format — which is why it is written down now
rather than discovered later.

**Assumes:** M5 is done, and M2's visual language is settled enough that a
vault-wide GLSL change would not be rewriting crystals nobody had committed to.

---

## `v1.0.0`

Not a milestone. It is the first build that **plays music and draws the visuals, on
the real hardware, in the theater**, without anything that needs explaining away.

---

## Deliberately out of scope

Not being built — but the facet abstraction and `AudioFrame` must be able to absorb
them without redesign, which is the actual constraint:

- Video facet (FFmpeg is already a dependency, so decoding to a GL texture should be nearly free)
- Image/slideshow facet with Ken Burns motion and beat-synced transitions
- Multichannel LPCM with per-channel analysis
- Home Assistant integration for archive triggering and lighting
- MIDI or DMX output driven from `AudioFrame`, for room lighting
