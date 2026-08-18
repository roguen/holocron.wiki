Why Holocron is built the way it is. Every entry here was argued out once; this page
exists so it does not have to be argued out again from a blank slate.

**How to use this log.** Entries are append-only. An `Accepted` entry is never edited to
say something different — it is marked `Superseded` and a new entry replaces it, with a
pointer in both directions. That is the same rule the `AudioFrame` contract itself runs
on, for the same reason: silently rewriting a decision destroys the record of why the
old one looked right at the time.

**Statuses**

| Status | Meaning |
|---|---|
| **Accepted** | Decided. Change it only through a new entry that supersedes it. |
| **Open** | Genuinely undecided. Named here so it does not get decided by accident. |
| **Superseded** | Was accepted, has been replaced. Kept for the reasoning. |

[`docs/audio-frame.md`](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md)
§9 listed **nine** items for contract sign-off
([#2](https://github.com/roguen/holocron/issues/2), **closed 2026-08-01**). They split
into two kinds.

The first seven (D-004 through D-009, plus the counters in D-005) are recorded here as
**Accepted**, because that is what the code does and what a reader should assume — but
each was a one-line change then and a vault-wide migration after the first crystals
ship. Those carry a **Sign-off** line.

The last two were **genuinely unresolved** and had no answer in the code at all —
O-004 and O-005 below. They were found during the sign-off review, not designed in.
**Both were signed off on 2026-08-01 (session 2)** and now carry Decisions; see
O-004 and O-005 for what was chosen and what it costs.

M1 does not start until all nine are settled. Seven of the nine are the Accepted
entries above, which stand unless overturned; the two that were open are now closed.

---

## Index

| ID | Decision | Status |
|---|---|---|
| [D-001](#d-001-holocron-is-the-player-rather-than-a-capture-based-visualizer) | Holocron is the player rather than a capture-based visualizer | Accepted |
| [D-002](#d-002-audioframe-is-one-frozen-contract-with-an-add-only-rule) | AudioFrame is one frozen contract with an add-only rule | Accepted |
| [D-003](#d-003-trackcontext-is-a-separate-struct-from-audioframe) | TrackContext is a separate struct from AudioFrame | Accepted |
| [D-004](#d-004-analysis-runs-at-a-fixed-48-khz-regardless-of-file-rate) | Analysis runs at a fixed 48 kHz regardless of file rate | Accepted |
| [D-005](#d-005-discrete-events-are-monotonic-counters-rather-than-booleans) | Discrete events are monotonic counters rather than booleans | Accepted |
| [D-006](#d-006-spectral-centroid-and-rolloff-are-normalized-rather-than-in-hz) | Spectral centroid and rolloff are normalized rather than in Hz | Accepted |
| [D-007](#d-007-loudness_short-stays-in-lufs) | `loudness_short` stays in LUFS | Accepted |
| [D-008](#d-008-kfftsize-stays-at-2048-and-bands-0-to-6-stay-correlated) | kFftSize stays at 2048 and bands 0 to 6 stay correlated | Accepted |
| [D-009](#d-009-texturehandle-is-uint32_t-rather-than-gluint) | TextureHandle is `uint32_t` rather than `GLuint` | Accepted |
| [D-010](#d-010-holocron-is-licensed-gpl-30-or-later) | Holocron is licensed GPL-3.0-or-later | Accepted |
| [D-011](#d-011-permissive-only-fft-and-loudness-libraries) | Permissive-only FFT and loudness libraries | **Superseded by D-010** |
| [D-012](#d-012-libprojectm-is-linked-dynamically-through-its-c-api) | libprojectM is linked dynamically through its C API | Accepted |
| [D-013](#d-013-milkdrop-preset-packs-are-not-vendored) | MilkDrop preset packs are not vendored | Accepted |
| [D-014](#d-014-vault-crystals-must-be-original-or-gpl-compatible) | Vault crystals must be original or GPL-compatible | Accepted |
| [D-015](#d-015-gitattributes-binary-patterns-are-written-in-character-class-form) | `.gitattributes` binary patterns are written in character-class form | Accepted |
| [D-016](#d-016-gitignore-rules-are-anchored-and-the-msvc-configuration-block-is-deleted) | `.gitignore` rules are anchored and the MSVC block is deleted | Accepted |
| [D-017](#d-017-ci-runs-on-linux-from-before-there-is-a-build-system) | CI runs on Linux from before there is a build system | Accepted |
| [D-018](#d-018-headers-are-verified-through-an-including-tu-and-a-pinned-sizeof) | Headers are verified through an including TU and a pinned sizeof | Accepted |
| [D-019](#d-019-a-real-gatekeepertoml-is-never-committed) | A real `gatekeeper.toml` is never committed | Accepted |
| [D-020](#d-020-commits-use-the-github-noreply-identity) | Commits use the GitHub noreply identity | Accepted |
| [D-021](#d-021-receiver-control-over-eiscp-is-an-optional-m7-hook) | Receiver control over eISCP is an optional M7 hook | Accepted |
| [D-022](#d-022-the-rack-machine-runs-windows-and-windows-is-the-target) | The rack machine runs Windows, and Windows is the target | Accepted |
| [D-023](#d-023-build-system-is-cmake--ninja--msvc-dependencies-via-vcpkg-manifest-mode) | Build system is CMake + Ninja + MSVC, dependencies via vcpkg | Accepted |
| [D-024](#d-024-pocketfft-for-the-fft-libebur128-for-loudness-onset-detection-in-tree) | pocketfft for the FFT, libebur128 for loudness, onset in-tree | Accepted |
| [D-025](#d-025-copyright-is-held-by-roguen-keller-personally) | Copyright is held by Roguen Keller personally | Accepted |
| [D-026](#d-026-the-licence-rule-sits-at-the-repository-boundary-not-in-the-loader) | The licence rule sits at the repository boundary, not in the loader | Accepted |
| [D-027](#d-027---trim-ms-is-a-difference-not-a-latency-and-it-measures-zero) | `--trim-ms` is a difference, not a latency, and it measures zero | **Superseded by D-028** |
| [D-028](#d-028---trim-ms-measures-85-and-the-instrument-is-the-hard-part) | `--trim-ms` measures −85, and the instrument is the hard part | Accepted |
| [D-029](#d-029-the-primary-use-case-is-casting-from-plexamp-and-holocron-is-the-target) | The primary use case is casting from Plexamp, and Holocron is the target | Accepted |
| [D-030](#d-030-cpp-httplib-serves-the-companion-endpoints-rather-than-a-hand-rolled-server) | cpp-httplib serves the Companion endpoints, rather than a hand-rolled server | Accepted |
| [D-031](#d-031-a-plex-cast-target-needs-an-account-not-just-a-lan-announcement) | A Plex cast target needs an account, not just a LAN announcement | Accepted |
| [D-032](#d-032-the-records-colours-are-part-of-the-contract-and-the-pipeline-for-them-takes-no-new-dependency) | The record's colours are part of the contract, and the pipeline for them takes no new dependency | Accepted |
| [D-033](#d-033-the-minor-version-counts-milestones-finished-not-milestone-numbers) | The minor version counts milestones finished, not milestone numbers | Accepted |
| [D-034](#d-034-the-control-surface-is-a-web-page-on-the-companion-port-not-an-on-screen-menu) | The control surface is a web page on the Companion port, not an on-screen menu | Accepted |
| [D-035](#d-035-text-is-rasterized-by-the-platform-not-by-a-font-library) | Text is rasterized by the platform, not by a font library | Accepted |
| [D-036](#d-036-a-layer-belongs-to-the-compositor-not-to-the-facet-that-draws-into-it) | A layer belongs to the compositor, not to the facet that draws into it | Accepted |
| [D-037](#d-037-switching-crystal-crossfades-and-the-choices-inside-that-are-all-judgement) | Switching crystal crossfades, and the choices inside that are all judgement | Accepted |
| [D-038](#d-038-lyrics-are-one-line-at-a-time-and-the-library-question-was-answered-by-asking-the-server) | Lyrics are one line at a time, and the library question was answered by asking the server | Accepted |
| [D-039](#d-039-libprojectm-is-opened-at-runtime-not-linked) | libprojectM is opened at runtime, not linked | Accepted |
| [D-040](#d-040-projectm-renders-into-the-back-buffer-and-is-blitted-into-its-layer) | projectM renders into the back buffer and is blitted into its layer | Accepted |
| [D-041](#d-041-projectm-is-fed-from-audioframewaveform-not-from-a-second-pcm-tap) | projectM is fed from `AudioFrame::waveform`, not from a second PCM tap | Accepted |
| [D-042](#d-042-projectm-is-a-vault-entry-and-a-layer-source-not-a-mode) | projectM is a vault entry and a layer source, not a mode | Accepted |
| [D-043](#d-043-overlay-text-is-outlined-and-its-ink-has-a-luminance-floor-rather-than-sitting-on-a-bigger-scrim) | overlay text is outlined and its ink has a luminance floor, rather than sitting on a bigger scrim | Accepted |
| [D-044](#d-044-the-artwork-cache-stays-in-memory-because-the-nas-already-answers-a-repeat-sleeve-in-1-ms) | the artwork cache stays in memory, because the NAS already answers a repeat sleeve in 1 ms | Accepted |
| [D-045](#d-045-the-phone-is-the-control-surface-and-m6s-first-criterion-says-so) | the phone IS the control surface, and M6's first criterion says so | Accepted |
| [D-046](#d-046-shaders-are-authored-at-version-300-es-and-compiled-unchanged-on-both-platforms) | shaders are authored at `#version 300 es` and compiled unchanged on both platforms | Accepted |
| [D-047](#d-047-gl_rgba16f-layers-port-to-the-shield--es-32-makes-them-core-and-two-real-es-drivers-agree) | `GL_RGBA16F` layers port to the Shield — ES 3.2 makes them core, and two real ES drivers agree | Accepted |
| [D-048](#d-048-m7-is-confirmed-against-the-receiver-and-the-input-codes-came-from-the-receiver-rather-than-a-table) | M7 is confirmed against the receiver, and the input codes came from the receiver rather than a table | Accepted |
| [D-049](#d-049-m6-closed-on-the-projector-and-three-things-had-to-be-fixed-before-the-question-could-even-be-asked) | M6 closed on the projector, and three things had to be fixed before the question could even be asked | Accepted |
| [D-050](#d-050-the-vault-is-re-read-while-the-player-runs-and-follow-new-defaults-off) | the vault is re-read while the player runs, and follow-new defaults off | Accepted |
| [D-051](#d-051-the-dsa-port-is-one-bind-based-path-not-two-behind-an-ifdef) | the DSA port is one bind-based path, not two behind an `#ifdef` | Accepted |
| [D-052](#d-052-a-herald-errand-may-be-a-template-and-a-volume-ceiling-is-mandatory) | a herald errand may be a template, and a volume ceiling is mandatory | Accepted |
| [D-053](#d-053-on-android-the-audio-sink-is-sdlsink-and-the-question-that-framed-it-was-the-wrong-shape) | on Android the audio sink is `SdlSink`, and the question that framed it was the wrong shape | Accepted |
| [D-054](#d-054-the-android-branches-are-behind-a-compiler-not-behind-an-ifdef-nobody-compiles) | the Android branches are behind a compiler, not behind an `#ifdef` nobody compiles | Accepted |
| [D-055](#d-055-android-gets-the-ndks-es-header-not-a-second-glad-configuration) | Android gets the NDK's ES header, not a second glad configuration | Accepted |
| [D-056](#d-056-the-android-application-is-one-shared-library-and-a-sixty-line-packaging-script-not-gradle) | the Android application is one shared library and a sixty-line packaging script, not Gradle | Accepted |
| [D-057](#d-057-the-machine-identifier-is-remembered-in-a-file-beside-the-config-not-written-back-into-it) | the machine identifier is remembered in a file beside the config, not written back into it | Accepted |
| [D-058](#d-058-the-companion-port-is-exclusive-says-why-it-failed-and-moves-rather-than-giving-up) | the Companion port is exclusive, says why it failed, and moves rather than giving up | Accepted |
| [D-059](#d-059-a-plex-token-is-bound-to-the-client-identifier-it-was-linked-with-and-is-not-portable) | a Plex token is bound to the client identifier it was linked with, and is not portable | Accepted |
| [D-060](#d-060-holocron-writes-the-receivers-power-and-input-and-never-its-listening-mode-on-a-shared-input) | Holocron writes the receiver's power and input, and never its listening mode on a shared input | Accepted |
| [D-061](#d-061-a-measured-value-belongs-in-one-place-and-trim_ms-proved-it-by-drifting) | a measured value belongs in one place, and `trim_ms` proved it by drifting | **Superseded in part by D-064** |
| [D-062](#d-062-on-a-television-backgrounding-the-app-must-not-stop-the-music-being-controllable) | on a television, backgrounding the app must not stop the music being controllable | Accepted |
| [D-063](#d-063-holocron-cannot-see-what-android-does-below-the-audiotrack-so-it-says-so-instead) | Holocron cannot see what Android does below the AudioTrack, so it says so instead | Accepted |
| [D-064](#d-064-measured-values-get-a-committed-record-and-a-check-not-a-single-home) | measured values get a committed record and a check, not a single home | Accepted |
| [D-065](#d-065-a-render-cost-is-measured-on-the-machine-paying-it-or-it-is-not-measured) | a render cost is measured on the machine paying it, or it is not measured | Accepted |
| [D-066](#d-066-the-shield-and-the-pc-are-two-tiers-not-one-target-converging) | the Shield and the PC are two tiers, not one target converging | Accepted |
| [D-067](#d-067-a-volume-ceiling-is-chosen-against-the-worst-reading-of-the-evidence-not-the-best) | a volume ceiling is chosen against the worst reading of the evidence, not the best | **Principle stands; value superseded by D-068** |
| [D-068](#d-068-the-receivers-protocol-units-are-not-its-display-units-and-nothing-converts-between-them) | the receiver's protocol units are not its display units, and nothing converts between them | Accepted |
| [D-069](#d-069-presets-reach-a-destination-by-the-owners-hand-never-inside-an-artifact-we-publish) | presets reach a destination by the owner's hand, never inside an artifact we publish | Accepted |
| [D-070](#d-070-back-ends-the-app-home-does-not-and-the-difference-is-measured-rather-than-assumed) | BACK ends the app, HOME does not, and the difference is measured rather than assumed | Accepted |
| [D-071](#d-071-the-photo-transcoder-does-not-transcode-and-png-art-was-never-moot) | the photo transcoder does not transcode, and PNG art was never moot | Accepted |
| [D-072](#d-072-a-shield-with-its-display-off-does-not-start-holocron-and-that-is-half-of-issue-281) | a Shield with its display off does not start Holocron, and that is half of issue 281 | Accepted |
| [D-073](#d-073-ci-builds-and-signs-both-artifacts-and-a-packaging-job-must-be-rehearsed-twice) | CI builds and signs both artifacts, and a packaging job must be rehearsed twice | Accepted |
| [D-074](#d-074-the-palettes-lightness-floor-was-a-subsidy-not-a-guard) | the palette's lightness floor was a subsidy, not a guard | Accepted |
| [D-075](#d-075-the-display-wake-must-not-be-done-from-the-render-thread) | the display wake must not be done from the render thread | Accepted |
| [D-076](#d-076-the-android-service-work-will-not-and-cannot-survive-a-force-stop) | the Android Service work will not, and cannot, survive a force-stop | Accepted |
| [D-077](#d-077-the-cold-cast-needs-system_alert_window-and-nothing-else-available-will-do) | the cold cast needs SYSTEM_ALERT_WINDOW, and nothing else available will do | Accepted |
| [O-001](#o-001-the-shape-of-the-audiosink-interface) | The shape of the `AudioSink` interface | **Accepted** — pull/callback; M1 unblocked |
| [O-002](#o-002-how-m1-gets-verified-on-a-host-with-no-audio-path) | How M1 gets verified on a host with no audio path | **Accepted** — the harness was built and is permanent |
| [O-003](#o-003-whether-bit-perfect-at-native-rate-survives-windows) | Whether bit-perfect at native rate survives Windows | **Accepted** — it survives, and refusal is reported rather than hidden |
| [O-004](#o-004-whether-a-band-index-has-a-fixed-meaning) | Whether a band index has a fixed meaning | **Accepted** — edges fixed as `constexpr` |
| [O-005](#o-005-who-owns-time_seconds) | Who owns `time_seconds` | **Accepted** — render stamps a private copy |
| [O-006](#o-006-which-opengl-version-holocron-targets) | Which OpenGL version Holocron targets | **Accepted** — 4.5 core |

---

## D-001: Holocron is the player rather than a capture-based visualizer

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The obvious shape for a visualizer is: something else plays the music, the
visualizer taps the output. That was evaluated against the actual room and does not work
there, for two independent reasons.

First, **there is nothing to capture.** The theater's normal sources hand a *compressed
bitstream* to the Onkyo TX-RZ720, and the receiver decodes internally. No decoded PCM
exists anywhere in that path — there is no loopback device to open, because there is
nothing on it.

Second, **the receiver only passes video from the currently selected input.** A separate
visualizer box physically cannot put pixels on the projector while a different box is
selected for audio. The Monitor Out feeding the projector follows the active input.

Either reason alone kills the split-box design. Together they are decisive.

**Decision.** One process owns the whole path: browse Plex, decode locally with FFmpeg,
render, and send LPCM out over HDMI. The visualizer *is* the player.

**Consequences.**

- The scope grows by a decoder, a transport, a Plex client, and an on-screen UI. That is
  the price and it was paid knowingly — it is not scope creep.
- A/V sync becomes structural rather than estimated. The analysis tap sits at the
  playback point minus one measured output-device latency, so features describe what is
  in the room now. One device offset for the whole system, trimmed once in
  `gatekeeper.toml`, instead of a per-track guess.
- Nothing is lost on fidelity. Decoded FLAC sent as LPCM over HDMI is bit-identical to
  what the receiver would have decoded itself.
- Because Holocron now *originates* LPCM rather than a bitstream, the receiver will not
  auto-select a listening mode — see [D-021](#d-021-receiver-control-over-eiscp-is-an-optional-m7-hook).

**Revisit if:** the source chain changes so that decoded PCM is available on the LAN
*and* the display path stops being tied to the selected input. Both would have to become
true; either one alone leaves the split design broken.

---

## D-002: AudioFrame is one frozen contract with an add-only rule

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Every crystal, every facet, and every manifest binding reads audio state
from one place. The failure mode being designed against is not a crash — it is a
redefinition. If "bass" quietly changes meaning, range, or units, there is no compiler
error anywhere; there is only a vault of crystals that all look slightly wrong, and no
obvious cause.

**Decision.** `include/holocron/audio_frame.hpp` is *the* contract. Fields may be
**added**. The meaning, units, or range of an existing field may **never** change, and a
field name is never reused or repurposed. If a crystal needs a feature that is not on the
struct, it is added to the struct — not computed inside the crystal and not inside a
facet.

The struct is `static_assert`-ed trivially copyable and standard layout, because it
crosses the analysis/render thread boundary by `memcpy` into a lock-free triple buffer.
`sizeof(AudioFrame)` is currently **10768 bytes** (10.5 KiB), so all three slots come to
31.5 KiB and stay resident in L2.

**Consequences.**

- Adding is safe by construction: old crystals ignore new fields.
- One definition, one cost, one behaviour. A feature computed inside a crystal is
  invisible to every other crystal and gets reimplemented three more times with three
  slightly different smoothing constants.
- No `std::string`, no owning pointers, no virtuals may enter the struct — that is what
  forced [D-003](#d-003-trackcontext-is-a-separate-struct-from-audioframe).
- The roadmap is gated on this: **M1 does not start until the contract is signed off**,
  because every milestone after it reads from the struct.
- The add procedure is written down in `docs/audio-frame.md` §8 — add and document the
  field, compute it once per frame in the analysis stage, register its name for manifest
  binding, and add it to the debug facet's readout.

**Revisit if:** never, for the "don't change" half. The "add" half needs no revisiting —
it is the escape hatch.

---

## D-003: TrackContext is a separate struct from AudioFrame

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Crystals need non-audio per-track state too: title, artist, album art
texture, extracted palette, transport state. The tempting move is to hang it off
`AudioFrame` so there is one object to pass.

**Decision.** `TrackContext` is its own struct in
`include/holocron/track_context.hpp`, not a member of `AudioFrame`.

**Consequences.**

- `AudioFrame` stays trivially copyable and crosses the thread boundary at 93.75 Hz by
  raw copy. `TrackContext` owns `std::string`s and a GL texture handle, changes a few
  times an hour, and is owned by the render thread — the metadata thread prepares a
  replacement off-thread and swaps it in between render frames.
- Merging them would drag heap allocation into the hot path for no benefit.
- The split is why `TrackContext::track_changed_this_frame` is safe while
  `AudioFrame::onset` is not: TrackContext is updated *on* the render thread, so the flag
  is observed exactly once. See [D-005](#d-005-discrete-events-are-monotonic-counters-rather-than-booleans).
- Transport state (`playing`) lives here, which is why `AudioFrame` deliberately has no
  `playing` or `paused` flag — the analysis thread keeps publishing at a constant rate
  while stopped so visuals keep breathing instead of freezing on a stale frame.
- Crystals receive it by const reference and must not retain the string data past the
  current render call.

**Sign-off:** `has_art` and `track_change_count` on `TrackContext`, and the neutral
fallback-ramp guarantee on `palette` when there is no art, are §9 item 5. The fallback
ramp means no crystal has to special-case a missing sleeve or renders invisible.

---

## D-004: Analysis runs at a fixed 48 kHz regardless of file rate

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The library is mostly lossless FLAC and ALAC, which means 44.1 kHz rips
sitting next to 96 and 192 kHz masters. If the analysis ran at the file's rate, a
2048-sample window would be 46 ms of audio on a 44.1 kHz rip and 10.7 ms on a 192 kHz
master — 4x different frequency resolution and 4x different update rate. The same crystal
would visibly behave differently depending on which pressing was playing, and the author
would have no way to tell which behaviour was the "real" one.

**Decision.** The **output path** opens the device at the file's native rate and stays
bit-perfect. The **analysis tap** is resampled to a fixed `kAnalysisRate = 48000`.

Everything downstream is expressed in constants derived from that, never from the file
rate: `kFftSize` 2048, `kHopSize` 512, `kSpectrumBins` 1024, `kBinHz` 23.4375 Hz,
`kFrameRateHz` 93.75 Hz, `kWindowSeconds` 42.67 ms.

**Consequences.**

- `AudioFrame::sample_rate` is the **source file's** rate and is for display and logging
  only. It must never be used to interpret an array in the struct. This is a standing
  trap for anyone who assumes the usual convention.
- Cost is one resampler on a tap nobody listens to. Quality on that tap is irrelevant to
  fidelity — the listening path never touches it.
- Buys identical crystal behaviour across the entire library.

**Sign-off:** §9 item 1.

**Revisit if:** the resampler shows up as a real cost in a profile — which would be
surprising, since it runs on a mono-summed analysis feed. Note that after the first
crystals ship this is no longer a one-line change: it retunes every envelope constant and
every band in the vault at once.

---

## D-005: Discrete events are monotonic counters rather than booleans

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The analysis thread publishes at 93.75 Hz. The render thread runs at vsync —
60, 120, 144 Hz. Neither rate divides the other, so the render thread is *constantly*
either skipping a published frame or re-reading one it already saw. A boolean event flag
is therefore observed zero times or twice, at random:

```cpp
if (frame.onset) fire();   // WRONG: drops onsets below 93.75 fps, double-fires above it
```

The symptom is a visual that stutters and double-flashes, and it reads exactly like a DSP
timing bug. It is not one — it is an aliasing artifact of the thread boundary, and no
amount of detector tuning fixes it.

**Decision.** Add `frame_index`, `onset_count`, and `beat_count` as monotonic
`std::uint32_t`/`std::uint64_t` counters. Consumers edge-detect against their own stored
copy:

```cpp
if (frame.onset_count != last_onset) { last_onset = frame.onset_count; fire(); }
```

**Consequences.**

- Correct under both frame drop and frame repeat, with no assumptions about either rate.
- The `onset` boolean is kept, but demoted: it is for the debug facet and for anyone who
  wants raw detector output. It is not the general-purpose trigger, and it is documented
  as such in the header directly above the field.
- For continuous visuals the right field is `onset_strength`, which is enveloped, decays
  smoothly, and has no edge semantics at all. Most crystals should reach for that first.
- `frame_index` also lets a consumer distinguish "fresh frame" from "same frame again",
  which is what makes per-frame accumulation correct.
- `TrackContext::track_changed_this_frame` is exempt — see
  [D-003](#d-003-trackcontext-is-a-separate-struct-from-audioframe).

**Sign-off:** §9 item 4. Without these, onset-triggered crystals will drop and
double-fire, and the bug will be misattributed to the detector for as long as it takes
someone to read this page.

---

## D-006: Spectral centroid and rolloff are normalized rather than in Hz

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Standard DSP practice reports spectral centroid and rolloff in Hz. But a
shader receiving `1847.3` has no scale to interpret it against, so every crystal would
have to hardcode its own mapping — and they would all pick different ones.

**Decision.** Both are published normalized to 0..1 using a **log** mapping over
20 Hz to 24 kHz:

```
norm = log2(hz / 20) / log2(24000 / 20)
hz   = 20 * pow(1200, norm)
```

So 0.0 is 20 Hz, 0.5 is roughly 693 Hz, and 1.0 is 24 kHz. `spectral_flux` is likewise
0..1 (rectified frame-to-frame change).

**Consequences.**

- Log rather than linear because pitch perception is logarithmic. A linear mapping parks
  every real musical signal in the bottom tenth of the range, and the resulting visual
  barely moves — which looks like a broken feature, not a design choice.
- Surprising to anyone expecting standard DSP units. Mitigated by documenting the exact
  inverse mapping in both the header and `docs/audio-frame.md` §6, so nothing is lost:
  a crystal that genuinely wants Hz can recover it in one line.
- Consistent with the rest of the struct, where 0..1 is the default and every exception
  is called out.

**Sign-off:** §9 item 2.

---

## D-007: `loudness_short` stays in LUFS

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Everything else audio-derived on `AudioFrame` is 0..1. Normalizing
`loudness_short` too would make the struct uniform.

**Decision.** It stays as **LUFS**, ITU-R BS.1770-4 with a 3-second window: a negative dB
value, typically -40 (very quiet) to -5 (loud modern master), with silence reported
as -70.

**Consequences.**

- It is the one non-0..1 *audio* field, deliberately. (`stereo_correlation` at -1..1 is
  the other non-0..1 field, but that range is inherent to correlation.)
- Normalizing it would discard the only absolute, cross-track-comparable loudness figure
  in the struct — which is exactly what makes it answer "is this a quiet record". The
  `_norm` fields deliberately destroy that information (see the auto-gain note in
  `docs/audio-frame.md` §4), so if this field were normalized too, absolute level would
  be unavailable anywhere except `rms` and `peak`.
- Crystals that want a 0..1 drive signal use `rms`, `peak`, or a `_norm` field. To map
  LUFS by hand the documented approach is `clamp((loudness_short + 40) / 35, 0, 1)`.

**Sign-off:** §9 item 3.

---

## D-008: kFftSize stays at 2048 and bands 0 to 6 stay correlated

**Status:** Accepted
**Date:** 2026-08-01

**Context.** With `kAnalysisRate` 48000 and `kFftSize` 2048, bin spacing is
**23.4375 Hz**. The 32 log-spaced bands sit over a default 30 Hz to 16 kHz range, a ratio
of **1.2168** per band (0.283 octave). A band is narrower than a single FFT bin wherever
`f * (r - 1) < kBinHz`, i.e. below **108 Hz** — which with the default edges is
**bands 0 through 6**. Seven bands drawing on the same two or three bins. They move
together.

This is the time/frequency tradeoff, not an interpolation bug, and no amount of clever
band-fitting removes it.

**Decision.** Keep `kFftSize` at 2048 and accept the correlation, in exchange for tighter
transient response.

**Consequences.**

- Do not design a crystal whose effect depends on band 2 and band 5 being independent.
  This is documented in the header, in `docs/audio-frame.md` §3, and here, because the
  alternative is someone spending an evening wondering why the bottom of the spectrum
  looks like one fat blob.
- Going to 4096 moves the limit to about **54 Hz** (bands 0 through 2 correlated) and
  costs roughly **21 ms** more time smearing, which shows up as mushier transients on
  fast percussion. The update rate would be unchanged, because that is set by the hop
  (512) and not the window.
- Transient snap is what a music visualizer lives on, which is why the default favours it.

**Sign-off:** §9 item 6.

**Revisit if:** a crystal design is actually blocked by the low bands moving together and
the author judges 21 ms of extra smearing acceptable. It is a one-line change to the
constant — but it retunes the feel of every crystal already in the vault, so it stops
being cheap the moment M2 ships.

---

## D-009: TextureHandle is `uint32_t` rather than `GLuint`

**Status:** Accepted
**Date:** 2026-08-01

**Context.** `TrackContext` carries an album art texture. Spelling it `GLuint` would pull
a GL loader dependency into a header that the metadata and Plex layers need to include.

**Decision.** `using TextureHandle = std::uint32_t;`

**Consequences.**

- `track_context.hpp` depends only on the standard library plus glm. The M5 Plex layer
  can include it without dragging in glad.
- This is exact, not approximate: OpenGL specifies `GLuint` as a 32-bit unsigned integer.
- `0` is the "no texture" sentinel and must be checked before sampling — art arrives
  asynchronously and will be `0` for the first frames of any track.

**Sign-off:** §9 item 7.

---

## D-010: Holocron is licensed GPL-3.0-or-later

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The project is in the MilkDrop lineage, it links libprojectM (LGPL-2.1) and
FFmpeg, and it is public at `github.com/roguen/holocron`. The choice was between a
permissive licence and strong copyleft.

**Decision.** **GPL-3.0-or-later.** `LICENSE` is the GPL-3.0 text and every source file
carries `SPDX-License-Identifier: GPL-3.0-or-later`.

**Consequences.**

- Forks and derivatives stay open. Two costs, both accepted deliberately: GPL is
  incompatible in practice with Apple App Store distribution, and it discourages closed
  commercial reuse.
- **FFmpeg's build configuration stops being a landmine.** FFmpeg is LGPL-2.1+ by
  default; `--enable-gpl` relicenses it to GPL-2.0-or-later, which is what Debian, Ubuntu
  and Arch actually ship. Under a permissive licence that would have quietly
  GPL-encumbered every distributed binary. Under GPL-3.0-or-later, linking the distro
  FFmpeg is simply fine.
- `--enable-nonfree` stays off regardless. It produces a binary that may not be
  redistributed under *any* licence. Every decoder this project needs — `flac`, `alac`,
  `mp3`, `aac`, `opus` — is native and LGPL anyway.
- **This reversed the DSP dependency policy.** See
  [D-011](#d-011-permissive-only-fft-and-loudness-libraries), which it supersedes: FFTW
  (GPL-2.0+) and aubio (GPL-3.0) were previously ruled out and are now perfectly usable.
- It does *not* constrain the licence of dependencies downward — permissive libraries
  remain fine. It only widens what is permitted.

**Revisit if:** App Store distribution or closed commercial reuse ever becomes a goal.
Both are currently non-goals, and a relicence would require the consent of every
contributor by then, so treat this as effectively one-way.

---

## D-011: Permissive-only FFT and loudness libraries

**Status:** **Superseded by [D-010](#d-010-holocron-is-licensed-gpl-30-or-later)**
**Date:** 2026-08-01 (superseded same day)

**Context.** Before the licence was settled, the working assumption was a permissive
Holocron. Under that assumption, the obvious DSP libraries were all disqualifying: FFTW
is GPL-2.0+, aubio is GPL-3.0, Essentia is AGPL-3.0. Linking any of them would have
relicensed the whole distributed binary.

**Decision (as it stood).** Permissive-only: KissFFT or PFFFT for the transform,
libebur128 (MIT) for BS.1770 loudness, and spectral-flux onset detection written in-tree.

**Why it was superseded.** [D-010](#d-010-holocron-is-licensed-gpl-30-or-later) chose
GPL-3.0-or-later, which removes the constraint entirely. FFTW and aubio are now
compatible and available. The reasoning above was sound *given a permissive licence*; it
simply no longer applies.

**What survives the reversal.**

- libebur128 (MIT) is still a perfectly good choice — GPL does not require GPL
  dependencies, it only permits them. The option set widened; nothing was removed.
- Writing onset detection in-tree still has an independent justification: `AudioFrame`'s
  counter semantics (see [D-005](#d-005-discrete-events-are-monotonic-counters-rather-than-booleans))
  are not something an off-the-shelf library provides. The library choice for onsets is
  now a straight engineering call, not a licensing one.
- Essentia's AGPL-3.0 remains worth thinking about separately if it is ever considered,
  since AGPL adds a network-service obligation that GPL-3.0 does not.

**Follow-up — done.** The "Planned dependencies" section of `README.md` stated the
permissive-only policy as the intent after it had been superseded. Rewritten to match
D-010 in `ec94f7f`. Recorded here rather than by editing the entry above, which is
`Superseded` and stays as the record of why the old answer looked right.

---

## D-012: libprojectM is linked dynamically through its C API

**Status:** Accepted
**Date:** 2026-08-01

**Context.** M4 drives libprojectM 4.x as a facet source so MilkDrop presets can render
inside the compositor. libprojectM is LGPL-2.1.

**Decision.** Link libprojectM **dynamically**, and bind against the **C API**
(`projectM.h`, `playlist.h`) rather than the C++ headers.

**Consequences.**

- This is a design constraint on how M4 is built, not an implementation detail to be
  optimized away later. Static linking would move the LGPL boundary inside the Holocron
  binary; keeping it at the shared library keeps the obligation simple and local.
- The C++ headers are avoided because their inline functions and templates risk making
  the calling object file a derivative work — a needless argument to have.
- The C ABI is also what makes the boundary hold across MSVC and clang on the Windows
  target (D-022) — a present requirement rather than future-proofing — so the
  licensing choice and the portability choice point the same way.

**Unresolved sub-item, to confirm at M4 rather than assume:** whether the shipped
`COPYING` says LGPL-2.1-**only** or LGPL-2.1-**or-later**. Combined with a GPL-3.0 work
that distinction matters, because only the "or later" form upgrades cleanly into the
GPL-3 family. Record the exact SPDX identifier when the dependency actually lands.

---

## D-013: MilkDrop preset packs are not vendored

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The classic preset packs run to **tens of thousands of files by hundreds of
authors**, overwhelmingly with no licence statement at all. No statement means all rights
reserved by each individual author. There is no realistic path to clearing them, and no
lawful way to redistribute them in a public repository.

**Decision.** Never vendor them. `gatekeeper.toml` points at wherever the user keeps
their own copy.

**Consequences.**

- `.gitignore` has a dedicated block for `/presets/`, `/milkdrop/`, and
  `/projectm-presets/` so that a stray `git add -A` during development cannot pull 40,000
  files of someone else's work into a public repo. That block is a safety net for this
  decision, not a convenience.
- M4 must handle a missing or empty preset path gracefully — the packs are user-supplied
  and will be absent on a fresh install.

**Revisit if:** a substantial pack appears with an explicit, redistributable licence. That
would be a per-pack decision, not a reversal of the general rule.

---

## D-014: Vault crystals must be original or GPL-compatible

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The vault **is** committed — crystals are first-party source and as much the
product as the engine. That makes the vault the mirror image of the risk in
[D-013](#d-013-milkdrop-preset-packs-are-not-vendored): instead of third-party files being
pulled in wholesale, the danger is third-party *shader code* arriving one paste at a time.

The specific hazard is Shadertoy. Its default licence is **CC BY-NC-SA 3.0** — the
non-commercial clause and the share-alike clause are both incompatible with a
GPL-3.0-or-later vault, and a ported crystal will not look any different from an original
one in review.

**Decision.** Every crystal committed to the vault is either original work or carries a
licence explicitly compatible with GPL-3.0-or-later. A crystal derived from an outside
source must record that source and its licence.

**Consequences.**

- "I rewrote it in my own words" is not a defence for a shader — a port of a distinctive
  algorithm is a derivative work.
- Technique learned from reading other people's shaders is fine and unavoidable; copying
  a specific implementation is not.
- CC BY-SA 4.0 is upward-compatible with GPL-3.0 and is the one common Creative Commons
  form that can be accepted. Anything carrying **NC** cannot be, ever.

---

## D-015: `.gitattributes` binary patterns are written in character-class form

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Git's own text detection looks for a **NUL byte in the first 8000 bytes** and
nothing else. There is no non-printable-ratio heuristic. A binary file that happens to
contain no NUL in its header — entirely possible for audio, font, and compressed formats
— is therefore classified as *text* by `* text=auto` and gets CR bytes injected on a
Windows checkout, silently, with no error and no warning.

This was **verified, not assumed**: a NUL-free **9000-byte** blob committed as `art.OGG`
came back **10286 bytes** through a clone with `core.autocrlf=true`. 1286 LF bytes had
been rewritten to CRLF. The file was corrupt and nothing reported it.

The second half of the problem is matching. Git attribute matching is **case-sensitive
whenever `core.ignorecase` is false**, which is every Linux checkout and all of CI. A
plain `*.flac` therefore silently fails to match `TRACK.FLAC` — and rippers do emit
uppercase extensions. On the Windows target `core.ignorecase` is `true`, so the case folds
and the gap is **invisible exactly where the work happens** — it surfaces only on Linux CI,
which is the case-sensitive side.

> **Amended 2026-08-01 (session 2).** This originally read "on the macOS dev host … only
> corrupts files on the primary target", which had the failure geometry backwards even
> after correcting the platform name. Windows is *also* case-insensitive, so the gap stays
> invisible where the work happens; what changed is the direction of harm. A file added
> from a **case-sensitive** checkout — CI, or a contributor on Linux — misses the
> attribute, gets normalized as text, and arrives corrupt on the Windows target. The
> patterns are unchanged; only the reason was wrong.

**Decision.** Every binary pattern is written in character-class form:
`*.[fF][lL][aA][cC]`, `*.[oO][gG][gG]`, `*.[tT][tT][fF]`, and so on, across audio, image,
video, and font sections. `.gitattributes` also had to be in the **first commit**
(`b99c519`), because attributes apply at `git add` and `git checkout` time and never
retroactively — landing it later means an isolated `git add --renormalize .` repair commit
tangled into whatever else was in flight.

**Consequences.**

- The list is load-bearing, not decorative. Adding a media format means adding it in class
  form *and* mirroring it in the `.gitignore` media block, so the two files keep
  describing the same set.
- CI enforces the invariant with `git add --renormalize .` followed by a diff check, plus
  a stray-CRLF scan that excludes the formats pinned CRLF by contract (`.bat`, `.cmd`,
  `.sln`, `.vcxproj`, `.props`).
- Crystal source (`.frag` and `.toml`) is pinned LF on every platform, because a shader
  cache keyed on source content must produce the same key on the Windows target and on
  Linux CI.
  Both halves are pinned — pinning only the shader would still let an identical crystal
  hash differently across platforms.

---

## D-016: `.gitignore` rules are anchored and the MSVC configuration block is deleted

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Two failure modes, both verified rather than theorized.

**Blast radius.** An unanchored `build/` matches at *any* depth. Tested: it silently
ignored `src/build/gen.cmake`. A plausible first-party source directory disappeared from
`git status` with no indication.

**Case collision.** On the Windows NTFS target `core.ignorecase=true`, so a rule `/Debug/`
*also* ignores a top-level `debug/` — while Linux CI tracks `debug/` happily. That is a
divergence between the machine where the work happens and CI, and it is invisible on the
machine where the work happens. (Originally written as "this macOS APFS host"; the
conclusion survives the platform change unaltered, because NTFS is case-insensitive too.)

**Decision.**

- A **leading slash** anchors every rule whose name could plausibly also be a source
  directory: `/build/`, `/build-*/`, `/cmake-build-*/`, `/out/`, `/install/`,
  `/coverage/`, `/presets/`, `/cache/`, `/logs/`. `_deps/` and `CMakeFiles/` are left
  unanchored on purpose — CMake genuinely writes them at arbitrary depth and neither is a
  credible first-party name.
- A **trailing slash** means directory-only, so a rule can never swallow a file.
- The MSVC `Debug/` `Release/` `x64/` block was **deleted outright**. Anchoring bounds the
  blast radius but does not solve case-insensitivity, and the real fix is not cleverer
  patterns — it is not writing rules that collide with plausible source directory names in
  the first place. CMake writes MSVC configuration output inside the build tree, which
  `/build/` already covers, and those rules were inherited from hand-rolled `.vcxproj`
  layouts this project will never have.

**Consequences.**

- Deliberate omissions are documented in the file itself so they are not "helpfully"
  re-added: no `*.map` (a linker map only appears in the build tree, while
  `src/render/lut.map` is plausible source), no `*.user`, and no blanket `*.toml`,
  `*.frag`, `*.glsl`, `*.png` or `*.jpg` anywhere — those are first-party source.
- The media block uses character-class patterns for the same case-sensitivity reason as
  [D-015](#d-015-gitattributes-binary-patterns-are-written-in-character-class-form), and
  `!tests/fixtures/**` re-includes fixtures with `**` rather than `*` because a
  single-level negation would rescue `tests/fixtures/tone.wav` and silently miss
  `tests/fixtures/audio/tone.wav`.
- A negation can never rescue a file whose *parent directory* is ignored. That is a hard
  git rule with no workaround, and it is why the source-extension guard at the bottom of
  the file is described as a seatbelt rather than a guarantee. `git status --ignored`
  remains the real check.

---

## D-017: CI runs on Linux from before there is a build system

**Status:** Accepted
**Date:** 2026-08-01

**Context.** Development happens on macOS arm64, whose filesystem is case-insensitive.
Three whole classes of bug are therefore invisible on the machine where the work happens
and appear only on the primary target:

- a header included as `"AudioFrame.hpp"` but named `audio_frame.hpp`
- two tracked paths differing only in case, which cannot coexist on a macOS checkout
- `.gitattributes` patterns that silently fail to match, per
  [D-015](#d-015-gitattributes-binary-patterns-are-written-in-character-class-form)

None of these produce a local error.

**Decision.** A GitHub Actions workflow on `ubuntu-latest` exists **before** there is any
build system to test, with two jobs: `contract` (headers compile under g++ and clang++)
and `hygiene` (renormalize check, case-collision check, stray-CRLF check, committed-secret
check).

**Consequences.**

- It paid for itself immediately. The first run caught that **GCC rejects
  `#pragma once in main file` under `-Werror`** when a header is compiled directly, which
  produced commit `4e23bfe` and [D-018](#d-018-headers-are-verified-through-an-including-tu-and-a-pinned-sizeof).
- The case-collision check is `git ls-files | tr 'A-Z' 'a-z' | sort | uniq -d`. Free to
  prevent, painful to discover after someone clones a tree that cannot be checked out.
- Both g++ and clang++ are run, not just one, because they disagree about diagnostics
  under `-Werror` in exactly the way that produced D-018.

**Revisit if:** never in the sense of removing it. The CMake build matrix (Linux plus
Windows) lands with M1 and adds to this rather than replacing it — Linux stays the
case-sensitivity canary regardless of what else gets built.

### Update, 2026-08-01 (session 2) — the host inverted, the decision held

**The Context above is obsolete in its premise and unchanged in its conclusion.** Under
[D-022](#d-022-the-rack-machine-runs-windows-and-windows-is-the-target) the work happens
on the Windows rack machine, not a macOS arm64 host. Read "macOS arm64" as "the Windows
target" throughout: Windows is *also* case-insensitive, so all three bug classes stay
invisible where the work happens, and Linux CI remains the only case-sensitive surface
the project has.

The second bullet needs one correction beyond the platform name — two tracked paths
differing only in case cannot coexist on a **Windows** checkout either, so the hazard is
identical rather than merely analogous.

**What genuinely changes: CI no longer builds for the target platform.** The original
argument was that CI covered the deployment target while the dev host could not see its
faults. That relationship is now inverted — CI covers the *canary*, and nothing covers
the target. That is a real gap and it is not fixed by this entry; the "Revisit if" line
above already anticipates the Windows half of the matrix arriving with M1, and it should
be treated as required rather than additive.

---

## D-018: Headers are verified through an including TU and a pinned sizeof

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The first CI attempt compiled the headers directly with `-fsyntax-only`.
GCC rejects `#pragma once in main file` under `-Werror`, so the job failed on a header
that was in fact correct. Compiling a header as the main translation unit is also not what
the job is trying to prove.

**Decision.** Each header is checked by a generated TU that **includes it twice**:

```
printf '#include "holocron/audio_frame.hpp"\n#include "holocron/audio_frame.hpp"\n' > tu_audio.cpp
```

compiled with `-std=c++20 -Wall -Wextra -Werror -fsyntax-only -Iinclude` under both g++
and clang++. Separately, a small program asserts the struct invariants and pins the size:

```cpp
static_assert(std::is_trivially_copyable_v<AudioFrame>);
static_assert(std::is_standard_layout_v<AudioFrame>);
return sizeof(AudioFrame) == 10768 ? 0 : 1;
```

**Consequences.**

- Including twice additionally verifies the include guard actually guards.
- `audio_frame.hpp` is compiled with **no third-party include path at all**, which proves
  it stays std-only. If that ever fails, the contract has grown a dependency it was
  designed not to have. `track_context.hpp` is compiled against glm only.
- The pinned `10768` means an accidental field addition surfaces as a **deliberate
  decision** — the job fails and someone has to update the number on purpose. Adding a
  field to a frozen contract should require a moment of thought, and this is the cheapest
  way to force one.
- When the number changes legitimately, update it in `.github/workflows/ci.yml` in the
  same commit as the field, and add a Decision-Log entry if the field is contract-visible.

---

## D-019: A real `gatekeeper.toml` is never committed

**Status:** Accepted
**Date:** 2026-08-01

**Context.** `gatekeeper.toml` holds the audio device selection and latency trim, the
analysis tuning, the vault and preset paths — and the Plex server address and auth token.
An `X-Plex-Token` is a long-lived credential granting access to the entire library. Once
it lands in a commit on a public repo that anyone has forked, rewriting history does not
retract it: the fork keeps the object.

**Decision.** The ignore rule existed **before the first commit**, unanchored on purpose
so a stray copy in a subdirectory is also caught (`gatekeeper.toml`,
`gatekeeper.local.toml`, `*.token`, `plex_token*`). CI additionally fails the build if a
`gatekeeper.toml` is ever tracked at any path. A redacted `gatekeeper.example.toml` is
unaffected by the patterns and is the intended way to document the schema — it lands with
M1, when there is a loader to describe.

**Consequences.** The rule has to exist before the first commit, not after the first
mistake. This is the highest-stakes block in `.gitignore` and the CI check is the backstop
for the case where someone force-adds.

---

## D-020: Commits use the GitHub noreply identity

**Status:** Accepted
**Date:** 2026-08-01

**Context.** The repository is public. Every commit permanently publishes its author
email, and commit metadata is not something a later cleanup can retract from forks and
mirrors — the same permanence argument as
[D-019](#d-019-a-real-gatekeepertoml-is-never-committed).

**Decision.** `user.email` is set **repo-locally** to
`4869915+roguen@users.noreply.github.com`, GitHub's per-account noreply address. Both
commits in the repository carry it as author and committer.

**Consequences.**

- Commits still attribute correctly to the GitHub account and still count toward
  contribution history — the numeric prefix is what links the address to the account.
- No personal address is harvested from the public history.
- It is set locally rather than globally on purpose, so a machine-wide default cannot
  quietly override it for this repo.

**Revisit if:** a future CLA, DCO sign-off, or a distro packaging requirement demands a
reachable maintainer address. Even then, a project-level contact address in `README.md`
is preferable to putting a personal one in every commit.

---

## D-021: Receiver control over eISCP is an optional M7 hook

**Status:** Accepted
**Date:** 2026-08-01

**Context.** A consequence of [D-001](#d-001-holocron-is-the-player-rather-than-a-capture-based-visualizer):
the theater's other sources hand the receiver a *compressed bitstream*, and the receiver
auto-selects a listening mode from it. Holocron sends **LPCM**, which does not trigger
that selection. Left alone, the correct input and listening mode have to be picked by hand
on the remote every time.

**Decision.** M7 adds an **optional** hook speaking eISCP (Onkyo/Integra Serial Control
over Ethernet, TCP port **60128**) to set receiver input and listening mode on start.

**Consequences.**

- Optional and last in the roadmap on purpose: it is a convenience for one specific piece
  of hardware, and nothing in M1 through M6 may depend on it. Holocron must work fully
  with the hook disabled or the receiver absent.
- It is model- and vendor-specific. Treat it as a plugin-shaped concern, not as a core
  subsystem.
- Onkyo and Integra are trademarks of their respective owners; Holocron is unaffiliated.

**Revisit if:** the receiver is replaced with hardware that either auto-selects a
listening mode for LPCM or speaks a different control protocol.

---

## O-001: The shape of the `AudioSink` interface

**Status:** **Accepted** — **M1 is unblocked**
**Date:** 2026-08-01 · **Reframed and decided:** 2026-08-01 (session 2) · **Tracking.** [#1](https://github.com/roguen/holocron/issues/1)

**Context.** The sketched interface is a blocking push:

```cpp
size_t write(const float* interleaved, size_t frames);
```

**WASAPI exclusive mode cannot implement that.** It is an event-driven *pull* model:
`AUDCLNT_STREAMFLAGS_EVENTCALLBACK` plus `SetEventHandle`, then
`IAudioRenderClient::GetBuffer` / `ReleaseBuffer` filling **exactly one full device period
per wakeup** — no partial fill, and no back-pressure primitive to build a blocking
`write()` on.

Wrapping it forces an internal thread and an interposed ring buffer whose fill level
varies. That breaks the central premise of `docs/audio-frame.md` §1, where the analysis
tap reads at "the playback point minus output device latency" and treats that latency as a
**measurable constant** trimmed once in `gatekeeper.toml`. On Windows it would not be
constant, and no hand-trim fixes drift that moves.

Two related defects in the same sketch:

- `latency_seconds()` flattens what **both** platforms natively expose as a correlated
  (frame-position, timestamp) pair — `snd_pcm_htimestamp` and `IAudioClock::GetPosition`.
  The flattening throws away exactly the information the analysis tap needs.
- A `bool` return from `open()` cannot distinguish "device busy" from "format unsupported"
  from "44.1 kHz unavailable on this endpoint". Those are three different recoveries.

**Leading candidate, not yet decided.** A pull/callback interface. It is first-class on
ALSA, WASAPI, CoreAudio **and** SDL3; a push interface is first-class on none of them.
Since SDL3 is already a dependency and is natively pull-based, writing an `SdlSink`
*first* is the cheapest possible proof that the abstraction is not merely ALSA-shaped —
and it interacts usefully with [O-002](#o-002-how-m1-gets-verified-on-a-host-with-no-audio-path),
since SDL3 works on the macOS dev host.

**Why it is Open.** The interface has not been rewritten and no sink has been implemented.
Nothing has been committed either way.

**Cost of deciding late.** The sink implementation, the analysis tap placement, and the
latency trim in `gatekeeper.toml` all encode the answer. Changing it after M1 means
touching the audio path, the analysis stage, and the config schema together.

### Update, 2026-08-01 (session 2) — the candidate is now the only option

**D-022 converts this from a design preference into a constraint.** The entry above
argues for pull/callback on the grounds that it is first-class on ALSA, WASAPI,
CoreAudio *and* SDL3 while push is first-class on none. With the target fixed as
Windows, that comparison collapses: **WASAPI is not one backend among several, it is
the backend.** So the WASAPI objection is no longer a portability argument to be
weighed — it is a statement that the sketched interface cannot be implemented at all.

Two of this entry's supporting arguments need retiring or rewording:

- *"since SDL3 works on the macOS dev host"* — the reason `SdlSink` was attractive was
  that it gave audible output on a machine with no ALSA. That machine is gone. `SdlSink`
  is **still worth writing first**, but for the surviving reason: it is the cheapest
  proof the abstraction is not merely WASAPI-shaped, which is exactly what M1's exit
  criterion asks for.
- The `latency_seconds()` defect cited `snd_pcm_htimestamp` *and*
  `IAudioClock::GetPosition` as the correlated pair both platforms expose. Only the
  latter is relevant now, and it is joined by `IAudioClient::GetStreamLatency`.

Measured on the target, so the "one full device period per wakeup" model is concrete
rather than abstract: both active endpoints report a **10 ms default and 3 ms minimum
device period**, and a shared-mode mix format of 2 ch / 48000 Hz / 32-bit float.

The third defect — `bool` from `open()` being unable to distinguish "device busy" from
"format unsupported" from "this rate unavailable on this endpoint" — has been promoted
from hypothetical to observed. On this machine the theater endpoint returns
`AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED`, which is a **fourth** distinct condition and one
a `bool` cannot express either. An error enum is not speculative generality.

---

### Decision, 2026-08-01 (session 2)

**`AudioSink` is a pull/callback interface.** The blocking `write()` sketch is discarded.
Three changes, all forced by the analysis above rather than chosen for elegance:

1. **The sink pulls.** It owns a rendering thread or callback and asks the application to
   fill exactly one device period per wakeup. Nothing above the sink blocks on it. This is
   the only shape WASAPI exclusive mode can implement natively
   (`AUDCLNT_STREAMFLAGS_EVENTCALLBACK` + `SetEventHandle` +
   `GetBuffer`/`ReleaseBuffer`), and it is equally natural on SDL3.

2. **Latency is reported as a correlated pair, not a scalar.** `latency_seconds()` is
   replaced by something returning a (frame-position, timestamp) pair — the form
   `IAudioClock::GetPosition` natively provides, alongside
   `IAudioClient::GetStreamLatency`. Flattening it to one number discards exactly the
   information the analysis tap needs to sit at "the playback point minus output device
   latency".

3. **`open()` returns an error enum, not `bool`.** At least four distinct conditions are
   observable on this hardware and each has a different recovery: device busy, format
   unsupported, this rate unavailable on this endpoint, and exclusive mode not permitted
   by policy. A `bool` collapses them into "it didn't work".

**Consequences.**

- **The constant-latency premise survives.** With no interposed ring buffer of varying
  fill, the sink's own contribution to latency is stable, so the single hand-trim in
  `gatekeeper.toml` keeps meaning the same thing between sessions. That premise is what
  `docs/audio-frame.md` §1 is built on; a push wrapper would have quietly voided it.
- **The application must produce audio on the sink's schedule**, which means the decode
  path feeds a ring buffer the callback drains, rather than the decoder driving the
  device. Zero allocation and zero locks in that callback is not negotiable (D-002's
  neighbours in `CLAUDE.md`).
- **`SdlSink` is written first**, before `WasapiSink`. Not because SDL3 is the target —
  it is not — but because it is the cheapest proof the interface is not merely
  WASAPI-shaped, which is one of M1's exit criteria. It also gives a working audio path
  while the WASAPI backend is still being written.
- The `AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED` condition observed on the theater endpoint
  is now representable, which matters because it is the current state of the machine.

**Revisit if** multichannel LPCM is attempted, since channel-count negotiation joins rate
negotiation in the same `open()` path.

---

## O-002: How M1 gets verified on a host with no audio path

**Status:** **Accepted** — option 1 was built, and it outlived the problem it was proposed for
**Date:** 2026-08-01 · **Reframed:** 2026-08-01 (session 2) · **Closed:** 2026-08-12

**Context.** M1's debug facet exists to draw every field of `AudioFrame` so the numbers
can be trusted before anything is built on them. But the only development machine today is
macOS arm64, which has **no ALSA** and therefore no audio output path — so on the machine
where the work happens, there is nothing to verify against.

**Options on the table, none chosen.**

1. **`NullSink` plus a PCM-dump sink.** The analysis stage runs headless against a fixture
   file on any platform. Cheapest, keeps CI honest, and has the side benefit of making the
   analysis stage genuinely unit-testable — a known-frequency tone should land in a known
   bin, a known-tempo loop should produce a known `bpm`.
2. **A `CoreAudioSink`.** Real output on the dev host, but a whole platform backend
   written for a machine that is not a target.
3. **Commit to Linux hardware from M1 onward.** Develop against the real target and stop
   pretending macOS is a viable host for the audio half.

Option 1 is the current favourite on cost, and it composes with the `SdlSink` idea in
[O-001](#o-001-the-shape-of-the-audiosink-interface) — SDL3 would give audible output on
macOS without a bespoke backend.

**Why it is Open.** Nothing is written, and the choice partly depends on how O-001 lands.

### Update, 2026-08-01 (session 2) — the premise is void, the option survives

This entry's framing — "the only development machine today is macOS arm64, which has no
audio output path" — **no longer describes reality**. Under D-022 the work happens on the
rack machine, which has a working HDMI endpoint wired to the receiver. There is no
host-without-audio to design around.

That kills options 2 and 3 as *motivated by this problem*: a `CoreAudioSink` would be a
backend for a machine that left the project, and "commit to Linux hardware" is contrary
to D-022.

**Option 1 survives on independent merit, and should be re-justified rather than
inherited.** The headless decode → analyze → dump path was never really about the Mac. It
is what makes the analysis stage unit-testable — a known-frequency tone landing in a known
bin, a known-tempo loop producing a known `bpm` — and what lets `AudioFrame` output be
diffed against a golden file in CI. That value is unchanged, and O-005's resolution makes
it concrete: with no render thread, `time_seconds` carries the analysis-stamped value and
every dumped frame is deterministic.

**The issue title is now misleading** and should be re-worded away from "a host with no
audio path" toward what it is actually for: an offline, deterministic analysis harness.

### Closed, 2026-08-12 — option 1, and it was never scaffolding

`holocron-analyze` is that harness and it is permanent rather than temporary. The
re-justification the update above asked for is what actually happened, and the
evidence is stronger than the argument was:

- **It found two bugs within minutes of existing**, both at the *start* of a
  track, and both invisible to a unit-test suite that had only ever asserted on
  steady state (#44).
- **The golden file exists** — `tests/fixtures/analysis-golden.csv`, 750 frames of
  a generated fixture, compared field by field against the harness's own CSV
  writer so the golden guards real output rather than a second copy of it. That
  was one of M1's last two exit criteria, closed 2026-08-10.
- **It ran on the Shield**, which is the use nobody predicted. Against the same
  tone through Windows/MSVC and Tegra/clang: 21,802 of 21,996 cells bit-identical,
  182 inside the golden's own tolerance, and all 12 exceedances differing by
  exactly one printed ULP. M1's whole spine confirmed on a second architecture,
  with no window, no GL context and no audio device involved.

**The argument generalised beyond audio**, which is the part worth carrying
forward. `holocron --frames N --shot out.bmp` is the same escape hatch for the
renderer, and it found two layout defects that no exit code could have shown: a
facet that draws the wrong thing and one that draws the right thing are
indistinguishable to a test that only checks whether the process exited cleanly.

---

## O-003: Whether bit-perfect at native rate survives Windows

**Status:** **Accepted** — bit-perfect survives Windows, and a refusal is reported rather than hidden
**Date:** 2026-08-01 · **Reframed:** 2026-08-01 (session 2) · **Closed:** 2026-08-12

**Context.** `docs/audio-frame.md` §2 states unconditionally that the output path opens at
the file's native rate and stays bit-perfect. On Linux and HDMI to the Onkyo, that holds.

Many Windows HDMI and onboard endpoints offer only **48 / 96 / 192 kHz** in exclusive
mode. A 44.1 kHz rip — which is most of the library — cannot be played bit-perfect at its
native rate there at all.

**Options.**

- Fall back to shared mode on Windows and accept the OS mixer's resampling.
- Resample in-process and stop calling it bit-perfect on that platform.

Either way, §2's promise needs a platform qualifier. Note that this affects only the
**output** path — [D-004](#d-004-analysis-runs-at-a-fixed-48-khz-regardless-of-file-rate)
means the analysis tap is resampled to 48 kHz anyway, so crystal behaviour is unaffected
by whichever way this lands.

**Why it is Open.** Windows is a future target and no `WasapiSink` exists. But the claim
is already written down as unconditional, so the wording should be qualified well before
any Windows build ships.

### Update, 2026-08-01 (session 2) — no longer hypothetical

**Windows is now the target (D-022), so this entry is live and blocking rather than
anticipatory.** It also has measurements. Exclusive-mode stereo support was probed
directly via `IAudioClient::IsFormatSupported` on both active render endpoints:

| Rate | Family | `Realtek Digital Output` (S/PDIF, **not** the theater path) | `4 - AV Receiver` (HDMI, the theater path) |
|---|---|---|---|
| 44.1 kHz | 44.1 | **yes** (16-bit, 24-in-32) | not measurable |
| 48 kHz | 48 | yes | not measurable |
| 88.2 kHz | 44.1 | **no** | not measurable |
| 96 kHz | 48 | yes | not measurable |
| 176.4 kHz | 44.1 | **no** | not measurable |
| 192 kHz | 48 | yes | not measurable |

Two findings, and the second matters more than the first:

1. **The predicted wrinkle is real but narrower than written.** This entry says Windows
   endpoints "offer only 48 / 96 / 192". On the measured endpoint, 44.1 itself *is*
   supported — it is 88.2 and 176.4 that are refused. So the exposure is not "most of the
   library"; CD rips at 44.1 play bit-perfect, and only the 44.1-family hi-res rates fall
   back. That is a much smaller problem than the entry assumes, and the wording overstates
   it in the opposite direction from §2.
2. **The theater endpoint could not be measured at all.** Every rate returned
   `AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED` (`0x8889000E`) — the "allow applications to take
   exclusive control" policy is disabled on that endpoint, confirmed in the registry as
   `0`. **This is a machine setting, not a hardware or driver limit**, and until it is
   changed nothing can be concluded about what the Onkyo actually accepts. The numbers
   above come from an S/PDIF endpoint that is not in the signal chain and should not be
   generalised to it.

Both endpoints report a shared-mode mix format of 2 ch / 48000 Hz / 32-bit float, with a
10 ms default and 3 ms minimum device period.

**What this entry still needs:** the exclusive-mode policy enabled on the HDMI endpoint,
the rate matrix re-run against the receiver, and only then a choice between shared-mode
fallback and in-process resampling. Note that the receiver must be powered on and on the
correct input for its EDID — and therefore its advertised formats — to be the ones
Windows sees, exactly as [[Theater-and-Signal-Chain]] warns.

### Closed, 2026-08-12 — it survives, and the third option was the right one

**The answer is yes, on this rack.** `WasapiSink` opens the theater HDMI endpoint
in exclusive mode at **44.1 kHz**, bit-perfect, at a 160-frame period with no
dropouts across a full track. Most of the library is 44.1 kHz rips, which is the
case the entry was worried about, and it is the case that works.

**Neither option on the table was taken.** The entry offered a choice between
shared-mode fallback and in-process resampling — both of which silently change
the samples — and #32 chose a third: **the sink reports `kRateUnavailable` and
never resamples without saying so.** A sink that quietly resamples has broken §2's
promise with no way for anyone to detect it, and the caller is the right place to
decide what to do instead. `is_bit_perfect()` is a question that can be *asked*,
computed from what was actually negotiated, and the player prints the answer every
run.

**§2 did get its platform qualifier**, which is the thing the entry said was
needed most urgently — and it is now carried by the program rather than only by
the prose. On the Shield the same mechanism reports `false` with a reason, which
is D-063.

**The exclusive-mode policy turned out to need two checkboxes, not one.** "Allow
applications to take exclusive control" permits exclusive mode at all; "Give
exclusive mode applications priority" lets it preempt a stream already running.
With only the first ticked, `open()` returns `kDeviceBusy` whenever anything else
is playing — which on a desktop is most of the time. That is why `open()` returns
an error enum rather than a bool: "not permitted by policy" and "device busy" are
different problems with different fixes, and **both were hit on this hardware, in
that order**.

**What is left is a footnote rather than a decision.** The rates *above* 44.1 on
the theater HDMI endpoint remain unprobed. The one endpoint ever measured that way
was S/PDIF and is not in the signal chain: it accepted 44.1, 48, 96 and 192 and
refused 88.2 and 176.4. Nothing about the Onkyo should be inferred from it, and
nothing depends on the answer today.

---

## Adding an entry

1. Take the next free ID: `D-nnn` for a decision, `O-nnn` for something genuinely
   undecided.
2. Use the same fields: **Status**, **Date**, **Context**, **Decision**,
   **Consequences**, and a **Revisit if** line whenever a concrete condition would reopen
   it. Add **Sign-off** if it is one of the `docs/audio-frame.md` §9 items.
3. If it replaces an existing entry, mark the old one `Superseded by D-nnn` and link both
   ways. Do not edit the old reasoning — it is the record of why the old answer looked
   right.
4. When an `Open` entry is resolved, change its status, add the **Decision** and
   **Consequences** that were missing, and keep the ID.
5. If a decision was verified empirically, **say so and give the numbers**. The entries
   here that cite 9000 to 10286 bytes, 108 Hz, 23.4375 Hz, or `sizeof == 10768` are the
   ones that will still be believed in a year.

---

## O-004: Whether a band index has a fixed meaning

**Status.** **Accepted** · **Raised.** 2026-08-01 · **Decided.** 2026-08-01 (session 2) · **Tracking.** [#15](https://github.com/roguen/holocron/issues/15) · **Sign-off.** `docs/audio-frame.md` §9 item 8

**Context.** D-002 makes `AudioFrame` a single contract whose whole value is that a field
means the same thing everywhere — bind `band[5]` in a crystal and it behaves identically
on every install. But `docs/audio-frame.md` §3 describes the band range as
`[band_low_hz, band_high_hz]` with *gatekeeper defaults* of 30 Hz to 16 kHz. Configurable.

If a user widens that range, `band[5]` covers a different frequency span, and every
crystal in the vault that binds that index quietly means something else on that machine.
No error, no warning, and no way for the crystal to detect it. The same applies to the
bass/mid/treble crossovers.

This was not designed in — it is a collision between two decisions that each looked
right alone. It partially voids the guarantee D-002 exists to provide, and it was not
among the original seven sign-off items.

**Options.**

1. **Fix the edges as `constexpr`** alongside `kBands`. Loses tunability, gains the
   guarantee. Consistent with `kAnalysisRate` already being fixed for exactly this reason
   (D-004).
2. **Keep them configurable but publish them** — `band_edge_hz[kBands+1]` on the frame,
   or queryable from the analysis engine. Costs 132 bytes and does not help a shader that
   hardcodes an index.
3. **Keep configurable, document loudly** that band indices are installation-specific and
   crystals should prefer `bass`/`mid`/`treble` or the array's overall shape.

Option 1 is most consistent with the rest of the contract.

**Decision.** **Option 1 — the band edges are fixed as `constexpr` alongside `kBands`.**
`band_low_hz` and `band_high_hz` stop being gatekeeper-configurable and become part of
the contract, exactly as `kAnalysisRate` already is under D-004.

**Consequences.**

- `band[i]` now means the same frequency span on every installation. The
  one-definition-everywhere guarantee D-002 exists to provide is restored in full, and a
  crystal that binds an index is portable by construction rather than by convention.
- The gatekeeper loses two knobs. That is the whole cost, and it is deliberate: the
  configurability was never asked for, it arrived as a default, and it silently voided a
  guarantee the rest of the contract is built on.
- §3's arithmetic becomes fixed rather than illustrative. With 30 Hz–16 kHz over 32
  bands, the ratio stays 1.2168 and **bands 0–6 remain correlated below 108 Hz** — that
  property is now a permanent, documented consequence rather than an artefact of one
  configuration.
- Crystals may bind individual band indices without hedging. The advice to prefer
  `bass`/`mid`/`treble` becomes a stylistic preference, not a correctness requirement.

**Revisit if** a real need for per-room band tuning appears — but note that need is
better served by a display-side curve than by moving the analysis edges underneath the
vault, and that the crossovers for `bass`/`mid`/`treble` are a separate question from the
band array's edges.

---

## O-005: Who owns `time_seconds`

**Status.** **Accepted** · **Raised.** 2026-08-01 · **Decided.** 2026-08-01 (session 2) · **Tracking.** [#16](https://github.com/roguen/holocron/issues/16) · **Sign-off.** `docs/audio-frame.md` §9 item 9

**Context.** `audio_frame.hpp` and `docs/audio-frame.md` §7 both say `time_seconds` is
written by the **render** thread at the moment it takes the frame — deliberately, so it
is that render frame's own wall clock: strictly increasing, never repeated, free of
analysis-hop jitter, and safe to animate from.

Everything else about the struct describes the opposite direction of flow. The analysis
thread writes into a spare slot and atomically swaps; the `static_assert`s exist to make
that `memcpy` safe. So three things are undefined:

1. What does the analysis thread put in `time_seconds` in the published slot?
2. If the render thread stamps the **shared** slot rather than its own copy, that is a
   data race against the analysis thread's next write into it.
3. An offline harness has no render thread. For the fixture-replay path in O-002, every
   dumped frame's `time_seconds` is meaningless and cannot be diffed against a golden
   file — which is exactly the workflow that would make the analysis testable.

**Options.**

- **Analysis thread stamps it**, render leaves it alone. Loses the jitter-free property
  §7 sells.
- **Render thread stamps its own private copy** after the triple-buffer read, never the
  shared slot. Keeps the property and closes the race — but needs saying explicitly,
  because the current wording does not distinguish the two.
- **Move wall clock off `AudioFrame`** entirely and pass it to facets alongside `dt`.
  Cleanest separation; a small change to the facet signature.

The second is the smallest correct fix. The third is the most honest about what the field
actually is.

**Decision.** **Option 2 — the render thread stamps its own private copy** after the
triple-buffer read, and never writes to the shared slot.

**Consequences.**

- The data race is closed by construction. The render thread's only interaction with
  shared memory stays a read; nothing on the render side ever writes where the analysis
  thread will write next.
- §7's property survives intact: `time_seconds` remains that render frame's own wall
  clock — strictly increasing, never repeated, free of analysis-hop jitter, and safe to
  drive continuous animation from.
- **What the analysis thread writes into the published slot must now be specified, not
  left undefined.** It writes a defined value — the natural choice is the analysis-side
  timestamp of that frame, so the offline path has something meaningful — and the render
  thread overwrites it in its private copy. Whichever value is chosen, it is documented
  rather than incidental, because "undefined" is what made this an issue.
- The **offline harness works**: with no render thread, no overwrite happens, and every
  dumped frame carries the analysis-stamped value. That is deterministic and diffable
  against a golden file, which is the workflow O-002 depends on.
- The read path gains a documented obligation. Taking a frame from the triple buffer and
  reading `time_seconds` off the *shared* slot is now a bug with a name, and it is the
  kind that produces plausible-looking output — so it belongs in the debug facet's
  checks, not only in prose.

**Revisit if** the facet signature is reworked for another reason, at which point
option 3 — moving wall clock off `AudioFrame` entirely and passing it alongside `dt` —
becomes cheap and is the more honest separation.

---

## O-006: Which OpenGL version Holocron targets

**Status.** **Accepted** · **Raised.** 2026-08-01 · **Decided.** 2026-08-01 (session 2) · **Tracking.** [#12](https://github.com/roguen/holocron/issues/12)

**Context.** M1 specifies an **OpenGL 4.5 core** context. The development host is macOS
arm64, where Apple's OpenGL implementation is deprecated and **frozen at 4.1 core** — a
4.5 context cannot be created there at all. Everything a modern renderer reaches for
above 4.1 is absent: direct state access (`glCreateBuffers`, `glTextureStorage2D`),
compute shaders and SSBOs (4.3), `KHR_debug` (4.3), `ARB_clip_control` (4.5).

This compounds O-002. That entry frames "M1 cannot be verified on the only machine that
exists" as an audio problem, and all three of its remedies address only audio. The render
half is equally unrunnable on the dev host, and the debug facet — the tool that makes the
analysis numbers trustworthy — is a *renderer*.

**Options.**

1. **Target 4.1 core.** Runs everywhere including macOS; gives up DSA, compute and SSBOs
   for the life of the project.
2. **Target 4.5 with an extension-gated 4.1 path.** Every target first-class, two
   renderers forever.
3. **Target 4.5, accept macOS is compile-only.** Simplest code; the dev host can never
   run the debug facet.
4. **Vulkan via MoltenVK, or ANGLE.** Keeps every target first-class at a much larger
   cost, and libprojectM (D-012) would have to be reconciled with it.

Must be settled **before the CMake target exists** ([#13](https://github.com/roguen/holocron/issues/13)),
because the answers diverge structurally rather than incrementally. Note the constraint
from D-012: libprojectM renders into the shared context, so whatever profile wins has to
be one libprojectM 4.x supports.

### Update, 2026-08-01 (session 2) — the constraint no longer exists

**The 4.1 cap was a property of the macOS dev host, and that host is gone** (D-022). The
rack machine was measured directly rather than inferred from a driver version: a WGL
context was created and queried on the real GPU.

| | |
|---|---|
| `GL_RENDERER` | AMD Radeon RX 6800 |
| `GL_VERSION` | **4.6.0 Core Profile Context 26.7.1.260713** |
| GLSL / extensions | 4.60 · 297 |
| Core contexts created | **3.3, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6 — all succeeded** |

Every feature this entry lists as absent under the 4.1 cap is **present**:
`ARB_direct_state_access`, `ARB_clip_control`, `ARB_compute_shader`,
`ARB_shader_storage_buffer_object`, `KHR_debug`.
`MAX_COMPUTE_WORK_GROUP_INVOCATIONS` is 1024.

**This kills options 1 and 4 outright.** Targeting 4.1 core would now surrender DSA,
compute and SSBOs to satisfy a machine that is no longer in the project, and
Vulkan/MoltenVK existed only to keep macOS first-class. Option 2's second renderer has
nothing left to be second for.

**What remains is a much smaller choice: 4.5 core or 4.6 core.** The recommendation is
**4.5 core** — it is what M1 already specifies, it is comfortably within what this driver
exposes, it satisfies D-012, and 4.6 adds little beyond SPIR-V ingestion that this
project has a use for. Choosing 4.5 also keeps the door open to a future GPU or driver
that stops short of 4.6, at no present cost.

**Decision.** **Target OpenGL 4.5 core.**

**Consequences.**

- M1's original specification stands unchanged; nothing needs rewriting to accommodate
  a lowered target.
- Direct state access, compute shaders, SSBOs, `KHR_debug` and `ARB_clip_control` are
  all available and may be used freely. The renderer is written once, against one
  profile, with no extension-gated fallback path.
- D-012 is satisfied: libprojectM 4.x supports a 4.5 core context, so the M4 facet can
  render into the shared context without a profile negotiation.
- **4.6 is deliberately left on the table rather than taken.** The measured driver
  offers it, but the only material addition for this project would be SPIR-V ingestion,
  which nothing planned needs. Targeting 4.5 costs nothing today and keeps the project
  runnable on a future GPU or driver that stops short of 4.6.
- The blocker framing — "the render half of M1 cannot run on the only machine that
  exists" — is void and should be dropped from the Roadmap.

**Revisit if** a crystal or facet needs SPIR-V, or if libprojectM's requirements move.

---

## D-023: Build system is CMake + Ninja + MSVC, dependencies via vcpkg manifest mode

**Status:** **Accepted**
**Date:** 2026-08-01 (session 2)
**Tracking:** [#13](https://github.com/roguen/holocron/issues/13)

**Context.** There was no build system and no decision on how ten dependencies are
acquired, and `.gitignore` endorsed two mutually exclusive strategies at once. D-022
fixing the platform as Windows removes most of the option space: the system package
manager route that would be natural on Linux does not exist here.

**Decision.** **MSVC Build Tools (C++20) + CMake + Ninja, with vcpkg in manifest mode**
for dependency acquisition. A `vcpkg.json` manifest is committed; dependency sources and
binaries are not.

**Consequences.**

- Dependency versions become reproducible and reviewable, because the manifest is in the
  tree and pins what is used. This is the property the two-strategies ambiguity was
  destroying.
- `.gitignore` must be reconciled to endorse exactly one strategy. Whichever lines
  describe the losing approach are now actively misleading and should go.
- **FFmpeg needs its licence configuration chosen deliberately, not defaulted into.**
  D-010 puts the project under GPL-3.0-or-later, so `--enable-gpl` is permissible but
  `--enable-nonfree` is not, and the port's default feature set must be checked against
  that rather than assumed.
- **libprojectM at M4 may not come from the manifest.** D-012 requires dynamic linking
  through the C API to keep the LGPL boundary intact; if the vcpkg port links statically
  by default, it has to be handled separately rather than bent into the manifest.
- CI implications are real and unresolved: see D-022's note that CI currently never
  builds for the target platform.

**Revisit if** vcpkg proves unable to supply a dependency under an acceptable licence
configuration, in which case `FetchContent` for that one dependency is the fallback
rather than a wholesale change of strategy.

---

## D-024: pocketfft for the FFT, libebur128 for loudness, onset detection in-tree

**Status:** **Accepted**
**Date:** 2026-08-01 (session 2)
**Tracking:** [#9](https://github.com/roguen/holocron/issues/9)

**Context.** The analysis stage needs an FFT and a loudness meter. D-010 puts the
project under GPL-3.0-or-later, so GPL dependencies are *compatible* — which means this
was a technical choice rather than a licensing one, and the licence question that
usually decides it did not apply.

**Decision.**

**FFT: `pocketfft`** — BSD-3-Clause, header-only (`pocketfft_hdronly.h`). The same
implementation SciPy and NumPy use, so its accuracy is exercised far harder by other
people than this project ever will.

**FFTW was rejected on cost, not licence.** It was genuinely available under D-010. But
the workload is a **2048-point real FFT at 93.75 Hz** — roughly 190k points per second,
which is nothing. FFTW's advantage is planning and SIMD for large or repeated transforms
at scale; paying a heavier dependency and a GPL-2.0 obligation to accelerate something
already this cheap is the wrong trade. KissFFT was the runner-up and would have been
fine; pocketfft wins on accuracy pedigree and on needing no separate build.

**Loudness: `libebur128` 1.2.6** — MIT. It implements **ITU-R BS.1770-4 directly**,
which is exactly what `loudness_short` is specified as. Hand-rolling it would mean
reimplementing the K-weighting filter and the gating logic, and getting either subtly
wrong produces a number that *looks* plausible and is not comparable across tracks —
which would destroy the only reason the field is left un-normalized (D-007).

**Onset detection: in-tree, no library.** `AudioFrame`'s contract is monotonic counters
plus a decaying strength (D-005), specified precisely because the render and analysis
threads run at unrelated rates. No off-the-shelf detector provides those semantics.
aubio is GPL-3.0 and therefore compatible, but it brings its own pipeline, buffering
assumptions and notion of time, none of which line up with a fixed 48 kHz tap publishing
at 93.75 Hz into a triple buffer. The adaptive-threshold spectral flux this needs is a
modest amount of code and is better owned than adapted.

**Consequences.**

- **The FFT is reached through exactly one translation unit** and linked `PRIVATE`, so
  nothing above the analysis stage knows which library is in use. Revisiting this is
  contained rather than invasive — which is the property that made it safe to decide
  quickly.
- Both libraries are permissive. Neither adds a redistribution obligation beyond
  attribution, which [#7](https://github.com/roguen/holocron/issues/7) already has to
  cover.
- Nothing here touches the contract. `AudioFrame`'s fields, units and ranges are
  independent of which library computes them.

**Revisit if** profiling shows the FFT is material — it will not at these sizes — or if
multichannel analysis changes the loudness requirement.

---

## D-022: The rack machine runs Windows, and Windows is the target

**Status:** **Accepted**
**Date:** 2026-08-01 (session 2)
**Supersedes:** the "Linux primary" premise recorded in [[Theater-and-Signal-Chain]] and
the "target is Linux" framing in [[Working-Agreement]] §3.

**Context.** Every document written before this entry assumed a two-machine world: a
macOS arm64 development host and a Linux x86-64 destination. That assumption is behind
O-001, O-002, O-003 and O-006, and behind the ALSA references in the normative contract.

The destination machine now exists and was inspected. **It runs Windows 10 Pro and will
continue to.** The hardware is as designed — Intel i3-9100F, 16 GB RAM, Radeon RX 6800
(16 GB), 466 GB WDC WDS500G2B0C SSD — and the signal chain is real: the connected
display's EDID reads `ONK` / `AV Receiver`, confirming the Onkyo is in the chain and is
the active output. There is a single Windows partition, no Linux partition, no
unallocated space, and no WSL distribution.

**Decision.** **Windows is the target platform.** Linux is not a planned target. It stays
available as a fallback if some requirement turns out to be genuinely unsatisfiable on
Windows, but that would mean rebuilding the box from a fresh OS install and is explicitly
not desirable.

**Consequences.** This is load-bearing for four open entries and one accepted one:

- **O-001 (`AudioSink` shape) is now forced rather than preferred.** WASAPI is not a
  future target; it is the only target. The pull/callback interface stops being the
  leading candidate and becomes the only one that can work, and the constant-latency
  premise the analysis tap depends on is the thing most at risk. This *raises* O-001's
  priority — it was never affected by the move in the sense of changing shape, but it is
  now on the critical path.
- **O-002 loses its premise entirely.** "A host with no audio path" is false here; there
  is a working HDMI endpoint wired to the receiver. What survives on independent merit is
  the headless fixture-replay path, which is what makes the analysis diffable in CI.
- **O-003 is promoted from a future concern to a live one**, and now has measurements.
  See that entry.
- **O-006's blocker premise is dead.** See the update above.
- **D-017 (CI runs on Linux) needs revisiting.** Its rationale was that the target was
  Linux and the dev host could not see Linux-only faults. The target is now the machine
  the work happens on, which inverts the argument. Linux CI still has value — it is a
  free second compiler and catches case and line-ending faults that Windows cannot see —
  but it is no longer testing the deployment platform, and **CI that never builds for the
  target is a gap**. Tracked as a new issue rather than silently amended here.

**What does not change.** Nothing about the analysis contract. D-004 fixes the analysis
tap at 48 kHz regardless of platform, so crystal behaviour is unaffected by any of this.
The `AudioFrame` layout, the band arithmetic, and the envelope and auto-gain rules are
platform-independent by design, which is the design working as intended.

**Revisit if** a hard requirement proves unsatisfiable on Windows — the two candidates
are exclusive-mode rate coverage (O-003) and any libprojectM packaging problem at M4.

---

## D-025: Copyright is held by Roguen Keller personally

**Status:** **Accepted**
**Date:** 2026-08-02 (session 3)
**Closes:** the SPDX-header question that was tracked as an issue, now deleted.

**Context.** Two headers already read `Copyright (c) 2026 Roguen Keller`, chosen to match
the git identity rather than because the question had been answered. Two things were
genuinely open: whether an LLC visible in the account context was the correct holder, and
whether anything about the development environment created an outside claim.

**Decision.** **The copyright holder is Roguen Keller.** No change to the existing SPDX
headers; new files carry the same line.

**On the LLC.** All Terrain Development LLC pays for the tooling used to build this, and
Roguen Keller is its sole owner. Paying for a tool does not make the tool's vendor or the
paying entity the author of what is made with it, and attributing personal work to the
LLC would be less accurate rather than more. The relationship is recorded here so the
question does not get re-opened from the account context alone.

**On the development environment.** An earlier machine's *global* git identity was an
unrelated work address — configuration inherited by the clone, nothing more. It was never
used: every commit in this repository's history is authored under the GitHub noreply
address that `scripts/setup-git-identity.sh` configures, and no tracked file has ever
carried the other address. This work is personal, was done on personally owned hardware,
and used no employer resources. The owner has confirmed all of the above.

**Consequences.** The question is settled and should not be re-raised on the strength of
an email address in a tooling account. If the LLC ever becomes the correct holder --
because the project is assigned to it, or because it starts funding work rather than
tools -- that is a new decision superseding this one, and the cost of making it grows
with every file that carries a header.

**Not legal advice.** This records the owner's determination about his own work. It is a
project decision, not an opinion about anyone's agreements.

---

## D-026: The licence rule sits at the repository boundary, not in the loader

**Status:** **Accepted**
**Date:** 2026-08-03 (session 4)
**Supersedes:** the load-time enforcement shipped in `v0.1.13` under
[#10](https://github.com/roguen/holocron/issues/10). Same goal, wrong place.

**Context.** `v0.1.13` reserved `author`, `license` and `source_url` on the crystal
manifest and made the LOADER refuse a crystal declaring a NonCommercial or NoDerivatives
licence, or one naming a source without an author. The reasoning was that a licence you
collect and never check is the shape this project has deleted three metrics over. That
reasoning was sound and it was applied to the wrong object.

**What was wrong with it.** Copyright obligations attach to **distribution**, not to use.
A crystal sitting on the owner's own disk, drawn on his own machine, raises no licence
question whatever its manifest says. Refusing to draw it policed something nobody has a
claim over -- and it broke precisely the authoring loop hot reload had just been built to
make fast: adapt a shader, save it, watch the player decline to render.

The owner raised it directly -- *"license items are getting in the way ... I just want to
build this for myself"* -- and was right. The framing that resolved it: the public GitHub
repository, not his use of the software, is the only act of distribution in the picture.

**Decision.** The loader has **no opinion**. It reads the three keys, stores them, and
cannot fail over any of them; an empty value is taken as absent rather than rejected.
`publishable()` answers the publishing question instead, and the **test suite** applies it
to `crystals/` and to nothing else. A crystal adapted from anywhere may be kept in a vault
of the owner's own and drawn freely -- `--vault` points anywhere.

**Consequences.** The enforcement surface is now a single test, which says so in its own
comment: delete it and nothing anywhere checks. `CONTRIBUTING.md` was rewritten to state
that the project is **not accepting code contributions**, removing the one irreversible
act available here -- a merged outside contribution cannot be withdrawn by unilateral
decision and permanently ends the ability to relicense.

**A known gap, left open deliberately.** The refusal list catches `-NC-` and `-ND-` SPDX
segments. It does **not** catch `CC-BY-SA-3.0`, which is also GPL-incompatible;
`CC-BY-SA-4.0` is fine because Creative Commons declared it one-way compatible with GPLv3
in 2015. Recorded rather than closed, because the rule now governs only what one person
commits to one vault.

---

## D-027: `--trim-ms` is a difference, not a latency, and it measures zero

**Status:** **Superseded by [D-028](#d-028---trim-ms-measures-85-and-the-instrument-is-the-hard-part)**
**Date:** 2026-08-03 (session 4)
**Closes:** the last M1-era item that only the owner could do.

> **The reasoning below stands; the number does not.** The framing — that the trim
> is a *difference* between audio and display latency rather than a latency — is
> correct and is carried forward. The measured value of zero was an artifact of
> the instrument used to take it, which drove its flash from an **envelope** whose
> peak lands after the transient. D-028 records the corrected value and the three
> further instruments it took to get there.

**Context.** §1 and D-004 put the analysis tap at "the playback point minus output device
latency", with the residue trimmed by hand. Every document described that residue as
latency *downstream of the device clock* -- the DAC, the HDMI link, the receiver's
processing -- defaulting to zero, meaning "no trim applied" rather than "no latency
exists". Every handoff since M1 listed it as blocked on the owner.

**What the measurement exposed.** The description was incomplete in the direction that
makes a zero look like a non-answer. The judgement is made by **watching a screen**, and
the display's own input lag pushes the opposite way:

```
trim = audio latency after the device clock  -  display latency
```

**Decision.** `trim_ms = 0.0` on this rack, recorded as a **measurement**. Bracketed
rather than guessed: both `+40` and `-40` were judged worse, which is the step separating
a measurement from the first value anybody tried. It means **"under roughly 20 ms"**, not
"exactly nothing" -- judging a full-field flash against a kick drum by eye does not
resolve finer than that, and a number that cannot state its own resolution invites more
confidence than it earned.

**Consequences.** Zero does **not** mean the Onkyo adds nothing; it means the two
latencies roughly cancel. The value belongs to a **whole rack** rather than to a box in
it, so changing the display -- or taking the receiver out of a direct mode into one doing
real processing -- invalidates it.

**Why it went unmeasured for a milestone, and what changed.** Measuring meant restarting
the player for every candidate, which loses your place in the track and turns a comparison
into a chore. `--calibrate` now moves the trim with the arrow keys while the track plays
and prints the lines to paste into `gatekeeper.toml`. The lesson generalises: **a
measurement nobody can take easily is a measurement that does not get taken.**

Also measured in the same run, on real music rather than a synthetic probe: placing the
tap by position rather than newest-wins corrects **51.1 ms**.

---

## D-028: `--trim-ms` measures −85, and the instrument is the hard part

**Status:** **Accepted** — value refined to **−90**, then **superseded by −30** on
2026-08-10 when the projector evening changed the link. The framing below is
unchanged and is what produced all three numbers; see the addendum at the end and
D-061.
**Date:** 2026-08-03 (session 4), addendum 2026-08-04, superseded 2026-08-10
**Supersedes:** [D-027](#d-027---trim-ms-is-a-difference-not-a-latency-and-it-measures-zero), whose framing is kept and whose number was wrong.

**Decision.** `trim_ms = -85` on this rack: RX 6800 into an Onkyo TX-RZ720 in
**Direct**, out to a **BenQ TK800** projector at 4K, WASAPI exclusive at a 160-frame
period. Negative because the projector is slower than the audio path.

**Rated input lag is about half the real figure.** The TK800 is rated 44 ms and behaves
like ~85. A rated number is measured at 1080p, usually to mid-frame, and excludes 4K/HDR
processing and the one to two refreshes of vsync'd present pipeline between drawing a
frame and it reaching the screen. **Expect roughly double any published figure, and
measure rather than deriving.** An earlier prediction of −45 was made by trusting the
rated number and was wrong for exactly this reason.

### Four instruments, four different ways of being wrong

This is the part worth keeping. Every wrong answer came from the **instrument**, not
from the quantity, and none of them announced themselves as broken.

| Reported | Judged against | Fault |
|---|---|---|
| `0` | `onset_strength` | An **envelope**. Its peak lands after the transient that caused it, so aligning to the peak biases positive by the attack time. |
| `-235` | `pulse`'s rotation | Six-fold symmetry: the picture looks identical every sixth of a beat, so "aligned" is ambiguous across a twelfth of a beat and the sweep has no optimum. Also **unphysical** — it requires the audio path to have negative latency, which is what finally killed it. |
| unusable | a step at `beat_phase` | The tracker's **phase varies by over 100 ms between tracks** (−10.7 ms on one, +96 ms on another, stable within each). Issue #94. |
| "completely random" | `onset` gated on `bass_norm` | The gate was **anti-correlated with its own purpose**. `bass_norm` is an envelope with an attack, so its median value *at the onset frame* is 0.12 — it rejects the kick itself and passes whatever onsets land during the decay of previous ones. |

**The general lesson: a measurement is only as good as the thing it is judged against.**
Four failures, zero of them in the quantity being measured.

**What finally worked.** A generated click track — one bright click per second with
silence between (`scripts/make-calibration-tone.ps1`), and an instrument bound to
exactly one field: the raw `onset` **boolean**, true for one analysis frame at the
transient, with nothing interpreting in between.

Two design points that were got wrong first and are worth recording. The click is
**bright, not kick-shaped**: one cycle of 55 Hz lasts 18 ms, so a low sound arrives as a
swell and cannot be pinned the way a bright transient can — making the reference
pleasant made it less timeable. And it must be **normalised**, because the noise edge and
the tone body sum past full scale and hard-clip precisely the transient the file exists
to make timeable.

**Music cannot be the reference.** Real material fires around four onsets a second and
no listener can say which one a given flash belonged to. That is not a tuning problem; it
is the absence of an unambiguous event.

**Consequences.** The value belongs to the whole rack — projector, resolution, receiver
listening mode. Re-measure with `--calibrate` after changing any of them. `audio.lead_ms`
must stay comfortably above `|trim_ms|`, or the request is clamped on some frames and not
others and the placement jitters between two values.

### Addendum, 2026-08-04: refined to −90, and a fifth failed instrument

**Not superseded**, because nothing above is retracted. The value moved 5 ms — inside its
own stated error bar — and the reasoning is unchanged. Recorded here rather than as a new
entry because a refinement within the uncertainty is not a different decision.

**`trim_ms = -90`.** Bracketed against a generated click track: clearly early at −135,
clearly late at −50, midpoint **−92.5 ± 42 ms**, recorded as −90 on the 5 ms grid the
tool steps in.

**The old −85 survives as corroboration rather than being discarded.** It sits well
inside the new bracket, and it was taken with a different instrument on different
material. Three independent estimates now agree, which is what makes this a property of
the rack rather than of whatever was playing:

| Method | Result |
|---|---|
| This bracket, synthetic click track | −92.5 |
| Earlier sweep against real music | −85 |
| Arithmetic: rated 44 ms lag, roughly doubled | ≈ −88 |

**A fifth instrument failed first.** The raw `onset` boolean — unbiased and the right
idea — is true for exactly one analysis frame, and a 10.7 ms event sampled by a 16.7 ms
render loop is missed constantly. The owner reported flashes arriving in unpredictable
bursts of two to four, which is exactly what that looks like from the couch.

**What finally worked was the field D-028 rejected.** That rejection confused the
envelope's *peak* with its *leading edge*. The peak lags; the edge does not. A **curve**
on the envelope reads the peak, a **step** reads the edge. Across 165 clicks, every
threshold from 0.02 to 0.5 catches 165/165 with an identical **5.3 ms** lag — half a
frame of quantisation, not an attack time. The threshold only chooses how long the flash
stays up.

**The technique is now `docs/calibrating-sync.md`** rather than folklore spread across a
script, an instrument, a CLI flag and forty lines of config comment — none of which was
findable by someone asking how to re-measure. The forty lines collapsed to a pointer,
because two copies of the same instructions drift and this project has been bitten by
exactly that.

---

## D-029: The primary use case is casting from Plexamp, and Holocron is the target

**Status:** **Accepted**
**Date:** 2026-08-04 (session 4)
**Settles:** what Holocron is *for*, which had been described two different ways in two
different places.

**Context.** The README and `CLAUDE.md` both said Holocron "browses a Plex Media Server".
This page's own [[Roadmap]] already said something else — M5's first exit criterion has
always read "Holocron appears as a cast target in the Plex mobile app". Nobody had
noticed the two disagreed, and the README's version implied building a library browser
that nobody wanted.

Asked directly, the owner was unambiguous: *"I am not seeking to make a music player."*
He uses **Plexamp on a Pixel 10** and casts to the theater.

**Decision.** **Holocron is a Plex playback target.** You are in Plexamp, you pick an
album, you cast it, and the room fills with music and light. There is no Holocron
interface to drive and no second library to browse.

M5 is therefore **the milestone that matters** — everything before it is the engine, and
it is what turns this from a thing you launch into a thing you cast to. M6 loses library
browsing entirely: Plexamp is a better browser than this project would build, it is
already in the owner's hand, and a copy of it on the projector would be strictly worse.

**What this does NOT change: the architecture.** Holocron still decodes, still owns the
audio device, still places the analysis tap at the playback point. Bit-perfect exclusive
mode, `FrameHistory`, and D-028's trim all stand. Only the entry point moves.

**A third reason for being the player, found while checking the alternative.** The
obvious other design was a visualizer on the Shield watching Plex play. **The operating
system does not permit it.** Android only lets one app capture another's audio if the
playing app allows it — a one-line manifest opt-out entirely at Plex's discretion — and
Android TV runs a single fullscreen app, so a separate visualizer has nowhere to draw.
The platform pushes toward one app that does both, which is what this already was. That
now sits in the README beside the two reasons already recorded.

**The Shield becomes M8, deliberately after M5.** The Companion protocol is pure
networking and ports to Android unchanged; the platform layer does not port at all.
Doing the protocol on Windows first de-risks the unknown half without also fighting a new
platform — and the PC already drives the same Onkyo and the same projector, so the entire
use case can work end to end before any porting begins. Windows remains the target until
that is explicitly revisited (D-022).

---

## D-030: cpp-httplib serves the Companion endpoints, rather than a hand-rolled server

**Status:** **Accepted**
**Date:** 2026-08-04 (session 5)
**Settles:** the one M5 dependency question, asked under `CLAUDE.md`'s rule that a new
dependency needs the owner's approval.

**Context.** M5 needs an HTTP server for the Plex Companion `/player/...` endpoints.
The endpoints themselves are simple — GETs with query parameters, returning small XML
documents — so hand-rolling one was a real option and was put to the owner alongside
cpp-httplib.

**Decision.** **cpp-httplib**, MIT and header-only, already in vcpkg and pinned by the
same `builtin-baseline` as everything else. `default-features` is off: the port's
optional features are OpenSSL, zlib and brotli, and Companion is plain HTTP on the LAN,
so none applies. Pulling OpenSSL in for a server that will never terminate TLS would add
a large dependency and its licence-exception handling for nothing.

**Why not hand-roll it.** The endpoints are simple; **HTTP request parsing is not**.
Partial reads, header folding and chunked bodies are the classic quiet failures, and
this is a protocol with **no specification to check an answer against** — so a parsing
bug would present as "the device does not appear in Plexamp", which is indistinguishable
from a protocol mistake. Buying that off for a header-only MIT dependency is cheap.

**Contained the same way every other third-party library here is.** httplib appears in
exactly one translation unit in `src/plex/` and in no header — the pimpl in
`CompanionServer` exists for that and not for compile times, because `httplib.h` drags
`<windows.h>` in on the target. Same rule FFmpeg, SDL, GL and the socket layer are
already held to.

**One behaviour worth recording, because it cost time.** httplib's `stop()` is a no-op
while its internal running flag is still false, so a `start()` that returns before the
listen thread has got that far, followed promptly by a `stop()`, leaves the listener
running and the `join()` waiting forever. `CompanionServer::start()` waits for readiness
before returning. Found by a test **hanging rather than failing**, which is the failure
mode to expect from this class of bug.

---

## D-031: A Plex cast target needs an account, not just a LAN announcement

**Status:** **Accepted**
**Date:** 2026-08-04 (session 5)
**Settles:** how Holocron actually becomes castable, after GDM discovery worked perfectly
and produced nothing.

**Context.** GDM discovery landed and was verified end to end: the media server listed
Holocron at `/clients` with the correct address, port, identifier and capabilities. It
appeared in neither Plexamp nor Plex Web.

**Plex Web is what cracked it.** It is a browser app and **cannot do multicast at all**,
so its device list cannot be coming from the local network. It is scoped to the Plex
*account*. Any player that only announces on the LAN is invisible to it — and to Plexamp.

**Decision. Four things are required, and GDM is only the first:**

| | | Without it |
|---|---|---|
| GDM announcement | puts the player in the media server's `/clients` list | — |
| An account token | `holocron --link` | no account presence at all |
| A device with `provides=player` | created by *any* authenticated request carrying the full `X-Plex-*` header set | not a player as far as Plex is concerned |
| A published connection URI | `PUT /devices/{id}.xml?Connection[][uri]=…` | the device exists, `/api/v2/resources` omits it, and **nothing offers it** |

**The fourth step is the one that hides.** The third *succeeds silently* — the device
appears in `/devices.xml` looking entirely correct, and is simply absent from the list
controllers actually read, because that endpoint only returns devices something can
reach. There is no error anywhere.

**Authentication is the PIN link flow, never a password.** Holocron asks plex.tv for a
code; the sign-in happens on Plex's own page in the owner's browser; what returns is a
token scoped to this device and revocable on its own from the account page. It is also
the flow designed for a device with no keyboard, which is what the Shield becomes at M8 —
so the awkward part is paid for once rather than rewritten there. The token lives in
`gatekeeper.toml`, which is why that file is gitignored and CI fails if it is ever
tracked.

**Registration is not fatal on failure.** A player that refuses to start because plex.tv
is unreachable is worse than one that plays the file you asked for and reports that the
casting half is unavailable.

**The general lesson, and it cost a round trip to learn twice.** `navigation` was dropped
from the announced capabilities on the reasoning that Holocron has no menu and D-029 says
it will not grow one. Sound reasoning; wrong call. With no specification to check an
answer against, **a deviation that looks harmless is indistinguishable from a protocol
mistake**, and the only feedback available is whether a device shows up on a phone. Match
the reference implementation first, trim later with evidence.

---

## D-032: The record's colours are part of the contract, and the pipeline for them takes no new dependency

**Status:** **Accepted**
**Date:** 2026-08-08 (session 6)
**Settles:** how album art reaches a crystal, and what a crystal is guaranteed about it.

**Context.** `TrackContext` has promised a palette since it was written and nothing ever
computed one — the header was not compiled by any target, which is why `glm` was absent
from `CMakeLists.txt` until this session. M5's last exit criterion was to make it real.

**Decision 1: the palette is part of the contract, supplied to every crystal without a
manifest entry.**

Colouring a crystal from the record being played is the cheapest way to make a small vault
feel much larger, and **it only works if every crystal draws from the same swatches**. A
crystal that sampled the art itself would get a different answer per crystal, which is
exactly the outcome a shared palette exists to prevent. Manifest-bound was rejected for
the same reason: anything optional in a manifest is something a crystal can quietly
disagree about. It is also not expressible there — `frame_binding.hpp` maps names to
`AudioFrame` fields and none of these is one.

**Decision 2: no `swscale`, and the colour conversion is written out.** Confirmed with the
owner.

`vcpkg.json` takes FFmpeg with an explicit feature list and states that `swscale` is
dropped because an audio decoder does not use it. Converting one thumbnail per track is
about twenty lines of arithmetic. Taking the dependency would reverse a documented
decision and invalidate the vcpkg cache, which costs roughly twenty-five minutes of
Windows CI on the change that does it.

BT.601 because that is what JPEG specifies, with full-range and limited-range handled
separately — confusing those two crushes blacks or washes the image out, and either way
the palette built from it is confidently wrong with no error anywhere.

**Decision 3: PNG is refused rather than supported, and deferred rather than fixed.** See
issue 116.

PNG needs zlib, which the same `default-features: false` line excludes. Holocron fetches
art through Plex's photo transcoder, which returns JPEG, so nothing is blocked today. The
PNG code path is kept because it costs nothing and starts working the day zlib arrives,
and a PNG is **refused cleanly rather than misdecoded** — which is the property that
matters, since a sleeve of noise would feed the palette confident wrong colours and
report nothing. Adding zlib is the answer when art starts coming from local files, where
embedded PNG is common.

**Decision 4: "dominant" is not "most common".**

The most common colour on a sleeve is usually the border, the background or the black bar
at the top, so ranking by raw population returns five greys for a record that is plainly
red. Population is weighted towards saturated, mid-luminance colour — with a **floor
rather than a cut-off**, so a genuinely monochrome sleeve still yields a usable palette
instead of nothing.

The accent is likewise **not the second most dominant colour**. On a sleeve whose two
largest areas are a mid blue and a slightly darker mid blue, swatch 1 gives a crystal
nothing to draw with. The accent is the most contrasting colour the record actually
contains, above a population floor so a single pixel of JPEG ringing cannot win it.

**Decision 5: two colour spaces, used deliberately, in opposite directions.**

Bucketing and distance are computed in **sRGB**, because its non-linearity is roughly
perceptual, so equal steps there are closer to equal steps to an eye; quantizing in linear
would put most buckets in highlights nobody can tell apart. The **result is linear**,
because linear is what a shader may multiply and add in, and the art texture is
`SRGB8_ALPHA8` so the sampler agrees with it.

**And because `GL_FRAMEBUFFER_SRGB` is off, a crystal must convert back for display.**
`pulse` carries a `to_display()` with the reasoning written out, since this is the first
thing `docs/cutting-crystals.md` will have to explain. Every mistake in this decision is
of the same character: no error, no warning, just colours that never quite match the
sleeve.

**What a crystal is guaranteed.** Five swatches, a primary and an accent, always
populated and never zero — with no art they are a deliberate neutral ramp rather than
black, so a crystal never special-cases the missing case and never renders invisible.
`u_has_art` must be tested before sampling the texture: art arrives asynchronously and is
absent for the first frames of every track.

---

## D-033: The minor version counts milestones finished, not milestone numbers

**Status:** **Accepted**
**Date:** 2026-08-08 (session 6)
**Settles:** what version M5 releases as, given it was completed first.

**Context.** The versioning rule said "minor per completed milestone" and the mapping
spelled that out as `M1 → v0.2.0, M2 → v0.3.0, … M5 → v0.6.0`. That mapping silently
assumed the milestones would be finished in order.

They were not. D-029 made M5 the milestone that matters and it was taken out of order
deliberately, so M5 finished while M2's visual language, M3 and M4 are all still open.

**The two readings, and why neither is obviously right.**

Following the mapping literally publishes **`v0.6.0`** — correct about *which*
milestone is done and wrong about how much, because a reader seeing `0.6.0` reasonably
concludes five milestones are behind it.

Treating it as a count publishes **`v0.2.0`** — correct about how much is done and
disconnected from the milestone's own number, so `v0.2.0` meaning M5 needs explaining
wherever it appears.

**Decision: the count. `v0.2.0` is M5.** The owner's call. A version number is read far
more often than the mapping that produced it, and the failure mode of overstating is
worse than the failure mode of needing a footnote: "five milestones done" is a claim
about the software, while "the second minor release happens to be M5" is a fact about
this project's ordering that the Roadmap already explains at length.

**What was rejected.** `v0.1.17`, a patch, on the grounds that two M5 exit criteria are
still unticked (the on-disk artwork cache and metadata-derived filename sanitising).
Rejected because neither is functional — casting an album works end to end and is
audible — and because a milestone that is behaviourally complete but tagged as a patch
understates just as badly as `v0.6.0` overstates.

**Consequence for the documents.** The rule is rewritten in `CLAUDE.md` and
[[Working-Agreement]] rather than merely applied, and the old mapping is kept as
"was to mean" instead of deleted. A rule that was followed once by exception is a rule
the next person re-derives; a rule that was rewritten is one they read.

---

## D-034: The control surface is a web page on the Companion port, not an on-screen menu

**Status:** **Accepted**
**Date:** 2026-08-09 (session 7)
**Settles:** how the visuals are controlled, given the owner is never at the keyboard.

**Context.** Until this, the only way to change the visualization was the arrow keys.
D-029 puts the owner on a couch with a phone; the keyboard is at the machine. A
keyboard-only control is in practice no control at all, and issue 130 recorded the
request as "we need a way to switch the visualization that is running or toggle the
lyrics on/off".

**Three options, and they are not equivalent.**

| | |
|---|---|
| A page on the port already listening | works today, on the device already in his hand, no new dependency |
| An on-screen UI driven by a remote | what M6 nominally describes; needs text rendering, a font dependency, an HID remote and a focus model |
| Extending the Plex Companion surface | **rejected outright** — the protocol has no concept of "switch visualization", and inventing commands a real controller never sends is unverifiable |

**Decision: the web page.** cpp-httplib is already serving the Companion endpoints
on 32500, so `GET /control` costs no new dependency and it survives M8 — the page is
served by the same C++ that ports to the Shield.

**Three properties that are deliberate, not incidental.**

**No JavaScript.** Every button is a plain form POST that redirects back with a 303.
A reload therefore always shows what is actually running, and **a control surface
that lies about the current state is worse than none**. POST-redirect-GET also stops
a pull-to-refresh on a phone re-firing the last button.

**Intent is owned by the server, not the render loop.** The first version had the
render loop publish the whole control state every frame, which raced *visibly*: the
POST queues the change and redirects, and the browser's follow-up GET normally
arrives before the render loop has run, so the page rendered the previous state. For
the crystal list that read as a menu that would not follow; for a toggle it was
worse, because the button carries the state it wants to move **to**, so a stale page
sent the wrong target and the overlay flipped on alternate taps. Owning intent in the
server and setting it synchronously inside the POST handler removes the race
entirely. The render loop pushes only descriptive fields, plus a correction when it
changes the crystal itself or refuses an index.

**It is NOT a library browser and has no transport controls.** D-029 and the M6 scope
both say Plexamp is the browser, and its transport already works.

**What this does not settle.** M6 still asks for an on-screen surface, and this is
not it — the page is a second thing to open. It is the right first answer because it
is useful immediately; option B remains open and now has its dependency solved by
D-035.

---

## D-035: Text is rasterized by the platform, not by a font library

**Status:** **Accepted**
**Date:** 2026-08-09 (session 7)
**Settles:** how Holocron draws text, which M6 needs and the project had none of.

**Context.** `vcpkg.json` lists no font library and CLAUDE.md requires asking before
adding a dependency. M6 needs a now-playing surface and issue 122 needs lyrics.

**Decision: the platform rasterizer, behind `_WIN32` inside one translation unit.**
Windows ships a text engine that knows about hinting, kerning and every installed
font. This is the same arrangement and the same trade already made twice — WASAPI for
exclusive-mode audio (D-022) and WinHTTP for TLS — and **the cost is identical and
stated rather than hidden: it needs a platform layer at M8**, exactly as the audio
backend does. M8 was never going to be a recompile.

**What was rejected.**

**FreeType or stb_truetype.** A real dependency for something the platform already
does, and in FreeType's case a licence question to handle for glyph rendering.

**A hand-authored bitmap font.** Considered seriously and rejected on two grounds.
95 glyphs of hand-entered bit patterns is a large amount of data that **cannot be
reviewed by reading it** — a single wrong bit is a slightly malformed letter that
nothing detects. And the result would still be one fixed size with no kerning, on a
projector, seen from a couch, where legibility is the entire M6 design constraint.

**One design choice that pays for itself.** `render_text` returns **white with the
coverage in alpha**, not coloured text, so the caller tints it. That is what lets the
record's palette colour the words without re-rasterizing them — and it is why the
now-playing card can follow the album art for free.

**One string at a time, no glyph atlas.** The strings change a few times an hour, so
rasterizing the whole string on demand is simpler than caching glyphs and cheaper
than the complexity it would save. If lyrics ever need per-word timing this becomes
the wrong shape and should be revisited **then**, rather than anticipated now.

**A trap found immediately and worth recording.** Tag bytes are arbitrary — ID3v2.3
defaults to Latin-1 — and this rasterizer calls `MultiByteToWideChar(CP_UTF8, …)`.
A mis-encoded tag produces mojibake with no error, no crash and no wrong-looking data
structure. `decoder.cpp` therefore validates UTF-8 and **drops** a tag it cannot
vouch for rather than guessing at its encoding, and `is_valid_utf8` is exported
purely so that can be tested (issue 133).

---

## D-036: A layer belongs to the compositor, not to the facet that draws into it

**Status:** **Accepted**
**Date:** 2026-08-09 (session 8)
**Settles:** who owns the off-screen surface introduced by M3, and the four format
questions issue 139 carried with it.

**Context.** Until M3, every facet drew straight to the window. That is fine for one
visualization and it makes the whole of M3 impossible — you cannot blend, crossfade or
stack two things that both draw to the screen. Issue 139 proposed giving each facet a
`RenderTarget` of its own and adding a compositing pass over them.

**Decision: the layers belong to the `Compositor`. A facet draws into whatever
framebuffer is bound and knows nothing about any of this.**

The deciding argument is hot reload. `CrystalWatch` builds a **second** `CrystalFacet`
on every save and swaps it in only if it compiled. If the surface were the facet's,
every save would allocate a fresh full-resolution float target, throw the old one away,
and show a black frame in the middle of the motion the author is trying to judge — and
`CrystalFacet` would have to grow an API to hand a framebuffer over, which is an API
that exists only to undo a bad ownership decision.

**The check on the call:** `CrystalFacet` and `DebugFacet` were **unchanged** by the
move to layers. If the ownership had been the other way round, both would have grown
FBO lifetime code and neither would have been simpler for it.

**What was rejected.** Facet-owned targets, as issue 139 sketched them. The tidiness of
"a facet owns what it draws into" is real but it is tidiness at the level of the type,
paid for at the level of the render loop.

**The four format questions, and where they landed.**

**Colour format: `GL_RGBA16F`, not `GL_RGBA8`** — as recommended. Crystals work in
linear light and add freely; `duel` accumulates a body, a halo, a trail, an impact flash
and a ring, and exceeds 1.0 before its vignette pulls it back. Eight bits clamp at every
intermediate stage, which would make a crystal's appearance depend on what else happened
to be on screen. That is the one thing a compositor must not do.

**Resolution: full per layer** — as recommended.

**Layer count: ONE allocated, and this is the departure.** The recommendation was two
plus the overlay. The stack takes a count and the pass takes per-layer state, so a
second layer is one integer and one more draw — but allocating one that nothing writes
into costs 66 MB of video memory at 4K for a surface no pixel is ever read from. Issue
140, the crossfade between crystals, is the first thing that needs it and is what will
prove the two-layer path actually runs. A path that has never run is a path that does
not work.

**The overlay stays outside the stack** — as recommended. `OverlayFacet` composites with
alpha in pixels onto whatever drew, and it is the only M6 surface that exists. Folding
it in is a small change and one that can be judged against something once the stack has
a second real user.

**What it costs, measured rather than assumed: 0.06 ms per frame at 3840x2160** on the
RX 6800. Three repetitions, timed as the slope between 500 and 4000 frames so process
startup cancels out. `pulse` went 0.238 to 0.300 ms and `duel` 1.299 to 1.356 ms; the
two agreeing on the increment is what says it is a fixed extra pass rather than
something proportional to the crystal.

That is far below what the arithmetic predicts. The extra traffic is roughly 132 MB per
frame, which at 0.06 ms would be 2.2 TB/s against the card's 512 GB/s of VRAM
bandwidth — so it cannot be coming from VRAM. The RX 6800's **128 MB Infinity Cache**
holds a 66 MB layer, and nothing else fits the number. **The figure does not travel to
another GPU**, and specifically not to the Shield at M8.

**Consequence for D-028: `--trim-ms` does NOT need re-measuring.** Issue 139 flagged the
compositor as a risk to a calibration this project fought for through three wrong
answers. It is not one. The pass is an extra draw call inside the same frame before the
same swap, so it adds no buffering stage — only 0.06 ms of GPU time, against a trim of
−90 ms recorded on a 5 ms grid. Three orders of magnitude below the resolution of the
instrument.

**One flag came out of it.** `--no-compositor` draws straight to the window. That
fallback is taken automatically when a float framebuffer cannot be allocated, so it
exists whether or not anything can reach it, and a path nothing can reach on purpose is
a path nobody finds out is broken. It is also the only way to measure the figure above.
The alternative considered — a throwaway build of the old code to measure against —
produces the same number once and leaves the fallback untestable forever.

**Revisit if:** something needs a layer at a fraction of the screen (the resolution
question reopens), or the archive format lands and needs genuinely variable depth.

---

## D-037: Switching crystal crossfades, and the choices inside that are all judgement

**Status:** **Accepted**
**Date:** 2026-08-09 (session 8)
**Settles:** what happens on screen when the crystal changes, and it is the second
user D-036 said the layer stack needed.

**Context.** [D-036](#d-036-a-layer-belongs-to-the-compositor-not-to-the-facet-that-draws-into-it)
allocated one layer and left the two-layer path written but never run. Switching
crystal was a hard cut. It is the obvious case that needs two layers and it is an M3
exit criterion in its own right.

**Decision: the outgoing crystal keeps drawing, into layer 1, at falling opacity over
the incoming one, for 0.4 seconds.**

**Bottom first, and the order is not arbitrary.** The new crystal is underneath and
the old one fades *off* it. The other way round has the new crystal fading *in* over a
static old one, which reads as a dissolve into the picture rather than out of it.

**A reload does not fade.** A reload replaces a crystal with a recompiled version of
itself; a transition there would make every save look like a glitch. `build_crystal`
therefore hands the outgoing facet back only when asked, and the reload path does not
ask.

**The second layer is allocated on the first switch and never given back.** Up front
it is 66 MB nothing writes into. Freed at the end of each fade, it is a 66 MB
allocation landing on the exact frame the next transition begins — the worst
available moment for one.

**A second switch mid-fade replaces the outgoing facet rather than stacking a third.**
The one it displaces was already at low opacity. Measured: two switches 180 ms apart
produce one fade of 402 ms and no accumulation.

**What was rejected.**

**Smoothstep on the fade.** It passes through the muddy half-and-half middle faster,
which is a real argument. Left alone because the difference over 0.4 s is small and
how a transition should *feel* is a judgement to make on the projector rather than
from a still. Worth revisiting with the owner watching.

**A longer or shorter duration.** 0.4 s is long enough to read as a transition and
short enough that pressing the arrow key twice does something sensible. It is a guess
that has not been seen on the rack.

**One bug this found, and it is a sequencing bug worth naming.** The switch has to
happen **before** the frame binds a layer, because a switch is what *starts* a fade
and therefore what decides how many layers the frame needs. With it after, the first
frame of every transition composited a single layer while the fade was at full — a
flash of the new picture, then the old one coming back.

**A method note that generalises: a transition cannot be checked with a screenshot.**
0.4 s is about 24 frames, `--frames N --shot` writes the last one, and the offset
between launching the player and posting a switch to the control page is not
controllable to that precision. Runs a third of a second apart looked identical
enough that "it works" and "it snaps instantly" were indistinguishable. Two things
settled it, and neither would have alone: the duration was **temporarily raised to
3 s**, where timing slop stops mattering and the blend is unmistakable, and the
**measured length is now printed** on completion. The picture proves the mechanism;
the number proves the duration.

**A tooling trap found the same way.** `Copy-Item` carries the *source* file's
timestamp, so restoring a parked copy moves mtime backwards and Ninja does not
rebuild. The 3-second experiment appeared to survive the restore, and the only tell
was the printed duration reading 3002 ms from a source that said 0.40.

**Revisit if:** the owner judges 0.4 s wrong on the projector, or a transition other
than a crossfade is wanted — at which point the blend mode already on `LayerState` is
where it goes.

---

## D-038: Lyrics are one line at a time, and the library question was answered by asking the server

**Status:** **Accepted**
**Date:** 2026-08-09 (session 8)
**Settles:** issue 122, which had been blocked for a session on a question about the
owner's library.

**Context.** A scrolling lyric display is worthless if the source has no timing, so
issue 122 was parked as "needs checking against the owner's own server". It was
listed as something only he could do.

**It was not.** The token in `gatekeeper.toml` and two read-only requests answered it
in five minutes. **A question that blocks a workstream is worth ten minutes of trying
to answer it yourself before it becomes an interruption** -- this one had cost a
session of delay and 15 minutes of his time to ask.

**What the server has.** Lyrics arrive as a `streamType="4"` stream on the track's
`Part`, from LyricFind through Plex Pass rather than from sidecar files. `format`
distinguishes them: `lrc` is timed, `txt` is not. A 40-track sample spread evenly
across all 50,414 tracks in the Music section advertised **16 synced, 14 text-only,
10 with nothing**.

**Decision: one line at a time, centred, and nothing at all when the lyrics are
unsynced.**

**What was rejected.**

**A scrolling column with the current line highlighted**, which is what the issue
title proposed and what every lyric display does. On a projector seen from a couch
the line being sung has to be findable in the time it takes to glance up, and a
block of text makes that a search rather than a read. The words are the
visualization's guest, not its subject.

**Showing unsynced lyrics as a static block.** A third of the library only has
those, so it would be the common case -- and a wall of motionless text over a moving
picture is not what was asked for. The toggle says why instead.

**Wrapping a long line.** It needs a layout engine this project does not have, and a
two-line lyric moves every other element on screen. Scaled to fit instead.

**Three findings about the protocol that are not guessable.**

- **The lyric streams are not in the section listing.** A sweep over
  `/library/sections/N/all` returns no `Stream` elements at all and reports that
  every track has none. They appear only on `/library/metadata/{ratingKey}`.
- **There are usually several `txt` streams and one `lrc`, and the `lrc` is rarely
  first.** "Take the first `streamType=4`" gets an unsynced one about three times in
  four.
- **The body is served as `Content-Type: text/html`.** Nothing may switch on it.

**One decision inside the parser worth keeping.** The stream's `format` is a HINT
about a file this code did not write; a body with no parseable timestamps comes back
unsynced whatever it claimed. And every fraction spelling is accepted -- tenths,
hundredths and milliseconds -- because the fraction is not optional once the
separator is there, so a spelling the reader refuses takes the whole timestamp with
it and the file silently degrades to a static block with `[00:01.5]` printed in
front of every line. **Being strict fails loudly in the one place it cannot afford
to.** That was caught by a test failing, not by reading.

**A measurement that had to be walked back, and the reason is worth recording.**
The coverage figure above counts what the metadata ADVERTISES. It is not what the
server hands over: the same stream returned 1953 bytes, then 404 for a stretch of
several minutes, then 1953 bytes again -- same URL, same token, same shape (issue
153). A 40-track sweep run during one of those stretches got 404 on all 30 streams
it tried and briefly looked like proof that nothing worked.

**That is the fifth time in this project a wrong answer came from the instrument
rather than the quantity**, after the three `--trim-ms` failures in D-028 and the
montage script in session 7. This time the instrument was the server's own transient
state, which is a kind that cannot be designed out -- only noticed, by repeating the
measurement later.

**Revisit if:** the retry in issue 153 lands, at which point the practical coverage
rises and the figure should be re-measured over a longer window rather than a burst.

---

## D-039: libprojectM is opened at runtime, not linked

**Status:** **Accepted**
**Date:** 2026-08-09 (session 9)
**Settles:** the linkage half of issue 11 and of D-012.

**Context.** D-012 requires libprojectM to be "dynamically linked through its C API"
so the LGPL boundary stays at the shared library. There are three ways to satisfy
that sentence and they are not equivalent.

**Decision: neither linked nor shipped. `LoadLibrary`/`dlopen` at startup, every
entry point resolved by name.** `include/holocron/projectm_api.hpp` declares the 39
C functions the facet calls as function-pointer types. There is no `#include` of a
projectM header anywhere in the repository, no vcpkg dependency, no `find_package`,
and no import entry in the executable.

**Why this rather than the weaker readings.** It collects all three things issue 11
predicted, at once:

1. A build without libprojectM carries **no LGPL obligation from it**, because it
   contains none of it.
2. LGPL-2.1 §6(b)'s "operates properly with a user-installed modified version" is
   satisfied **by construction** — replacing the file *is* the loading mechanism.
   There is no relinking procedure to document.
3. A machine without it runs the player **one facet type short** rather than failing
   at startup on an unresolved symbol.

And a fourth that only shows up in the build, which turned out to matter most in
practice: **CI compiles this on both platforms every time.** A path built only when
an optional dependency is present is a path that rots, and this project has spent
real time on exactly that class of bug.

**What was rejected.**

**Adding `projectm` to `vcpkg.json` and linking the shared library.** The literal
reading of D-012 and the obvious thing. It makes libprojectM a *build* dependency:
"runs with libprojectM absent" becomes a configure-time switch, the absent path
stops being compiled in CI, and an LGPL library goes back onto the link line for no
benefit — the boundary would be in the same place either way.

**A `holocron-projectm` facet module** built against libprojectM in this repository
and loaded through `facet_abi.h`. This was the arrangement `facet_abi.h` was written
for, and it is a second C ABI boundary wrapping a library that already has one. It
also needs libprojectM present at build time to produce the module, so it loses
consequence 4 above. `facet_abi.h` remains what it says it is — the proof the M3
criterion asked for, and the shape a loadable facet would take.

**The cost, stated plainly: the declarations are ours.** A wrong signature across a
C ABI is undefined behaviour with no diagnostic — no link step to catch it, no
header to disagree with. Two things guard it. `load_projectm` refuses any major
version that is not 4, so a libprojectM 5 that changes a signature cannot be called
with these. And the real-library test **calls across the boundary** rather than only
resolving names: resolving proves a symbol exists and says nothing about its shape.

**A finding that belongs with this one.** libprojectM's Windows build makes every GL
call through GLEW's function-pointer table and **never calls `glewInit`** — the only
one in the 4.1.7 tree is in its own SDL test UI, because every projectM host is
expected to have linked GLEW itself. Holocron uses glad, so two loaders exist and
only one was initialised: `projectm_create` dereferenced a null function pointer and
the process died at `0xC0000005` with nothing printed. `glewExperimental` and
`glewInit` are now resolved from `glew32.dll` by name and called once with a context
current, which is doing what the host is supposed to do without linking GLEW.

**Revisit if:** libprojectM 5 appears, or a second loadable facet ever exists — at
which point `facet_abi.h` acquires the caller it was written for and the two
mechanisms should be looked at together.

---

## D-040: projectM renders into the back buffer and is blitted into its layer

**Status:** **Accepted**
**Date:** 2026-08-09 (session 9)
**Settles:** how M4's "renders to a texture, not the default framebuffer" is met.

**Context.** The exit criterion assumes libprojectM can be pointed at a framebuffer.
**It cannot.** `projectm_opengl_render_frame` in 4.1.7 calls
`glBindFramebuffer(GL_DRAW_FRAMEBUFFER, 0)` itself, sets its own viewport from the
window size it was given, and restores none of it. There is no entry point taking a
framebuffer object, and 4.1.7 is the newest release. This was read out of the source
rather than inferred from a symptom.

**Decision: render into the back buffer at layer size, then `glBlitFramebuffer` that
rectangle into the layer, then put the GL state back.** The back buffer is scratch
until `SwapBuffers` and the compositor clears it before assembling the picture, so
nothing projectM leaves there is ever seen.

**Measured** on the RX 6800 at 3840×2160, slope between 500 and 3000 frames, three
repetitions: **0.931 ms per frame through the layer against 0.740 ms straight to the
window**. The round trip costs about **0.19 ms**, of which 0.06 ms is the composite
pass D-036 already measured. Against a 16.7 ms budget that is a little over one per
cent.

**What was rejected.**

**Waiting for an upstream FBO entry point.** It does not exist in any shipped
version, and M4 is not blocked on somebody else's release.

**Interposing `glBindFramebuffer`.** It would work, and it is the kind of trick that
is impossible to reason about a year later.

**Letting projectM draw straight to the window when it is the only layer.** Tempting,
because a projectM vault entry usually *is* a stack of one — and it would exclude
projectM from the crossfade, the final pass and archives, which is most of what being
a facet means.

**Two costs, both real.**

**A projectM layer cannot exceed 1.0 and gets no bloom**, because the round trip goes
through the window's 8-bit format. MilkDrop output is 0..1 by construction so nothing
is lost from projectM itself, but a crystal over projectM gets no bloom contribution
from underneath.

**The state restore is load-bearing, not tidiness.** libprojectM leaves `GL_BLEND`
enabled with its own function, and `CrystalFacet` draws a full-screen triangle
expecting it to *replace* the layer. Without the restore, a crystal layered over
projectM blends into it — and the fault reads as a compositor bug two files away.

**Revisit if:** libprojectM gains `projectm_opengl_render_frame_fbo` or equivalent,
which removes the blit and the 8-bit round trip together.

---

## D-041: projectM is fed from `AudioFrame::waveform`, not from a second PCM tap

**Status:** **Accepted**
**Date:** 2026-08-09 (session 9)

**Context.** projectM wants raw PCM and does its own FFT. The obvious source is
`PcmRing`, and the previous handoff said so in as many words.

**Decision: feed `AudioFrame::waveform`** — 512 mono samples at 48 kHz, which is
exactly one analysis hop, so consecutive frames tile the signal with no gap and no
overlap. Fed once per new analysis frame, detected by `frame_index`.

**Why not `PcmRing`.** Two reasons, and the second decides it.

It is single-producer, single-consumer and its consumer is already the audio
callback. And a second tap on the decode side would be **uncorrected**: the decoder
runs ahead of the speakers (51 ms, measured at issue 53) and the trim pulls the
picture earlier still (−90 ms on this rack when this was written, −30 today, so about **80 ms** now — the conclusion is unchanged and the margin is still enormous), so projectM would react about **140 ms**
away from every crystal on screen beside it. Taking the waveform off the frame
`FrameHistory` has already selected by position puts projectM on the same clock as
everything else for free — the whole apparatus issue 53 built, reused rather than
bypassed.

**Duplicates are worse than gaps, which is why the feed is gated on `frame_index`.**
A render thread faster than 93.75 Hz — which is most of the time — would otherwise
push the same 512 samples twice, and a repeated stretch inside projectM's PCM ring is
a visible stutter in every scope a preset draws. A render thread slower than 93.75 Hz
skips frames instead, which leaves a small gap; those are counted and reported,
because a scope with gaps and a scope with a bug look identical.

**Proved rather than assumed.** With a track the scopes are jagged; with no track at
all — a zero waveform — they are smooth circles. Two screenshots, one difference.

**Mono, deliberately, and the fix is known.** That is what the contract carries, so
presets drawing separate left and right scopes draw them on top of each other. Adding
`waveform_left` and `waveform_right` to `AudioFrame` is the sanctioned route under
the contract rule, and adding a field later is explicitly safe. Shipping the simple
version first is what lets it be judged on a projector before 4 KB is added to a
struct that crosses a thread boundary 93.75 times a second.

**Revisit if:** the projector shows the collapsed stereo scopes to be a real loss.

---

## D-042: projectM is a vault entry and a layer source, not a mode

**Status:** **Accepted**
**Date:** 2026-08-09 (session 9)

**Decision: projectM joins the same list the crystals and archives are in**, and
`ArchiveLayer` grows a `source` so a layer is either a crystal or projectM.

**One list, which is the rule issue 155 already settled**: from the couch "what is on
screen" is one question. The arrow keys reach projectM, the crossfade covers moving
onto and off it, and `[render] advance` treats it like anything else.

**What was rejected.**

**A separate `--projectm-mode`, or a toggle that replaces the vault.** It would put
the loader's convenience in the user's way and give switching, crossfading and
auto-advance a second code path each — the exact thing "a crystal is an archive of
one" was introduced to avoid.

**Giving projectM a sentinel crystal stem** rather than giving the layer a source.
Cheaper by about thirty lines, and it makes `crystal = "projectm"` a magic string
every reader of the format has to know about.

**The payoff is that projectM composes.** `duel` screened over a MilkDrop preset with
its opacity bound to `bass_norm` is a file somebody can write, and neither side knows
about the other.

**No such archive ships in `crystals/`.** It would be a vault entry that fails to
build on every machine without libprojectM, which is most of them.

**Two things this cost, both found by writing the first one.** The vault scanner
validated every layer by loading its crystal, so a projectM layer handed an empty
stem to `load_crystal` and the whole archive was rejected with a message about a
manifest that could not be opened — a scanner asking the wrong question, reported as
a corrupt file. And the watch list would have added `.toml` and `.frag` to an empty
stem, putting two files named after nothing into the poll.

---

## D-043: overlay text is outlined and its ink has a luminance floor, rather than sitting on a bigger scrim

**Status:** **Accepted**
**Date:** 2026-08-09 (session 10)

**Decision: text over the picture gets a dark outline, and any palette colour used
as ink is lifted to a minimum luminance first.** The lyric line's opaque box is
removed. Issue 179, reported from the rack — the lyrics and the now-playing text
sometimes came out in a colour that blended into the visuals.

**Two causes, and the first published account of it was wrong.** The issue was filed
saying the now-playing card had no scrim. It has one — a full-width bottom gradient
at 0.72. The real problem is that the gradient's alpha falls off as
`pow(v_uv.y, 1.6)`, which concentrates it at the bottom edge, so at 4K the **title**
sits where the darkening has faded to about 0.07. The **artist** line, which is a
safe grey, sits at the bottom where the scrim is strongest. The protection and the
risk were the wrong way round, which is why it was intermittent rather than always
broken.

The second cause is that the ink was the raw `palette_accent`. An accent is chosen
for contrast against the **primary**, which says nothing about contrast against a
crystal — and the crystals tint from the same palette, so the words were frequently
the same hue as the thing moving behind them.

**What was rejected.**

**A stronger scrim, which is the obvious fix and cannot work.** Behind 0.42 of black
a blown-out crystal still leaves 0.58 luminance, and no coloured ink beats that.
Raising the alpha until it does means a black panel over the picture — and `scrim`'s
own doc comment already records that a hard-edged box "cut a visible seam straight
across the fighters' legs". The arithmetic says a partial scrim can make failure
unlikely and cannot make it impossible.

**Brightening alone, which is what `duel.frag` already does.** Its `brighten()`
scales the brightest channel to 1, preserving hue exactly. That rescues anything
merely dim and is not sufficient, because **brightness is not luminance**: a
brightened pure blue is still `(0, 0, 1)`, whose relative luminance is 0.072 —
darker than most of any picture it will be drawn over. So brightening is step one
and a luminance floor is step two.

**A high luminance floor.** Rejected because it washes every accent towards white
and throws away the point of tinting from the record at all. The floor is 0.25,
which leaves a saturated red — 0.213 — nudged and still red. It is a **backstop**,
not the mechanism; the outline is the mechanism.

**Abandoning the palette tint for text entirely**, which would have made this
trivial. Rejected: the tint is a deliberate touch (D-032) and the owner has not
asked for it to go. Making it readable is the smaller change and keeps what it was
for.

**Why an outline is the right mechanism.** It is local, so it works against any
background rather than against an assumed one. It costs eight small textured quads,
because the text mask is already a coverage map in alpha — the outline is the same
texture drawn offset in near-black, with nothing re-rasterized. And it is what every
subtitle renderer does, for exactly this problem.

**Three details that are decisions rather than taste.** Eight offsets, not four:
four leaves the diagonals of a stroke unprotected and the background shows through
the notch of a capital A. Near-black, not black: pure black against a dark crystal
reads as a hole punched in the picture. And the outline width is derived from the
text height **inside the facet** rather than passed in, so two callers cannot
disagree about it and neither has to think about it.

**Mixing towards white is done in LINEAR space**, which makes the required amount
solvable rather than iterated — luminance is linear in the channels, so
`t = (target − L) / (1 − L)` lands exactly on the floor.

**Verified with one variable changed**, over `duel` because it is the brightest thing
in the vault, with the accent forced to a dark navy. Before, the title is almost
invisible against the black background — and, revealingly, **more** legible where it
crosses a white fighter's leg, because dark-on-white has contrast. That asymmetry is
the whole reason the report said "sometimes".

**What a rendered frame cannot answer**, and is therefore still open: whether the
outline reads as an outline or as a smudge from ten feet away.

---

## D-044: the artwork cache stays in memory, because the NAS already answers a repeat sleeve in 1 ms

**Status:** **Accepted**
**Date:** 2026-08-10 (session 11)

**Decision: do not build the on-disk artwork cache. M5's criterion is amended to
say the cache is in memory, and the naming module that was built for the disk half
stays in the tree, unused, against the day a measurement says otherwise.**

This premise was supposed to be challenged by a design panel in session 10 and the
agent that would have argued it failed to return. Both surviving designs scored
lowest of all lenses on simplicity, 5/10 each, which pointed the same way and was
not evidence. So it was measured instead.

**The measurement.** Against the real library — `Garage67-NAS`, section 3, 4023
albums with art — asking the photo transcoder for exactly what `fetch_artwork`
asks for, 512 square, `minSize=1&upscale=1`. Twenty-five distinct albums per row,
timed from request to last byte, with the .NET request cache explicitly set to
`NoCacheNoStore` so nothing on this machine could answer:

| | min | median | max | mean |
|---|---|---|---|---|
| first sight of a sleeve | 17 ms | **38 ms** | 160 ms | 44 ms |
| the same 25 again | 1 ms | **1 ms** | 8 ms | 1 ms |
| and a third time | 1 ms | **1 ms** | 2 ms | 1 ms |

**The second row is the finding. Plex already has the disk cache.** Its photo
transcoder stores what it has rendered, so every fetch after the first — of any
sleeve, from any process, across a Holocron restart — costs a millisecond on the
LAN. An on-disk cache in Holocron would be a second copy of a cache the NAS is
already keeping one hop away, and on the case it would actually hit it saves that
one millisecond.

Two controls, because both were plausible objections:

- **A fresh TLS handshake per fetch made no measurable difference** — 45 ms mean
  against 49 ms pooled, on cold transcodes. Holocron's `https_client` opens a
  connection per request and that is not what costs anything here.
- **A width nothing had ever requested** (509, then 507) to force the server to
  transcode rather than serve from its cache: 49 ms and 45 ms mean, indistinguishable
  from a first sight at 512. So the 38 ms is the real cost of making a sleeve, and
  the 1 ms is the real cost of having made it before.

**What the cache would have bought, stated at full strength.** The in-memory cache
holds four sleeves, so a long shuffle across many albums misses on nearly every
track. That is the case the disk cache was for, and it is real. What it costs is
38 ms once per album ever and 1 ms on every subsequent encounter, **on a worker
thread that is not the render thread** — `ArtworkLoader` exists precisely so this
never touches a frame. Two frames of a 60 Hz display, once, for a sleeve nobody is
looking at yet.

**What it would have cost.** A filesystem path with real failure modes: atomic
`.part` writes through `MoveFileEx` because Explorer's thumbnailer and Defender open
files in a browsable directory, a `write_failures` counter, a FIFO sweep against a
budget, a directory scan to build the lookup index, a config key, a gitignore entry,
and a class of bug — a truncated or corrupt JPEG on disk — that the network path
cannot have because a short read there is an error rather than a file. Roughly
205 MB for this library at the measured mean of 53 KB a sleeve.

**Trading a documented millisecond for that is not a trade.**

**What was rejected.**

**Building it anyway because the criterion says so.** This project ticks criteria
with an amendment when the amendment is honest, and the alternative is worse: a
subsystem whose reason for existing is a sentence written before anyone measured
the thing it was meant to fix.

**Caching the palette rather than the bytes**, which is the only version with a
real argument left — it would skip the JPEG decode and the palette extraction too,
which the disk cache as designed would not. Rejected for now because nobody has
measured those either, and the same discipline applies. If the sleeve is ever late
enough to see, measure which of the three stages is late before caching any of them.

**Deleting `artwork_cache.hpp`.** It is the hard half — the Windows naming rules in
its header comment were established by writing bytes to each name on this machine
and three results contradicted the folklore. It is tested, it is pure, and it is
the part that would be got wrong if this is ever revisited. Same precedent as
`facet_abi.h`, which also ships with nothing implementing it: finding a design
problem while it is a header is cheap and finding it later is a redesign. Its
header now says it is deliberately unused and points here.

**What would reverse this.** A measurement, not an opinion:

- **M8, the Shield.** Wi-Fi rather than wired, and a weaker CPU for the JPEG
  decode. Still off the render thread, and the NAS-side 1 ms still applies — but
  the 38 ms first sight will not be 38 ms, and that is worth re-measuring there
  rather than assuming either way.
- **A remote library** reached over the internet rather than the LAN, where the
  first sight is a WAN round trip and the repeat may not be cached at all.
- **Anyone seeing the sleeve arrive late.** The palette colours the visuals; if it
  ever visibly pops in after a track starts, measure fetch, decode and extract
  separately before deciding which one to cache.

---

## D-045: the phone IS the control surface, and M6's first criterion says so

**Status:** **Accepted**
**Date:** 2026-08-10 (session 11)
**Decided by:** the owner, asked directly.

**Decision: M6's criterion 1 is amended. "Control of the facet stack" is
discharged by the phone's control page, not by anything drawn on the projector.**
The criterion previously read "Now playing, and control of the facet stack — not a
library browser", and was annotated "**not in-app**… the control half is a
phone-browser page". That annotation described the implementation as a shortfall.
It is not one. It is the design.

**The criterion contradicted a criterion that was already ticked.** M6's third
reads "Deliberately sparse; the phone remains the primary interaction path", and
carries the note that D-034 "chose the phone deliberately over an on-screen menu,
so this is now the design rather than a restraint". Criterion 1 asked for in-app
control of the thing criterion 3 says is controlled from the phone. Both could not
be satisfied as written, and the wording that predates the pivot is the one that
gives way.

**What predates what.** Criterion 1 was written before D-029 (2026-08-04) made
Holocron a cast target the owner drives from Plexamp, and before D-034
(2026-08-09) put control on the Companion port. Between them those two decisions
removed the premise: there is no moment at which the owner is in front of this
program with an input device, because the input device is his phone and it is
already in his hand for choosing the music.

**What is still on screen, and is not control.** The now-playing card, the lyric
line, and the colophon. All three are DISPLAYS: they answer a question without
accepting an answer. That distinction is what lets M6 be finished without a focus
model, a keymap, or an HID remote — none of which exist, and none of which anybody
has asked for since D-034.

**What was rejected.**

**A transient banner naming the crystal when it changes**, so "what is on screen"
is answerable from the couch without reaching for anything. This was the most
attractive of the three readings and it is genuinely small. Rejected because it
answers a question nobody has reported having: the owner picks what is playing
from the phone, and the phone already shows which crystal is current. Building it
now would be designing against a requirement nobody has written down, which is the
same mistake `Key`'s own comment warns about.

**Building Option B** — the on-screen UI with a focus model and an HID remote that
D-034 deferred and M6 nominally describes. Rejected: nobody has asked for it in
the two sessions since D-034, and it would re-open a settled decision to satisfy a
sentence written before that decision was made.

**Leaving the criterion open and unticked.** Rejected because an open criterion is
a claim that work remains, and that claim would be false. The honest state is that
the work was done differently from how the sentence imagined it, which is exactly
what an amendment is for. This project has now amended criteria five times, and
each one was a case of the code being right and the sentence being old.

**F1 is not a counter-example.** The colophon opens from the keyboard as well as
from the phone, and that is not on-screen *control* creeping back in — it is
redundancy for a licence obligation. LGPL-2.1 §6 is discharged by that panel, the
phone route depends on the Companion port being reachable, and a notice with a
single point of failure is not reliably available. See `holocron/notices.hpp`.

**What M6 still owes after this**: one criterion, "legible on a projector from a
couch", which is a judgement nobody can make from a desk.

---

## D-046: shaders are authored at `#version 300 es` and compiled unchanged on both platforms

**Status:** **Accepted**
**Date:** 2026-08-10 (session 11)
**Settles:** M8's stated "real unknown" — whether GLSL ES is a load-time shim or a
vault-wide edit. It is neither.

**Decision: every shader in the tree is authored as GLSL ES 3.00 and that one
source compiles on the RX 6800 and on the Shield.** No shim, no per-platform
source, no `#ifdef`.

**Why this option exists at all**, and it is the part that makes the Roadmap's
question decidable rather than a choice between two bad answers: **desktop OpenGL
has accepted ES shaders since GL 4.3 made `ARB_ES3_compatibility` core.** This
project already requires 4.5 (issue 12) and the rack reports 4.6. So `#version 300
es` is not a Shield dialect that has to be generated — it is a source both
platforms accept.

**The audit, verified in the tree rather than taken from the reader that produced
it.** Every figure below was re-checked by hand:

| | |
|---|---|
| Shaders carrying `#version 450 core` | **14** — 9 fragment, 5 vertex. 28 occurrences of the literal repo-wide. |
| Fragment shaders declaring a float precision | **zero.** `grep 'precision '` over `crystals/`, `instruments/` and `src/render/` returns nothing. |
| Desktop-only builtins in use | **zero.** No `textureLod`, `texelFetch`, `dFdx`, `fwidth`, `gl_FragColor`, `texture2D`, `#extension` or `GL_ARB` anywhere. |

**So the shader bodies are already ES-3.0-clean.** Nobody planned that; it is why
the port is three kinds of header line rather than a rewrite:

1. the `#version` line, 14 of them;
2. `precision highp float;` in the 9 fragment shaders — GLSL ES has **no default
   float precision in the fragment language**, so all nine fail to compile without
   it. The five vertex shaders need nothing, because ES predeclares it there;
3. explicit `highp` on the 6 bare `sampler2D` uniforms, because ES separately
   predeclares `precision lowp sampler2D;`.

**`highp` IS LOAD-BEARING, NOT A DEFAULT WORTH ARGUING ABOUT.** Three hash
functions — `drift.frag`'s `hash()`, `duel.frag`'s `hash11()` and
`final_pass.cpp`'s grain `hash()` — depend on the low bits of a large product
surviving `fract`. At `mediump` they collapse into repeating patterns: `drift`
becomes a grid, `duel`'s choreography stops varying beat to beat, and the grain
that exists specifically to dither 8-bit banding becomes a fixed pattern, which
`final_pass.cpp` already records as worse than no grain at all.

**And the sampler qualifier is the one that would have been missed.** Injecting
only the float line makes all nine fragment shaders compile and leaves the
compositor and the final pass sampling the `GL_RGBA16F` layers at `lowp` — range
±2, about 8 bits. That silently throws away the entire M3 float-layer decision at
the sampling end, and the symptom is clipped highlights on the Shield and a
correct picture on the desk.

**What was rejected.**

**A load-time shim** that rewrites `#version` and injects the precision line as
each crystal loads. It is about ten lines and it has one genuine advantage — it
covers third-party crystals on disk that this project did not author, which
`--vault DIR` explicitly supports. Rejected because its worst property is decisive:
**the ES source would then be generated at runtime on a device with no desk**, so
the ES path is only ever exercised on the Shield. Authoring at 300 es means the
desktop build compiles the same bytes the Shield will, every day, on the machine
where somebody is watching.

It also has three sharp edges that a reviewer would have to keep re-deriving: a
`#version` directive is only legal before any other token so the shim must
*replace* rather than prepend; a loose search for `version` would rewrite prose —
`duel.frag` says "the first version" repeatedly in comments; and replacing one line
with two shifts every compile-error line number, which `CrystalWatch` reports to an
author mid-edit, so it would need a `#line` directive to stay honest.

**A vault-wide edit with a per-platform second source.** Rejected for the obvious
reason: two sources of the same shader is the drift problem this project keeps
removing everywhere else.

**Consequences to carry.**

`docs/cutting-crystals.md` publishes `#version 450 core` as the first line of every
crystal, and that is the line third parties will copy. It changes in the same
commit as the shaders or the vault and its documentation disagree — invisibly,
because a 450-core crystal keeps working on the desk.

`duel.frag`'s `isnan`/`isinf` guard becomes weaker: GLSL ES does not require NaN
support and specifies `isnan` to return false where it is unsupported. The `len2 <
1e-9` guard in `sd_segment` is arithmetic and survives; the `isnan` net may become
a no-op. Worth a note in the file rather than a change.

**AND THE SHADERS ARE NOT THE HARD PART OF M8's RENDER WORK, which is the more
useful half of this finding.** About **41 call sites** across seven files in
`src/render/` use Direct State Access — `glCreateTextures`, `glTextureStorage2D`,
`glNamedFramebufferTexture`, `glBindTextureUnit` and friends — and **DSA does not
exist in OpenGL ES at any version**. Every one becomes a bind-then-operate pair,
and each is a place to leave the wrong object bound. Three header lines against
forty-one rewrites is the real ratio.

Three host-side capabilities also put the ES floor at **3.2** even though the
shader language only needs 3.0: `GL_RGBA16F` as colour-renderable, `glCopyImageSubData`,
and `glDebugMessageCallback`. The Tegra X1 exposes ES 3.2, so all three are
available — but the float-renderable one is the load-bearing check and is worth
confirming on the device before any other M8 render work, because the whole M3
float-layer decision rests on it.

**One claim in the analysis that was wrong, checked because it would have changed
the plan.** It reported that the 13 `#version 450 core` strings in test fixtures
are "compiled by the CI shader tests", so an ES port would fail CI until they were
updated. **Nothing in the suite compiles a shader** — there is no GL context in it,
and the fixtures are strings fed to the loader, which never touches GL. The
fixtures can be left alone.

---

## D-047: `GL_RGBA16F` layers port to the Shield — ES 3.2 makes them core, and two real ES drivers agree

**Status:** **Accepted**
**Date:** 2026-08-10 (session 12)
**Settles:** the question the whole of M3 rests on. D-036 chose float layers, and
the Roadmap flagged that if `GL_RGBA16F` were not colour-renderable on ES the
compositor would need a different format on the Shield.

**Decision: keep `GL_RGBA16F`. It is guaranteed by OpenGL ES 3.2 itself, which is
what the Shield reports.**

**Read out of the specification, not recalled.** `es_spec_3.2.pdf` (May 5, 2022),
table 8.10, "Sized internal color formats", page 162:

| Format | CR | TF | Req. rend. | Req. tex. |
|---|---|---|---|---|
| `RGBA16F` | ✓ | ✓ | ✓ | ✓ |
| `RGB16F` | | ✓ | | ✓ |
| `R32F` | ✓ | | ✓ | ✓ |

`RGBA16F` is colour-renderable, texture-filterable, **and required-renderable** —
so a conforming ES 3.2 driver may not decline it. `RGB16F` on the same page is
texture-only and `R32F` is renderable but not filterable, which is what says the
column reading is right rather than wishful: those two are known asymmetries and
they come out correct.

**Getting this from the PDF took three attempts and the first two were wrong**,
which is worth recording because the failure was silent. The checkmarks are a
`wasy10` glyph that text extraction drops entirely; a first pass counted trailing
whitespace and a second paired each row with the marks below it. The second pass
produced "`R8_SNORM` is colour-renderable", which is false, and would have been
believed if the control rows had not been checked. **What settled it was rendering
the page to a PNG and looking at it** — the same habit that found the colophon's
ghost image. Do not read a spec table out of extracted text.

**Two real ES drivers were also measured, because a spec table is not a driver.**
There is no Shield build yet, so the probe ran against ANGLE — which ships with
Edge — on the RX 6800, at ES 3.0 on the D3D11 backend and ES 3.1 on the Vulkan
backend. All four properties D-036 actually depends on hold on both:

| | |
|---|---|
| colour-renderable | FBO with an `RGBA16F` attachment reports `GL_FRAMEBUFFER_COMPLETE` |
| values above 1.0 survive | cleared to 2.5 / 0.25 / −0.5, read back 2.500 / 0.250 / −0.500 |
| blends | `GL_ONE, GL_ONE` over a 1.5 clear with a 2.0 draw gives 3.500 |
| filters linearly above 1.0 | the seam between 4.0 and 0.0 samples as 2.000 |

**One nuance that matters and is easy to miss.** At ES 3.0 and 3.1 those
properties come from `GL_EXT_color_buffer_float`, an *extension* — present on both
ANGLE backends, but not guaranteed. Only at 3.2 are they core. So the runtime
check stays: `render_target.cpp` already calls `glCheckNamedFramebufferStatus` and
the player already falls back to `--no-compositor` when a float framebuffer cannot
be allocated. That fallback is now load-bearing for any ES 3.0/3.1 device rather
than being theoretical.

**Rejected: a `GL_R11F_G11F_B10F` or 8-bit fallback layer.** It would have been
the answer if the format were not renderable, and it costs the alpha channel the
compositor's blend modes need. There is nothing to fall back *from*.

**Not verified on the Shield itself.** It is on the network — `192.168.68.38`,
answering Google Cast, named `SHIELD` — but ADB is not enabled, so nothing has
queried its driver. The check is `adb shell dumpsys SurfaceFlinger` once Developer
options and network debugging are on; what it must show is `GL_EXT_color_buffer_float`
in the extension list, or an ES version of 3.2. **The prediction is on record here
before the measurement**, which is the point of writing it down.

---

## D-048: M7 is confirmed against the receiver, and the input codes came from the receiver rather than a table

**Status:** **Accepted**
**Date:** 2026-08-10 (session 12)
**Settles:** M7's only open qualifier — every criterion was met in code and
verified against a loopback listener, and nothing had ever reached the amplifier.

**The receiver went on the network and the herald drove it.** ONKYO **TX-RZ720**
at `192.168.68.128`, firmware `1142-1020-3070-0011-0000`, identified by its own
`NRIQSTN` reply. Found by sweeping TCP 60128 across the /24, which is also how it
was established a month earlier that nothing was there.

| | |
|---|---|
| Framing | `PWRQSTN`, `MVLQSTN`, `SLIQSTN`, `LMDQSTN`, `NRIQSTN` all answered the exact header `eiscp.hpp` builds |
| Commands act | `SLI11 → SLI05` and `LMD80 → LMD01`, read back over fresh connections |
| The player | a real `[herald]` section: **3 commands sent, 0 failed** |

**The receiver was found in `LMD80` — Dolby PLII Movie — which is exactly the
state M7 exists to fix.** LPCM carries no flag to select a listening mode, so the
unit sits in whatever it was last left in, and it had been left in a matrixed
surround mode. That is the milestone's premise, observed rather than assumed.

**Decision: read input codes out of `NRIQSTN`, never out of a table.** The reply
carries a `<selectorlist>` naming every selector on the actual unit:

```
02 GAME    11 STRM BOX    05 PC     03 AUX    25 AM    24 FM
23 CD      12 TV          22 PHONO  2b NET    2e BLUETOOTH   80 Source
```

The example config's golden `SLI05` was right — `05` is PC and that is where
Holocron's HDMI goes. **`11` is STRM BOX and that is where the Shield goes**,
which is how M8's target was found to be in the rack at all. A published code
table would have got PC right by luck; it would not have said which input the
Shield was on.

**An accidental confirmation worth keeping.** The first probe was written with a
PowerShell operator-precedence bug that put `01 00 00 00` in the data-size field.
The receiver returned **nothing at all** — no error, no close, silence — which is
precisely what `eiscp.hpp` warns a wrong header size produces, and it is
indistinguishable from a receiver that is switched off. The header comment was
written from reasoning; it is now observed.

**Still not verified, and both need the owner:**

- **`PWR01` waking the unit from standby.** It was already on, so the command
  succeeded as a no-op. This also depends on *Setup → Hardware → Power Management
  → Network Standby → On*.
- **Audio over HDMI in Direct.** `IFAQSTN` reports `ANALOG,,,,Direct,2.0 ch,`
  with nothing playing. That is either the idle report or the PC input's audio
  being assigned to the analog jack, and the two are not distinguishable without
  putting sound into the theatre.

### D-047 CONFIRMED on the Shield, 2026-08-10, hours after it was written

The prediction above was recorded before the measurement, and both halves held.

Reached over ADB once the owner enabled network debugging. `dumpsys SurfaceFlinger`
on the device:

```
EGL implementation : 1.5
GLES: NVIDIA Corporation, NVIDIA Tegra, OpenGL ES 3.2 NVIDIA 495.00
```

**OpenGL ES 3.2** — so the core guarantee in the table above applies and needs no
extension. And the extension is there anyway:

| | |
|---|---|
| `GL_EXT_color_buffer_float` | **present** |
| `GL_EXT_color_buffer_half_float` | **present** |
| `GL_OES_texture_half_float_linear` | **present** |
| `GL_EXT_float_blend` | **present** |
| `GL_KHR_debug` | **present** — the debug callback survives the port |
| `GL_EXT_disjoint_timer_query` | **present** — GPU timings can be re-measured on the device |
| `GL_ARB_direct_state_access` | **absent** |
| `GL_EXT_direct_state_access` | **absent** |

Belt and braces on the float layers: core at 3.2 *and* the extension present, so
`GL_RGBA16F` layers survive the port with no fallback exercised. **The compositor
does not need a non-float path.**

**The two absences are the confirmation that matters more.** Direct state access is
not there under either name, at any version — which is what makes the ~41 DSA call
sites the actual body of M8's render work rather than a suspicion. Nothing else
found so far is load-bearing.

Device: `SHIELD Android TV`, product `mdarcy` (Shield TV Pro), Android 11, SDK 30,
board `tegra`. It is on the receiver's STRM BOX input, at `192.168.68.38`.

`GL_EXT_disjoint_timer_query` is worth noting for a reason beyond completeness: the
0.06 ms compositor figure and `duel`'s 8.10 ms are RX 6800 numbers that D-047 warns
not to carry over, and this extension is what will let them be re-measured on the
device rather than estimated.

### D-046 AMENDED 2026-08-10: the conclusion holds, one audit finding was read backwards

**The decision above stands. The prose describing it did not, and neither did one
of its own findings.**

**What was wrong.** D-046 reads "every shader in the tree is authored as GLSL ES
3.00" as though it had been done. It has not been — the audit table two paragraphs
below it correctly records **14 shaders carrying `#version 450 core`**, which is
still true at `v0.7.0`. The decision was intent; the sentence stated it as fact,
and `docs/shield.md` inherited the error without the qualifier.

**The finding that was inverted, and it matters more.** D-046 and the session-11
Time-Log both record **"zero precision qualifiers anywhere"** as evidence that
*"the bodies were already ES-clean; nobody planned that."*

That is backwards. **A GLSL ES 3.00 fragment shader has no default precision for
`float`.** Zero precision qualifiers is not cleanliness — it is a hard compile
failure on every fragment shader in the vault.

**Measured against a real ES compiler**, not argued. ANGLE's ESSL compiler, all
four shipped fragment shaders, three variants each:

| variant | result |
|---|---|
| as it ships, `#version 450 core` | **4 of 4 FAIL** — `'core' : invalid version directive` |
| `#version 300 es`, no precision | **4 of 4 FAIL** — `'' : No precision specified for (float)` |
| `#version 300 es` + `precision highp float;` | **4 of 4 COMPILE** |

**And the other half of D-046 was confirmed the same way.** The converted
`pulse.frag` was run against the real RX 6800 GL 4.5 core context: it compiled,
bound all six uniforms, and rendered correctly — checked with `--shot` and looked
at rather than inferred from an exit code. `precision highp float;` is legal and
ignored in desktop GLSL 4.50, so the added line is free on the desktop. One source
really does serve both platforms.

**A third requirement nobody had.** ANGLE rejects a `#version` directive that is
not the literal first line, although the GLSL ES 3.00 spec permits comments and
whitespace before it. Every shipped shader has a licence comment block above
`#version`, so the directive must be hoisted with the comment moved below. Whether
Tegra is equally strict is untested; the hoist costs nothing and satisfies both.

**How it was caught.** An adversarial design panel run for issue 214 found it while
grounding itself in the tree — three independent designers all inherited the
built-in vault and its contents unexamined, and the critic assigned the Shield lens
checked what was actually in the files. **Then it was verified by hand and by
measurement before anything was written down**, which is the rule this project
already has and which is why the panel's stronger claim -- that the shader bodies
themselves contain ES type errors -- was NOT recorded: it turned out to be a
cascade artifact of a malformed test transformation, and all four bodies compile
clean once the header is right.

**The general lesson, which is the reusable part.** D-046 was produced by an audit
that counted things correctly and interpreted one count with the wrong sign. Both
the count and the conclusion were reported with the same confidence. A number is
not a finding until somebody says what it would mean if it were the other way
round — "zero precision qualifiers" is *good news* under desktop GLSL and *fatal*
under ES, and nothing in the audit distinguished those.

Tracked as issue 215.

---

## D-049: M6 closed on the projector, and three things had to be fixed before the question could even be asked

**Status:** **Accepted**
**Date:** 2026-08-10 (session 12)
**Closed by:** the owner, directly, on the projector.

**M6's last exit criterion was "legible on a projector from a couch".** The card,
the lyric line and the colophon's seven pages of licence text all read from his
seat. That is the seventh milestone finished and leaves **M8 as the only one
open**.

**It is worth recording what had to happen first, because none of it was on any
list and all three would have produced a confident wrong answer.**

**There was no fullscreen mode.** Not a flag, not a config key, not a code path —
`grep -rn fullscreen` over `tools/`, `src/` and `include/` returned nothing, and
`[render]` defaults to 1280×720. The entire project targets a 4K projector and the
player could only ever open a window on the desktop. Issue 219.

**The desktop was 1920×1080 upscaled to a 4K signal.** Three sources disagreed and
the disagreement was the finding: `Win32_VideoController` reported 3840×2160, the
receiver's `IFV` reported a 4K signal, and SDL reported a 1920×1080 drawable at
density 1.00. The first two describe the *output signal*; only SDL described what
Holocron could actually draw into. **Judging text sharpness there would have
answered a question about an upscale.**

**The link was at 29 Hz, and for a reason that inverts.** It was carrying RGB
10-bit, and 4K60 at 10-bit needs ~22.3 Gbps against HDMI 2.0's 18. The precision
was buying nothing: Holocron renders into an **8-bit window** and `FinalPass`'s
grain exists precisely to dither it. So the chain was spending half the frame rate
on depth the renderer does not produce. Dropping to 8-bit RGB gave 4K **60 Hz**.
Issue 211.

**Then the trim had to be re-measured, and the first attempt used the wrong
instrument — mine.** `--calibrate` was pointed at a music track, and the report
that came back was *"less than helpful, I need something I can better identify"* —
which is, almost verbatim, the failure `docs/calibrating-sync.md` already describes:
dense material fires around four onsets a second and no listener can say which one
a flash belonged to. The synthetic click track exists for exactly this and had been
generated a week earlier. **The instrument was already right; the instruction was
wrong.**

Re-measured at 4K 60 Hz RGB 8-bit: bracketed late at 0 and early at −50, midpoint
−25, recorded as **−30** on the 5 ms grid. That is a 60 ms move from the −90
measured at 29 Hz. Two refreshes of vsync'd pipeline went from 69 ms to 33 ms,
which accounts for about 36 of it; the remainder is plausibly the projector
processing 4K60 8-bit faster than 4K30 10-bit, and is **not separately measured**.

**And bloom had never been on.** `bloom`, `bloom_threshold`, `vignette` and
`safe_area` are live `[render]` keys that `gatekeeper.example.toml` did not
mention. Bloom is what the `GL_RGBA16F` layers were *for* — crystals exceed 1.0
before their vignette and bloom is the pass that does something with the part above
white — and following the documented config could not have turned it on.

### The lesson, which is not about any of those bugs

**Every one of the three display faults was silent, and two of them looked
healthy.** A 1080p render upscaled to 4K produces no error. A link at 29 Hz
produces no error. A window that is not fullscreen produces no error. All three
present as "the picture is a bit soft", which is the easiest thing in the world to
blame on the projector.

The player now prints `window WxH logical, WxH pixels, density D` on open, because
those three failures are not distinguishable from each other — or from a correct
run — without the numbers. **A judgement instrument needs to state its own
calibration**, and this one could not.

### What the same evening also confirmed, incidentally

The ES shader conversion (#215) ran a **full track at 4K 60 Hz with bloom on**,
11,929 frames, zero GL errors — the first real workload on it rather than a
200-frame smoke test. `duel` measured **10.92 ms/frame at 4K**, inside the 16.7 ms
budget. Crossfades measured 401–417 ms against a 400 ms target. `storm` composited
three layers at 4K. Bit-perfect WASAPI exclusive held throughout with **zero
silence padded mid-track**, and the lapped-read counter added by #198 stayed at
zero across 18,694 analysis frames — its first real-world reading.

---

## D-050: the vault is re-read while the player runs, and follow-new defaults off

**2026-08-10.** Issue 214, asked for by the owner: *"I plan on making
enhancements/changes to visualizations and adding new ones all the time. If we are
not already doing so, architect in a way that will allow me to add these without
making a completely new code deployment to the machine."*

Designed by a nine-agent panel — three independent architectures, four adversarial
reviews, one synthesis — and built to that design in the order the issue set out.

### What was actually missing, stated once

Editing a crystal already needed no restart and never had: `CrystalWatch` is on by
default in every mode. **`scan_vault` ran once, at startup, and nothing re-read the
directory afterwards.** A crystal that did not exist when the process started could
not be reached until it restarted. That was the whole gap; everything else was
consequence.

### The decisions

**Poll the directory off-thread, against the one vault the player is already
configured with.** No second vault, no upload endpoint, no shared secret, no new
config key. `--vault` already points anywhere.

**`.frag` is stamped as well as `.toml`, and this is the one that is not
guessable.** `scan_vault` keys off manifests alone, so watching only `.toml` looks
right. It is wrong in exactly the case the feature exists for: a crystal arrives as
a **pair**, so the listing would settle the instant the manifest landed, the
re-scan would run while the shader was still being written, and the author's reward
for copying a working crystal in would be an error message about it.

**A look that fails yields nothing, never an empty listing.** Adoption is
wholesale, so reporting a blinked network share as a change would take every
crystal off the phone and leave the arrow keys nowhere to go, on a machine nobody
is sitting at. A genuinely empty directory is a successful look at zero files and
is still reported — deleting the last crystal is a real thing to do.

**`current` becomes `kNoCurrent`, not 0, when its entry goes.** The vault is sorted
by display name, so an index into a rebuilt list is not a reference to anything.
Falling back to the first entry would leave the picture right and every description
of it wrong — the same failure #216 already cost a fix for. It is re-anchored on
`(stem, kind)`, kept alongside rather than derived, so it survives a crystal being
deleted and put back.

**The generation is bumped only when the entry sequence differs.** Every crystal
button carries the generation of the list it was rendered from, and a POST whose
generation no longer matches is refused rather than obeyed against the wrong list.
Bumping on every re-scan instead would invalidate the page on every ordinary shader
save — the feature meant to make the vault easier to use would make it unusable
during the one activity it exists to support.

**Follow new arrivals defaults OFF.** The owner left this open with a
recommendation; the recommendation stands. An author copying a crystal in wants to
see it and pays one tap. A listener gets the visualization replaced mid-track by
something nobody asked for, which is disruptive and unexplainable to everyone else
in the room. A missed switch costs a tap; an unwanted one costs the moment.

**The rejected alternative, recorded because it is the better answer if the toggle
turns out to be switched on at the start of every authoring session:** follow only
while nothing is playing, derived from `session.active()` — the same predicate the
herald reads. ON for authoring and OFF for listening, with no toggle at all.
Rejected as the *default* because it makes the behaviour conditional on invisible
state, and "why did it switch that time and not this time" is a worse question than
"why didn't it switch".

**Remote ingress waits for M8**, on the owner's instruction. No write endpoint
ships, so there is no shared secret, no filename grammar, no Windows
reserved-device-name table and no CSRF exposure beyond one POST whose worst effect
is a directory re-scan.

### The toast, which no individual design had

All three architectures routed the only build-failure signal to `stderr` and
nothing else — a terminal on a fourth device. **That these were independently
missed three times is the strongest signal the review produced.** From the vault's
own seat three states are indistinguishable: the save was not noticed yet, it was
noticed and did not compile, and it compiled and changed nothing visible. Two of
those are bugs in the shader and one is a bug in the player.

Two seconds, top-left, amber on failure. Drawn **last**, over the colophon and the
card, because suppressing it behind whichever panel happens to be open is the same
defect coming back in through the draw order. Not gated by `--overlay`: an off
switch for the diagnostic channel is an off switch for knowing the player works.

### Two defects found by rendering a frame and looking at it

Both read as working in the log, and neither would have been caught any other way.

**The first line of a build log is the shader's absolute PATH**, not the error —
`crystal_facet.cpp` prefixes the driver's infolog with a header naming the file, in
three places, all ending in a colon. Taking it literally produced a toast that was
a truncated path with the error off the end of it: not a worse message than
nothing, but one that *looks* like the diagnostic while containing none of it.

**`VaultEntry.name` held a whole path under `--crystal`.** `vault.hpp` has always
said `name` is "what a person should ever be shown". The success toast read
`reloaded C:\Users\...\vault\pulse`. Fixing it at the source also fixed the phone's
crystal list and the "already on X" line.

### What it does not solve, so nobody assumes it does

It does not hot-reload code — a new `AudioFrame` field, blend mode or binding name
still means a build. It does not validate GLSL: a crystal that parses and does not
compile appears in the list and fails on switch. And **a half-written manifest still
loads successfully and wrongly**, with no error and no problem reported — defect S3
from the review, recorded rather than closed.

The scanner's shutdown is bounded but not instant. `stop_` is re-checked
immediately before the scan, so no new scan starts after a quit is requested, but
one already in flight on a dead network path must finish; `std::filesystem` offers
no cancellable walk. The default vault is a local directory.

### What an adversarial review of the finished branch found

Four lenses over the diff, every finding then handed to a separate agent whose
only instruction was to refute it. **Six survived. One was refuted.** Two of the
six contradicted invariants stated in comments written in the same branch, which
is the most useful kind of finding there is — the code and its own documentation
disagreeing, with nothing to notice it.

| | |
|---|---|
| **Rescan during a blip emptied the vault, permanently** | `VaultWatch` refuses to report a failed look, which covers the timer — but the button deliberately skips that test, and `scan_vault` returns zero entries for a directory it could not read. The button whose documented purpose is *"a share that was remounted"* was the way to lose the vault, with no self-correction. |
| **A crystal deleted and put back never came back on screen** | The reload was guarded on the *index*, and the two watches make that window deterministic rather than racy: CrystalWatch settles in ≤400 ms, VaultWatch needs ≥2000 ms plus a scan, so the returned files **always** report while `current` is `kNoCurrent`. CrystalWatch retires a change the moment it reports it, so the event was gone for good. |
| **A range-for over `directory_iterator` steps with the THROWING `operator++`** | Only the constructor takes an `error_code`. The comment three lines above said the opposite. On a worker thread that is a `catch(...)` that ends the thread and silently kills the feature for the process. |
| **The generation guard stopped halfway** | Checked on the HTTP worker, then a bare index was queued — and the render loop drains a re-scan *before* performing it. |
| **A crystal arriving during startup was missed, not delayed** | The scanner takes its baseline later than the startup scan it is the baseline for. |
| **The auto-advance clock did not restart on a crystal chosen from the phone** | **Pre-existing**, since the control page was written. The comment above the reset stated the invariant; the placement had quietly stopped implementing it. |

**The refuted one is worth keeping too.** A reviewer claimed the whole generation
scheme was defeated by the accept-to-use gap; the refuter established that the
guard does its job at accept time and that the residual is inherent to
index-as-intent rather than a broken check. Both were right about something, and
the fix that closes it — carrying the generation with the index — came out of
holding the two accounts side by side rather than from either alone.

### The lesson, which is the same one as D-049

**A comment asserting an invariant is not a check.** Two of these six were places
where prose in this branch said the code did something it did not: "the
error_code overloads throughout", and "the clock restarts on EVERY switch". Both
read as true, both were written in good faith, and neither had anything watching
it. The same shape as the display faults in D-049 — silent, plausible, and
invisible without an instrument pointed at it.

Three of the fixes were then **proven to fail** by breaking them on purpose.
Making an unreadable directory claim it was read turns the new unit case red and,
end to end on the rack, takes the vault from four crystals to one during a blip
and leaves it there. The deleted-and-restored case was verified by restoring an
**edited** shader and sampling the framebuffer — solid green at the centre, so
the returned file is what is drawing rather than the program that was already up.

---

## D-051: the DSA port is one bind-based path, not two behind an `#ifdef`

**2026-08-10.** M8's largest single body of render work, and the one D-047 turned
from a suspicion into a known quantity: direct state access is absent from ES at
every version, under both the core and the `EXT_direct_state_access` spelling,
measured on the Shield itself.

**43 call sites** — not the 41 counted by hand nor the 46 an audit agent
reported. Both earlier figures were counting comments.

### The decision

**One path.** The obvious shape is DSA on desktop behind an `#ifdef` and
bind-based for Android. Rejected: bind-based GL is legal on 4.5, so a single path
runs on the rack, in CI, on both platforms, every day, and is the same code the
Shield will run. A second path would be exercised only by a build that does not
exist yet — and this project already has the rule, written on the
`--no-compositor` fallback: *a path nothing can reach on purpose is a path nobody
finds out is broken.*

The cost is exactly what DSA was invented to avoid. Bind-then-modify mutates
global state, so a call that only meant to configure an object leaves it bound.
Handled by convention in `src/render/gl_bind.hpp` rather than by machinery: the
active texture unit is `GL_TEXTURE0` between operations, and anything binding in
order to configure does so on unit 0 and unbinds afterwards.

### The three that were not mechanical

- **`glCheckNamedFramebufferStatus` had to stay inside the bind.** Its bind-based
  form reads the binding as implicit state, so a check hoisted out of it would
  interrogate the *default* framebuffer and report success every time — silently
  deleting the fallback D-047 rests on. `docs/shield.md` named this call as the
  one to be careful with, before the work, and was right.
- **`RenderTarget::resize` now touches the current draw target**, which it never
  did under DSA, and it is reachable mid-frame when an archive gains a layer.
- **`glVertexAttribPointer`, not `glVertexAttribFormat`.** ES 3.2 has the
  separate-format API, so the decoupling could have been kept. It buys something
  when one format is fed by several buffers or one buffer feeds several formats,
  and neither is true of one interleaved array behind one debug facet.

### How it was checked, since no unit test in this project touches GL

Three scenes at 3840×2160 rendered from the pre-port sources and again from the
ported ones. The debug facet came back **bit-identical** — max channel delta 0
over a whole 4K frame — which is the strongest possible result for the file whose
vertex setup changed most. The two animated scenes differ by max channel delta 1.

**That ±1 was measured, not excused.** The same binary run twice produces max
delta 1 over 5.758% of bytes, against 5.669% for pre-port versus ported: the same
figure. It is the animation clock landing a fraction of a millisecond apart
between runs, amplified by the grain the final pass dithers with on purpose. A
binding bug does not produce ±1; it produces a black frame or the wrong texture.

**Establishing the noise floor is the whole method here**, and it is the same
move as the stereo probe's green control line in D-049: a measurement that cannot
distinguish its own noise from its subject is not a measurement. Comparing two
renders and finding "small differences" would have proved nothing either way.

### One comment rewritten rather than deleted

`debug_facet.cpp` opened with **"IT USES DSA ON PURPOSE"** and an argument that
code asking for 4.5 core while never using anything past 3.3 has not tested the
decision. That argument was right when it was made and was overtaken by a
measurement, so the header now says so. Leaving it would have been precisely the
defect D-050's review found twice: a comment asserting an invariant the code
beside it no longer implements.

### What is left of M8

The **platform layer** — `render_text` and `WasapiSink` are both behind `_WIN32`,
and neither is a rendering problem — plus an actual Android build. `KHR_debug` is
core in ES 3.2, so the debug callback survives.

---

## D-052: a herald errand may be a template, and a volume ceiling is mandatory

**2026-08-11.** Issue 126, raised after the owner reached for the volume on his
phone during a cast and nothing happened. **The owner chose the template shape**
when it was put to him; the ceiling below is my recommendation, taken under the
standing instruction to decide and record the alternative.

### Why the format had to grow at all

Every errand until now is a **constant**. `eiscp://192.0.2.50/PWR01` is a
complete instruction the moment it is read out of `gatekeeper.toml`, and that is
exactly what makes M7's third criterion true rather than claimed: replacing eISCP
with a Home Assistant webhook is an edit to a *value*.

A volume command is not a constant. It carries a number that only exists at the
moment the slider moves.

**Chosen: a parameterised template.** `on_volume = "eiscp://host/MVL{:02X}"`. It
keeps one concept, and a webhook still substitutes into a query string.

**Rejected: typed keys** — `volume_host`, `volume_port`, `volume_command`. Easier
to validate, and it breaks the property the generality was for: a second shape
means a webhook needs new *code* rather than a new value.

**Three placeholders, not a format language.** `{}` decimal, `{:02X}` and
`{:02x}` two hex digits. eISCP wants hex and a webhook wants decimal, which is
the whole of the requirement; implementing printf would be answering a question
nobody asked, and every extra spelling is one more thing that can be silently
wrong in a config file. A brace this does not understand is **named** rather than
passed through — passing it through would send `MVL{:2X}` to an amplifier.

### The ceiling, which is the part that matters

**`volume_max` is required and has no default.** Plex's slider is 0–100 and MVL
is hex, so a naive pass-through sends `MVL64` at the top — full output on a
theater amplifier, into a room, possibly at night, from a phone in somebody's
pocket.

There is no value that is safe on every rack, so the honest options were to
demand one or to guess one, **and the obvious guess is the amplifier's own
maximum** — the worst answer available. Demanding it makes the feature not work
until it is configured, which is annoying exactly once, against a failure that is
physically unpleasant and instantaneous.

The unit's real ceiling is a property of the **unit**, often of its own setup
menu, and must be read off it rather than a published table — D-048 again.

### A deadlock caught before it shipped

`controllable` claims `volume` from a **separate** flag from "what was last
sent". The first version derived the capability from the last value: so no slider
appeared on the phone, so no command arrived, so no level was ever sent, so the
capability never appeared. **Capability is known at startup; the last value is
not.** They looked like one fact and are two.

### Reported as sent, not as applied

The timeline's `volume` was a constant 100, which this issue flagged as a small
lie once the receiver is driven. It now reports the last **commanded** level. The
receiver can be turned up by its own remote at any moment and nothing here would
know, so that is the most it can truthfully claim.

### Verified without touching the amplifier, and the gap that leaves

The end-to-end path was driven against **192.0.2.50 — TEST-NET-1, guaranteed
unroutable**. That verified the arming line, the coalescing (**five slider values
produced two connection attempts**, against a measured 44 commands per drag), the
cooldown, and the refusal when no ceiling is set. The safety refusal was proven
to fail by removing it: `volume_max` then sits at its −1 default and the clamp
arithmetic underflows to 18446744073709551615.

**Issue 126 is deliberately left OPEN.** The code is done; the thing the issue is
about — that the slider changes the volume in the room — needs the unit. Two
questions remain and both are the kind D-048 says not to take from a table:
whether `MVL` on the TX-RZ720 is the two-hex-digit master volume this assumes,
and what its real maximum is.

Sending commands to somebody's amplifier unattended, at night, is not a thing to
do to prove a feature works.

---

## D-053: on Android the audio sink is `SdlSink`, and the question that framed it was the wrong shape

**2026-08-11.** M8's platform layer. The question handed over was *"decide whether
`SdlSink` is a shorter road than a WASAPI equivalent, because that shapes
everything after it."*

**It is, and by zero lines — but not for the reason the question implies.** The
premise underneath it is that AAudio is the Android analogue of WASAPI exclusive
mode. Measured on the Shield with `dumpsys media.audio_policy`, which prints the
device's own `/vendor/etc/audio_policy_configuration_nv.xml`, that premise is
false.

| output | flags | format | rates |
|---|---|---|---|
| `primary_output` | PRIMARY | PCM_16 | **48000 only** |
| `primary_output_fast` | PRIMARY, FAST | PCM_16 | 48000 only |
| `primary_output_deep_buffer` | PRIMARY, DEEP_BUFFER | PCM_16 | 48000 only |
| `fast_output` | FAST | PCM_16 | 48000 only |
| `deep_buffer` | DEEP_BUFFER | PCM_16 | 48000 only |
| `compressed_offload` | DIRECT, COMPRESS_OFFLOAD | MP3 / AAC | 44100, 48000 |
| `multichannel` | **DIRECT** | PCM_16, PCM_24_PACKED | 8000–192000, incl. 44100 |
| `passthrough` | **DIRECT** | dynamic | dynamic |
| `hra` | **DIRECT** | PCM_24_PACKED, PCM_FLOAT | 88200, 96000, 176400, 192000 |

**Every mixer output on this device is 48 kHz, 16-bit.** Every output that carries
44.1 kHz is `AUDIO_OUTPUT_FLAG_DIRECT`, and the NDK exposes no DIRECT flag —
AAudio has no such concept, and its `EXCLUSIVE` sharing mode means exclusive
access to an MMAP endpoint, not a bypassed mixer.

So a native AAudio backend would buy a genuine hardware clock
(`AAudioStream_getTimestamp` is exactly `SinkClock`'s correlated pair, where
`SdlSink`'s is derived and says so) and lower latency, and it would **not** buy
bit-perfection — the one thing `WasapiSink` exists for. On this device a 44.1 kHz
FLAC is resampled to 48 kHz and requantised to 16-bit whichever of SDL, AAudio or
OpenSL ES is underneath.

**Decision: `SdlSink`, with no new code.** `WasapiSink::available()` already
returns false off Windows and `PlaybackSession` already falls through, so nothing
above the sink changes and the player already reports `not bit-perfect`. The
interface designed at D-022 and O-001 did its job — swapping the backend was
already a runtime choice.

**Rejected: a native AAudio sink now.** For the clock, which the analysis tap
genuinely wants — `FrameHistory` places the tap by position and a derived clock is
a worse instrument. Revisit **after** something has run on the Shield and the
jitter has been observed. Writing it first optimises a picture that does not exist
on that device yet.

**Rejected: a JNI `AudioTrack` on a DIRECT output.** This is the only road to
bit-perfection on Android and it is genuinely unproven: a plain 44.1 kHz stereo
request will be routed to the mixer, because the policy engine reaches for a
DIRECT output only when no mixer output can serve the format. Whether stereo 44.1
can be forced onto `multichannel` at all is unverified. If bit-perfect output on
the Shield turns out to matter, this is the entry to reopen — and it should be
decided on its own terms rather than smuggled in as "the AAudio port".

**The honest consequence, stated rather than buried: the Shield will not be
bit-perfect.** D-004's promise holds on the rack and does not hold there. That is
a property of the device rather than of this code, and `is_bit_perfect()` reports
it truthfully — which is exactly why that was made a question a caller can ask
rather than a claim the sink makes silently.

---

## D-054: the Android branches are behind a compiler, not behind an `#ifdef` nobody compiles

**2026-08-11.** `render_text` and `https_client` each became a third branch in a
file that already had two, and the reason given for that arrangement — in
`text_render.cpp`'s own header — is that Linux CI still *reads* the file even
though it takes the other branch.

**That argument only holds for a branch some compiler compiles.** Nothing in this
project builds for Android, so `#elif defined(__ANDROID__)` would have been the
exact thing the project has a rule against, written on `--no-compositor` and again
on the DSA port at D-051: a path nothing can reach on purpose is a path nobody
finds out is broken.

**Decision: `scripts/android-check.sh` plus a CI job.** It cross-compiles every
translation unit in `src/` for `aarch64-linux-android30` with NDK clang under the
project's own warning set, and it is nearly free — GitHub's ubuntu runners ship an
NDK, so there is no download step.

**No hand-maintained file list**, because a list rots silently: the next platform
file is added, nobody adds it to the list, and the check goes on passing while
covering less. It walks `src/`, skips what needs a dependency it cannot find,
**prints what it skipped**, and **fails if a file carrying an `__ANDROID__` branch
was among the skipped** — the one outcome that would make it worthless.

**Rejected: per-platform translation units selected by CMake** —
`src/platform/windows/…`, `src/platform/android/…`. Tidier to read, and it
destroys the property the current arrangement was built for: Linux CI would
compile only the generic file and never see `wasapi_sink.cpp` again. The project
has already recorded what that second compiler catches that MSVC does not.

**It went red on its second commit and was right to.** `window.cpp` gained an
Android branch, the runner had no SDL3, so it was skipped — and the guard refused
to pass. That is the anti-rot rule firing within an hour of being written rather
than in six months.

**What it says, and what it must not be read as saying**, both printed in its own
output: every name the code uses exists in ES 3.2 core; nothing links, packages or
runs.

---

## D-055: Android gets the NDK's ES header, not a second glad configuration

**2026-08-11.** Issue 237, and it is a correction to something D-051 left implied.
The DSA port made every call site bind-based and the render half of M8 was
recorded as done. That was true of the *calls* and not of **how GL's declarations
arrive**.

`vcpkg.json` pinned glad to the feature `gl-api-45`, and a vcpkg feature is not
triplet-dependent — so installing the same manifest for `arm64-android` generated
the **desktop OpenGL 4.5 loader**. Measured against a real `arm64-android`
install: `GL_VERSION_4_5`, `gladLoadGLLoader` and three `glCreateTextures`
declarations, on a device that reports direct state access absent under both ARB
and EXT names.

**Every one of those declarations compiles on Android.** The render library
cross-compiled without a single error against that header, and every entry point
in it would have been null at load time. A compile check could not have caught it;
only running it could, and nothing has run.

**Decision: `src/render/gl_api.hpp` — `<GLES3/gl32.h>` on Android,
`<glad/glad.h>` elsewhere.** On Android there is nothing to load: ES entry points
are exported by the vendor's `libGLESv3.so` and link like any other library
function. So Android gets the platform's own header and library, which is what
every Android application does.

**There are no `#ifdef`s in any calling file and there must not be.** Eleven
include sites change by one line each. The only real conditionals are the context
request — ES 3.2 rather than 4.5 core — and a loader that returns immediately.
That single body of code is what D-051 bought.

**Rejected: asking vcpkg for `gles2-api-32` as well.** The port offers it, so it
was genuinely available. It changes the loader's *name* too —
`gladLoadGLLoader` becomes `gladLoadGLES2Loader` — so the source changes
regardless, and it would make which symbols exist depend on which features
resolved for which triplet. A build-configuration difference surfacing as a
source-level symbol difference is the harder thing to reason about, not the
easier one.

**Compiling against the real ES header immediately found two things the desktop
one had hidden**, and that is the payoff rather than a footnote:

- `APIENTRY` is not defined by the Khronos ES headers; they spell it
  `GL_APIENTRY`. One declaration needs it — the `KHR_debug` callback.
- **`GL_BGR` does not exist in OpenGL ES at any version**, and `--shot` read
  straight into the BMP's byte order with it. That is the mechanism this project
  verifies the renderer with, so it would have been lost on the one platform with
  no monitor to check against.

**The first verification of the `GL_BGR` fix was worthless, and the lesson is the
old one.** Comparing `--shot` output before and after came back bit-identical — on
a frame that was entirely black, which is identical whatever the byte order. A
measurement is only as good as the thing it is judged against. Redone against
`pulse` at 4K with the noise floor established first:

| | |
|---|---|
| same binary twice | max channel delta **253** over 56.7% of bytes |
| before versus after | max channel delta **2** over 33.0% of bytes |

`pulse` is animated, so two runs land at different phases and that floor is the
honest scale. The phase-robust check is the per-channel mean over the whole 4K
frame, where a swapped R and B would be unmissable: B=22.04 G=17.62 R=14.45
before, B=22.01 G=17.61 R=14.48 after, against 0.56 of run-to-run variation on R.

---

## D-056: the Android application is one shared library and a sixty-line packaging script, not Gradle

**2026-08-11.** Issue 242. The C++ had compiled for `aarch64-linux-android` since
D-054 and the whole tree linked; what did not exist was an *application*.

### The shape is the platform's, not a workaround

An Android app is a Java Activity that `dlopen`s a shared object and calls the C
symbol `SDL_main` out of it. So the player is a **shared library** on Android and
an executable everywhere else — `add_library(holocron SHARED …)` against
`add_executable`, same sources, same `OUTPUT_NAME`.

**SDL3 is static on the `arm64-android` triplet**, which the obvious arrangement
does not survive: `SDLActivity`'s default `getLibraries()` returns
`{"SDL3", "main"}` and `System.loadLibrary("SDL3")` would throw before anything
else ran, because there is no `libSDL3.so`. `HolocronActivity` overrides it to
name one library. SDL is linked *into* `libholocron.so` — its `JNI_OnLoad` and
all sixty-seven `Java_org_libsdl_app_*` natives with it — and SDLActivity takes
the last entry of that array as the object to find `SDL_main` in, so one element
is both the load list and the nomination.

**`SDL_main` lives in its own translation unit**, `tools/player/android_entry.cpp`,
rather than in `main.cpp`. Getting the symbol is one `#include <SDL3/SDL_main.h>`,
and doing it in `main.cpp` would put SDL into the one translation unit that has
stayed free of it. The project holds SDL, FFmpeg, GL and httplib to one
translation unit each, and that rule is what makes "swap the sink" real rather
than aspirational. It survived the port.

### Rejected: Gradle

**Chosen: `scripts/android-apk.sh`** — `aapt2`, `javac`, `d8`, `apksigner`, in
that order, all shipped by the SDK build-tools that had to be installed anyway.

**Rejected: Gradle and the Android Gradle Plugin.** Neither is installed, both
come from Google's Maven at build time, and they exist to solve problems this
application does not have: build variants, product flavours, resource merging
across library projects, and R8 shrinking of a Java codebase that is **one class
long**. What is actually needed is four tools in a fixed order with no
configuration.

**Revisit it** if the app grows a real resource tree, a second Activity, or any
Java dependency. At that point Gradle is earning its keep and the script is not.

### Rejected: vendoring SDL's Java

SDL's twelve `.java` files are **copied from the vcpkg buildtree at package time**,
not committed.

The Java half and the native half must be the same SDL version — `SDLActivity`
calls those sixty-seven natives *by name*. A vendored copy drifts from whatever
vcpkg is building the moment the baseline moves, and the failure arrives as an
`UnsatisfiedLinkError` at launch on a device rather than as a compile error on a
desk. Copying them out of the tree vcpkg actually built makes the mismatch
impossible by construction.

The cost is that packaging needs the buildtree present; `vcpkg install
sdl3:arm64-android` restores it, and the script says so when it is missing.

### Three things had to exist before anything could be seen, and none was foreseen

**Android throws a process's stdout away.** The player says everything it knows on
stdout — 128 `printf` lines including the GL version it actually got, the window
size in pixels, the audio backend and period, whether output is bit-perfect. On a
device all of it goes nowhere. `adb shell setprop log.redirect-stdio true` is the
documented way round it and is **refused on a retail build** — measured on this
Shield, "Failed to set property".

So the redirect happens in-process: a pipe, with the read end pumped into logcat
by a detached thread, set up before anything can print. Every existing `printf`
reaches logcat unchanged, which is the point — the alternative was rewriting 128
call sites onto a logging abstraction, and this project's own rule is that a log
line removed is an instrument removed.

**An Activity launches with cwd `/`.** `gatekeeper.toml` resolved to
`/gatekeeper.toml`, was missing, and the player came up on defaults — losing
`trim_ms`, the Plex token, the machine identity, fullscreen and the vault path in
one go, with nothing reporting a fault, because a missing config is a legitimate
first run.

`platform_paths.hpp` adds a **prefix, not a path scheme**. `data_directory()` is
empty on every desktop build, so `resolve_data_path()` returns its argument
unchanged and existing behaviour is bit-for-bit what it was; only a platform that
sets one behaves differently, and only for relative paths.

**The EXTERNAL app-specific directory, not the internal one**, and that is a
decision rather than a detail. Both are readable with no permission on API 30.
The difference is that `/sdcard/Android/data/<pkg>/files` can be written from
outside the app — over adb, over the network, from a file manager on the TV — and
`/data/data/<pkg>/files` cannot without root. The vault is **meant to be edited**:
D-050 made the player re-read it while running so a crystal copied in appears in
about three seconds. A vault nobody can copy into would turn that feature off on
the one platform with no shell to copy with.

### What running it actually settled

D-047 predicted `GL_RGBA16F` layers would port and measured it on ANGLE, never on
Tegra. The device now says so itself:

```
holocron: GL 3.2 core on NVIDIA Tegra
holocron: OpenGL ES 3.2 NVIDIA 495.00
holocron: opened "drift" ... 6 uniforms bound
holocron: compositing 1 layer of 1920x1080 RGBA16F
```

The ES 3.2 context, the float layers, a GLSL ES 3.00 crystal compiled by NVIDIA's
own compiler, the vault, and the hot reload — a `touch` over adb produced
`reloaded "drift"` three seconds later.

**And the JNI text rasterizer from D-054 works, first time, on hardware.** The
colophon renders legibly at 3840×2160. That is about 260 lines of JNI written with
no way to test it, and it matters more than it looks: two of the three routes to
the third-party notices need a rasterizer and the third needs a command line an
Android TV does not have, so this is a **licence obligation discharged** rather
than a nicety.

### A colour difference that was not a bug, recorded because the first reading was wrong

`drift` came out **red** on the Shield and **blue** on Windows. That is textbook
red-and-blue channel swap, and it is not one: the Windows run had a track with
embedded album art, `drift` tints from the palette, and Windows with **no track**
renders exactly the same red.

The controlled comparison took two minutes and stopped a bug report that would
have sent somebody into the ES pixel path looking for a fault that was not there.
A measurement is only as good as the thing it is judged against — the same lesson
as D-055's all-black frame, in the same session.

---

## D-057: the machine identifier is remembered in a file beside the config, not written back into it

**2026-08-11.** Issue 248, and the provisioning half of issue 242. The owner asked
the question that forced it: *"we want something that isn't going to change
right?"*

### Two defects, and the second was the dangerous one

`device_from(cfg)` was called twice in an ordinary launch, and with no identifier
in the config **each call generated a different UUID**. The visible symptom was
the "paste this into gatekeeper.toml" block printed twice with two different
values.

The real defect is that the identifier **announced over GDM** was then not the one
**reported to the server** on a progress update — and this project has already
paid for that class of mismatch once. `CLAUDE.md` records it: a controller that
sees two identifiers concludes it reached a *different* player and drops the
entry, which looks like the device appearing in the cast list and vanishing a
second later.

There is one device. There is one identifier. `device_identity` now reads it off
the device already built.

### The paste instruction could not be followed on the target

The old message told the reader to put the value in `gatekeeper.toml`. **An
Android TV has no keyboard, no editor and no shell**, so on the platform M8 exists
for that instruction was unfollowable — and until it was followed, every launch
was a new device on the account. A first run on the Shield could never become a
stable one.

### Chosen: a sidecar file. Rejected: writing the key back into gatekeeper.toml

Writing the key back is the obvious move and it means rewriting the config.
toml++ can parse and re-serialize, and doing so **destroys every comment and all
the hand formatting** — and comments surviving is one of the two reasons this
project chose TOML over JSON at all, recorded in `vcpkg.json`'s own dependency
note. A program that silently reformats a file the owner hand-edits is a worse
bargain than a second small file.

It is also the honest category. The identifier is not a preference anybody
chooses; it is an **identity the program was assigned and must not lose**. The
config says what the user wants; the sidecar says what the program is.

**`gatekeeper.toml` still wins when it carries the key.** An explicit setting beats
a remembered one, which is what keeps it possible to move an identity between
machines by hand.

**The unwritable case keeps the old paste message**, because that is the case it
was always right for: on a read-only location a human really is the only way the
value survives, and the instruction is then correct advice rather than an
impossible one.

### Rejected: the MAC address

Asked for first, and it is not usable on the target:

| | |
|---|---|
| `WifiInfo.getMacAddress()` | returns the constant `02:00:00:00:00:00` since Android 6 |
| `/sys/class/net/*/address` | closed to ordinary apps from API 24 |
| `Build.getSerial()` | needs a privileged permission from API 29 |

`adb shell` can read all three and **the app cannot** — a distinction worth
keeping, because checking from a shell would have said the opposite. Even where a
MAC is readable it is not stable in the way the question wanted: Ethernet and
Wi-Fi differ, and Wi-Fi randomises per network.

### Chosen for the Shield's own value: derived from ANDROID_ID, once

On the owner's instruction, and it is a better answer than random because it is
reproducible:

| | |
|---|---|
| `ANDROID_ID` | `25f900934982994` — **15** hex characters; Android drops leading zeros |
| padded to 64 bits | `025f900934982994` |
| UUIDv5, RFC 4122 | SHA-1 over the standard DNS namespace plus that string, with the version and variant nibbles stamped |
| **result** | **`47347feb-bcef-5b22-9f0a-ba9c615c87e4`** |

The padding is recorded because anyone re-deriving it without padding gets a
different answer.

**The derivation is NOT in the code, and that is the decision rather than an
omission.** Persistence is what makes the identifier stable — not the source it
was first drawn from. Putting SHA-1 in the binary to re-derive a value that is
written down on the first run buys nothing, and it would add a hash
implementation to a project that has deliberately acquired no crypto dependency.

`ANDROID_ID` has one caveat that persistence neutralises: it is scoped to the
app's **signing key**, so a debug-signed APK and a release-signed one give
different values and would quietly create a second device on the account. Derived
once and then written down, that cannot happen — which is the whole argument for
the sidecar restated from the other end.

### Verified

Windows, empty directory: run one generated and saved
`500dde30-cd7f-4e5b-8fd6-0338b293a79b` and said so; run two was silent and the
file was unchanged. One block printed rather than two.

On the Shield: provisioned with the derived UUID and relaunched, and the "no
machine identifier yet" line is **absent** — which is the proof, because had the
file not been read the run would have generated one and said so.

---

## D-058: the Companion port is exclusive, says why it failed, and moves rather than giving up

**2026-08-11.** Issue 247, closed in `v0.8.8`. Three decisions in one place,
because they are the same decision seen from three sides: **a port has to be
genuinely held before "in use" means anything, the reason has to survive to the
reader, and losing it must not lose the control surface.**

### CORRECTED THE SAME DAY: the occupant is the Plex PLAYER app

**This section is left standing with its error visible, because the error is the
more useful half.** It originally read "the filed diagnosis was wrong" and
concluded that nothing on the Shield holds 32500. Hours later, on the first cast
attempt, the port was taken — and the new message named the cause.

**`com.plexapp.android` 10.30.8.4222, uid 10088**, read out of `/proc/net/tcp6`
because `netstat` will not name a socket owned by another uid. It is that app's
**only** listening socket. Force-stopping it frees 32500; relaunching it rebinds
after about **fifteen seconds**. The check that produced the wrong answer gave it
ten, and "I looked and it was not there" became "it is not there" without the gap
being noticed — the same mistake the rest of this log keeps warning about, made
while writing the warning.

So issue 247's instinct was right and its component was wrong: **the Plex player
app, not Plex Media Server.** The consequence is larger than a correction — that
app is normally resident on this box, so **on a Shield with Plex installed
Holocron cannot reliably have 32500 at all.** The fallback below is the only
reason the control page exists there, rather than the defensive nicety it is
written up as.

**It also made the bound-port plumbing load-bearing.** On the first real cast the
Shield had been pushed onto 36599, and that is the port it registered with
plex.tv. Without that fix it would have published 32500 — held by the Plex app —
and every cast would have been delivered to the wrong process.

### What was established before any code was written, and still stands

| question | answer |
|---|---|
| Is anything listening on 32500? | **No.** `netstat -tlnp` on the device, repeatedly, over a day. |
| Does Plex Media Server hold it? | **No.** `com.plexapp.mediaserver.smb:service` runs as a foreground service and binds nothing in the 32xxx range. |
| Does the Plex **player** app hold it? | **YES** — see the correction above. This row said "No" for a few hours. |
| Does it bind today? | **Yes.** `0.0.0.0:32500` LISTEN, `/control` answers **HTTP 200 in 2.5 ms** from the rack. |
| In use, or not permitted? | **In use.** Holding it with `nc -l -p 32500` reproduces the reported message byte for byte. |
| Was it the permission? | **No.** The app uid is in `gid 3003`, `AID_INET`. |

The occupant on the day of the *report* still cannot be named, because nothing
logged it — but the occupant on the day of the *fix* was named in one line by the
new message, which is the whole point. A message that collapses two faults and
names no owner sent a session hunting a media server that was never holding
anything.

### "In use" was not a true statement on either platform

cpp-httplib's `default_socket_options` sets **`SO_REUSEPORT`** wherever it is
defined and `SO_REUSEADDR` otherwise. Both are the *sharing* options.

**Measured on the rack before any code changed:** two `holocron.exe` started
against the same config, netstat listed **both** as LISTENING on `0.0.0.0:32500`,
and **20 of 20 requests went to the first**. The second printed `Companion on TCP
32500`, printed a control-page URL, announced itself over GDM under the same
machine identifier, and served nothing. **A deaf player reporting success**, and
it was live on Windows, not Android.

Holocron now sets its own: **`SO_EXCLUSIVEADDRUSE` on Windows, `SO_REUSEADDR` and
deliberately not `SO_REUSEPORT` on POSIX.** On POSIX that pair still permits
rebinding a port in TIME_WAIT — which a restart needs — while refusing a second
live listener.

### The probe runs BEFORE the bind, and that ordering is not stylistic

`Server::bind_to_port` returns only true or false, and on the way out
`create_socket` runs `close()` on the failed socket and `freeaddrinfo()` through a
scope guard — so `errno` at the call site is whatever the cleanup left. Holocron
therefore does its own one-socket bind to learn the cause.

It does it **first**, not after a failure, because `bind_to_port` sets an internal
`is_decommissioned` flag when the bind fails and `bind_internal` returns −1 for
ever afterwards. **One failed bind makes the `Server` object permanently
unbindable**, so a fallback attempted on it fails for a reason that has nothing to
do with the port. Asking first is what makes recovery possible at all.

The remaining race — the probe says free and the bind still fails — is reported as
a hard failure rather than retried. A loop there would hide a port being fought
over.

### The port moves rather than the control surface disappearing

Nothing on the other side ever assumes the number: clients use the port announced
over GDM and published in the connection on the account. So a port that cannot be
had is recoverable — and **on Android it has to be**, because the Companion port
carries the only control surface a device with no keyboard has (D-045). Refusing
to start would cost the crystal switch, the colophon, the A/V trim and the volume
slider together.

**Verified on the Shield with 32500 held:** `Address already in use (98)`, moved to
**45857**, announced 45857 over GDM, and `/control` on 45857 answered **HTTP 200 in
2.5 ms** from the rack. A clean launch still takes 32500.

### The bound port was reaching nothing

Found while fixing the above. `CompanionServer::start` updated **its own copy** of
the device, while `start_discovery` took the device by const reference and handed
the untouched original to GDM. With `[plex] port = 0` — which the tests use and a
user may reasonably set — **GDM announced port 0** to every controller on the LAN,
and `http://<ip>:0` went to the account as the published connection. The bound
port is now written back before either.

### Rejected

- **Making the port configurable**, which is what the issue proposed. `[plex]
  port` already existed and was already live. The proposal was right about the
  shape and wrong about the cause.
- **A `[plex] port_fallback` boolean to turn the move off.** The port is announced
  rather than assumed, so there is nothing for a user to keep stable, and a switch
  nobody sets is a path that rots. Revisit if a firewall rule or a port forward
  ever needs pinning — setting `[plex] port` already does that, and the log names
  the port actually taken.
- **Leaving Windows on `SO_REUSEADDR`** to avoid the TIME_WAIT restart risk. That
  risk is real and was **measured rather than argued**: a test restarts a listener
  on the same port immediately after serving requests, so accepted sockets really
  are in TIME_WAIT. It rebinds.
- **Reading `errno` after `bind_to_port`.** It is clobbered; see above.

### Two things the control run caught, and one is a correction to this work

Three of the four new tests **pass with the exclusive socket options removed**,
because the probe moves the server before httplib is ever asked. The first draft
of the first test claimed the opposite in its own comment. A fourth test was added
that impersonates a second program with exactly httplib's options and requires the
kernel to refuse; only that one goes red, and the comment now says so.

And that fourth test asserted `EADDRINUSE` and **failed on Windows**, which
answers **`WSAEACCES`** instead. That is Windows saying the port is held
*exclusively* rather than merely held — reachable only when the holder really did
set `SO_EXCLUSIVEADDRUSE`, so the surprising code is itself the confirmation the
option took. The test now asserts *refused* rather than an errno; asserting one
made it a Windows test that happened to compile on Linux.

### Left open deliberately

**Holocron cannot be exited from the Shield.** BACK does nothing and HOME
backgrounds it with the socket still bound and serving — measured, the process
survived and `netstat` still showed the listener. It is freed only when Android
reclaims the process. `scripts/android-apk.sh install` runs `adb install -r` with
no `force-stop`, so a rapid install-and-launch cycle races the package manager's
kill against the new process's bind. That is the most plausible occupant on the
day, and it belongs to the lifecycle work in issue 242.


---

## D-059: a Plex token is bound to the client identifier it was linked with, and is not portable

**2026-08-11.** Established while getting the Shield onto the account, and it
overturns a claim `CLAUDE.md` has carried since M5.

### The claim that was wrong

> **Device with `provides=player`** — Created by *any* authenticated request
> carrying the full `X-Plex-*` header set

**It is not.** Measured: `GET /api/v2/user` against plex.tv with a valid account
token and the complete header set — product, client identifier, device, platform,
`provides=player,pubsub-player`, version, device name, token — returns **200 and
creates nothing** when the identifier has never been linked. Four requests across
two endpoints, re-checked after a delay: the device never appeared in
`/devices.xml`, which stayed at 26 entries.

The device record is created by the **PIN exchange**, bound to the
`X-Plex-Client-Identifier` sent at link time. The original observation was almost
certainly made with the identifier that *had* been linked, so the side effect was
attributed to the wrong request.

### What it cost, and the shape of the failure

The owner authorised copying the rack's token to the Shield rather than running
the PIN flow, on a recommendation that was mine and was wrong. The token copied
fine, the app read it, and **two HTTPS requests to plex.tv succeeded and parsed**
— which is a real result, because it is the first proof the Android JNI HTTPS
client works against a live server. Registration then failed at the third step
with *"this device is not on the account after registering it"*, which reads like
a bug in Holocron and is not.

### The way through, which needs no argv on the target

`--link` does not have to run on the device being linked. Give it a config
carrying the **target's** machine identifier:

```toml
[plex]
machine_identifier = "<the target's UUID>"
```

`holocron --link --config that.toml` prints a click-through URL — `strong=true`,
so the code is in the link and there is nothing to type — and the token it issues
is bound to the target. Push that token to the target's `gatekeeper.toml`.

**This matters most exactly where it is least convenient.** An Android TV has no
keyboard, no shell and no argv, so "run `--link` on the device" was the blocker
this was expected to require work to remove. It does not: the flow is portable
because the identifier is a parameter rather than a property of the machine.

Confirmed end to end. The account then lists the device, its `platform` corrected
from `Windows` to **Android** by the Shield's own first registration, and it
appears in `/api/v2/resources` — the list controllers actually read — with the
connection at the port actually bound.

### Rejected

- **Building a no-argv `--link` route on the Shield first** — a control-page
  button, or a config key. It is still the right thing for a shipped app and
  belongs with issue 242, but doing it first would have meant debugging a new UI
  path and an unproven network stack at the same time. The same reasoning D-029
  used to do the Plex protocol on Windows before Android.
- **Treating the copied token as a bug in `register_player`.** The log said the
  device was not on the account, which was literally true and correctly reported.
  The instinct to go and fix the code was wrong; the measurement was to ask
  plex.tv what it thought, from a second machine.


---

## D-060: Holocron writes the receiver's power and input, and never its listening mode on a shared input

**2026-08-11.** Another controller on this rack sets the listening mode from
playback context. Both it and Holocron's herald reach the same Onkyo TX-RZ720 at
`192.168.68.128:60128`, so ownership had to be decided before either could be
trusted.

**Named generically on purpose.** The other project is private and this wiki is
public. Adding its name is one edit and is the owner's call.

### A listening mode is not the same kind of thing as power or input

A receiver stores a listening mode **per input**. That makes it *shared state*
rather than a command:

| | | |
|---|---|---|
| `PWR`, `SLI` | momentary | two writers means the last one is simply right |
| `LMD` | stored, per input | a second writer **overwrites the stored preference** for whatever somebody is actually listening to on that input |

So "who wins the race" is the wrong question for `LMD`. There should be one
writer, and the argument is about which program can know the right answer.

### The split, by what each can know

| | knows | writes |
|---|---|---|
| **Holocron** | *"I am about to make sound on this input"*, earlier than anything else can | `PWR`, `SLI` |
| **the mode manager** | the library, the codec, the title, and what the receiver currently reports | `LMD` |

**And it is not a compromise — it is a description of what each can already do.**
The other project's only eISCP write is `LMD<code>`; it queries `SLIQSTN` and
`IFAQSTN` and emits no `PWR`, `SLI`, `MVL` or `AMT` anywhere, with volume
explicitly out of its scope. It *cannot* wake the amplifier or select an input.
Holocron can, and is the only thing that knows to.

### What changed, which is nothing in the code

The Shield's `gatekeeper.toml` carries `PWR01`, a wait, and `SLI11`, and **no
`LMD`**. That is the whole of Holocron's half.

**This is the M7 design collecting its dividend.** D-048 made an errand a URI so
the transport could be swapped by editing a value; the same property means an
entire responsibility can be *removed* by deleting a line. No code, no flag, no
build.

The rack's PC input keeps `LMD01` (Direct) — **nothing else claims input 05**, and
Direct is right for the bit-perfect path. Only input 11 has another owner.

### A hazard that neither project could have found alone

The other project's builtin mode table contains `PURE_DIRECT` → code `11`. Holocron
records in `include/holocron/eiscp.hpp` that **`LMD11` is Pure Audio, which on
several Onkyo models shuts down the video circuitry along with the front panel
display**. On an input whose entire purpose is a picture on a projector, that is a
black screen.

No rule selects it today, so it is latent. It is recorded here because the two
halves of the knowledge live in different repositories in different languages: a
listening-mode manager has no reason to think a listening mode touches video, and
the warning is in a C++ header it will never read.

### Rejected

- **Leaving both writing `LMD` and letting timing decide.** The other side
  debounces 3 s and lets the format settle for up to 8 s; Holocron's herald latches
  over 2.5 s. So it would usually win, and the symptom would be the mode flipping
  several seconds after playback starts — intermittent, and attributable to neither
  project from the couch.
- **Giving the mode manager power and input as well**, making it the sole receiver
  owner. It is built to *refuse* to act unless it can confirm the input; making it
  switch inputs inverts its own safety model. And it learns of playback from a Plex
  webhook, which arrives after the fact — too late to wake a cold amplifier before
  the first note.
- **Having Holocron notify it instead of the receiver**, over `http://`. Not
  needed: it already learns from Plex, and Holocron reports `/:/timeline` to the
  media server, so a cast is a real Plex session. It would also have cost the
  `http` errand encoder, which is refused by name in `herald.cpp` and remains
  unbuilt. The seam stays available and unspent.
- **Dropping the herald from the Shield entirely.** Then nothing wakes the
  receiver or selects STRM BOX, and casting to a cold rack plays to a dark room.

### What this does not settle

The errands have **not been sent**. `herald armed -- 3 errand(s) on start (2
command(s), 1 wait(s)), 0 on stop` is confirmed on the device with nothing
playing, and no connection to the receiver was made. **The next cast to the Shield
will power the receiver on and select STRM BOX for the first time.**


---

## D-061: a measured value belongs in one place, and `trim_ms` proved it by drifting

**2026-08-11.** Found by auditing the README and wiki, not by anything failing.
Issue 265.

### What happened

`gatekeeper.toml` has read `trim_ms = -30.0` since 2026-08-10 and records in full
how it got there. **Eleven published documents still said −90**, including the
README, `CLAUDE.md`, the `AudioFrame` contract doc, and this wiki's front page in
two places.

Nobody guessed and no rule was broken. −90 was measured 2026-08-04 at 4K **29 Hz**
RGB 10-bit. `docs/projector-evening.md` predicted at the time that "a large part of
that −90 is about to stop being true", asked for one re-calibration afterwards, and
expected −55 to −70. The re-measurement happened the same evening the link changed:
bracketed late at 0 and early at −50, midpoint −25, taken as **−30** on the 5 ms
grid, resolution about ±25 ms. Two refreshes of vsync'd present pipeline went from
69 ms to 33 ms, which accounts for about 36 of the 60 ms move.

**The prediction was about one resolution away from the result**, which is the
system working.

### The defect is where the number lives, not what it is

`docs/calibrating-sync.md` already says a trim belongs to the whole rack and must
be re-measured after changing the projector or the resolution. That rule was
followed. What no rule covered is that the **result then has to travel back out**
of `gatekeeper.toml` — which is **gitignored**, so it is simultaneously the source
of truth and the one file nobody but the owner can read — into every document that
quotes it.

This is the same shape as issue 38, where the version lives in five places and
nothing checks they agree. It is harder here, because CI cannot read the source.

### The rule going forward

**A measured value is quoted in one place and linked to from everywhere else.**
`docs/calibrating-sync.md` is the home for the trim. Prose elsewhere should say
what the number is *for* and point at it, rather than repeating a figure that goes
stale silently.

**Superseded in part by D-064**, which decided the enforcement and chose the
other mechanism: the value may be quoted anywhere, and a check makes it impossible
to quote it wrongly. The paragraph below is what was thought at the time.

Not yet enforced, and issue 265 weighs the two candidate mechanisms — a doc test
that greps, which would have to check against `gatekeeper.example.toml` and would
therefore check the wrong thing, versus removing the duplication outright.

### Corrected, and deliberately not corrected

Corrected to −30 where a document states a *current* value: README, `CLAUDE.md`
(twice, including the compositor argument that compares 0.06 ms of GPU time
against the trim), `docs/audio-frame.md`, `docs/projectm.md` (and the figure
derived from it: 51 + 90 ≈ 140 ms becomes 51 + 30 ≈ 80 ms), `docs/shield.md`, and
this wiki's Home page.

**Annotated rather than overwritten** where a document is the *record* of the
2026-08-04 measurement: `docs/calibrating-sync.md` and `docs/projector-evening.md`.
That measurement was correct for the rack it was made on. Overwriting it would
destroy the evidence for the very lesson this entry exists to keep — that both
numbers were right, and the refresh rate is part of the rack.


---

## D-062: on a television, backgrounding the app must not stop the music being controllable

**2026-08-11.** The owner's decision, issue 242. It is recorded because the
default was the opposite, and because the wrong behaviour is subtle enough to
have shipped unnoticed.

### The default is not mild

`SDL_ANDROID_BLOCK_ON_PAUSE` defaults to `"1"`, and with it **`SDL_PollEvent`
blocks indefinitely** once the Activity is paused. Holocron's render loop is
`while (window.pump())`, so the entire loop stops.

**The audio does not.** The decode thread, the ring and the device callback are
independent of the loop and never knew it paused. And commands from the Companion
server are *applied by the render loop* rather than in the handler that received
them — that was a deliberate M5 decision, because the loop is the thread that owns
the session.

So the shipped behaviour was: music still playing, a phone still showing a
progress bar that no longer moved, and every button on that phone doing nothing.
Not a crash, not an error, and not something the person holding the phone could
attribute to having pressed HOME thirty seconds earlier.

### The decision

**Keep running.** Holocron on a television is driven from a phone in another room,
and whether its Activity happens to be foreground is not something the person
holding the phone knows or should have to care about.

The obligation that comes with it: the loop is running with no surface, so it
must not touch GL. The render loop skips everything below its drawing boundary
while `Window::visible()` is false, and that boundary is where it is for a reason
worth keeping —

| above it, still running | below it, skipped |
|---|---|
| commands from the phone, the herald, both timelines, the control page, calibration, the trim, hot reload, the vault re-scan, auto-advance | GL |

### A watch, not the poll loop, and that is not a style choice

SDL3's own header says of every lifecycle event: *"This event must be handled in
a callback set with SDL_AddEventWatch()."* They are delivered synchronously from
the platform's lifecycle callback and the app is expected to have acted before it
returns. A handler in the poll loop runs whenever the render thread next gets
round to it — which on Android can be after the surface has already gone.

**It would have appeared to work.** That is why it is here.

The flags the watch writes are `std::atomic` because it is called from the Android
UI thread inside `onPause`, not from the render thread. `Window`'s `quit` flag was
a plain `bool` and became atomic for the same reason: a data race with no symptom
on x86 and an unpredictable one on the ARM target.

### The background tick is 16 ms, matching the foreground

Not as slow as it can get away with. Several things above the boundary count
**loops** rather than seconds, so a background loop at a different rate would
quietly change their behaviour — and the process is playing music, so it is not
asleep and there is no wake-up to save.

### Rejected

- **Stop playback on pause**, the conventional Android answer. It is right for an
  app somebody is looking at and wrong for a cast target, which is what D-029
  decided this is.
- **Leave `BLOCK_ON_PAUSE` at its default and accept the freeze.** The music
  continuing while the controls die is worse than either "everything stops" or
  "everything continues", because it is the only one of the three that gives the
  phone a false picture.
- **Keep drawing while backgrounded.** There is no surface. SDL guards the swap,
  but the rest of a frame is GL calls with nowhere to go.

### Measured, not reasoned about

On the Shield, mid-cast: the timeline advanced **15520 ms over ~15 s** of being
backgrounded, and `pause` then `play` from a controller both took effect while it
was. Returning to the foreground resumed drawing with nothing in logcat.


---

## D-063: Holocron cannot see what Android does below the AudioTrack, so it says so instead

**2026-08-11.** M8's audio criterion. Two of its four parts were built, one is
closed by measurement rather than built, and one belongs to the owner.

### The sub-criterion that was wrong, and how

It read: *"exactly one rate conversion in the chain, and it is Holocron's own
rather than AudioFlinger's — the device opened at the mixer's native 48 kHz
16-bit. Two conversions is the failure to avoid, and it is what opening at
44.1 kHz produces."*

**Wrong on the premise.** Opening at 44.1 kHz does not produce two conversions.
SDL opens the AudioTrack at the source rate, AudioFlinger resamples once, and
that is one. The question was never how many, only who does it — which is a much
weaker claim than the criterion made.

**Wrong on the means.** Opening at the mixer's rate requires knowing the mixer's
rate, and this sink cannot learn it. Measured, and now printed on every run:

```
holocron:   device 44100 Hz, platform default 44100 Hz
```

while `dumpsys media.audio_flinger` shows the mixer at **48000**. `SDL_GetAudio
DeviceFormat` reports the rate the AudioTrack was opened at, not the rate
underneath it. Reaching 48000 would mean hardcoding it — wrong on any device that
differs — or a second audio backend on AAudio, which D-053 already weighed and
rejected for buying latency rather than bit-perfection.

**Both errors are mine, from earlier the same day**, and both had the same shape:
a confident inference from real evidence that stopped one measurement short. The
measurement was one `printf` away and is now permanent.

### What replaces it

**The platform converts, Holocron cannot see it, and the player says so.** That is
the honest form, and it is what the other two parts deliver.

`is_bit_perfect()` moved onto the `AudioSink` interface with a default of
**false**. It had lived only on `WasapiSink`, and `PlaybackSession` asked only the
two WASAPI branches — so every platform on the SDL path answered "not
bit-perfect" because nothing had ever set the flag. **The right answer reached by
omission**, which survives exactly until the omission changes.

`bit_perfect_note()` sits beside it, because "not bit-perfect" alone is a fact
with no next step and the reasons lead different places: a shared mixer is worth
a settings change, and a platform whose every output is 48 kHz 16-bit is worth
accepting rather than chasing.

### The report was unreachable on the platform it was written for

Found while testing it. The audio report is printed when a device opens, and the
startup report only runs when a **track was named on the command line** — which
an Activity launch never does. So on the Shield the backend, the period and the
verdict had never been said at all.

*"The player reports honestly"* is not satisfied by a report nobody on that
platform can see. It is now printed where a cast opens the device too.

### Issue 240, and why the earlier prediction about it was wrong

`played_us` divided device frames by the **source** rate. `SinkClock` documents
its own units — *"Reported in DEVICE frames... so that dividing by
`format().sample_rate` yields seconds"* — and the call site used the other
number. Live on WASAPI shared mode: 8.8% fast, about 21 seconds over a
four-minute track, on the progress bar reported to Plexamp, the trim's target and
the seek position.

The Roadmap claimed on 2026-08-11 that this was *certain* on the Shield. It is
not, and the reason is the same fact this whole entry turns on: SDL's device rate
IS the source rate there, because the resampling happens below the frame counter.
**"The OS resamples" and "the frame counter is at the OS rate" are different
claims**, and only the second one makes this fire.

### What is left, and it is not code

`trim_ms` measured on the Shield's own chain, with `--calibrate` on the
projector. A judgement made by a person in the room, like every other trim this
project has recorded.

### Rejected

- **Hardcoding 48000 for Android.** It is the right answer for this Shield and an
  invented one for anything else. A number that is right by coincidence is worse
  than a number that is absent.
- **An AAudio backend to reach a DIRECT output.** D-053's rejection stands and
  this adds nothing to it: the NDK exposes no DIRECT flag, so the road ends in a
  JNI `AudioTrack` on an output the framework does not offer.
- **Routing playback through FFmpeg's `swresample`.** It would put the conversion
  where Holocron can see it, at the cost of restructuring the PCM path and the
  frame accounting `played_us` depends on — for a quality difference between two
  competent resamplers that nobody has measured and that would be inaudible at
  44.1 to 48. Revisit only if somebody measures one.


---

## D-064: measured values get a committed record and a check, not a single home

**2026-08-12.** Issue 265, and the enforcement D-061 left open. **This supersedes
D-061's "rule going forward"** — quote in one place and link from everywhere else
— and nothing else in that entry. The account of the drift there stands unchanged.

### The two candidates, and why neither worked as written

Issue 265 weighed a grep against `gatekeeper.example.toml`, and removing the
duplication outright. The objection to each is in the issue and both are correct:
the example file carries **defaults**, so `trim_ms = 0.0`, and a check against it
would compare prose to a number that was never measured on anything. Removing the
duplication is not a check at all — it reduces the number of places from eight to
one and then still relies on a person to update that one.

**They fail for different reasons, and only one of those reasons is repairable.**
The grep's flaw is *which file it compares against*, which is a choice. The
deduplication's flaw is that it has no failure mode: nothing goes red, ever.

### Decided: the check, pointed at a committed record

`docs/measurements.toml` is a new tracked file holding each measured value with
its date, the bracket it came from, the resolution that bracket implies and the
conditions it was measured under. `scripts/check-measurements.sh` enforces two
rules over every tracked `.md` and `.toml`, and **both directions are load-bearing**:

1. **A block quoting a recorded value must declare which measurement it means**,
   in a marker that renders as nothing — `<!-- measured: trim_ms.rack -->` in
   Markdown, `# measured: trim_ms.rack` in TOML. Without this half, a document
   written next month drifts silently and the check reports success for text it
   never looked at.
2. **A block declaring a measurement must quote its current value.** This is the
   half that catches 265: change `value` in the record and every stale document
   fails by name and line.

A superseded reading is quoted by declaring the dated key,
`trim_ms.rack@2026-08-04`. Saying which of the two you mean is the entire point —
a document that says −90 without saying "until 2026-08-10" is the bug, and one
that says it *with* the date is the record D-061 was careful to preserve.

Run it anywhere in the tree; it is in the hygiene job beside issue 38's version
check, which is the sibling problem.

```
scripts/check-measurements.sh
```

### Why not the single home

**The prose gets worse and the failure mode does not appear.** "It is measured at
−30 ms on the reference rack" is what makes the README paragraph land; replacing
it with "see the calibration doc" moves the number one click away in the document
whose job is to answer questions without one. That cost would be worth paying for
a mechanism — it is not worth paying for a discipline, which is what
deduplication remains. Eight documents becoming one document still leaves a
number that only a person can notice has gone stale.

The two are also not exclusive, and the check makes deduplication **optional**
rather than necessary: a document may now quote the figure freely, because it
cannot quote it wrongly.

### What it cannot do, said plainly

**It cannot check the record against `gatekeeper.toml`.** That file is gitignored
by design — it carries a Plex token — and CI has none. Updating the record after
re-measuring is a human step and remains one. What changed is that it is now
**one** human step instead of eight, and it is prompted at the moment it matters:
`--calibrate` prints the reminder in the same block as the value.

The script also compares against a local `gatekeeper.toml` when one is present,
and reports it **without failing**. On the rack that is the only automatic sign
that a re-measurement has not travelled out yet. It is not an error because a
second rack legitimately has a different trim, and failing a stranger's checkout
for owning different hardware would be wrong.

### It found a twelfth document on its first run

D-061 recorded eleven. `gatekeeper.example.toml` was a twelfth: its `trim_ms`
comment still opened *"MEASURED ON ONE RACK, 2026-08-04: -90 ms"* and presented
the superseded figure as current, ten lines above the key it documents. **The
audit missed it and the check found it immediately**, which is the argument for
the mechanism over the discipline stated as an observation rather than a claim.

### Two implementation facts worth keeping

**A trailing dot is a full stop more often than a decimal point.** The token
matcher first rejected any value followed by `.`, to keep `−90` from matching
inside `−90.5`. In prose most quotations end a sentence, so it silently matched
nothing in exactly the documents it was written for. A dot is now allowed when no
digit follows it. The failure was visible only because the run before the fix was
compared against a run with the markers deliberately removed.

**The boundary rules are what make a bare number checkable at all.** A value
matches only when the character before it is not alphanumeric, an underscore or a
hyphen, and the character after is not a digit. That is what keeps `android-30`
and `2024-11-30` out of a check about a trim of −30, and across eighteen tracked
documents it produced **no false positives**.

### The wiki is outside its reach, and the manual audit found live guidance

Same limitation issue 38's version check has and for the same reason: the wiki is
a separate repository with no PR mechanism, so nothing in CI can read it. These
pages stay a hand audit, and the hand audit run on 2026-08-12 found two passages
that were not merely stale but **actively misleading about a measurement nobody
has made yet**.

[[Theater-and-Signal-Chain]] and the Roadmap's M8 section both told the reader to
expect the Shield's trim to land near −90 and to treat a departure from −90 as
evidence about Android's audio latency. The rack has read −30 since 2026-08-10.
Issue 278 is the owner measuring exactly that value, so the stale figure would
have sent him looking in the wrong part of the range — and the Roadmap's own M8
criterion, twenty lines away, already said the rack's −30. **One page
contradicted another and both were on the same screen.**

Corrected rather than annotated, because guidance for a measurement that has not
happened yet is not a record of anything. The 4K 29 Hz arithmetic that sat under
it — roughly −88 ms of the −90 being display — was **dropped rather than
recomputed**: only about 36 ms of the 60 ms move was accounted for, the remainder
was never separately measured, and inventing a split for the current format would
put a derived number where a measured one used to be.

Records of what was true at the time were annotated with the date instead, not
overwritten: the M1 exit criterion, the `v0.2.0` row in the Working Agreement, and
D-028 and D-035 above.

### Rejected

- **A grep against `gatekeeper.example.toml`.** Issue 265's own objection stands:
  the example carries defaults, so it would compare published prose against
  `0.0`. The mechanism was worth keeping; the file it pointed at was not.
- **Quoting the value in one place and linking to it.** D-061's rule, superseded
  here. It removes drift by removing the duplication, at the cost of prose that
  reads worse everywhere and with nothing that can fail. Kept as a *style*
  preference where a document has no reason to name the figure — it is no longer
  the enforcement.
- **A C++ test under `ctest`.** It would run on both platforms and on every local
  build, which is a real advantage. It cannot enumerate *tracked* files without
  git, so it would need either a hardcoded list, which rots, or a directory walk,
  which picks up build output and whatever is parked unstaged. The set that
  matters is the set that is tracked.
- **Compiling the record into the binary so the player checks it at runtime.**
  The notices already do this and the machinery exists. It buys a check on the
  one machine where the value changes — and `--calibrate` printing the reminder
  buys the same thing for one line and no build step.
- **Failing the build when a local `gatekeeper.toml` disagrees.** See above: a
  second rack has a different trim and is not wrong.


---

## D-065: a render cost is measured on the machine paying it, or it is not measured

**2026-08-11.** Issues 283 and 288. Asked "what does a crystal cost on the
Shield" and found there was no way to ask.

### The instrument did not reach the platform it was needed on

Every render figure in this project — the compositor's 0.06 ms, `duel` at 3.72 ms,
the render-scale table — came from `--frames N` and the slope between two runs.
That switch is **argv-only**, deliberately and with a written rationale, and an
Android Activity launch passes no argv. So on the one platform whose performance
was actually in doubt, the project's own instrument could not be run at all.

The rationale for keeping `--frames` argv-only reads: *"On a device there IS a
screen, and `adb exec-out screencap -p` is a better instrument than `--shot`."*
True of `--shot`. **Not true of `--frames`, which was in the same sentence** — a
screenshot says nothing about how long a frame took. Two switches with different
purposes were grouped by how they are usually used together, and the grouping
carried a decision the second one did not deserve.

`[render] frame_report_seconds` is the replacement: mean and worst frame time
over a window, naming the crystal, the layer size, the window and the scale. Off
by default.

**The WORST is printed beside the mean and that is not decoration.** The timer
stops after the buffer swap, so with vsync on a healthy frame reads as the
refresh interval however little work it did. A mean of 16.7 ms with a worst of
16.7 ms is a budget being met; the same mean with a worst of 33 ms is not, and
the mean alone cannot tell them apart.

### What it found

Shield, 1920×1080, `vsync = false`, steady state:

| crystal | mean | worst | fps | of a 16.7 ms budget | rack |
|---|---|---|---|---|---|
| `pulse` | 5.56 ms | 13.70 | 180 | 33% | 0.25 ms |
| `drift` | **14.59 ms** | 28.41 | 69 | **87%** | 0.73 ms |
| `duel` | **120.97 ms** | 239.74 | **8.3** | 725% | 2.50 ms |
| `storm` | **135.61 ms** | 135.83 | **7.4** | 812% | — |

And the builds: `duel` **23,859 ms**, `storm` 16,437 ms, against 35 ms and 13 ms
on the rack. Roughly **600×**, on the render thread.

**The vault ships `storm` and `duel`.** They seed themselves out of the APK on
first run, and auto-advance walks into them on a track boundary. The default
vault on the default device contains two entries that cannot be watched.

### The owner's report was right and the first diagnosis of it was wrong

He reported *"switching the crystals has a significant delay, duel is
particularly slow."* The first answer quoted crossfade timings — 409 to 660 ms
against a nominal 400 — and called it unmeasured but plausible.

**The crossfade begins after the build.** It was never what he was describing.
The delay is a 24-second freeze, and the instrument that would have shown it did
not exist yet. *When a symptom is reported, measure the thing named rather than
the nearest thing already instrumented.*

### A sampling window shorter than the thing being measured

The first pass switched crystals every 22 seconds. `duel` takes 23.9 seconds to
build, so the window closed before the build did and the report described the
compile: mean 136 ms, worst 23,910 ms. Corrected figures held to three digits
across eight and ten consecutive windows.

Recorded because the wrong numbers looked entirely plausible — 136 ms is a bad
frame time, not an absurd one, and nothing about the line said it was mostly
setup.

### Decided: 4K on the Shield is closed on a measurement

`drift` is the cheapest crystal in the vault and is at **87% of a 16.7 ms budget
at 1080p**, with a worst frame of 28.41 ms — it misses frames now, with nothing
else on screen. Four times the pixels is not available at any price.

So `ANativeWindow_setBuffersGeometry` via
`SDL_PROP_WINDOW_ANDROID_WINDOW_POINTER`, which is how games render above the
launcher's resolution on this hardware and was the obvious next step, is **not
worth investigating**. Issue 283 closes on a number rather than on a plan.

### Rejected

- **`ANativeWindow_setBuffersGeometry` for a 4K surface.** The route is real and
  probably works. There is no headroom to use it. Revisit only if a frame at
  1080p ever comes in far under budget.
- **Shipping precompiled program binaries in the APK.** A program binary is
  specific to the driver that produced it, so it would be invalid on any other
  device or after any driver update. A runtime cache is the only portable form.
- **Keeping `[render] scale` capped at 1.0.** The cap existed because the resolve
  is a bilinear filter, which is the wrong one for supersampling — that argument
  is about picture quality and it still stands, and the key now says so. Above
  1.0 is documented as an instrument: on a device whose ROM caps the framebuffer
  it is the only way to shade 8.3M pixels and find out what 4K would cost before
  doing any work to reach it.
- **Reporting only the mean.** See above; with vsync on it cannot distinguish a
  met budget from a missed one.

---

## D-066: the Shield and the PC are two tiers, not one target converging

**Status: Accepted** · 2026-08-12 · decided by the owner after asking the question
directly · supersedes nothing, but it settles a framing that had been implicit
since M8 was written

**The question, in the owner's words:** *"are we ever going to get visual
performance of the Shield up to the PC? Are we gonna be able to watch 4K on the
Shield or is that just not possible for that hardware? … if we really want to get
the best experience in terms of visuals and in terms of sound quality, is the PC
the ultimate choice for this?"*

**The answer is no, no, and yes, and none of it is a porting problem.** All three
walls are measured, two of them on the device itself.

`CLAUDE.md` has described the Shield since 2026-08-04 as *"the long-term target …
so the theater does not need the PC powered on"*, and M8 as the milestone that
gets it there. Read quickly, that says the Shield **replaces** the rack. Nothing
ever said so, and by 2026-08-11 the measurements said it cannot. This entry
writes the correction down before the next session inherits the softer reading.

### Wall 1 — shading, and it is a flat hardware ratio

Measured on the Shield at 1920×1080 with `vsync = false`, against the same
crystals on the rack ([issue 288](https://github.com/roguen/holocron/issues/288),
recorded in D-065):

| crystal | Shield | rack (RX 6800) | ratio |
|---|---|---|---|
| `pulse` | 5.56 ms | 0.25 ms | **22×** |
| `drift` | 14.59 ms | 0.73 ms | **20×** |
| `duel` | 120.97 ms | 2.50 ms | **48×** |

Published figures for the two parts, for scale rather than as measurements taken
here: Tegra X1+ is 256 Maxwell cores, roughly **0.65 TFLOPS** on **25.6 GB/s** of
LPDDR4. The RX 6800 is roughly **16 TFLOPS** on **512 GB/s** plus 128 MB of
Infinity Cache. That is 25× the shading and **20× the bandwidth**.

**The measured 20–22× lands on the bandwidth ratio rather than the compute one**,
which is the useful part of the comparison: these crystals are bound by memory
traffic, not arithmetic, so a cleverer shader does not buy back the gap. `duel`
at 48× is the outlier and is unexplained; issue 288 owns it.

### Wall 2 — 4K, which is closed twice over

**The ROM caps the framebuffer.** `ro.config.size_override` reads `1920,1080`,
is read-only, and is derived from NVIDIA's `persist.vendor.sys.NV_DISPYRES=1080`.
`wm size reset` is a no-op because it resets *to* that value. Tegra upscales to
the 4K signal. **Nothing this project has ever rendered on the Shield was at 4K**,
including the cast that was recorded as 3840×2160 for a day and was not
(issue 283, corrected in `docs/shield.md` §5).

**And there is no headroom if it lifted.** `drift` is the cheapest crystal in the
vault and is at **87% of a 16.7 ms budget at 1080p**, missing frames already with
nothing else on screen. Four times the pixels is not available at any price. That
is why D-065 closed the `ANativeWindow_setBuffersGeometry` route on a number
rather than on a plan.

### Wall 3 — bit-perfect audio, which is the device's own policy

From `/vendor/etc/audio_policy_configuration_nv.xml`, read off the device:
**every mixer output on the Shield is 48 kHz, 16-bit.** The outputs that carry
44.1 kHz are all `AUDIO_OUTPUT_FLAG_DIRECT`, and **the NDK exposes no DIRECT
flag** — AAudio has no such concept, and its `EXCLUSIVE` sharing mode means
exclusive access to an MMAP endpoint, not a bypassed mixer.

Observed rather than derived (D-063): Holocron's own AudioTrack runs at
`SRate 44100`, `PCM_FLOAT`, and AudioFlinger resamples to 48 kHz and requantises
to 16-bit **below** the frame counter. Hi-res material collapses the same way —
the `hra` output does 88.2 through 192 kHz and is `DIRECT` too.

The rack is verified bit-perfect through WASAPI exclusive mode, and the player
prints which of the two it got on every run. **Only one of the two boxes can make
the claim, and it is not the Shield.**

The path to the receiver is digital either way and the Onkyo's DAC is unchanged,
so what is lost is a software resample and a 16-bit requantisation rather than an
analog stage. Whether that is audible in the room is the owner's ears and not
this log's business. Whether it is *measurable* is settled.

### Decided

**Two destinations, two tiers, permanently.**

| | the PC | the Shield |
|---|---|---|
| what it is | the reference | the convenience tier |
| resolution | 4K | 1080p, upscaled by Tegra |
| crystals | all of them, with headroom | the cheap ones; `duel` and `storm` are unwatchable |
| audio | bit-perfect, verified | 48 kHz 16-bit, by device policy |
| costs | a PC powered on | ~10 W, silent, instant |

The Shield is not a worse copy of the rack on its way to becoming the rack. It is
a **second product tier with its own envelope**, and the work it deserves is work
that fits that envelope — cheap crystals, `[render] scale` per entry, a shader
cache — not work aimed at closing a 20× gap that will not close.

### Consequence 1 — the two announce different names

Both boxes announced themselves as `Holocron` in Plexamp's device list, which was
harmless while only one of them existed and is not now: two identical entries on
one account for two players that sound and look different.

- **The name is the device.** `Theater PC` on the desktop build, `Theater Shield`
  on the Android one, platform-derived in `plex_device.hpp` so the Shield is right
  on a fresh install — a default that needs an ADB session to correct is wrong on
  the one platform with no keyboard. `[plex] device_name` still overrides.
- **The product is the app, and it did not move.** `product = "Holocron"` on both,
  because that is the field Plex means by *what program is this*, and it is what
  the account's authorised-device list shows. The owner asked for exactly this
  split: *"they should also both identify as Holocron, being that is the app
  running."*

### Consequence 2 — both destinations are first-class, in development and in release

Written into `CLAUDE.md` and the Working-Agreement rather than left as an
intention. **Every change considers both destinations, and every version or
milestone release produces artifacts for both and is deployed to both.**

This is not new policy so much as an admission that the old policy had a hole.
`scripts/android-check.sh` cross-compiles every TU in `src/` in CI, which is real
and is why the Android build has not rotted — but *nothing links, packages or
runs* for Android in CI, and no release has ever produced an APK. The Shield has
been brought up to each version by hand, at the end, when something was noticed.
That is how two shipped crystals reached the default vault on the target device
at 7 fps and nothing said so.

### Rejected

- **Aiming M8 at parity.** The gap is 20× on bandwidth and the framebuffer is
  capped by a read-only ROM property. There is no sequence of commits that gets
  there.
- **Announcing `device_class = "stb"` on the Shield.** Very probably the correct
  word for a set-top box, and Plex clients group the list by it — so it is exactly
  the obviously-harmless deviation that cost this project a session when dropping
  `navigation` from the capability string made the device vanish from Plexamp with
  no other symptom. **Match the reference first, trim afterwards with evidence.**
  The name already answers the question; the class touches something a controller
  may be matching on. Revisit only with a phone in hand.
- **A native AAudio sink to recover bit-perfection.** It cannot: there is no
  DIRECT flag in the NDK. A JNI `AudioTrack` forced onto the `multichannel` output
  is the only road and remains unverified — the policy engine reaches for a DIRECT
  output only when no mixer output can serve the format. D-053's rejection stands
  for the same reasons.
- **Dropping the Shield.** It works end to end today: it is cast to, it plays, it
  is controllable, it drives the receiver's input, and it does it at 10 W with the
  rack asleep. That was the whole point of M8 and none of the above takes it away.

### Deliberately NOT decided

**Whether a small fanless Windows box should eventually replace the Shield.** It
was raised in the same conversation and the owner has not ruled on it. A modern
iGPU is on the order of 10× Tegra X1+ and would keep WASAPI exclusive mode, 4K and
the entire Windows path while idling near the Shield's power draw — so it is the
only known way to have the rack's *experience* without the rack's *PC*. It costs
money and it moots part of M8.

Named here so it does not get decided by accident, in either direction, and so the
next session does not rediscover it as though it were new.


---

## D-067: a volume ceiling is chosen against the worst reading of the evidence, not the best

**2026-08-12.** Issue 126 reached real hardware for the first time, five sessions
after it was built, and immediately produced a discrepancy that had to be
resolved before the ceiling could be set.

### What was measured

Driven from the Companion endpoint against the Onkyo TX-RZ720 with
`volume_max = 40`, every step read back off the unit with `MVLQSTN`:

| slider | 10% | 25% | 50% | 100% |
|---|---|---|---|---|
| MVL | 4 | 10 | 20 | **40** |

Exact throughout. A deliberately fast burst of six concurrent values ending at
100 also landed on 40, so the coalescing keeps the **last** value.

**Tested with nothing playing**, and that is the method worth keeping. The volume
endpoint needs no session, so the whole path runs in silence. The receiver was
sitting at **MVL 91**; casting something to test the slider would have been very
loud in the room before the first slider move could have brought it down. The
first command took it 91 → 20.

### The discrepancy

The owner then drove the slider from Plexamp and reported *"it starts at 0 and
tops out at 20"* — half the ceiling. The mapping is
`(level * volume_max) / 100`, so his phone sends **50** at the top of its travel.

Not the arithmetic and not the coalescing; both were measured and both are
correct. Filed as issue 312, cause unknown.

### The decision

**`volume_max = 60`, chosen to be safe under BOTH readings of an unresolved
discrepancy** rather than under the more likely one.

- If the phone really does cap at half, the achievable top is **30**.
- If it reaches 100, the top is **60** — inside the owner's stated listening
  range of 40–60.

Neither can produce full output on a theater amp. The reasoning is written into
the config beside the value, because the next person to raise it needs to know
312 is open.

**The general form, and it is why this is a decision and not a note:** when a
safety limit has to be set while a measurement is in dispute, pick the value that
is acceptable under every reading still standing. The alternative — assume the
likely explanation and set the ceiling accordingly — is right most of the time
and produces full output into a dark room the once it is not.

### Rejected

- **Raising it to 100 so the phone's half-travel reaches 50.** It is probably
  what the owner wants and it is exactly the reasoning to refuse: it is correct
  only if the half-travel hypothesis is right, and wrong in the loudest possible
  direction if it is not.
- **Leaving it at 40.** Safe, and it makes the feature useless — the owner
  listens at 40–60 and his top would be 20. A safety limit that prevents ordinary
  use gets removed rather than respected.
- **Deriving the ceiling from the receiver's reported maximum.** `MVLQSTN` gives
  the current level, not the scale, and the maximum is often a property of the
  unit's own setup menu. The same lesson the input codes taught: read it off the
  unit, and where you cannot, do not guess.

---

## D-068: the receiver's protocol units are not its display units, and nothing converts between them

**Status:** **Accepted** — supersedes D-067's *value*, not its principle
**Date:** 2026-08-12 · **Closes:** issue 312

**Context.** D-067 set `volume_max = 60` while two readings of a discrepancy were
both standing: either the phone sent 50 at the top of its travel, or something
else halved the result. Both predicted the same observed number, which is why
neither could be eliminated by reasoning.

### What was measured

The drag instrument from PR 315 was built precisely because the existing log
could not answer this — it collapsed a run of `setParameters` to its first value
and a count, and the answer is the last or the largest. With it in place, on real
Plexamp gestures:

```
companion: ... and 24 more setParameters (a slider being dragged) -- volume 4 to 100, low 0, high 100
holocron: herald -- MVL3C sent to 192.168.68.128
```

**`high 100`.** The phone sends the full range. Five drags were captured across
the session, every one of them reaching 100 at the top and scaling to exactly
`(level * volume_max) / 100`.

What is halved is the **front panel**, confirmed three ways:

| evidence | value |
|---|---|
| `MVL 60` sent, panel read by the owner | **30** |
| `MVL 80` sent, panel read by the owner | **40** |
| the unit's own NRI document, zone 1 | `volmax="82" volstep="0"` |

`volmax` is in panel units and `volstep = 0` is Onkyo's encoding for half-step
volume, so the eISCP value is double the displayed one and the receiver's real
maximum is **MVL 164**.

### The decision

**`volume_max` stays in the protocol's units, and no code converts to panel
units.** It is documented as such at every site that mentions it —
`gatekeeper.example.toml`, `herald.hpp`, `CLAUDE.md` — with the reference rack's
own mapping written down beside it.

The validator's upper bound moves from **100 to 255**, which is what the
*spelling* allows: `{:02X}` renders two hex digits, 255 is `FF`, and 256 would go
on the wire as a malformed `100`.

**The ceiling is now 140 — a displayed 70 — set by the owner** above the 60 he
had stated earlier, with the mapping confirmed in front of him. Verified on the
rack: `MVL8C` sent at the top of a drag.

### Consequences

**The validator carried the same bug as the issue**, and finding it took acting
on the fix rather than reasoning about it. `volume_max` was checked against
`1..100` because *Plex's slider* is 0..100 — but it is not in Plex's units. A
real ceiling of 140 was refused outright, and refusing it did not clamp the
volume: `forwards_volume()` went false, the timeline stopped claiming the
capability, and **the slider disappeared from the phone entirely**. Every ceiling
above a displayed 50 was unreachable on this receiver.

**A unit error can be invisible to every check that does not leave the machine.**
The protocol round-trips exactly — `MVLQSTN` returned what was sent at all four
positions D-067 measured — so the software agreed with itself perfectly while
being out by a factor of two against the room.

### Rejected

- **Halving in the code.** The obvious fix and the wrong one. The ratio belongs
  to the receiver rather than to eISCP: a unit reporting `volstep = 1` is 1:1, so
  this would be right on the reference rack and silently wrong on the next.
- **Querying `NRIQSTN` at startup to learn `volstep` and convert automatically.**
  Tempting, and it fails on the same principle as D-048 in reverse: it makes the
  meaning of a configured number depend on a network round trip that can fail, so
  a receiver that is slow to answer would change what `volume_max` means. A
  safety limit must not be interpreted differently depending on whether a query
  succeeded. It also could not have been done tonight — see below.
- **Keeping the `1..100` bound and telling people to write panel units.** That is
  a second unit system, chosen for the convenience of a validator, and it would
  make `on_volume`'s webhook spelling mean something different again.
- **Raising the ceiling myself once the mapping was known.** It is the loudness
  limit on a theater amp and the owner's to set. He was given the mapping and the
  table and chose 70.

### What D-067 got right, and what it did not

**Its principle stands and is not superseded:** when a safety limit must be set
while a measurement is in dispute, choose the value acceptable under every
reading still standing. That is why the wrong hypothesis cost nothing —
`volume_max = 60` was quiet rather than dangerous, and a session of being wrong
about *why* produced no bad outcome in the room.

**What it got wrong is that it treated the dispute as being about the phone.**
Both of its readings located the fault upstream, and neither considered that the
number being *read back* was in different units from the number being sent. It
also concluded the risk was of being too loud; the truth was that 60 topped out
**below** where the owner listens, so the feature was useless rather than unsafe.

### A side finding worth keeping

**This receiver appears to accept only one eISCP connection at a time.** Opening
a second one to query `NRIQSTN` immediately closed the volume watcher holding the
first. That matters beyond diagnostics: the herald opens a connection per command
by design (D-048), and D-060 already records that another program on this network
drives listening mode on the Shield's input. Two clients wanting the receiver at
the same moment is a real configuration here, not a hypothetical — and it is what
makes the automatic-conversion alternative above unimplementable without cost.

**Revisit if** the receiver is replaced, or a second one is added that reports
`volstep = 1`. The mapping is a property of the unit and the config comment says
so; nothing in the code assumes it.

---

## D-069: presets reach a destination by the owner's hand, never inside an artifact we publish

**Status:** **Accepted**
**Date:** 2026-08-12 · **Extends:** D-039, the standing rule in `CLAUDE.md`, and [[Preset-Packs]]

**Context.** The owner asked for more visualizations on both destinations, taken
from the MilkDrop library rather than authored new. Answering it properly meant
establishing what the packs actually permit, which had never been checked against
the primary texts.

### What the licences actually say

**projectM's own default pack, Cream of the Crop, ships a `LICENSE.md` that
grants nothing.** Fetched verbatim, it states that presets "were, in almost all
cases, not released under any specific license", concedes that "each preset
author holds the full copyright", then *infers* public domain status from two
decades of wide distribution — and offers a takedown process.

Three of those are fatal to reading it as a grant. Publishing freely does not
place a work in the public domain; the projectM team is not the rights-holder and
cannot dedicate someone else's work; and **a takedown process is affirmative
evidence against permission** — you do not need one if you have it. GitHub's own
detector agrees, returning `NOASSERTION`.

Checked exhaustively rather than sampled: **zero of the 9,795 presets carry a
licence, copyright or author header.** The `.milk` format has no field for one.
Attribution exists only by filename convention, and a large share are marked as
edits and remixes of other presets, so the authorship chain is deep, informal and
unrecorded. **There is no realistic path to clearing this pack**, which is a
reason to stop asking rather than to research harder.

Of everything surveyed, only two sets carry a real grant: `jberg/butterchurn-presets`
(MIT, 504 presets) and `0jar/milkdrop-presets` (WTFPL with a genuine copyright
line, 11 presets). Both are small.

### The decision

**A preset directory is supplied by the owner and read from a path. It is never
committed, and it is never placed inside an artifact this project publishes.**

The second clause is the new one. The first was already the rule.

### Why the second clause was needed

**`v0.9.0` established a pattern that makes the mistake plausible**: the vault
ships *inside the APK* and unpacks itself on first run. That is correct and safe —
those are first-party GPL-3 crystals we wrote.

Applying the same mechanism to presets would be **redistribution of 9,795 works by
hundreds of copyright holders with no grant of rights, published to the world
through a GitHub release**. And the pull toward doing it is strong rather than
theoretical: an Android TV has no comfortable way for its owner to drop a preset
folder onto the box, so "just bundle them like the vault" is the obvious fix to a
real usability problem. That is exactly the shape of a mistake that gets made.

**Standing rule 5 sharpens it further.** Every release must publish an APK for the
Shield. So the bundling decision would not be a private convenience — it would be
a public distribution, on every tag, automatically.

### Consequences

- **Whatever provisioning the Shield eventually gets for presets must move bytes
  the OWNER supplies** — a directory he pushes, external storage he populates, a
  path he types. Never bytes we ship.
- **The APK is checkable, and was checked.** The build made 2026-08-12 carries
  nine assets: seven first-party crystal files and two for the sync instrument.
  Zero `.milk` files. That check is cheap and should be repeated whenever the
  asset staging changes.
- **Running a pack is untouched.** Downloading Cream of the Crop and pointing
  `[projectm] preset_path` at it is the intended workflow and is what the presets
  were publicly released for. Nothing here restricts the owner on his own machine.

### Rejected

- **Treating `LICENSE.md` as permission because projectM itself relies on it.**
  Official adoption is not a licence. projectM ships these under the same
  `NOASSERTION` posture, and inheriting an upstream project's legal exposure is
  still taking on the exposure.
- **Shipping only the MIT-licensed Butterchurn subset in the APK.** Clean, and it
  buys almost nothing — 504 presets against the 9,795 he already runs, and it
  would establish exactly the bundling mechanism this entry exists to prevent,
  with a "but these ones are fine" exception that the next person will widen.
- **Clearing the pack by contacting authors.** Hundreds of them, many anonymous,
  many works derivative of other works whose authors would also need asking.
- **A private repository for presets.** Raised by the owner and declined for a
  different reason: it is large, re-downloadable, buys no backup value, and a
  private repository is still a copy on somebody else's servers.

**Revisit if** a substantial pack appears with a real, author-executed licence —
CC0 or similar — at which point bundling *that* becomes a question worth asking
on its own terms rather than as an exception to this one.

---

## D-070: BACK ends the app, HOME does not, and the difference is measured rather than assumed

**Status:** **Accepted**
**Date:** 2026-08-13 · **Closes:** issue 298 · **Refines:** D-062

**Context.** D-062 decided that backgrounding must not stop the music: Holocron is
driven from a phone in another room, and whether its Activity happens to be
foreground is not something the listener knows or should have to care about. That
decision is right, and it made **every** exit route mean "keep playing" — including
the one button on the remote that means the opposite.

### The decision

**BACK ends the Activity. HOME backgrounds it and playback continues.** They are
different intentions and are now handled differently.

`SDL_HINT_ANDROID_TRAP_BACK_BUTTON` is set to `"1"` in `android_entry.cpp`, beside
the `BLOCK_ON_PAUSE` hint and for the same reason — SDL reads it when video
initialises, and that file is the first Holocron code to run.

### The half that is easy to get wrong

**Without the hint, the handler is dead code.** Left at its default, SDL passes
BACK to Android and the key event never reaches the loop at all. A branch on
`SDL_SCANCODE_AC_BACK` would compile, look correct, and never fire. Anyone
implementing this from the SDL scancode alone would ship nothing and believe
otherwise.

**What it costs:** Android's own back navigation becomes ours. That is acceptable
here and nowhere else — Holocron is a single Activity with no stack, so there is
nothing to navigate back to.

### Measured, because a pid does not answer the question

| button | `onDestroy` |
|---|---|
| HOME | **0** |
| BACK | **1** — `onPause`, `surfaceDestroyed`, `onStop`, `onDestroy`, "SDLActivity thread ends" |

**The process lingers after BACK, and that is not a failure.** Android caches a
process after its Activity finishes. An earlier attempt at this verification
concluded from a vanished pid and happened to be right — but a pid also vanishes
when the system reclaims memory, so it does not distinguish "the app ended" from
"the system tidied up". `onDestroy` does.

### Rejected

- **Ending playback on HOME too.** That is D-062 reversed, and D-062 is correct:
  a glance at another app is not an instruction to stop the music.
- **A `#ifdef __ANDROID__` around the branch.** A PC keyboard has no `AC_BACK`, so
  the branch simply never fires there. A platform conditional would make the two
  destinations diverge in source for no behavioural gain, against standing rule 5.
- **Matching on keycode.** `AC_BACK` has no sensible keycode, and a file matching
  some keys by keycode and one by scancode is a file where the next person picks
  whichever they saw first. The whole chain is scancodes now.

### A consequence worth more than the fix

The reason for quitting is written with `say()` rather than `printf`, so it reaches
the **run log** — a file — and not only logcat, which is a ring buffer and was
measured to have already rolled by the time the question was asked.

That required `holocron_render` to link `holocron::platform`, and it is the first
time the run log extends past GL context creation. Issue 281 had named exactly that
limitation: the log covered startup and nothing after. **281's cause remains
unknown**; this widens the instrument that will describe it when it recurs.

**Revisit if** Holocron ever grows a second Activity or a real back stack, at which
point trapping the button wholesale stops being free.

---

## D-071: the photo transcoder does not transcode, and PNG art was never moot

**Status:** **Accepted**
**Date:** 2026-08-13 · **Refines:** the "Decision 3" paragraph in the album-art
entry above, which is now known to be wrong · **Issue:** 116

**Context.** The album-art entry recorded three decisions, and the third read: *PNG
is refused rather than supported, and deferred rather than fixed* — on the grounds
that Holocron fetches art from Plex through the photo transcoder, which returns
JPEG, so the PNG path was a latent limitation kept only against the day zlib
arrived. `image_decode.hpp`, `test_image_decode.cpp`, `CLAUDE.md` and `README.md`
all repeated some form of it.

**Nobody had looked at the bytes.** The plan for 116 opened with a five-minute
measurement to turn *inferred* into *measured*, and it inverted the conclusion.

### What was measured

Every album in all three artist-type sections on the reference library, requested
through `/photo/:/transcode` at 512×512 with exactly what `artwork_path()` sent,
classified by the **first bytes of the body** rather than the content type:

| section | JPEG | PNG | PNG % |
|---|---|---|---|
| AudioBooks | 321 | 126 | 28.2% |
| Music | 1,967 | 31 | 1.6% |
| Radio Dramas | 5 | 0 | 0.0% |
| **total** | **2,293** | **157** | **6.4%** |

Recorded as `artwork_png.count` and `artwork_png.rate` in
`docs/measurements.toml`.

### The decision

**Ask the transcoder for JPEG: `&format=jpeg` on the artwork request.** That takes
it to 0 of 2,450. No new dependency, nothing new shipped on either destination.

**The endpoint called `/photo/:/transcode` does not transcode.** It resizes and
passes the source format straight through. It also labelled every one of those 157
responses `image/jpeg` and ignored `Accept: image/jpeg` — the same lie `sniff()`
was already written to survive, and the only reason this failed cleanly rather
than feeding the palette noise.

So 116 was **live, not latent**: 157 albums lost their artwork *and* the palette
drawn from it, and the only symptom was the picture going grey with nothing said
anywhere.

### Two things that are not guessable

**The spelling is load-bearing.** `format=jpg` and `format=JPEG` are both accepted,
ignored, and answered with the source format — no error, no warning. Only lowercase
`jpeg` works. A silently-ignored parameter is indistinguishable from a working one,
which is why the test pins it character by character.

**zlib was never the fix, and the filed cause was wrong twice over.**
`default-features: false` did not drop zlib: zlib is not among the vcpkg ffmpeg
port's default features at the pinned baseline either, so flipping that back would
pull in avdevice, avfilter and swscale and *still* leave PNG refused. The real
mechanism is FFmpeg's own configure — `png_decoder_select="inflate_wrapper"`,
`inflate_wrapper_deps="zlib"` — against a build that is `--disable-zlib`.

### The silence was the other half, and it is closed

A server too old to know `format` degrades to the old behaviour **without saying
so**, so the instrumentation still earns its place. `decode_image` now fills
`out_detail` on all seven non-`kOk` returns — three used to return blank, so
whether a failure could be diagnosed depended on which one you hit — and
`ArtworkLoader` says both the enum and the detail through `say()`, which on the
Shield reaches `holocron.log` rather than a logcat ring buffer.

**Verified as a paired observation on the rack**, casting a real PNG-sleeved album
through the real Companion handler twice and changing only the URL parameter.
Without it the log named the format and the remedy; with it, nothing. The fix and
the instrument, each checked once.

### What stays open, and why zlib still would not finish it

116 remains open for the day art is read from a **local file**, where there is no
request to add a parameter to. Even then, zlib alone is a first step and not the
job: `pngdec.c` emits ten pixel layouts — PAL8, MONOBLACK, YA8, YA16BE, GRAY16BE,
RGB48BE and RGBA64BE beyond the four `packed_to_rgba` handles — and indexed PNG is
ordinary for simple cover art. Every PNG in this census happened to be RGB24 (141)
or RGBA (16), so this library would have been fine and another need not be.

**The general lesson, and it is the same one three times over now.** An inference
sitting where a measurement belongs survives because it is plausible. This one held
for five days across four files, and the thing that settled it was reading two
bytes.

---

## D-072: a Shield with its display off does not start Holocron, and that is half of issue 281

**Status:** **Accepted** — as a finding, not yet as a fix
**Date:** 2026-08-13 · **Splits:** issue 281 into 333 and 334 · **Issue:** 333

**Context.** Issue 281 had been open since 2026-08-11 with two occurrences that
contradicted each other: one where `SDLThread` was present and no socket existed,
and one where there was no `SDLThread` at all. Two instrumentation commits had gone
in without a cause for either. The refusal to collapse them into one fault was the
best judgement in the researched plan and it was correct.

### What was measured

**Launching Holocron while the Shield's display is OFF.** The Activity is created,
resumed, and immediately stopped:

```
07:11:40.406 V/SDL onCreate()
07:11:40.416 V/SDL nativeSetupJNI()
07:11:40.487 V/SDL onStart()
07:11:40.488 V/SDL onResume()
07:11:40.502 V/SDL onPause()
07:11:40.519 V/SDL onStop()
```

`onResume` to `onStop` in **15 milliseconds**. SDL creates its native thread only
inside the RESUMED branch of `handleNativeState`, gated on a ready surface **and**
`mIsResumedCalled` — and `onStop` clears `mIsResumedCalled` and sets
`mCurrentNativeState = PAUSED`. There is no surface, the gate is never satisfied,
and because `SDLSurface.surfaceChanged` is the only thing that would retry it, it
never runs again until another `onStart`.

State at the time: `mWakefulness=Asleep`, `Display Power: state=OFF`.

Thread names read from `/proc/<pid>/task/*/comm` rather than inferred — no
`SDLThread`. Consequences, all matching 281's 2026-08-12 evidence exactly: no
listening socket for the app's uid in either `/proc/net/tcp` or `/proc/net/udp`; no
run log, because `open_run_log` is the first thing `android_entry.cpp` does and it
never runs; a live process carrying `SDLActivity`, the ART daemons, Binders and a
`RenderThread`.

### The control

Same APK, same launch command, display woken first with
`input keyevent KEYCODE_WAKEUP`: `mWakefulness=Awake`, **14 `SDLThread`s**, and the
run log appears ending in `startup -- companion tcp 32550, gdm udp 32412`. One
variable changed.

**`am start` does not recover it.** A second launch into a sleeping display repeats
the same five lifecycle calls and stops again — observed in the same logcat.

### The decision

**This is recorded as a diagnosed cause and NOT yet as a fix**, because what to do
about it is a genuine choice and none of the options is obviously right: report it
only; refuse loudly from the Java side; retry when a surface arrives, which means
touching SDL's own gate and reintroducing the Java/native drift that
`scripts/android-apk.sh` exists to prevent; or decide that an app launched with no
display *should* not start a renderer, in which case the only bug is the silence.

Recommended: the Java-side report first, and nothing further until a lifecycle log
has caught an occurrence that was not deliberately provoked.

### Two things this settles that are not about the cause

**The Shield is CDT, UTC−5.** `Thu Aug 13 07:06:55 CDT` against `12:06:55 UTC`. So
281's `lastSeen=2026-08-11T18:41:59Z` is **13:41:59 local**, about six hours forty
*before* the launches in the report — the plex.tv advert **predates** the socketless
process and was not published by it. That half of 281's title is Plex retaining a
stale entry, and nothing in Holocron withdraws a published connection.

**The projector guardrail was wrong.** The operating notes asserted that waking the
Shield brings up the projector and receiver over HDMI. The owner reports that in
practice he does not see it happen, and stronger: the device was asleep through this
entire session and neither `adb install`, `monkey` nor `am start` woke it.

### The lesson, and it cost four hours to learn twice in one day

**An instrument checked only against a healthy box is not checked.**
`scripts/shield-capture.sh` shipped that morning to answer exactly one question —
does `SDLThread` exist — using `ps -A -T -o PID,TID,ETIME,S,ARGS`. `ARGS` is the
*process* command line, so every thread printed the package name and the thread
names were nowhere in the output. It ran, produced a plausible table, and was
silent on the fault. Nothing about reading it would have surfaced that; the output
looked like an answer.

**Revisit if** SDL is updated, since the gate in `SDLActivity.handleNativeState` is
the mechanism, or if the Shield is ever configured to stay awake — which would hide
this rather than fix it.

---

## D-073: CI builds and signs both artifacts, and a packaging job must be rehearsed twice

**Status:** **Accepted**
**Date:** 2026-08-13 · **Closes:** issue 293 · **Serves:** standing rule 5

**Context.** Rule 5 says every release publishes for both destinations and deploys
to both. Both artifacts had always been built by hand on one machine, and that is
not a process complaint — it shipped a defect. `v1.0.0`'s Windows zip was a Debug
build importing `ucrtbased.dll`, `VCRUNTIME140D.dll` and `MSVCP140D.dll`. **It
would not have launched on any computer without Visual Studio installed**, and
nobody could have known, because the only machine that ever ran it is the one that
built it.

### The decision

**Two jobs, on tags only, plus `workflow_dispatch` for rehearsal.**
`package-windows` builds the `windows-release` preset and fails outright on a
debug-CRT import. `package-android` decodes `ANDROID_KEYSTORE_BASE64` and refuses
to proceed without it, before the seventeen minutes of FFmpeg rather than after.

Tags only because the Android leg needs the real arm64-android dependency set;
what a pull request needs to know is whether the code compiles for Android, and
the existing `android` job already answers that in two minutes.

### The finding that justifies the whole approach

**A CI job can pass exactly once, and one rehearsal reads as proof.**

Rehearsal 1 went green on all seven jobs. Rehearsal 2 failed. The only difference
was a cache hit: `scripts/android-apk.sh` takes SDL's Java from vcpkg's
**buildtree**, which exists only when vcpkg actually COMPILED the port. Rehearsal
1 had no cache and built it; rehearsal 2 restored what rehearsal 1 saved, so sdl3
was unpacked from a binary archive and packaging stopped with *"SDL's Java sources
are not in the vcpkg buildtree."*

**A release is always a warm-cache run**, so the real failure would have arrived
mid-release. **Rehearse a packaging job at least twice.**

Fixed by removing the cache from that job rather than the buildtree dependency:
taking SDL's Java from the buildtree is deliberate, because vendoring it lets the
Java and native halves drift and *that* failure is an `UnsatisfiedLinkError` on a
device rather than a compile error. Tags only, so ~17 minutes a few times a year
buys determinism.

### And a green check is not a working check

The debug-CRT guard passed rehearsal 1 **while proving nothing**. Two holes, both
found by running it by hand rather than trusting the tick:

- It named three DLLs. A real Debug build here imports **four** —
  `VCRUNTIME140_1D.dll` was missing from the pattern.
- It would have passed on **no output at all**, which is not hypothetical: run
  locally as a control, the identical check declared a Debug binary clean because
  **Git Bash rewrote `/IMPORTS` into `C:\Program Files\Git\IMPORTS`** and dumpbin
  never dumped anything. The wrong answer was confident and identical in shape to
  the right one.

It now also requires the **release** runtime to be present, so an empty read fails
instead of passing. The same MSYS trap the notes already record for adb paths, in
a new place: use `MSYS_NO_PATHCONV=1` or `//FLAG` for any Windows tool taking a
`/SWITCH` from Bash.

### The keystore, and what it actually protects

`android-apk.sh` hardcodes `-storepass android` and the alias `holocrondebug`, so
**there is no secret password.** The key's value is CONTINUITY — that the same
file keeps being used, because that is what Android compares when updating an
installed app. A differently-signed APK cannot update; the only way through is an
uninstall, which wipes the app's `gatekeeper.toml`, machine identifier and Plex
token. That is a re-provisioning per build, not an install error.

It existed in exactly one gitignored file on one machine, so losing that disk
would have permanently orphaned the Shield's installed app. It is now in the
private `holocron-config` repository, verified **byte-identical** to the key that
signs the APK, and in the repository secret.

**Verified end to end**: the CI-built APK's certificate matches the keystore's
(`e17debe1…f88790bb`), and it installed over the running app on the Shield with
`adb install -r` — no uninstall, and `gatekeeper.toml` and `machine-identifier`
came through with identical sizes and mtimes.

### Also closed: the stale library

`android-apk.sh` printed `native build/android/lib/arm64-v8a/libholocron.so
(147M)` and packaged whatever was on disk. That produced a signed, verified,
installable APK containing **none** of a day's work, from a library four hours
older than the sources — the line reads like a build step and is only a `stat`. It
now compares against every source that feeds it and refuses.

**It fires on a branch switch, and that is the point rather than a false
positive**: `git checkout` rewrites the mtime of every file that differs, so
moving between branches makes the library stale with nobody editing anything.
That is the quietest way to reach it and is how it was first hit.

### What is NOT proven

**`Attach it to the release` has never executed.** All three rehearsals were
`workflow_dispatch`, and the step is deliberately gated to tags so a rehearsal
cannot touch a published release. The first real tag is its first run.

**Revisit if** the seventeen minutes per release becomes worth removing: teach
`android-apk.sh` to take SDL's Java path from the environment and have CI check
out `libsdl-org/SDL` at whatever version the baseline pins.

---

## D-074: the palette's lightness floor was a subsidy, not a guard

**Status:** **Accepted**
**Date:** 2026-08-13 · **Closes:** issue 297 · **Splits out:** issue 343

**Context.** The owner, on the projector: *"Pulse looks too dark. I realize we're
taking it from the colors of the album."* Issue 297 wrote it up and offered three
places the fix could live, ruling out `extract_palette` first and explicitly:
*"wrong — it would make the palette lie about the sleeve."* That rested on a
premise nobody had checked, that the extraction was already honest.

It was not. Measured with `--art` over eighteen real sleeves, reading the palette
back out of the real `extract_palette`: **the primary came back at a relative
luminance below 0.05 on twelve of the eighteen.** Abbey Road, which is four men
crossing a sunlit street, gave **0.007**. Unknown Pleasures and twenty one pilots
gave **0.000**. So the issue's own closing question — *is it too dark on every
record, or only on dark sleeves?* — had the answer "on bright ones too", and that
answer moves the fix.

**The mechanism.** `vibrancy_weight` scores a bucket as `population × sat_term ×
light_term`, and the lightness term was far flatter than its own comment claimed:

```
light_term = 0.15 + 0.85 · (1 − (2L−1)²)
```

The bare parabola still returns **0.36** at a tenth of full lightness, and the
additive floor took that to **0.456**. So a near-black region only had to be
about **2.2×** more populous than a mid-tone one to be called the record's
dominant colour. A black surround, a paper border or a shadow is routinely twenty
times more populous than the subject inside it. The weighting lost every time it
was the thing that mattered, and it did so silently.

### The decision

```
light_term = 0.001 + 0.999 · (1 − (2L−1)²)⁴
```

**Two changes, and the floor is the more important of them.** A floor exists to
stop a *degenerate image* producing a degenerate answer. The parabola is exactly
zero at pure black and pure white, so without one, a single stray dark pixel
outranks an entire sheet of pure white paper — 16000 × 0 loses to 1 × anything.
That is what a floor is for. It is **not** a share of the vote, and having it be
one was the defect.

0.001 wins that argument sixteen thousand to one and is provably not carrying the
fix: **0.0, 1e-4, 5e-4, 1e-3 and 3e-3 all give the identical primary on all
eighteen sleeves.**

**The fourth power** makes a tenth-lightness colour need **60×** the population to
win, and a twentieth-lightness one **250×**. Chosen against what a border can
actually be rather than to fit the eighteen: a surround can be 90% of a thumb
against a 3% subject, which is 30×, and 60× clears it with room.

**Result: twelve of eighteen below 0.05 becomes four.** Confirmed on the picture
as well, from two binaries built from the same tree differing only in those two
lines and run on the same command — `--art`, `--crystal pulse`, no track, so the
spectral centroid is zero and the frame shows the primary alone, which is the
exact worst case. Frame p99 luminance: Abbey Road 21.6 → 58.4, Unknown Pleasures
3.0 → 128.0, Back in Black 10.4 → 83.6, twenty one pilots 3.0 → 70.0 — the last
from an invisible ring to a strong red one.

### What is deliberately not claimed

**The four that remain dark are correct, not residue.** They are records that
really are almost entirely dark; Metallica has **89% of its pixels in the darkest
tenth**. Promoting a stray highlight to "the colour of this record" would be a
worse bug than the one being fixed and a quieter one — **a dark picture is
visibly wrong, a wrong hue looks deliberate.** There is a test asserting a black
record still comes back black.

**Consumption-side normalisation stays rejected**, which the owner decided before
this was built and which the measurement supports. Normalising the pre-fix values
invented saturated hues out of rounding error: The Police (0.001, 0, 0) → pure
red; 3 Doors Down (0, 0, 0.001) → pure blue; Joy Division (0, 0, 0), where the
maximum is zero and there is nothing to normalise. After this change that is true
of four sleeves rather than fourteen, so the objection is **weaker and not
gone**. `pulse`'s art path being dimmer than its no-art path on *every* record —
297's "or all of them" half — is split out as **issue 343** and is the owner's
call, being the contract-shaped decision 297's third bullet describes.

### The lesson worth keeping

**A test written at a ratio the defect does not reach cannot see it.** No existing
extraction test needed re-baselining, and that had been predicted to be the main
cost of this change. The existing case — *"a saturated subject beats a larger grey
background"* — is written at **three parts to one**, and the old weighting was
already right at that ratio. Real sleeves are at ten and twenty to one. The two
new regression tests are written at 92:8 and both fail on the old weighting,
checked by reverting it rather than assumed.

---

## D-075: the display wake must not be done from the render thread

**Status:** **Accepted**
**Date:** 2026-08-13 · **Serves:** issue 338 steps 0 and 1 · **Leaves open:** issue 333

**Context.** The owner's ask: *"Make cold-casting work"* — pick an album in
Plexamp with the theater off, cast it, have the theater come to life. Measured
beforehand, most of it already did: a **running** Holocron keeps its Companion
socket and its GDM binding with the Shield's display off, and answers a
`playMedia` with 200. The missing piece was narrower than it looked. Nothing
turned the screen on.

### The decision, and it is about a thread rather than an API

`wake_screen()` lives in the platform layer beside `acquire_multicast_lock`, same
shape: compiled everywhere, `kUnsupported` off Android, never throws, never
aborts. It performs `PowerManager.newWakeLock(SCREEN_BRIGHT_WAKE_LOCK |
ACQUIRE_CAUSES_WAKEUP | ON_AFTER_RELEASE).acquire(3000)`.

**It is called from the Companion server's play, queue and queue-handoff
handlers, which run on the server's worker thread — NOT from the render loop.**

That is the whole decision. A "when playback starts" hook belongs in the render
loop by every other instinct in this codebase, and there it would not work: SDL
parks the thread running `SDL_main` while the Activity is paused
(`SDL_HINT_ANDROID_BLOCK_ON_PAUSE`, on by default, and right — a render loop with
no surface has nothing to draw into). With the display off the Activity *is*
paused, so a command handed to the render thread is not looked at **until
something else wakes the screen**. The wake would have waited on the thing it was
supposed to cause, and the resulting bug would have had a perfectly plausible
explanation available for it.

The Companion server's threads are not parked, which is exactly why a cast to a
sleeping Shield is answered at all.

**A timed acquire and no release.** `ACQUIRE_CAUSES_WAKEUP` has already done the
work by the time `acquire` returns; the three seconds only carry the display until
the Activity resumes and SDL disables the screensaver, which holds it on from then
on. Letting the timeout do the releasing means a fault in that file costs three
seconds of screen rather than a projector lamp left burning overnight — and it is
why the interface hands back no handle a caller could hold.

**`SCREEN_BRIGHT` rather than `FULL_WAKE_LOCK`:** the extra thing FULL does is
light a keyboard backlight, which a television does not have.

### Step 0 came first and was not optional

`companion: play`, `holocron: playing` and the audio-device line were `std::printf`.
On the Shield stdout is logcat and logcat is a ring buffer, so **the durable file
could say what the player started with and nothing about what it did.** During
this very investigation the run log was read after a cast to a sleeping Shield,
showed no playback, and the cast was concluded to have been dropped. It had not
been. Same lesson as D-068's, one layer up: **check whether the instrument records
the quantity before concluding anything from its silence.**

The per-request transcript `companion: GET /path` is deliberately left on stdout —
one line per request from a controller that polls would bury the four or five
lines the run log exists to carry. There is a test asserting it stays out, because
a later tidy-up would otherwise flood the log with nothing complaining.

### Confirmed on the device

Display measured **off** first — `mWakefulness=Asleep`, `Display Power: state=OFF`,
`mScreenState=OFF`. After a `playMedia` at the Shield's Companion port: all three
read **on**, and the run log carried the whole sequence, 18 ms from the command
arriving to the wake being asked for.

### What this does NOT settle

**Whether playback begins while the Shield is asleep.** 338 asked it; this run
cannot answer it, because the wake fired 463 ms before playback started and the
two are no longer separable. Moot for the feature, still open as a fact.

**The cold case — issue 333 — is untouched.** If Holocron is not running there is
nothing listening to cast to, and a launch into a dark display never starts SDL's
thread. Step 1 delivers the feature in normal use, where the Shield is left
running; the cold case is a reboot, a force-stop, or Android reclaiming the
process, and closing it means moving the network half into a Service independent
of the Activity.

## D-076: the Android Service work will not, and cannot, survive a force-stop

**Status:** **Accepted, and since MEASURED rather than reasoned** — see the
confirmation at the end of this entry
**Date:** 2026-08-14 · **Serves:** issue 333 / issue 338 step 2 · **Leaves open:**
the cast handoff, which is still not built

**Context.** 338 step 2 names issue 333's remaining shape as "a reboot, a
force-stop, or Android reclaiming the process" — one phrase, three causes,
read together as though a single design closes all three. It does not, and
saying so before anything is built is the point of this entry: the design
posted on #333 was written up rather than implemented at the time (no
device was available to verify Activity/Service lifecycle behaviour against),
and the one thing worth fixing in the writing itself is the implied scope.

**Written ahead of the evidence, and that was the risk taken.** This entry
was authored from Android's documented policy while the Shield was
unavailable — exactly the kind of claim this project has been wrong about
four times in a month. It has since been checked, and it held. The
confirmation is at the bottom rather than replacing the reasoning, because
the reasoning is what would have to be revisited if a future platform
version changes the behaviour.

### The decision

**A foreground `HolocronService`, `START_STICKY`, started from
`HolocronActivity.onCreate` and from a `BOOT_COMPLETED` receiver, addresses
reboot and process-reclaim. It does not, and cannot, address a force-stop.**

Android disables a force-stopped app's services, alarms and broadcast
receivers as a matter of platform policy — `BOOT_COMPLETED` does not fire for
a force-stopped app until the user explicitly launches it again, and no
component can bring itself back from that state by design. This is not a gap
in the design on #333; it is a boundary the platform itself draws, and no
service architecture on either side of it changes that.

### Why this needs saying now rather than being discovered later

`GdmResponder` and `CompanionServer` have no SDL dependency in either header —
what actually gates them today is `SDL_main` only being entered once
`SDLActivity` reaches its RESUMED branch (issue 333's own finding), not
anything about the network layer itself. That makes "decouple the network
half from the Activity" sound like it closes the whole cold case, and reading
338's own phrasing invites exactly that conclusion. **It closes two thirds of
it.** The remaining third is a property of the platform, not of this
codebase, and the distinction is worth having on record before anyone spends
a session trying to build past it.

### Rejected alternative

Keeping the Shield permanently awake, considered and rejected on #338 before
this entry existed — it hides the fault rather than fixing it. Nothing here
revisits that; it is recorded because a reader arriving at the force-stop
question fresh might otherwise reach for it as the shortcut this entry rules
out for reboot and reclaim, and it was already ruled out for the whole issue.

### CONFIRMED ON THE DEVICE, 2026-08-14, and one reading nearly said the opposite

The Service now exists (PR 354) and the claim above was checked against it
rather than left as reasoning.

**The control.** `am force-stop io.github.roguen.holocron`, then wait 25
seconds:

```
pidof io.github.roguen.holocron   -> (nothing)
dumpsys activity services ...     -> 0 ServiceRecord
curl :32550/resources             -> 000
```

No process, no service record, dead port. `START_STICKY` does not bring it
back, which is the entry's claim exactly: a force-stopped app's services are
disabled, not merely killed.

**An earlier reading looked like a refutation and was not, and it is worth
recording because it is a trap with a plausible face.** Minutes before the
above, `/resources` answered **200** shortly after a force-stop — which reads
as "the Service survived force-stop", the opposite of this entry. It had not.
An `adb install -r` immediately beforehand had **re-enabled the package**,
which clears the force-stopped flag and restarts sticky services; what was
observed was the install's own restart, not survival.

**So a force-stop test is only valid if nothing re-installed the app first**,
and that is not obvious from either command. The clean test above puts 25
seconds and no install between the force-stop and the check.

## D-077: the cold cast needs SYSTEM_ALERT_WINDOW, and nothing else available will do

**Status:** **Accepted**
**Date:** 2026-08-15 · **Serves:** issue 333 / issue 338 · **Closes:** the cold
case, except for confirming audio from a real Plexamp cast

**Context.** D-076 put the network half in a Service so the box stays castable
with no Activity. That worked, and left one step: a cast arriving with nothing on
screen was *accepted, answered 200, resolved and parked* — and never played,
because the Service has no decoder and no GL and must not have them. Something
has to start the Activity, and on Android 10 an app cannot simply do that from
the background.

### The decision

**Declare `SYSTEM_ALERT_WINDOW`, and require it to be effective on the device.**

Three mechanisms were tried on the Shield, in this order, and only the third
works:

| | |
|---|---|
| Plain `startActivity` from the foreground service | **Refused.** `Background activity start [... isCallingUidForeground: false; callingUidProcState: FOREGROUND_SERVICE; isBgStartWhitelisted: false]`. **A foreground service is not an exemption.** The call returns without throwing, so nothing on our side can detect it |
| A full-screen-intent notification — what alarm clocks and calling apps use | **Posts and is never consumed.** Declaring `USE_FULL_SCREEN_INTENT` silenced the warning and changed nothing: no `NotificationService` or `StatusBar` line appears at all, consistent with an Android TV having **no notification shade**. Kept as a fallback because it costs nothing where the appop is missing |
| `SYSTEM_ALERT_WINDOW` | **Works**, and Android names it: `Background activity start ... allowed because SYSTEM_ALERT_WINDOW permission is granted` |

### It was asserted before it was measured, and the owner caught it

This entry's claim was first written from a run where the **manifest declaration
and the appop grant landed together** — so only the pair had been tested, and the
conclusion "a manual grant is required" did not follow from it. The owner then
reported the Settings toggle was already on without him touching it, which is
exactly what that mistake would look like from his side.

He turned it **off** and asked for the test. With everything else identical —
same build, same rebooted-and-sleeping cold state, same cast:

```
W ActivityTaskManager: Background activity start [... isBgStartWhitelisted: false]
E ActivityTaskManager: Abort background activity starts from 10096
```

**So the claim was right and the reasoning was not**, and both halves are worth
keeping: being right for the wrong reason is the state that survives longest
undetected.

**What is still not established**: whether a never-touched fresh install sits at
`allow` or `deny`. The A/B used explicit `allow` against explicit `deny`; a fresh
install is at `default`, which for this appop means *defer to the permission
check*. That is why `docs/shield.md` says **check it, and grant it if it is not
on** rather than *always grant it* — an instruction that is correct either way.

### The symptom when it is off is the worst available one

**The theater lights up and nothing plays.** `wake_screen()` is an ordinary wake
lock and is untouched by the activity-start restriction, so the display comes on,
the box looks like it is responding, and the refusal exists only in logcat. A
failure that looks like success is the shape this project keeps paying for.

### An ordering that is inverted from D-075, on purpose

D-075 established that the wake must be called from a thread that is not parked.
This adds a second constraint in the other direction: **the wake must come BEFORE
the launch**, because starting the Activity into a dark display reproduces issue
333's own cause and it dies back to nothing.

That is the opposite of what the full-screen-intent path wants — one only takes
over the screen when the device is off or locked, so waking first downgrades it.
Both orderings were measured. It is moot here because the notification is never
consumed on this device, and the order is chosen for the mechanism that works.

### A test scenario that produces a convincing wrong answer

**Quitting with BACK and then casting kills the process on relaunch.** SDL has
already run `SDL_main` to completion in it, so bringing the Activity back replaces
the process — `Process io.github.roguen.holocron has died: fg TOP` — and the
parked cast, which lives in that process's memory, dies with it. It looks exactly
like the in-process stash being broken, and it is not.

**After a reboot the Service has no SDL history**, the Activity starts in the same
process, and the stash survives as designed. **Reboot before testing this rather
than quitting.** The cold case that matters is the one that works; the failure was
an artefact of how the device got into its state.

### Rejected alternatives

**Keeping the Activity alive on BACK** so the app retains a task and is exempt.
That contradicts D-070, which made BACK mean "I am finished with this" on a
television deliberately — and it would not help the reboot case, where there is no
task at all.

**Keeping the Shield permanently awake**, rejected on #338 before any of this and
still rejected: it hides the fault rather than fixing it.

---

## D-078: a lyric line's end is derived from the track's own rhythm, because nothing serves it

**Status:** **Accepted**
**Date:** 2026-08-15 · **Serves:** issue 296 (first half) · **Leaves open:** the
word-level half, which is a different question with a different answer

**Context.** After seeing the lyric display on the projector the owner asked for
two things: *"I want the lyrics to come off the screen once they are done singing
those"*, and a highlight or crawl showing which words are being sung. Only the
first is decided here.

A line was drawn from its own timestamp until the next line's, so the last line
of a verse stayed on screen through the instrumental after it — 20 to 25 seconds
on the tracks measured.

### The thing that had to be checked first, and looked like a free answer

**Plex serves a different document depending on the `Accept` header, and Holocron
had only ever seen one of them.**

| `Accept` | body |
|---|---|
| `text/plain` | LRC — one `[mm:ss.xx]` per line, which is what `fetch_lyrics` asks for |
| `application/xml` | a `<Lyrics>` document: `<Line startOffset endOffset>` with `<Span text startOffset endOffset>` children |
| `text/html`, `*/*` | **404** — on a stream that serves fine to `text/plain` in the same second |

The XML has an `endOffset` on every line, which is exactly the field this issue
needs. **It is not a line's end.** Of the 285 lines in the collected corpus that
have a following line, **285 end precisely on that next line's `startOffset`**
and none end earlier. It is the next start restated. So the richer document adds
nothing, switching to it would be work for no information, and the end has to be
derived.

The same corpus answers the issue's *other* half at the same time, in the
negative: **0 of 293 lines carry per-word timing.** Every `<Line>` holds exactly
one `<Span>`, whose text is the whole line and whose offsets are the line's own
— so the schema has the mechanism and the provider leaves it empty. That is a
separate decision and is not made here; it is recorded on the issue.

### The decision

**`dwell = clamp(2.5 × that track's median line gap, 3 s, 12 s)`**, computed once
in `parse_lyrics` and stored on `Lyrics`. `lyric_index_at` still answers "which
line is due" and is unchanged; the new `lyric_visible_at` answers "what should be
on screen", and that is what the player asks.

**Per track, not a constant.** The only evidence in an LRC file for how long a
line lasts is how long the other lines of the same song last. The per-track
medians measured run 3.2 s to 5.25 s, and a single number is late on the fast one
and cuts a phrase on the slow one.

**The median, not the mean.** One long instrumental moves a mean to a value that
describes no line in the song. There is a test that pushes half a track's lines
out by two minutes and requires the answer not to move.

**2.5 is chosen off the knee rather than fitted.** Across the tracks measured,
**14.7%** of gaps exceed 1.5× that track's median, **6.7%** exceed 2.0×,
**6.3%** exceed 2.5× and **5.5%** exceed 3.0×. The cliff is between 1.5 and 2.0;
above it the only gaps left are the real instrumentals, so anything from 2 to 3
behaves nearly the same and the exact number does not matter — which is the
property worth having in a constant nobody will re-derive.

**What it actually does, which is the number worth keeping.** Over the corpus
the rule fires on **15 gaps**, and **none of them was a line the LRC had already
marked as instrumental** — so the file's own empty-line markers do not cover
these cases and the dwell is not redundant with them. Each one removes a stale
line that would otherwise have sat on screen: **median 10.1 s, p90 30.5 s, and a
maximum of 198 s**. Across eight tracks that is **379 seconds of stale lyric, or
about 47 seconds per track.**

**Fewer than six lines returns zero, meaning never clear.** That is the behaviour
of every release up to `v1.0.5`. A median from four gaps is a guess, and the two
failure modes are not symmetric: a line cleared early is a missing lyric, a line
cleared late is a blemish.

### The rejected alternatives

| | Why not |
|---|---|
| **A fixed dwell for every track** | Simplest, and wrong at both ends. It has to be long enough not to cut a ballad's line, which makes it useless on anything faster |
| **Switch the fetch to the XML form for `endOffset`** | The measurement above: 73 of 73 endings are the next line's start. It would be a new parser, a new request shape and a new failure mode, for no new information |
| **Treat the LRC's empty marker lines as the whole mechanism** | They are real — `[01:12.00]` with nothing after it is how an LRC marks an instrumental, and `parse_lyrics` already keeps them — but they are not written reliably enough to be the only rule. Where they exist the dwell never fires, so the two compose |

### What made it checkable at all

`song` was assigned in exactly one place — the cast's lyric fetch — so the lyric
overlay could only be looked at by casting from a phone. **`--lyrics PATH`** now
loads an LRC as if it had been fetched, through the real `parse_lyrics`, and
turns the overlay on; with no audio device it follows the analysis clock so
`--no-audio --frames N --shot` works. That is the same remedy `--art PATH` was
for the album-art half of the crystal contract (D-071's session), and the same
lesson: **a value that becomes true in exactly one place is a value no screenshot
has ever exercised.**

It paid for itself immediately. Two binaries differing only in whether the dwell
is applied, same LRC, same frame, 52.3 s into a track whose line *"Or I'm out of
my mind"* is stamped at 40.54 s with the next line 25.6 s later: the old one
still draws it, the new one is clear.

### One thing measured here that belongs to issue 153

The lyric-body 404s are **a budget on the token, not a property of the stream**.
Global across streams — one that served a minute ago refuses in the same burst as
one never asked for — and unaffected by request shape: `download=1`,
`format=lrc`, a Plexamp-shaped header set and dropping the client identifier all
404 identically inside a stretch.

**What the budget is has NOT been pinned, and two attempts to pin it were both
too confident.** Every observation, in order: ten minutes of silence then a burst
gave 3; five minutes gave 1; once every five minutes gave 404, 404; fifteen
minutes then a burst gave **5 of 5**; fifteen minutes again gave **404 on the
first request**. So it is not a per-minute rate, and it is not simply bought by
silence either — the same fifteen-minute pause paid twice and then did not. About
14 bodies over 90 minutes is the only summary the evidence supports.

Both wrong readings were written down before the contradicting observation
arrived, and both were corrected in place before anything was published. That is
the *"say which half of a claim was measured and which was reasoned"* habit from
D-077 doing its job one entry later. It is recorded in `lyrics.hpp` and deliberately **not** in
`docs/measurements.toml`: its natural spelling ("about three") collides with
ordinary prose in four tracked documents, which is the exact trap that file warns
about for values that are not distinctive tokens.

It does settle the direction for 153 without changing it: **more requests is the
one remedy that cannot work.** And ordinary playback is nowhere near this budget
— two requests per track, one track every few minutes — so a 404 seen during a
cast is not obviously the same phenomenon as one seen during a sweep, and nothing
here has measured the playback case.

---

## D-079: a crystal may sample its own previous frame, and geiss is why

**Status:** **Accepted**
**Date:** 2026-08-18 · **Serves:** issue 373 · **Closes:** the gap
`docs/cutting-crystals.md` has named since M2

**Context.** The owner asked for Ryan Geiss's 1998 screensaver in the vault. The
interesting part is not the answer to that request but what answering it
exposed.

### There is nothing to leverage, and that was checked rather than assumed

`geissomatik` has exactly one repository. Thirteen forks; eleven identical or
behind, and the one that diverged (75 commits, 40× the size) is somebody's
unrelated personal monorepo that happens to have been forked from it.

The shipped engine cannot run on either destination and never could:
`proc_map.cpp` is a **runtime x86 code generator** — it allocates a
`PAGE_EXECUTE_READWRITE` buffer, pastes hand-written MMX fragments together with
`ADDBLOCK`, patches the jump targets with `FixJumpTarget`, and calls the result.
22 `__asm` blocks, `cmake -A Win32`, 32-bit only. It cannot load into x64
Holocron on the rack, and on the Shield's aarch64 it cannot execute at all. The
`if (iDispBits == 8) … else //32-bit case` split in that file is **colour depth,
not word size** — both branches are x86.

**The licence was the one thing that was fine**: 3-Clause BSD, his own source,
GPL-3 compatible. The rare case where vendoring would have been allowed, and
there was nothing in it to vendor.

### The decision

**Feedback belongs to the compositor, and a crystal opts in from its manifest.**

Geiss wrote down what his engine does, and his framing is the whole finding:

> "From a graphics perspective, Geiss worked by essentially a fast repetition of
> 2 simple steps: draw some audio waveform into an image. Warp the image. … **On
> modern PCs, the GPU can do this warp for you in its sleep** (and in fact, this
> is how Milkdrop works). But this was more or less before GPUs existed."

Every hard thing in that repository exists to make one bilinear sample fast on a
Pentium. On a GPU it is `texture()` with `GL_LINEAR`. **So the request was never
for a port — it was for the previous frame**, which is exactly what
`docs/cutting-crystals.md` had been calling *"the single biggest limit versus the
MilkDrop lineage"* and, correctly, *"a compositor concern rather than a
crystal-format one"*.

`feedback = true` in the manifest; `u_feedback` and `u_has_feedback` in the
shader.

### Four things that are not free choices

**Ping-pong, not a copy.** The layer gets a second target of the same size;
`bind_layer` binds the write side, `feedback_texture` returns the other, and
`swap_feedback` exchanges them **after** `composite()` has read the new one. A
blit into a history target is easier to describe and costs a full-screen copy per
feedback layer per frame. Swapping *before* the composite still draws — one frame
stale — and the only symptom is a lag nobody would trace back to the swap.

**Allocated only when asked**, the rule the read-back canvas already follows: a
second 4K `RGBA16F` surface is 66 MB, and a vault where nothing wants feedback
must not pay for it.

**Asked for every frame, not once on switch.** The surface can go away underneath
a crystal — a resize reallocates, an allocation fails — and one that asked once
and was refused would sample nothing for ever with nothing said.
`enable_feedback` is a no-op when it is already on.

**Not on `TrackContext`, which is where the album art lives.** Art is a property
of what is *playing* and is identical for every facet drawing it; feedback is a
property of the **layer**. On the track, two crystals in one archive would share
a history and quietly draw into each other. The crossfade path offsets its index
for the same reason.

### The rejected alternatives

| | Why not |
|---|---|
| **Host the real engine the way projectM is hosted** (D-039/D-040) | 32-bit x86 codegen. Rack-only by construction and Shield-never, which fails the "both devices" half of the request before any work starts |
| **Port the engine to portable C** | Keeps the algorithm, drops the codegen — weeks of work, and the output is a fork of somebody else's Win32 program rather than something first-party |
| **A history texture written by a blit** | Simpler to explain, costs a full-screen copy per feedback layer per frame, forever |
| **Feedback on every layer, always** | 66 MB per layer whether or not anything wants it |

### What the crystal is not, said out loud

`crystals/geiss` does not draw a waveform, and its own header says so.
`AudioFrame` carries `waveform`, but the manifest binds **scalar** fields by name
and the format has no array or texture binding — so the injected figure is driven
by the bands instead. **The warp is faithful; the thing being warped is a
stand-in.** A waveform texture uniform is the honest fix and is a much smaller
change than this one was; recording the gap here is what stops the next reader
assuming fidelity that was never claimed.

Clean-room from the description rather than from his code, which — being BSD-3 —
could have been used.

### What it unlocks, which is the actual value

Not one visualizer. Trails, accumulation, and the whole MilkDrop family of looks
become expressible as ordinary crystals. And unlike projectM, which is
Windows-only in this project, **a feedback crystal runs on both destinations** —
one extra texture read per pixel, against `duel`'s 120.97 ms on the Shield.

**Not yet measured on the device**, and that is owed before anyone calls it
Shield-ready. `[render] frame_report_seconds` is how.
