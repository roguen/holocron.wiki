**Holocron** is a full-screen GPU music visualization engine that is also the music player — MilkDrop's lineage, rebuilt as a single process that browses Plex, decodes locally with FFmpeg, sends LPCM to the receiver over HDMI, and drives every visual from that same decoded stream. This wiki is the working space for building it. The [README](https://github.com/roguen/holocron#readme) is the front door for someone who just found the repo and wants to know what Holocron *is*; the wiki is for the person who has to build it and needs to know what was decided, what is still open, and what the target machine actually looks like.

> Vocabulary — **facet**, **crystal**, **vault**, **archive**, **gatekeeper** — is defined once in the [README's Vocabulary section](https://github.com/roguen/holocron#vocabulary) and used here without re-explaining.

---

## Current status

**Pre-M1. Nothing runs.**

| | |
|---|---|
| **Milestone** | Pre-M1, deliberately blocked — see [[Roadmap]] for what is in the way. |
| **Contract** | `AudioFrame` is **frozen pending sign-off** — 9 open decisions in [§9](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-open-decisions-for-sign-off). Each is a one-line change now and a vault-wide migration later. |
| **Build system** | None. No CMake, no `main()`, no executable, nothing vendored. |
| **Runtime** | Nothing runs, on any platform. There is nothing to run. |
| **CI** | Green on `main`. |
| **Version** | `v0.1.1`. `main` is the stable line; work happens on branches. See [[Working-Agreement]]. |
| **Repo** | Two headers, one spec, and the hygiene scaffolding around them. No source yet. |

**What CI actually proves.** Both jobs run on Linux on purpose — the bug classes they catch are invisible on the macOS dev host. `audio_frame.hpp` and `track_context.hpp` compile under both `g++` and `clang++` at `-std=c++20 -Wall -Wextra -Werror`, `audio_frame.hpp` with no third-party include path at all; `AudioFrame` is trivially copyable, standard-layout, and exactly 10768 bytes, so an accidental field addition fails the build instead of silently changing the ABI. Repo hygiene checks line-ending normalization, case-colliding paths, stray CRLF, and that no `gatekeeper.toml` is ever committed. None of this proves anything *works* — only that the contract is well-formed and the tree is portable.

**What blocks M1.** Sign-off on the §9 decisions, and settling the shape of `AudioSink` before `AlsaSink` gets written — the sketched push interface cannot implement WASAPI exclusive mode, and wrapping it breaks the constant-latency premise the analysis tap depends on. See [[Decision-Log]].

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
- **The reasoning behind it** — [`docs/audio-frame.md`](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md), and the [open decisions awaiting sign-off](https://github.com/roguen/holocron/blob/main/docs/audio-frame.md#9-open-decisions-for-sign-off)
