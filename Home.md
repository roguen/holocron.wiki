**Holocron** is a full-screen GPU music visualization engine that is also the music player — MilkDrop's lineage, rebuilt as a single process that browses Plex, decodes locally with FFmpeg, sends LPCM to the receiver over HDMI, and drives every visual from that same decoded stream. This wiki is the working space for building it. The [README](https://github.com/roguen/holocron#readme) is the front door for someone who just found the repo and wants to know what Holocron *is*; the wiki is for the person who has to build it and needs to know what was decided, what is still open, and what the target machine actually looks like.

> Vocabulary — **facet**, **crystal**, **vault**, **archive**, **gatekeeper** — is defined once in the [README's Vocabulary section](https://github.com/roguen/holocron#vocabulary) and used here without re-explaining.

---

## Current status

**Pre-M1. Nothing runs.**

| | |
|---|---|
| **Milestone** | **M1 started** (2026-08-01). Build system, test harness and `AudioSink` are in. See [[Roadmap]]. |
| **Contract** | `AudioFrame` is **signed off** (2026-08-01). All nine [§9](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-decisions-taken-at-sign-off) items are settled. Fields may still be added; existing meanings may not change. |
| **Target** | **Windows 10 Pro**, x86-64, Radeon RX 6800, in the theater rack. See D-022. Linux is CI only. |
| **Build system** | **CMake + Ninja + MSVC, vcpkg manifest mode** (D-023). `cmake --preset windows`. |
| **Analysis** | **Complete.** Every `AudioFrame` field is populated and tested — spectrum, bands, levels, stereo, spectral descriptors, rhythm, loudness. |
| **Decode** | FFmpeg behind `Decoder` (native rate) + `Resampler` (48 kHz tap), kept as separate types so the bit-perfect output promise cannot be broken by accident. |
| **Publication** | `TripleBuffer` — lock-free SPSC, verified tear-free over 200k frames under real thread contention. |
| **Tests** | **86 cases, green on Windows and Linux.** Catch2 v3 + CTest. |
| **Runtime** | `holocron-analyze`, the offline harness — the only executable. Still no audio out and nothing drawn. |
| **CI** | Green on `main`. **Four required checks, including a build and test on both platforms.** |
| **Version** | `v0.1.7` tagged. `main` is **protected**; work flows through `development`. See [[Working-Agreement]]. |
| **Repo** | Four headers, one spec, a build, an analysis library, and a test suite. |

**What CI actually proves.** Four required checks. The two hygiene-and-contract jobs run on Linux on purpose — the bug classes they catch are invisible on the Windows target's case-insensitive filesystem, and Linux is a free second compiler. **The build-and-test job now runs on both Windows and Linux**, closing the gap where CI tested the canary and nothing tested what ships. `audio_frame.hpp` and `track_context.hpp` compile under both `g++` and `clang++` at `-std=c++20 -Wall -Wextra -Werror`, `audio_frame.hpp` with no third-party include path at all; `AudioFrame` is trivially copyable, standard-layout, and exactly 10768 bytes, so an accidental field addition fails the build instead of silently changing the ABI. Repo hygiene checks line-ending normalization, case-colliding paths, stray CRLF, and that no `gatekeeper.toml` is ever committed. None of this proves anything *works* — only that the contract is well-formed and the tree is portable.

**What blocks M1. Nothing.** All four blockers cleared on 2026-08-01: the contract signed off (#2), OpenGL 4.5 core (#12), MSVC + CMake + Ninja + vcpkg (#13), and `AudioSink` settled as a **pull/callback** interface (#1) — a correlated (frame-position, timestamp) pair instead of a scalar latency, and an error enum instead of `bool` from `open()`. See [[Decision-Log]] O-001.

**What is actually built.** A CMake + vcpkg build, a Catch2 suite of **86 cases** green on both platforms, the `AudioSink` interface with `NullSink` behind it, **the complete analysis stage** — interleaved PCM in, `AudioFrame` out, at a fixed 93.75 Hz — the FFmpeg decoder and resampler behind it, the lock-free `TripleBuffer` that publishes frames to the render thread, and `holocron-analyze`, the offline harness that runs the whole chain over a file. Still no audio out and nothing drawn.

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
