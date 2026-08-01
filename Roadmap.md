The README lists M1–M7 in one line each. This page is the version with **exit
criteria** — what has to be true to call a milestone done — and what each one
assumes the previous one delivered.

Version mapping and the branch/PR rules are in [[Working-Agreement]].

---

## Current position

**Pre-M1, and no longer blocked.** The `AudioFrame` contract was signed off on
2026-08-01 ([#2](https://github.com/roguen/holocron/issues/2) closed) — all nine §9
items are settled, including the two that were genuinely unresolved rather than
merely reversible.

**M1 is underway.** Landed through `v0.1.5`: a CMake + Ninja + MSVC build with vcpkg
manifest mode; a Catch2 suite of **39 cases and 52k assertions** green on Windows and
Linux; the `AudioSink` interface implementing the #1 decision with `NullSink` behind it;
`constexpr` band edges, which #15 decided but never landed; and **the spectral analysis
stage** (D-024 / #9), verified against synthetic signals rather than golden files nobody
has checked.

At `v0.1.6` the **analysis stage is complete**: adaptive-threshold onset detection with
monotonic counters, autocorrelation tempo bounded to a musically plausible range, a
phase-locked `beat_phase` that free-runs when confidence is lost, and BS.1770-4 loudness
via libebur128. **Every `AudioFrame` field is populated and tested** — 55 cases, 65.7k
assertions.

Still missing, and it is the whole audio path: no `main()`, no decoder, no real sink, no
triple buffer, no debug facet. Nothing plays audio and nothing draws.

Against M1's exit criteria, what is genuinely done is *"`AudioFrame` is fully populated;
no field is a stub"*. The headless-fixture criterion is close — the analysis is already
deterministic and chunk-invariant — but needs a decoder and a dump path before it can be
diffed against a golden file.

**M1 is unblocked.** All four blockers are resolved:

| | |
|---|---|
| [#1](https://github.com/roguen/holocron/issues/1) | **Decided: `AudioSink` is a pull/callback interface.** The blocking-write sketch is discarded — it cannot implement WASAPI exclusive mode, and wrapping it would have broken the constant-latency premise the analysis tap depends on. Also: latency is reported as a correlated (frame-position, timestamp) pair rather than a scalar, and `open()` returns an error enum rather than `bool`, because four distinct failure conditions are observable on this hardware. See O-001. |

| | |
|---|---|
| [#12](https://github.com/roguen/holocron/issues/12) | **Decided: OpenGL 4.5 core.** The macOS 4.1 cap left with the dev host; the rack GPU measured 4.6 core with DSA, compute, SSBO, `clip_control` and `KHR_debug` all present. |
| [#13](https://github.com/roguen/holocron/issues/13) | **Decided: MSVC + CMake + Ninja + vcpkg manifest mode** (D-023). The CMake target *layout* is still open, and `.gitignore` still needs reconciling to one strategy. |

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

- [ ] `--file path.flac` plays a local file end to end, bit-perfect at its native rate where the endpoint accepts it — see the §2 platform qualifier and [#32](https://github.com/roguen/holocron/issues/32)
- [ ] The `--file` path is permanent, not scaffolding — it is how every future crystal gets cut
- [ ] `AudioFrame` is fully populated; no field is a stub
- [ ] Analysis runs headless against a fixture and produces output diffable against a golden file
- [ ] Measured output latency, and a working manual trim in `gatekeeper.toml`
- [ ] The debug facet draws every field: FFT bars, waveform, onset flashes, numeric readout
- [ ] Zero allocation and zero locks in the audio callback, demonstrated not assumed
- [ ] At least two `AudioSink` implementations exist, to prove the interface is not WASAPI-shaped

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

## M5 · Plex → `v0.6.0`

**Exit criteria**

- [ ] Holocron appears as a cast target in the Plex mobile app and plays what is sent to it
- [ ] GDM discovery over UDP, plus the local HTTP server for playback and timeline subscription
- [ ] Streams and decodes lossless without transcoding
- [ ] Metadata and album art fetched and cached; cache path configurable and gitignored
- [ ] Palette extraction fills `TrackContext` — five swatches, primary and accent
- [ ] Filenames derived from track metadata are sanitized for Windows before they ever hit disk

**Assumes:** `TrackContext` is stable, and the palette contract holds — including
the fallback ramp when a track has no art.

> The Companion protocol is not formally documented. Consult `plex-mpv-shim` and
> `plex-media-player` as prior art rather than guessing at endpoints.

---

## M6 · On-screen UI → `v0.7.0`

**Exit criteria**

- [ ] Artists, albums, playlists, now playing — navigable by keyboard or HID remote
- [ ] Legible on a projector from a couch: this is the actual design constraint
- [ ] Deliberately sparse; the phone remains the primary interaction path
- [ ] An about panel surfacing `THIRD-PARTY-NOTICES.md`, since displaying copyright notices triggers the LGPL §6 credit duty

**Assumes:** M5 can enumerate a library.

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
