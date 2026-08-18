**Holocron** is a full-screen GPU music visualization engine that is also the music player — MilkDrop's lineage, rebuilt as a single process that **is a Plex cast target**, decodes locally with FFmpeg, sends LPCM to the receiver over HDMI, and drives every visual from that same decoded stream. *(This said "browses Plex" until 2026-08-09. It was corrected in the README and `CLAUDE.md` when D-029 settled the use case and missed here: the owner picks an album in Plexamp on his phone and casts it, so Holocron is the thing he casts **to**. Building a browser would have meant building a worse version of the tool he already prefers.)* This wiki is the working space for building it. The [README](https://github.com/roguen/holocron#readme) is the front door for someone who just found the repo and wants to know what Holocron *is*; the wiki is for the person who has to build it and needs to know what was decided, what is still open, and what the target machine actually looks like.

> Vocabulary — **facet**, **crystal**, **vault**, **archive**, **gatekeeper** — is defined once in the [README's Vocabulary section](https://github.com/roguen/holocron#vocabulary) and used here without re-explaining.

---

## Current status

**`v1.0.8`. ALL EIGHT MILESTONES ARE FINISHED.** It plays, it draws, and you cast
to it from the phone — on the PC **and** on the Shield. M8 closed 2026-08-12 when
`trim_ms` was measured on the Shield's own chain, and `1.0.0` was taken the same
day because the same build did the whole job on both destinations.

**`v1.0.7` removes the limit that kept the MilkDrop family of looks out of the
crystal format: a crystal may now sample the frame it drew last.** `feedback =
true` in a manifest gives the shader `u_feedback` and `u_has_feedback`, so trails
and accumulation are expressible without writing any C++ ([D-079](Decision-Log#d-079-a-crystal-may-sample-its-own-previous-frame-and-geiss-is-why)).
`crystals/geiss` is the first user — and it is a **reimplementation of Ryan
Geiss's own description of his 1998 screensaver, not a port of his code**, because
the original engine is a runtime x86 code generator that cannot execute on either
destination. Every hard thing in that repository exists to make one bilinear
sample fast on a Pentium; here that sample is `texture()` with `GL_LINEAR`.

**`v1.0.4` made the Shield stay castable when Holocron is not running, and
`v1.0.5` made a cast to it actually play.** Plex discovery and the Companion
port now live in an Android service with a lifecycle of its own, so closing the
app no longer takes the theater off the network — and a power-cycled box puts
itself back on it. Confirmed by rebooting the real Shield and touching nothing
afterwards: the launcher came up, no Activity ever started, and the port was
already answering.

**And a cast to a theater that is not running at all now brings it up and plays.**
Confirmed on a **real Plexamp cast** to a rebooted, sleeping Shield: music, the
picture, a moving progress bar and the phone's volume driving the receiver — on
the *first* cast. The service takes the command, parks it, wakes the box and
starts the player, which collects it and plays. That is the cold case closed
([#333](https://github.com/roguen/holocron/issues/333),
[#338](https://github.com/roguen/holocron/issues/338)).

**It is worth knowing that it takes about half a minute.** Cold-starting means
loading a 147 MB library, SDL and GL, and there is no way round that today. The
phone shows the track as *buffering* throughout rather than appearing dead, which
is what makes the wait legible — and getting that wrong was a real bug
([#361](https://github.com/roguen/holocron/issues/361)): for one release the
first cold cast played with the phone never following it, no progress bar and no
volume, because the service told the controller nothing was playing while the
player started.

It costs one thing per device: **"Display over other apps" has to be on for
Holocron.** Android refuses to let an app raise a screen from the background
otherwise, and being a foreground service is not an exemption — measured both
ways, by turning it off and watching the launch abort. With it off the failure
takes the worst possible shape: the theater lights up and nothing plays. See
**D-077**.

A force-stop is permanently out of scope — Android switches a force-stopped app's
services off until somebody opens it again (**D-076**, measured rather than
assumed).

<!-- measured: palette_black.before -->
<!-- measured: palette_black.after -->
**`v1.0.3` stopped the palette calling bright records black, and made a cast to a
sleeping Shield turn the television on.** The weighting that picks a sleeve's
dominant colour had a floor on its lightness term, and that floor was quietly a
share of the vote rather than a guard against a degenerate image — so a black
border only had to be about twice as populous as the subject inside it to win.
Over eighteen real covers the dominant colour came back effectively black on
**12 of 18**, *Abbey Road* among them; now **4 of 18**, and those four are records
that really are almost entirely dark (**D-074**).

The Shield half was mostly already working — with the display off it keeps its
socket and answers the cast — and what was missing was only that nothing asked the
screen to come on. **D-075** records the part that is not guessable: the wake
cannot be done from the render thread, because SDL parks it while the Activity is
paused, so it is called from the Companion server's threads instead.

<!-- measured: artwork_png.count -->
<!-- measured: artwork_png.rate -->
**`v1.0.2` is the first release CI built and signed**, and it fixes album art on
**157 of 2,450** covers — **6.4%** of a real library, and 28.2% of the AudioBooks
section. Plex's photo transcoder does not transcode: it resizes and hands back
whatever format the sleeve was stored in, labelled `image/jpeg` either way, so a
PNG cover arrived undecodable and took the album's palette with it. One URL
parameter fixed it, not zlib. Issue 281 was split once one of its two faults was
diagnosed, and the packaging work found three defects each invisible until the
exact circumstance it was gated behind occurred (**D-073**).

**`v1.0.1` carried the volume units fix (D-068), the cast-volume query (#319), and
volume forwarding brought to the Shield, which had none.** It was also the first
release whose artifacts were checked *before* publication rather than after — a
preflight found the Windows zip had always been a **Debug** build, importing the
non-redistributable debug CRT and unable to launch on a machine without Visual
Studio, and that the APK carried **no licence text at all**. Both fixed there, and
**`v1.0.0`'s broken zip has since been deleted** from that release with a note
saying why. `v1.0.2` makes the debug-CRT check a build failure rather than a thing
somebody has to remember.

**The current phase is refinement, not construction.** Nothing on the list below
is a milestone; what is left is the issue list, and `1.0.0` never claimed that was
empty.

**There are two destinations now, and they are two tiers rather than one target
converging** (**D-066**, 2026-08-12). The PC is the reference — 4K, every crystal,
bit-perfect. The Shield is the convenience tier — 1080p, the cheaper crystals,
48 kHz 16-bit — at about 10 W with the desktop off. The gap is measured and does
not close: 20× on memory bandwidth, a ROM that caps the framebuffer, and an audio
policy with no bit-perfect path. The two therefore announce **`Theater PC`** and
**`Theater Shield`** while both keep the `Holocron` product identity, and
**standing rule 5** now requires every release to be published for and deployed to
both.

> **This status line has been badly wrong twice.** It read "Pre-M1. Nothing runs."
> until 2026-08-09, months after the spine worked, and it said "seven milestones,
> only M8 remains" while the version row two tables down already said `v1.0.0`.
> Check it against [[Roadmap]] and the repo before trusting it.

### Milestones at a glance

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.shield -->
| | Milestone | State | Shipped as |
|---|---|---|---|
| ☑ | **M1** · Spine and audio | **DONE — 8 of 8**, closed 2026-08-10. The two criteria nobody had picked up in ten sessions: a golden-file diff for the headless analysis, and the audio callback's allocations **counted** rather than assumed. | `v0.5.0` |
| ☑ | **M2** · Crystals | **DONE — 8 of 8, two amended.** Per-uniform envelope overrides landed 2026-08-10 and the owner closed the milestone the same day. The **visual language** was his judgement, which is why it stayed open after the code was done. | `v0.6.0` |
| ☑ | **M3** · Compositor | **DONE** | `v0.3.0` |
| ☑ | **M4** · projectM | **DONE** | `v0.4.0` |
| ☑ | **M5** · Plex cast target | **DONE — all six, one amended.** D-044: the art cache stays in memory, because the NAS answers a repeat sleeve in **1 ms** and already keeps on disk what this was asking Holocron to copy. | `v0.2.0` |
| ☑ | **M6** · On-screen UI | **DONE — 4 of 4, one amended.** Closed 2026-08-10 by the owner **on the projector** — the card, the lyric line and the colophon all read from the couch. Criterion 1 was amended the same day (**D-045**: the phone IS the control surface). | `v0.8.0` |
| ☑ | **M7** · eISCP receiver hook | **DONE — 3 of 3.** Closed 2026-08-10, the day the receiver went on the network. The herald drove a real ONKYO TX-RZ720: `SLI11 → SLI05`, `LMD80 → LMD01`, 3 commands sent and 0 failed. It was **found in Dolby PLII Movie**, which is the milestone's premise observed rather than assumed. **D-048.** | `v0.7.0` |
| ☑ | **M8** · Android TV | **DONE, closed 2026-08-12 on the owner's word.** Rendering, platform layer, packaging and provisioning all landed first; the audio criterion closed last, when `trim_ms` was measured on the Shield's own chain at **+260 ms** against the rack's −30 (issue 278). One finding worth carrying forward rather than filing away: the Shield does not hold its frame budget at 1080p on the heavier crystals, mitigated by a per-crystal render scale rather than made cheap (D-065, D-066, issue 288). See [[Roadmap]]. | `v1.0.0` |

**M1 closed on 2026-08-10** and was, until then, the oldest open milestone — three
later ones had finished first. Its last two criteria had sat untouched for ten
sessions because neither blocked anything, which is the whole lesson: a criterion
that protects something already working has no natural moment at which anyone
picks it up. [[Roadmap]] has what each took.

**The minor version counts milestones FINISHED, not milestone numbers** — one per
completed milestone, in the order they finish, not the milestone's own number.
`v0.2.0` is M5, taken out of order on purpose (D-029). Full rule in
[[Working-Agreement]] §4; not restated below.

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.rack@2026-08-04 -->
<!-- measured: trim_ms.shield -->
| | |
|---|---|
| **Contract** | `AudioFrame` is **signed off** (2026-08-01). All nine [§9](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-decisions-taken-at-sign-off) items are settled. Fields may still be added; existing meanings may not change. |
| **Destinations** | **Two, both first-class** (standing rule 5). The rack — **Windows 10 Pro**, x86-64, Radeon RX 6800 (D-022) — is the reference tier and the build and test target. The **NVIDIA Shield** Android TV Pro is the convenience tier (D-066). Linux is CI only and is not a destination. |
| **Build system** | **CMake + Ninja + MSVC, vcpkg manifest mode** (D-023). `cmake --preset windows`. |
| **Analysis** | **Complete.** Every `AudioFrame` field is populated and tested — spectrum, bands, levels, stereo, spectral descriptors, rhythm, loudness. Tempo no longer locks onto an octave of the true value, and `bpm_confidence` is now scaled by how much evidence supports it (#46). |
| **Decode** | FFmpeg behind `Decoder` (native rate) + `Resampler` (48 kHz tap), kept as separate types so the bit-perfect output promise cannot be broken by accident. |
| **Publication** | `TripleBuffer` — lock-free SPSC, verified tear-free over 200k frames under real thread contention. Answers *"newest frame"*, which is the right question only when there is no clock to place anything against. |
| **Tap placement** | `FrameHistory` — bounded history selectable **by position**, so the frame on screen is the one the speakers are producing. **51 ms of correction measured** against newest-wins (#53). |
| **PCM handoff** | `PcmRing` — lock-free SPSC ring from the decode thread to the audio callback. Lossless and ordered, which is the *opposite* of `TripleBuffer`'s job: a dropped buffer there is a skipped frame, here it is a click. |
| **Sink** | `WasapiSink` — **exclusive mode verified bit-perfect on the rack**: 160 frames per period (~3.6 ms), zero dropouts, a real `IAudioClock`. Shared mode as fallback. `SdlSink` behind it, exercised headless on both CI platforms through SDL's dummy driver. The backend is chosen **at runtime through the interface**, which is the first time the abstraction from #1 has been used rather than justified. |
| **Render** | `Window` — OpenGL **4.5 core** with `KHR_debug` on the desktop, **ES 3.2** on Tegra from the same shaders — and `DebugFacet`, drawing every `AudioFrame` field as bars and markers. The DSA port covered 43 call sites and left one bind-based path (D-051); Android takes the NDK's own `<GLES3/gl32.h>` rather than a generated loader, because glad would have produced a desktop loader that compiled perfectly and was null at runtime (D-055). |
| **Tests** | **600 cases on Windows, 601 on Linux, green on both.** Catch2 v3 + CTest. Counted 2026-08-12 from a live `ctest` run and from the Linux CI log of the merged run, not carried forward. *(This row has gone stale three times, and was corrected twice in one day — verify against a real run rather than trusting the number.)* |
| **Licensing** | [THIRD-PARTY-NOTICES.md](https://github.com/roguen/holocron/blob/main/THIRD-PARTY-NOTICES.md) records every linked library, its licence, and **how it is linked** — FFmpeg, SDL3 and libebur128 ship as DLLs on Windows, which is what satisfies the LGPL relinking obligation. Copyright is held by Roguen Keller personally (D-025). |
| **Runtime** | `holocron` — **it plays audio and it draws.** Verified on the rack: GL 4.5 core on the RX 6800, WASAPI exclusive at 160 frames per period, bit-perfect, zero silence padded across a real track. `holocron-analyze` remains the offline harness. |
| **Sync** | **`--trim-ms` measures −30 on the rack** (2026-08-10 at 4K 60 Hz 8-bit; bracketed 0 to −50, midpoint −25, taken as −30, so ±25 ms). It was −90 until the projector evening changed the link from 4K 29 Hz — **the refresh rate is part of the rack**. Negative because the BenQ TK800 is slower than the audio path. A **difference, not a latency** (`trim = audio latency after the device clock − display latency`), so it belongs to the whole rack. Procedure in `docs/calibrating-sync.md`; **five instruments were wrong before this one** — see [[Decision-Log]] D-028. |
| **Lead budget** | A negative trim asks for a frame *ahead* of the playback point, bounded by how far the decoder has run ahead. That was `period_frames * 16` — about 58 ms in exclusive mode — and was the ceiling a trim sweep kept hitting. Now sized in **time** (`audio.lead_ms`, default 250); periods were the wrong unit, since exclusive gives 160 frames and shared ~441. |
| **CI** | Green on `main`. **Four required checks, including a build and test on both platforms.** Windows went from ~23 min to ~2 after #50. |
| **Crystals** | **M2 is DONE.** A crystal is `<stem>.frag` + `<stem>.toml`; the manifest binds uniforms to `AudioFrame` fields **by name**, validated at load. **Hot reload** — saving either file rebuilds it in place, a failed compile leaves the running crystal on screen, and `u_time` carries across. **The vault** — `--vault DIR` loads a directory and the arrow keys move through it, ordered by manifest name because `directory_iterator` order differs between platforms. **Per-uniform envelope overrides**: a binding may be a table, `{ bind = "spectral_centroid", attack = 0.05, decay = 0.25 }`, stepped on analysis hops rather than drawn frames so it means the same on any display. The last open question, the **visual language**, was the owner's judgement — he closed the milestone once he'd seen it. |
| **Config** | `gatekeeper.toml` is read for the keys the player acts on — backend, `trim_ms`, window size, vsync, GL debug, vault path. Flags beat the file, the file beats the defaults. An unrecognised key is ignored in silence; a **live** key holding a bad value is fatal, because silently falling back would discard a measured trim with no diagnostic. |
| **Performance** | **The Shield does not hold its 16.7 ms frame budget**, measured 2026-08-11 at 1920×1080 with vsync off: `drift` 14.59 ms (87% of budget, worst frame 28.41 — it misses frames), `duel` 120.97 ms (8.3 fps), `storm` 135.61 ms (7.4 fps), and `pulse` comfortably inside it. **`geiss` was added to that list 2026-08-18** and holds the budget at full scale with about 3x margin — the feedback buffer costs it roughly 3 ms over `pulse` measured back to back, which is one extra 1080p `RGBA16F` surface read once per frame. Figures and the one unresolved disagreement are in `docs/measurements.toml`. `duel` also takes ~23.9 s to compile there (35 ms on the rack) on the render thread, which is what read as sluggish crystal switching. **4K is closed on this measurement** — no headroom for four times the pixels. See D-065, issue 288. |
| **Version** | **`v1.0.8`, 2026-08-18** — a patch. A cast to a player whose Activity is BACKGROUNDED now brings the picture back (#382): the music played and the Android TV launcher stayed on screen, because #333's cold-cast path handles *no Activity at all* and this is the case where one already exists. Reproducible with one keypress — launch, HOME, cast — and verified on the real Shield against the published APK. Previously **`v1.0.7`, 2026-08-18** — a patch; all eight milestones were already finished. It carries feedback buffers, so a crystal can sample the frame it drew last (**D-079**, #373), `crystals/geiss` as their first user, a timeout on every CI job (#374), and `storm` out of the Shield's vault (#288's first half). **Deployed to both destinations**, and `geiss` measured on the Shield rather than assumed. *(This row read `v1.0.1` until 2026-08-18 and was six releases stale.)* Below is what `v1.0.0` meant and it still stands: **`v1.0.0`, 2026-08-12. ALL EIGHT MILESTONES ARE FINISHED, and the thing does what the front page says it does.** M8 closed when `trim_ms` was measured on the Shield's own chain — **+260 ms**, against the rack's **−30**. It does not port and it CHANGES SIGN, because `played_us` comes from SDL's frame counter and that sits above AudioFlinger's own buffering: the sound arrives later than the clock claims and the picture reads as early. `docs/shield.md` had predicted the opposite, and the display half of its argument was right while the audio half was wrong (issue 278). **`1.0.0` had been reserved from the start** for "the first build that plays music and renders end to end, not for finishing any particular milestone" — and the same build now does that on BOTH destinations, each cast to from Plexamp on the phone. The milestone count said `v0.10.0`; the criterion said 1.0, and the criterion won. **It does not claim an empty issue list** — `duel` and `storm` are mitigated by a render scale rather than made cheap (288), the player can still invent an identity if launched from the wrong directory (308), and the phone's volume slider **now reaches the amplifier** — measured 2026-08-12, MVL 91 to 20 on one command and exact across four positions, though the range is wrong from Plexamp and the ceiling is set against the worst reading of that (126, 312, **D-067**). |
| **projectM** | **M4 IS DONE (`v0.4.0`).** MilkDrop presets through libprojectM 4.1.7, which is **neither linked nor shipped** — opened at runtime through its C API, 39 entry points resolved by name, no header in the tree and no vcpkg dependency (D-039). A machine without it runs one vault entry short, and that path is exercised on every CI run. projectM is a vault entry the arrow keys reach and a layer source an archive can name beside a crystal. It renders into the back buffer and is blitted into its layer, because `projectm_opengl_render_frame` binds framebuffer 0 itself (D-040) — **0.19 ms at 4K**. Audio comes from `AudioFrame::waveform` rather than a second PCM tap, so it shares the clock with every crystal (D-041). |
| **Compositor** | **M3 IS DONE (`v0.3.0`).** All seven exit criteria, every figure measured on the rack. `GL_RGBA16F` layers owned by the `Compositor` rather than the facets (D-036), **0.06 ms per frame at 4K**. Seven blend modes. **Archives** — a saved facet stack with opacity bindable to an `AudioFrame` field. Crossfade on switch and auto-advance on the track. `[render] scale` decouples internal resolution (`duel` at 4K: 3.72 → 1.89 → 1.08 ms). A final pass with grain, vignette, safe-area mask and **bloom**, which is what the float layers were chosen for and costs 70 µs. |
| **Plex** | **Casting works end to end.** Pick an album in Plexamp, cast it, and it plays — bit-perfect, auto-advancing through the queue, with pause, skip both ways, `skipTo`, seeking, a live progress bar, and the visuals coloured from the album art. Four things are needed to appear in a cast list and GDM is only the first (D-031). |
| **Track context** | `TrackContext` is populated: title, artist, album, transport, the album art as an sRGB texture, and a **palette** — five swatches, a primary and a contrast accent, in linear RGB, supplied to every crystal without a manifest entry (D-032). |
| **Repo** | A build, an analysis library, a decoder, a sink, a renderer, two executables, and a test suite. |

**What CI actually proves.** Five jobs run and four of them are required — the Android cross-compile job is the one that is not. The two hygiene-and-contract jobs run on Linux on purpose — the bug classes they catch are invisible on the Windows target's case-insensitive filesystem, and Linux is a free second compiler. **The build-and-test job now runs on both Windows and Linux**, closing the gap where CI tested the canary and nothing tested what ships. `audio_frame.hpp` and `track_context.hpp` compile under both `g++` and `clang++` at `-std=c++20 -Wall -Wextra -Werror`, `audio_frame.hpp` with no third-party include path at all; `AudioFrame` is trivially copyable, standard-layout, and exactly 10768 bytes, so an accidental field addition fails the build instead of silently changing the ABI. Repo hygiene checks line-ending normalization, case-colliding paths, stray CRLF, and that no `gatekeeper.toml` is ever committed. None of this proves anything *works* — only that the contract is well-formed and the tree is portable.

**M1 itself — what its eight exit criteria were, and how each was met — is not
repeated here.** This page used to carry that whole account inline, back when M1
was the whole project; all eight are finished now, and the record lives
better where it can grow with the project instead of freezing the day M1 closed:

- [[Roadmap]]'s M1 section — the eight exit criteria, one by one, and what each took.
- [[Decision-Log]] D-028 — the `trim_ms` measurement and the five instruments that gave a wrong answer before one gave a right one.
- `docs/audio-frame.md` §3 and [[Decision-Log]] D-008 — why `kFftSize` stays 2048, and the corrected band-correlation count.
- `docs/cutting-crystals.md` — the two `AudioFrame` behaviours that read as bugs on first meeting: `loudness_short` at −70 LUFS for a track's first three seconds, and `bpm` holding its last good value under low confidence rather than jumping around.

---

## Pages

| Page | What it's for |
|---|---|
| **Home** | This page. Status board and routing. Start here, leave quickly. |
| [[Working-Agreement]] | How work gets done: what counts as done, branch and commit conventions, what CI is expected to catch, and when a decision has to be written down rather than just made. |
| [[Time-Log]] | What was worked on, when, and for how long. Append-only, no editorializing. |
| [[Decision-Log]] | Every decision that closed — with the alternative rejected and the reason. Reversals get a new entry; the old one stays. |
| [[Roadmap]] | M1–M8 past the README's one-liners: exit criteria per milestone, and what each one assumes the previous one delivered. |
| [[Theater-and-Signal-Chain]] | The physical target — the rack, the TX-RZ720, HDMI LPCM to the receiver and Monitor Out to the projector, the NAS — and why local decode is the only path that works there. |
| [[Preset-Packs]] | MilkDrop preset licensing, why nothing is vendored, how to point `gatekeeper.toml` at your own copy, and the Shadertoy CC BY-NC-SA trap for ported crystals. |

---

## Where things live

| Place | Holds | Versioned with the code? |
|---|---|---|
| [`README.md`](https://github.com/roguen/holocron#readme) | The front door. What Holocron is, why it is the player, vocabulary, roadmap at a glance, licensing. Written for a stranger. | Yes |
| [`docs/`](https://github.com/roguen/holocron/tree/main/docs) | **Normative specs.** Field units, ranges, threading model, interface contracts — the things that make code wrong if you get them wrong. | **Yes** |
| **This wiki** | **Living project material.** Decisions, time, plans, environment notes. | **No** |
| **`holocron-config`** *(private)* | **Per-machine configuration, credentials stripped.** `gatekeeper.toml` is gitignored here and existed in one place per machine with no backup — losing it means losing a measured `trim_ms`, a `volume_max` in the receiver's own units, and the `machine_identifier` a Plex token is bound to. The token itself is **not** stored; `holocron --link` re-obtains it in a minute. A pre-commit hook refuses any credential-shaped key with a value. **Presets do not go in it** — a private repository is still a copy on somebody else's servers, and [[Preset-Packs]] is the rule. | **No** |
| [Issues](https://github.com/roguen/holocron/issues) | Discrete open work and open questions — one thread per argument, with a resolution to close against. | n/a |

The line between `docs/` and the wiki is **normative vs. living**. A spec in `docs/` describes the code in the *same commit*: it branches with a change, gets reviewed in the same pull request, and a tag pins the version of the spec that matches that build. Asking "what did `AudioFrame` guarantee at v0.3?" is a real question with a real answer, and only `docs/` can answer it. The wiki is a separate git repository with no branches and no tags — it always reflects *now*, and that is a feature: it can be corrected without a PR, and there is no meaningful "the Decision-Log as of v0.3". If getting it wrong breaks the program, it is a spec. If it is about the project rather than the program, it belongs here.

---

## Links

- **Repo** — <https://github.com/roguen/holocron> (GPL-3.0-or-later)
- **Issues** — <https://github.com/roguen/holocron/issues>
- **The `AudioFrame` contract** — [`include/holocron/audio_frame.hpp`](https://github.com/roguen/holocron/blob/main/include/holocron/audio_frame.hpp) · [`include/holocron/track_context.hpp`](https://github.com/roguen/holocron/blob/main/include/holocron/track_context.hpp)
- **The reasoning behind it** — [`docs/audio-frame.md`](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md), and the [signed-off §9 decisions](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-decisions-taken-at-sign-off)
