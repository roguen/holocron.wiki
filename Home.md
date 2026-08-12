**Holocron** is a full-screen GPU music visualization engine that is also the music player — MilkDrop's lineage, rebuilt as a single process that **is a Plex cast target**, decodes locally with FFmpeg, sends LPCM to the receiver over HDMI, and drives every visual from that same decoded stream. *(This said "browses Plex" until 2026-08-09. It was corrected in the README and `CLAUDE.md` when D-029 settled the use case and missed here: the owner picks an album in Plexamp on his phone and casts it, so Holocron is the thing he casts **to**. Building a browser would have meant building a worse version of the tool he already prefers.)* This wiki is the working space for building it. The [README](https://github.com/roguen/holocron#readme) is the front door for someone who just found the repo and wants to know what Holocron *is*; the wiki is for the person who has to build it and needs to know what was decided, what is still open, and what the target machine actually looks like.

> Vocabulary — **facet**, **crystal**, **vault**, **archive**, **gatekeeper** — is defined once in the [README's Vocabulary section](https://github.com/roguen/holocron#vocabulary) and used here without re-explaining.

---

## Current status

**`v0.6.1`. It plays, it draws, and you cast to it from the phone.** **Five**
milestones are finished — M5, M3, M4, M1, M2, M7 and M6. Only M8 remains. This line
read "Pre-M1. Nothing runs." until 2026-08-09, which had been wrong for months.

### Milestones at a glance

| | Milestone | State | Shipped as |
|---|---|---|---|
| ☑ | **M1** · Spine and audio | **DONE — 8 of 8**, closed 2026-08-10. The two criteria nobody had picked up in ten sessions: a golden-file diff for the headless analysis, and the audio callback's allocations **counted** rather than assumed. | `v0.5.0` |
| ☑ | **M2** · Crystals | **DONE — 8 of 8, two amended.** Per-uniform envelope overrides landed 2026-08-10 and the owner closed the milestone the same day. The **visual language** was his judgement, which is why it stayed open after the code was done. | `v0.6.0` |
| ☑ | **M3** · Compositor | **DONE** | `v0.3.0` |
| ☑ | **M4** · projectM | **DONE** | `v0.4.0` |
| ☑ | **M5** · Plex cast target | **DONE — all six, one amended.** D-044: the art cache stays in memory, because the NAS answers a repeat sleeve in **1 ms** and already keeps on disk what this was asking Holocron to copy. | `v0.2.0` |
| ☑ | **M6** · On-screen UI | **DONE — 4 of 4, one amended.** Closed 2026-08-10 by the owner **on the projector** — the card, the lyric line and the colophon all read from the couch. The first time anything from `v0.3.0` to `v0.7.0` had been seen in the room it was built for. Criterion 1 was amended the same day (**D-045**: the phone IS the control surface). | `v0.8.0` |
| ☑ | **M7** · eISCP receiver hook | **DONE — 3 of 3.** Closed 2026-08-10, the day the receiver went on the network. The herald drove a real ONKYO TX-RZ720: `SLI11 → SLI05`, `LMD80 → LMD01`, 3 commands sent and 0 failed. It was **found in Dolby PLII Movie**, which is the milestone's premise observed rather than assumed. **D-048.** | `v0.7.0` |
| ☐ | **M8** · Android TV | **in official scope, two unknowns settled.** **D-046**: author at `#version 300 es` and one source compiles on both platforms. **D-047**: the float layers port — `GL_RGBA16F` is colour-renderable *and required-renderable* in ES 3.2 core, read out of the spec table and measured on two real ES drivers. The Shield is in the rack at `192.168.68.38`, on the receiver's STRM BOX input. The real work is ~41 DSA call sites, which ES has at no version. | — |

**M1 closed on 2026-08-10** and was, until then, the oldest open milestone — three
later ones had finished first. Its last two criteria had sat untouched for ten
sessions because neither blocked anything, which is the whole lesson: a criterion
that protects something already working has no natural moment at which anyone
picks it up. [[Roadmap]] has what each took.

**The minor version counts milestones FINISHED, not milestone numbers** — `v0.2.0`
is M5, taken out of order on purpose (D-029).

| | |
|---|---|
| **Contract** | `AudioFrame` is **signed off** (2026-08-01). All nine [§9](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-decisions-taken-at-sign-off) items are settled. Fields may still be added; existing meanings may not change. |
| **Target** | **Windows 10 Pro**, x86-64, Radeon RX 6800, in the theater rack. See D-022. Linux is CI only. |
| **Build system** | **CMake + Ninja + MSVC, vcpkg manifest mode** (D-023). `cmake --preset windows`. |
| **Analysis** | **Complete.** Every `AudioFrame` field is populated and tested — spectrum, bands, levels, stereo, spectral descriptors, rhythm, loudness. Tempo no longer locks onto an octave of the true value, and `bpm_confidence` is now scaled by how much evidence supports it (#46). |
| **Decode** | FFmpeg behind `Decoder` (native rate) + `Resampler` (48 kHz tap), kept as separate types so the bit-perfect output promise cannot be broken by accident. |
| **Publication** | `TripleBuffer` — lock-free SPSC, verified tear-free over 200k frames under real thread contention. Answers *"newest frame"*, which is the right question only when there is no clock to place anything against. |
| **Tap placement** | `FrameHistory` — bounded history selectable **by position**, so the frame on screen is the one the speakers are producing. **51 ms of correction measured** against newest-wins (#53). |
| **PCM handoff** | `PcmRing` — lock-free SPSC ring from the decode thread to the audio callback. Lossless and ordered, which is the *opposite* of `TripleBuffer`'s job: a dropped buffer there is a skipped frame, here it is a click. |
| **Sink** | `WasapiSink` — **exclusive mode verified bit-perfect on the rack**: 160 frames per period (~3.6 ms), zero dropouts, a real `IAudioClock`. Shared mode as fallback. `SdlSink` behind it, exercised headless on both CI platforms through SDL's dummy driver. The backend is chosen **at runtime through the interface**, which is the first time the abstraction from #1 has been used rather than justified. |
| **Render** | `Window` — OpenGL **4.5 core** with `KHR_debug` — and `DebugFacet`, drawing every `AudioFrame` field as bars and markers. |
| **Tests** | **553 cases on Windows, 554 on Linux, green on both.** Catch2 v3 + CTest. *(This row said 173 until 2026-08-10 and 492 until 2026-08-11; it has now been stale twice, so check it against `ctest` rather than reading it.)* |
| **Licensing** | [THIRD-PARTY-NOTICES.md](https://github.com/roguen/holocron/blob/main/THIRD-PARTY-NOTICES.md) records every linked library, its licence, and **how it is linked** — FFmpeg, SDL3 and libebur128 ship as DLLs on Windows, which is what satisfies the LGPL relinking obligation. Copyright is held by Roguen Keller personally (D-025). |
| **Runtime** | `holocron` — **it plays audio and it draws.** Verified on the rack: GL 4.5 core on the RX 6800, WASAPI exclusive at 160 frames per period, bit-perfect, zero silence padded across a real track. `holocron-analyze` remains the offline harness. |
| **Sync** | **`--trim-ms` measures −30 on the rack** (2026-08-10 at 4K 60 Hz 8-bit; bracketed 0 to −50, midpoint −25, taken as −30, so ±25 ms). It was −90 until the projector evening changed the link from 4K 29 Hz — **the refresh rate is part of the rack**. Negative because the BenQ TK800 is slower than the audio path. A **difference, not a latency** (`trim = audio latency after the device clock − display latency`), so it belongs to the whole rack. Procedure in `docs/calibrating-sync.md`; **five instruments were wrong before this one** — see [[Decision-Log]] D-028. |
| **Lead budget** | A negative trim asks for a frame *ahead* of the playback point, bounded by how far the decoder has run ahead. That was `period_frames * 16` — about 58 ms in exclusive mode — and was the ceiling a trim sweep kept hitting. Now sized in **time** (`audio.lead_ms`, default 250); periods were the wrong unit, since exclusive gives 160 frames and shared ~441. |
| **CI** | Green on `main`. **Four required checks, including a build and test on both platforms.** Windows went from ~23 min to ~2 after #50. |
| **Crystals** | **M2's plumbing is complete.** A crystal is `<stem>.frag` + `<stem>.toml`; the manifest binds uniforms to `AudioFrame` fields **by name**, validated at load. **Hot reload** — saving either file rebuilds it in place, a failed compile leaves the running crystal on screen, and `u_time` carries across. **The vault** — `--vault DIR` loads a directory and the arrow keys move through it, ordered by manifest name because `directory_iterator` order differs between platforms. **Per-uniform envelope overrides** as of `v0.5.1`: a binding may be a table, `{ bind = "spectral_centroid", attack = 0.05, decay = 0.25 }`, stepped on analysis hops rather than drawn frames so it means the same on any display. What remains is not plumbing: the **visual language** is undecided and is the owner's call. |
| **Config** | `gatekeeper.toml` is read for the keys the player acts on — backend, `trim_ms`, window size, vsync, GL debug, vault path. Flags beat the file, the file beats the defaults. An unrecognised key is ignored in silence; a **live** key holding a bad value is fatal, because silently falling back would discard a measured trim with no diagnostic. |
| **Performance** | **THE SHIELD DOES NOT HOLD ITS FRAME BUDGET, measured 2026-08-11** (**D-065**, issue 288). At 1920×1080 with vsync off: `pulse` 5.56 ms, `drift` **14.59 ms**, `duel` **120.97 ms (8.3 fps)**, `storm` **135.61 ms (7.4 fps)**. `drift` is the CHEAPEST crystal and sits at **87% of a 16.7 ms budget** with a worst frame of 28.41 — it misses frames now. `duel` takes **23,859 ms to compile** there against 35 ms on the rack, on the render thread; that 24-second freeze is what was reported as sluggish switching, and the first diagnosis quoted crossfade timings, which begin *after* the build. The instrument had to be built first: every render figure in this project came from `--frames N`, which is argv-only and therefore unrunnable on Android — `[render] frame_report_seconds` replaces it. **4K is closed on this measurement** (283): no headroom. |
| **Version** | **`v0.9.1` tagged, and THE SHIELD HAS BEEN CAST TO FROM PLEXAMP** (2026-08-11) — the real thing from the phone rather than a synthetic `playMedia` posted from the rack, and it broke on the first attempt. Handing over a queue Plexamp ALREADY OWNS sends `playMedia` with a `containerKey` and **no `createPlayQueue`**; the handler resolved the track and ignored the queue, so the wrong song played, the phone polled 339 times without drawing its controls, and it stopped at `0 of 0 in the queue`. **One missing call, three symptoms** (280), fixed and **confirmed by a cast** — all four timeline identifiers populated and the queue walked to track four. `v0.9.1` also gives every measured value a committed record and a CI check (265, **D-064**), which found a twelfth stale document on its first run; and corrects three documents that said the Shield rendered at 4K — **nothing ever has** (283), the ROM caps the framebuffer at 1920×1080 and the box has been up 18 days, so there was no window in which it was true. D-049 repeated on a second box. **`v0.9.0`: the Android app can be PROVISIONED** — it keeps playing and stays controllable while backgrounded (**D-062**), holds a `MulticastLock`, ships its vault inside the APK, and has config keys for the switches that had only flags (242). **`v0.8.8`, and THE SHIELD HAS BEEN CAST TO** (2026-08-11) — a FLAC over HTTPS from the NAS, playing in real time, the crystal driven by it. The token is not portable between devices (**D-059**): `--link` was run on the rack carrying the Shield's identifier. **`v0.8.8`** `v0.8.8` makes the Companion port bind honestly, report the real reason when it cannot, and **move rather than lose the control surface** (issue 247, **D-058**) — and the filed diagnosis was wrong: nothing on the Shield holds 32500. It also fixes a live Windows bug, where cpp-httplib's default socket options let a **second** Holocron bind the same port and be deaf while reporting success. `v0.8.7` remembers the machine identifier instead of asking somebody to paste it (issue 248, **D-057**). `v0.8.6` gives FFmpeg TLS where schannel does not exist and makes the Plex account path portable (issues 239 and 241). `v0.8.5` is **Holocron running on the Shield** -- an Android application, a crystal on screen and the licence panel legible (**D-056**). `v0.8.4` is M8's platform layer (**D-053**, **D-054**) plus the ES header the render half still needed (issue 237, **D-055**) — a patch, because M8 is not finished. `v0.8.3` is the phone's volume slider reaching the receiver (issue 126, **D-052**) — built, released, and **not yet confirmed on the amplifier**, which is why that issue is still open. `v0.8.1` is the hot vault (issue 214, **D-050**) and `v0.8.2` is M8's DSA port plus issue 199 (**D-051**); both are patches because no milestone completed. `v0.8.0` is M6, the seventh milestone this project has finished; `v0.7.0` was M7, the sixth; `v0.6.0` was M2, the fifth, and `v0.5.0` was M1, the fourth. `v0.2.0` was M5, `v0.3.0` was M3 and `v0.4.0` was M4; the minor number counts milestones *finished* rather than milestone numbers, because M5 was taken out of order (D-029). Note that two-digit patch components sort *after* single digits only under version ordering, not string ordering. `main` is **protected**; work flows through `development`. See [[Working-Agreement]]. |
| **projectM** | **M4 IS DONE (`v0.4.0`).** MilkDrop presets through libprojectM 4.1.7, which is **neither linked nor shipped** — opened at runtime through its C API, 39 entry points resolved by name, no header in the tree and no vcpkg dependency (D-039). A machine without it runs one vault entry short, and that path is exercised on every CI run. projectM is a vault entry the arrow keys reach and a layer source an archive can name beside a crystal. It renders into the back buffer and is blitted into its layer, because `projectm_opengl_render_frame` binds framebuffer 0 itself (D-040) — **0.19 ms at 4K**. Audio comes from `AudioFrame::waveform` rather than a second PCM tap, so it shares the clock with every crystal (D-041). |
| **Compositor** | **M3 IS DONE (`v0.3.0`).** All seven exit criteria, every figure measured on the rack. `GL_RGBA16F` layers owned by the `Compositor` rather than the facets (D-036), **0.06 ms per frame at 4K**. Seven blend modes. **Archives** — a saved facet stack with opacity bindable to an `AudioFrame` field. Crossfade on switch and auto-advance on the track. `[render] scale` decouples internal resolution (`duel` at 4K: 3.72 → 1.89 → 1.08 ms). A final pass with grain, vignette, safe-area mask and **bloom**, which is what the float layers were chosen for and costs 70 µs. |
| **Plex** | **Casting works end to end.** Pick an album in Plexamp, cast it, and it plays — bit-perfect, auto-advancing through the queue, with pause, skip both ways, `skipTo`, seeking, a live progress bar, and the visuals coloured from the album art. Four things are needed to appear in a cast list and GDM is only the first (D-031). |
| **Track context** | `TrackContext` is populated: title, artist, album, transport, the album art as an sRGB texture, and a **palette** — five swatches, a primary and a contrast accent, in linear RGB, supplied to every crystal without a manifest entry (D-032). |
| **Repo** | A build, an analysis library, a decoder, a sink, a renderer, two executables, and a test suite. |

**What CI actually proves.** Four required checks. The two hygiene-and-contract jobs run on Linux on purpose — the bug classes they catch are invisible on the Windows target's case-insensitive filesystem, and Linux is a free second compiler. **The build-and-test job now runs on both Windows and Linux**, closing the gap where CI tested the canary and nothing tested what ships. `audio_frame.hpp` and `track_context.hpp` compile under both `g++` and `clang++` at `-std=c++20 -Wall -Wextra -Werror`, `audio_frame.hpp` with no third-party include path at all; `AudioFrame` is trivially copyable, standard-layout, and exactly 10768 bytes, so an accidental field addition fails the build instead of silently changing the ABI. Repo hygiene checks line-ending normalization, case-colliding paths, stray CRLF, and that no `gatekeeper.toml` is ever committed. None of this proves anything *works* — only that the contract is well-formed and the tree is portable.

**Everything from here to the end of this section is a snapshot of M1, kept as a
record.** It was the front page when M1 was the whole project; seven milestones
have finished since. Read the table above for what is true now.

**What blocked M1. Nothing.** All four blockers cleared on 2026-08-01: the contract signed off (#2), OpenGL 4.5 core (#12), MSVC + CMake + Ninja + vcpkg (#13), and `AudioSink` settled as a **pull/callback** interface (#1) — a correlated (frame-position, timestamp) pair instead of a scalar latency, and an error enum instead of `bool` from `open()`. See [[Decision-Log]] O-001.

**What was built by the end of M1.** A CMake + vcpkg build, a Catch2 suite of **173 cases** green on both platforms — the suite is **548 on Windows and 549 on Linux** now — **the complete analysis stage** — interleaved PCM in, `AudioFrame` out, at a fixed 93.75 Hz — the FFmpeg decoder and resampler behind it, two lock-free structures (`TripleBuffer` publishing to the render thread, `PcmRing` feeding the audio callback), `SdlSink` behind the `AudioSink` interface, an OpenGL 4.5 core window with a debug facet that draws every field, and two executables: `holocron`, which plays a file and draws it, and `holocron-analyze`, the offline harness.

**M1's spine is complete.** It decodes, analyses, plays bit-perfect through the mixer-bypassed path, draws every field, and draws the frame the speakers are producing rather than the newest one the decoder has reached.

**What was not built at that point.** No compositor, no projectM, no Plex, no UI, no eISCP. **All five are finished now** — M3 at `v0.3.0`, M4 at `v0.4.0`, M5 at `v0.2.0`, M6 at `v0.8.0`, M7 at `v0.7.0` — and so is M2, whose real exit criterion was the visual language rather than any remaining plumbing. Only M8 is open.

**The trim is no longer a declaration.** `--trim-ms` measures **−30** on this rack, in `gatekeeper.toml`, negative because the projector is slower than the audio path. It read **−90** when this paragraph was written, and three independent estimates agreed on that — a click-track bracket at −92.5, a music sweep at −85, and arithmetic predicting ≈ −88. Then the projector evening moved the link from 4K 29 Hz 10-bit to 4K 60 Hz 8-bit and it was re-measured to −30. **Both numbers were right for the rack they were measured on**, which is the point: it is a property of the whole chain, and the refresh rate is part of the chain.

Getting there took **five instruments**, each wrong in a different way, and the lesson generalises well past this one number: **a measurement is only as good as the thing it is judged against.** A curve on an envelope timed a fade rather than an edge and biased it positive; a six-fold rotation had no alignable moment and produced a figure requiring negative audio latency; `beat_phase` varies by over 100 ms between tracks; a `bass_norm` kick gate was anti-correlated with kicks; and a one-frame boolean was dropped by the render loop in unpredictable bursts. Five failures, none of them in the quantity being measured. See [[Decision-Log]] D-028, issue #94, and `docs/calibrating-sync.md`.

The analysis numbers are **verified rather than asserted**, which is the argument O-002 makes. A tone at bin 43's centre lands in bin 43; a full-scale sine reads exactly 1.0; silence produces zeros and auto-gain does *not* amplify it to full scale. And pushing one sample at a time produces frames identical to pushing a whole buffer — without that, a dumped fixture is not reproducible and golden-file comparison is meaningless.

One of those tests earned its place immediately: it found that §3's claim about `kFftSize = 4096` was wrong by one band. The real figure is bands 0–3, and **band 3 clears the threshold by 0.011% of a bin** — the boundary sits almost exactly on a band edge, so the count was never stable. Corrected, and both the count and the margin are now pinned.

**The analysis half of M1 is done.** Every `AudioFrame` field is populated — onset detection, tempo, beat and bar phase, and ITU-R BS.1770-4 loudness via libebur128. §8's rule that a crystal reads from `AudioFrame` and nothing else only means something once no field is a stub, and that is now true.

Two behaviours to know before meeting them as apparent bugs: **`loudness_short` reads −70 for the first three seconds** of any track, because a 3-second window has nothing to report before three seconds; and **`bpm` holds its last good value when confidence is low** rather than jumping around.

**What is still missing** is the audio *device* and the renderer: no real `AudioSink` backend, no window, no GL context, no debug facet. Nothing plays audio and nothing draws.

The offline harness is the thing to reach for meanwhile — point `holocron-analyze` at a real file and read the summary or the per-frame CSV. **Both bugs in #44 were found that way and by nothing else**, because the unit tests all asserted on steady state and never looked at how a track begins.

---

## Pages

| Page | What it's for |
|---|---|
| **Home** | This page. Status board and routing. Start here, leave quickly. |
| [[Working-Agreement]] | How work gets done: what counts as done, branch and commit conventions, what CI is expected to catch, and when a decision has to be written down rather than just made. |
| [[Time-Log]] | What was worked on, when, and for how long. Append-only, no editorializing. |
| [[Decision-Log]] | Every decision that closed — with the alternative rejected and the reason. Reversals get a new entry; the old one stays. |
| [[Roadmap]] | M1–M7 past the README's one-liners: exit criteria per milestone, and what each one assumes the previous one delivered. |
| [[Theater-and-Signal-Chain]] | The physical target — the rack, the TX-RZ720, HDMI LPCM to the receiver and Monitor Out to the projector, the NAS — and why local decode is the only path that works there. |
| [[Preset-Packs]] | MilkDrop preset licensing, why nothing is vendored, how to point `gatekeeper.toml` at your own copy, and the Shadertoy CC BY-NC-SA trap for ported crystals. |

---

## Where things live

| Place | Holds | Versioned with the code? |
|---|---|---|
| [`README.md`](https://github.com/roguen/holocron#readme) | The front door. What Holocron is, why it is the player, vocabulary, roadmap at a glance, licensing. Written for a stranger. | Yes |
| [`docs/`](https://github.com/roguen/holocron/tree/main/docs) | **Normative specs.** Field units, ranges, threading model, interface contracts — the things that make code wrong if you get them wrong. | **Yes** |
| **This wiki** | **Living project material.** Decisions, time, plans, environment notes. | **No** |
| [Issues](https://github.com/roguen/holocron/issues) | Discrete open work and open questions — one thread per argument, with a resolution to close against. | n/a |

The line between `docs/` and the wiki is **normative vs. living**. A spec in `docs/` describes the code in the *same commit*: it branches with a change, gets reviewed in the same pull request, and a tag pins the version of the spec that matches that build. Asking "what did `AudioFrame` guarantee at v0.3?" is a real question with a real answer, and only `docs/` can answer it. The wiki is a separate git repository with no branches and no tags — it always reflects *now*, and that is a feature: it can be corrected without a PR, and there is no meaningful "the Decision-Log as of v0.3". If getting it wrong breaks the program, it is a spec. If it is about the project rather than the program, it belongs here.

---

## Links

- **Repo** — <https://github.com/roguen/holocron> (GPL-3.0-or-later)
- **Issues** — <https://github.com/roguen/holocron/issues>
- **The `AudioFrame` contract** — [`include/holocron/audio_frame.hpp`](https://github.com/roguen/holocron/blob/main/include/holocron/audio_frame.hpp) · [`include/holocron/track_context.hpp`](https://github.com/roguen/holocron/blob/main/include/holocron/track_context.hpp)
- **The reasoning behind it** — [`docs/audio-frame.md`](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md), and the [signed-off §9 decisions](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-decisions-taken-at-sign-off)
