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
§9 lists **nine** items awaiting contract sign-off
([#2](https://github.com/roguen/holocron/issues/2)), and they split into two kinds.

The first seven (D-004 through D-009, plus the counters in D-005) are recorded here as
**Accepted**, because that is what the code currently does and what a reader should
assume — but each is a one-line change today and a vault-wide migration after the first
crystals ship. Those carry a **Sign-off** line.

The last two are **genuinely unresolved** and have no answer in the code at all —
O-004 and O-005 below. They were found during the sign-off review, not designed in.

M1 does not start until all nine are settled.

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
| [O-001](#o-001-the-shape-of-the-audiosink-interface) | The shape of the `AudioSink` interface | **Open** |
| [O-002](#o-002-how-m1-gets-verified-on-a-host-with-no-audio-path) | How M1 gets verified on a host with no audio path | **Open** |
| [O-003](#o-003-whether-bit-perfect-at-native-rate-survives-windows) | Whether bit-perfect at native rate survives Windows | **Open** |
| [O-004](#o-004-whether-a-band-index-has-a-fixed-meaning) | Whether a band index has a fixed meaning | **Open** |
| [O-005](#o-005-who-owns-time_seconds) | Who owns `time_seconds` | **Open** |
| [O-006](#o-006-which-opengl-version-holocron-targets) | Which OpenGL version Holocron targets | **Open** |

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

**Follow-up.** The "Planned dependencies" section of `README.md` still states the
permissive-only policy as the intent. That paragraph is stale and should be rewritten to
match D-010 the next time the README is touched.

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
- The C ABI is also what keeps the Windows door open across MSVC and clang, so the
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
uppercase extensions. On the macOS dev host `core.ignorecase` is `true` (confirmed in this
repo's local config), so the case folds and the gap is **invisible exactly where the work
happens**, corrupting files only on the primary target.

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
  cache keyed on source content must produce the same key on macOS, Linux, and Windows.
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

**Case collision.** On this macOS APFS host `core.ignorecase=true`, so a rule `/Debug/`
*also* ignores a top-level `debug/` — while Linux tracks `debug/` happily. That is a
divergence between the development host and the primary target that is invisible on the
host where the work happens.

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

**Status:** **Open** — must be settled before `AlsaSink` is written, i.e. inside M1
**Date:** 2026-08-01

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

**Cost of deciding late.** `AlsaSink`, the analysis tap placement, and the latency trim in
`gatekeeper.toml` all encode the answer. Changing it after M1 means touching the audio
path, the analysis stage, and the config schema together.

---

## O-002: How M1 gets verified on a host with no audio path

**Status:** **Open** — blocks the M1 exit criteria
**Date:** 2026-08-01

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

---

## O-003: Whether bit-perfect at native rate survives Windows

**Status:** **Open** — not blocking, but the documentation is currently overstated
**Date:** 2026-08-01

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

**Status.** Open · **Raised.** 2026-08-01 · **Tracking.** [#15](https://github.com/roguen/holocron/issues/15) · Blocks [#2](https://github.com/roguen/holocron/issues/2)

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

Option 1 is most consistent with the rest of the contract. **Revisit if** a real need for
per-room band tuning appears — but note that need is better served by a display-side
curve than by moving the analysis edges underneath the vault.

---

## O-005: Who owns `time_seconds`

**Status.** Open · **Raised.** 2026-08-01 · **Tracking.** [#16](https://github.com/roguen/holocron/issues/16) · Blocks [#2](https://github.com/roguen/holocron/issues/2)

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

---

## O-006: Which OpenGL version Holocron targets

**Status.** Open · **Raised.** 2026-08-01 · **Tracking.** [#12](https://github.com/roguen/holocron/issues/12)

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
