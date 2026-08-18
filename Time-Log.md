Running ledger of time spent on Holocron, per [[Working-Agreement]] §1.

**The columns overlap and must not be summed.** Background analysis runs while
Roguen is reading, which is the point of running it in the background.

- **Wall clock** — measured, from real timestamps.
- **Your time** — 15 minutes per check-in, per the convention. Not a measurement.
- **Background compute** — measured subagent wall time; runs in parallel, so it is
  often larger than the elapsed segment containing it.

---

## Index

| Section | What it covers |
|---|---|
| [Totals to date](#totals-to-date) | Aggregate figures for sessions 1 and 2, kept apart because they were measured differently |
| [2026-08-01 — Session 1](#2026-08-01--session-1) | The `AudioFrame` contract, GitHub setup, working agreement, and handoff |
| [2026-08-01 — Session 2](#2026-08-01--session-2) | Environment bring-up, decisions applied, the analysis stage, decoder and harness |
| [2026-08-02 — Session 3](#2026-08-02--session-3) | Cutting `v0.1.7`, handed over mid-flight with a PR still running |
| [2026-08-02 / 08-03 — Session 4](#2026-08-02--08-03--session-4) | Hot reload, the vault, config, and the measured trim |
| [2026-08-04 — Session 5](#2026-08-04--session-5) | Holocron is castable, and D-031 on what that actually took |
| [2026-08-08 — Session 6](#2026-08-08--session-6) | The cast bugs, `v0.2.0` tagged, M5 done |
| [2026-08-09 — Session 7](#2026-08-09--session-7) | The beat grid, a control surface, and text |
| [Notes on the accounting](#notes-on-the-accounting) | How blocked time, idle time and zero-scored interactions are counted |
| [2026-08-09 — Session 8](#2026-08-09--session-8) | The compositor, the crossfade, and what is blocked |
| [2026-08-09 — Session 8, second half](#2026-08-09--session-8-second-half) | The backlog landed: `duel`, tuning and lyrics |
| [2026-08-09 — Session 8, third block: M3 finished](#2026-08-09--session-8-third-block-m3-finished) | M3, the compositor milestone, finished at `v0.3.0` |
| [2026-08-09 — Session 9: M4 finished](#2026-08-09--session-9-m4-finished) | projectM linked at runtime, M4 finished at `v0.4.0` |
| [2026-08-09 — Session 10: the owner drove the visuals](#2026-08-09--session-10-the-owner-drove-the-visuals) | The owner's own feedback pass on the crystals |
| [2026-08-10 — Session 11: M1 finished, and one thing decided by not building it](#2026-08-10--session-11-m1-finished-and-one-thing-decided-by-not-building-it) | M1 closed, M2's last criterion, M6 started |
| [Session 12](#session-12) | Two bugs, M7 confirmed against the receiver, M6 closed on the projector, projectM revisited |
| [Session 13](#session-13) | The hot vault (issue 214), M8's render work, the phone's volume slider |
| [Session 14](#session-14) | M8's platform layer, and the app runs on the Shield for the first time |
| [Session 15 — 2026-08-11 — the Companion port, and a Windows bug found behind it](#session-15--2026-08-11--the-companion-port-and-a-windows-bug-found-behind-it) | The Companion port bug, the first Shield cast, provisioning, the audio criterion |
| [Session 16 — 2026-08-11 — the first Plexamp cast, and the three things it broke](#session-16--2026-08-11--the-first-plexamp-cast-and-the-three-things-it-broke) | The first real phone-initiated cast, and the Shield's frame budget |

---

## Totals to date

Sessions 1 and 2 are kept apart below because they were measured differently: session 1
recorded wall clock only, session 2 records per-turn agent-active time. Combining them
into one figure would present two different measurements as one.

### Session 1

| | |
|---|---|
| **Wall clock** | **181 min** (2026-08-01, 08:59:35 CDT → 12:00) |
| ├─ *blocked* | **~70 min** on a session limit, reset 11:40. Neither work nor your time. |
| └─ *productive* | **~111 min** |
| **Your time** | **75 min** — 5 check-ins × 15 |
| **Background compute** | **49.9 min** across 12 analysis agents, ~876k tokens |

> The two sub-rows previously read ~70 and ~102, which sum to 172 rather than the stated
> 181. Corrected to ~111 so the parts match the whole; the wall-clock figure is the
> measured one and was not changed.

### Session 2

| | |
|---|---|
| **Agent-active** | **≥ 48 min** — measured per turn, but turns 5 and 6 were not stamped, so this is a **lower bound** |
| **Idle** | **≥ 25 min** — measured between check-ins, same caveat |
| **Your time** | **75 min** — 5 check-ins × 15 |
| **Background compute** | **45.2 min** across 13 agents, ~1.35M tokens (two workflows) |

**Output to date:** 4 tags (through `v0.1.3`) · **5 PRs merged, none open** · 29 issues,
**13 closed / 16 open** · 7 wiki pages · 7 commits on `main` · CI green throughout
session 2

**As of `v0.1.4` that is no longer true.** The repository now builds and runs 23 tests
on two platforms. It still does not play audio or draw anything — no `main()`, no
decoder, no analysis stage, no real sink, no debug facet — so "builds and tests green"
should not be read as "works".

---

## 2026-08-01 — Session 1

### Phase 1 · The `AudioFrame` contract
`08:59:35 → ~09:12` · ~13 min

Wrote the contract, `TrackContext`, and `docs/audio-frame.md`. Verified the header
compiles standalone and the `static_assert`s hold; confirmed the documented band
arithmetic (10768-byte frame, 23.4375 Hz bins, bands 0–6 correlated below 108.1 Hz)
against a real compile rather than by hand.

**Check-in 1** — contract delivered, 7 open decisions for sign-off. `15 min`

### Phase 2 · GitHub initialization
`~09:12 → 10:07` · ~55 min · 38.9 min background compute

Repo init with scoped identity, cross-platform scaffolding, licensing analysis,
Windows portability audit. Adversarial review reproduced **actual byte corruption**
in a throwaway repo — a NUL-free blob committed as `art.OGG` came back 10286 bytes
from 9000 — and found three `.gitignore` rules that silently dropped first-party
source. One analysis agent returned a placeholder and had to be re-run; the re-run
produced the WASAPI finding, the most consequential result of the session.

**Check-in 2** — commit email, push, licence. Three decisions, one interruption. `15 min`
**Check-in 3** — session summary, 4 open items. `15 min`

### Phase 3 · Working agreement, backlog, wiki
`10:07 → 11:51` · ~104 min elapsed, ~70 of it blocked · 11 min background compute

Standing rules recorded. Labels, milestones M1–M7, `v0.1.0` baseline tag. A backlog
critic found 24 issues with the planned issue list — including **three blockers
nobody had raised**: macOS caps OpenGL at 4.1 while M1 specifies 4.5 core; no
decision on the build system or dependency acquisition; and a live self-contradiction
in the shipped README, introduced when the licence changed to GPL-3.0 and the
dependency section was not updated with it.

First exercise of the branch workflow: `fix/doc-consistency` → PR #21 → CI green →
squash-merge → #17 and #20 auto-closed → tagged `v0.1.1`.

**Check-in 4** — process setup summary. `15 min`

### Phase 4 · Handoff to the destination machine
`11:51 → present`

`CLAUDE.md` and `scripts/setup-git-identity.sh`, via `docs/claude-md-handoff` →
PR #23 → merge → `v0.1.2`. A clone previously carried nine files and none of the
project's operating context, because the standing rules lived in machine-local
agent memory that does not survive a move.

Verified by cold-cloning into a clean directory. Before the bootstrap ran, the
clone would have authored commits under the machine's **global** git identity —
an address unrelated to this project — and published it to a public repo
permanently. That is the failure the script exists to prevent, and it reproduced
exactly as predicted.

**Check-in 5** — accruing. `15 min`

---

## 2026-08-01 — Session 2

**Timezone note.** Session 1 was logged in CDT on the macOS dev host. This machine's
clock is **Pacific**. All session 2 timestamps below are local to this box (PDT).
The two sessions are contiguous in real time despite the apparent clock jump.

### Turn boundaries — measured, per the session 1 note

| Turn | Boundary | Local time | Interval |
|---|---|---|---|
| 1 | prompt received / work begins | `10:07:42` | |
| 1 | work ends, check-in raised | `10:13:57` | **agent-active 6 min 15 s** |
| — | *idle, awaiting decisions* | | **idle 5 min 05 s** |
| 2 | prompt received / work begins | `10:19:02` | |
| 2 | work ends, check-in raised | `10:28:54` | **agent-active 9 min 52 s** |
| — | *idle, awaiting decisions* | | **idle 20 min 10 s** |
| 3 | prompt received / work begins | `10:49:04` | |
| 3 | work ends, check-in raised | `10:59:08` | **agent-active 10 min 04 s** |
| 4 | resumed on background-task completion | `10:59:08` | *not an owner interaction* |
| 4 | work ends, check-in raised | `11:21:08` | **agent-active 22 min 00 s** |
| 5 | *boundaries not stamped — see below* | — | **unmeasured** |
| 6 | *start not stamped* | — | |
| 6 | work ends, check-in raised | `11:44:12` | **unmeasured** |

> **A lapse worth recording rather than papering over.** Turns 5 and 6 were not
> stamped at their start. Turn 5 was a short text-only reply and turn 6 began
> immediately after, so no timestamp was taken before work started. Their durations
> are therefore **unknown**, not estimated — and per rule 1 an unknown does not get
> a plausible-looking number attached to it. The totals below exclude them, which
> means the real agent-active figure is **higher** than stated.
>
> Cause: stamping was being done as a deliberate act at the top of a turn rather
> than as the first step of every turn. Fixed by treating the stamp as unconditional,
> including on turns that look conversational — turn 6 looked conversational and
> turned into the largest editing pass of the session.

Turn 4 was triggered by a background task completing, not by the owner, so it opens
**no idle interval** — the gap it follows is turn 3's own. Worth distinguishing in the
ledger, because otherwise self-resumed work would inflate the idle figure the batching
argument rests on.

**Agent-active so far: at least 48 min 11 s. Idle: at least 25 min 15 s.** Both are
lower bounds, because turns 5 and 6 are unmeasured. Within the measured turns they are
estimated — the first real figures of either kind in the project. Session 1 could
claim no agent-active number because turn boundaries were not recorded; they are now,
and idle is simply the gap between a check-in timestamp and the next prompt-received
timestamp.

Worth noting now that there are two idle samples: **idle has already grown from 5 min
to 20 min between check-ins**, and agent-active per turn is roughly flat at 6–10 min.
Over this session idle and agent-active are running close to 1:1. That is the number
session 1 could not produce, and it is the argument for batching stated as a
measurement rather than a convention.

Note that idle time is **not** the owner's 15-minute convention and must not be
confused with it. The 5 min 05 s above is wall-clock gap; the convention charges 15
min per check-in regardless of how fast the reply comes. They measure different
things and, like the other three columns, must not be summed.

### Phase 1 · Environment bring-up on the destination machine
`10:07:42 → 10:13:57` · 6.25 min · no background compute

Cloned `holocron` and `holocron.wiki`, ran `scripts/setup-git-identity.sh` before any
commit (identity local to the clone, `origin` pinned to the owning account, nothing
global touched — global identity was in fact empty on this box, so the work-address
failure mode session 1 reproduced did not arise here).

Read `CLAUDE.md`, `docs/audio-frame.md`, `Decision-Log`, `Roadmap`,
`Theater-and-Signal-Chain`, `Working-Agreement`, and the 17 open issues.

**Hardware verified empirically rather than assumed**, per the Decision-Log rule that
entries citing real numbers are the ones still believed in a year. Two probes were
compiled and run against this machine (`csc.exe`, the only compiler present):

- **OpenGL** — a real WGL context, not a driver-version guess. `GL_RENDERER` AMD
  Radeon RX 6800, `GL_VERSION` **4.6.0 Core Profile Context 26.7.1.260713**, GLSL
  4.60, 297 extensions. Core contexts created successfully at **every** version from
  3.3 through **4.6**. All five features [[Decision-Log]] O-006 names as absent under
  the macOS 4.1 cap are **present**: `ARB_direct_state_access`, `ARB_clip_control`,
  `ARB_compute_shader`, `ARB_shader_storage_buffer_object`, `KHR_debug`.
  `MAX_COMPUTE_WORK_GROUP_INVOCATIONS` 1024.
- **Audio** — WASAPI endpoint enumeration plus exclusive-mode format probing.

**The finding that reframes the session: this machine runs Windows 10 Pro, not
Linux.** Single 500 GB NVMe, one Windows partition, no Linux partition, no
unallocated space, no WSL distribution installed. The *hardware* matches the
[[Theater-and-Signal-Chain]] description exactly — discrete GPU, and the connected
display's EDID reads **`ONK` / `AV Receiver`**, confirming the Onkyo is physically in
the chain and is the active output. The OS does not match.

Consequences recorded at the check-in below; they touch #12, #3, #1, #13 and O-003.

**Check-in 1** — target-OS decision plus #12/#3 dispositions, batched into one
interruption. `15 min`

### Phase 2 · Decisions applied
`10:19:02 → 10:28:54` · 9.87 min · no background compute

Target platform settled as **Windows, permanently** (D-022), and #15/#16 signed off.

Installed `gh` 2.97.0, CMake 4.4.1, Ninja 1.13.2. **No C++ compiler** — MSVC Build
Tools needs elevation and this session is not admin. `gh` is installed but not
authenticated, so **no issue could be opened and nothing could be pushed**; three
commits are sitting local across the two clones.

Recorded the decisions rather than only acting on them: O-004 and O-005 resolved in
place keeping their IDs (per the log's own rule 4), new **D-022** enumerating what the
Windows decision does to O-001, O-002, O-003, O-006 and D-017, and measured evidence
added to O-006 and O-003. Reconciled `docs/audio-frame.md` §1–§2, which named ALSA
directly in the normative sections, and §9 items 8–9. Branch `docs/contract-signoff`,
unpushed.

**Check-in 2** — #12 (4.5 vs 4.6), #13 (build strategy), #2 closure, and three
commands needing elevation or interactive auth. Four items, one interruption. `15 min`

### Phase 3 · Decisions published
`10:49:04 → 10:59:08` · 10.07 min

`gh` authenticated by the owner, so the credential helper the identity script wanted
could finally be configured — re-running the script was enough, it is idempotent as
advertised. Both clones pushed; three local commits cleared.

Recorded **O-006 → 4.5 core** and new **D-023** (MSVC + CMake + Ninja + vcpkg manifest
mode). Opened [PR #24](https://github.com/roguen/holocron/pull/24) — CI green on both
checks, `MERGEABLE`/`CLEAN`. Caught a stale fact in passing: `CLAUDE.md` claimed
`v0.1.1` while the latest tag was already `v0.1.2`.

**The merge to `main` was blocked by the environment's permission classifier**, so
#24 is open awaiting the owner, and `v0.1.3` is untagged. Not worked around.

Commented the reframing onto #13 (strategy decided, layout still open, not closed),
#3 (premise void — the "host with no audio path" is gone; the offline harness survives
on its own merits) and #1 (**now the only open M1 blocker**, and forced rather than
preferred by D-022).

A four-lens staleness sweep over the repo and wiki was running at the check-in, with
adversarial verification before anything becomes a public issue.

**Check-in 3** — merge authorisation, elevated MSVC install, exclusive-mode toggle.
`15 min`

### Phase 4 · Staleness sweep, and a self-inflicted contradiction caught
`10:59:08 → 11:21:08` · 22 min · **22.9 min background compute** (9 agents, ~829k tokens)

A four-lens sweep over both repos — platform assumptions, contract consistency, repo
hygiene, cross-document contradictions — each lens adversarially verified by a second
agent required to quote text verbatim from a real file and to default to refuting.
**83 findings survived** out of a larger raw set; 26 high, 34 medium, 23 low. The
verification pass earned its cost: it downgraded several severities and rejected
findings whose quotes could not be located.

**The most important finding was against my own work.** The sign-off commit changed
`docs/audio-frame.md` §9 but left §3 describing the band edges as *"gatekeeper
defaults"* — so the normative spec contradicted itself inside one file, and a crystal
author reading the two sections would have got opposite answers. The same staleness sat
in `audio_frame.hpp` (band comment, the `time_seconds` comment missing the private-copy
distinction the whole of #16 turns on, and the last ALSA reference in the contract) and
in the README. Fixed on the same branch rather than deferred; comment-only in the
header, and CI's `sizeof == 10768` pin confirmed it.

Per rule 2 that one is **not** an issue — found and fixed within the session, never
surfaced. The rest became [#25](https://github.com/roguen/holocron/issues/25)–[#30](https://github.com/roguen/holocron/issues/30).

[#30](https://github.com/roguen/holocron/issues/30) was found by hand while applying
#15, not by the sweep, and is the one worth reading: fixing the band edges **inverted
the portability advice**. Crystals were told to prefer `bass`/`mid`/`treble` over band
indices; those three are now the fields whose meaning still varies per install. Raised
as a `decision`/`contract` item rather than settled unilaterally.

**Check-in 4** — accruing. `15 min`

### Phase 5 · Reconciliation applied
`turn 6, start not stamped → 11:44:12`

The check-in before this one ended by asking permission to start work that was
already authorised by rule 2. **That question cost 15 minutes to answer "yes".** The
rule it violated is the same one it was nominally respecting: batching is cheap
because interruptions are expensive, and an interruption that carries no decision is
pure cost. Work that needs no decision from the owner now proceeds without asking.

Applied [#25](https://github.com/roguen/holocron/issues/25) and
[#28](https://github.com/roguen/holocron/issues/28) on `docs/windows-reconciliation`
→ [PR #31](https://github.com/roguen/holocron/pull/31), CI green. Applied
[#26](https://github.com/roguen/holocron/issues/26) and
[#27](https://github.com/roguen/holocron/issues/27) to the wiki directly and closed
them by hand, since `Fixes #N` in a wiki commit does not reach the tracker.

**Caught a branching mistake before it cost anything.** The first attempt branched
`docs/windows-reconciliation` from `main`, which does not contain PR #24 — and #25/#28
edit `README.md` and `CLAUDE.md`, the same files #24 edits. That would have guaranteed
conflicts. Rebased onto `docs/contract-signoff` and based PR #31 there, so the two
stack and GitHub retargets #31 to `main` automatically when #24 merges.

The substantive part was not find-and-replace. Three examples:

- `.gitattributes` had its **failure geometry inverted**, not merely its platform
  names wrong. It argued the case-matching gap "only corrupts files on the target
  platform" — but Windows is *also* case-insensitive, so the gap stays invisible where
  the work happens and the corruption runs the other way, from a case-sensitive
  checkout normalizing a file that then arrives broken on the target. Same patterns,
  correct reason.
- [[Theater-and-Signal-Chain]] gave **operational instructions that do not work here**
  — read ELD from `/proc/asound/card*/`. Replaced with `IsFormatSupported` in
  exclusive mode, which is what actually produced this session's numbers.
- The README's open question 2 needed rewriting rather than retargeting: its premise
  was a host with no audio path. What survives is the offline harness, re-justified on
  its own merits.

Throughout, where a number came from the Realtek S/PDIF endpoint that is stated
explicitly, because it is **not** the theater path and must not be generalised to the
Onkyo — which stays unprobed while exclusive mode is disabled on it.

**Check-in 5** — accruing. `15 min`

### Phase 6 · Verifying the verification
`turn 7, → 12:07:13` · **15.3 min background compute** (4 agents, ~524k tokens)

A three-lens sweep — residual staleness, factual accuracy against the measured
hardware, and newly-introduced contradictions — was run against the reconciliation
pass. It found **19 confirmed problems, several of them created by that pass.** All
fixed.

**The worst was self-inflicted and was exactly the failure mode flagged as the one to
watch.** The rewritten verification checklist in [[Theater-and-Signal-Chain]] claimed
`IsFormatSupported` against the HDMI endpoint "is what produced the numbers in the
Windows-wrinkle section" — but those numbers came from the Realtek S/PDIF endpoint.
**Every HDMI probe returned `AUDCLNT_E_EXCLUSIVE_MODE_NOT_ALLOWED`.** The sentence
asserted knowledge of the Onkyo that does not exist, four lines below a paragraph
saying so. It also told the reader to "confirm 176.4 and 192 kHz are really accepted",
presuming 176.4 is good when it was **refused** on the only endpoint ever measured.

Second real defect: **four documents cited #3 for the exclusive-mode rate fallback.**
#3 is the offline-harness question (O-002). O-003 had no issue at all — that absence
is what let the citation drift. Opened
[#32](https://github.com/roguen/holocron/issues/32) and retargeted all four.

Also fixed: §7 still described `time_seconds` in the pre-#16 wording; §1 still named
ALSA; §3 still said "default edges"; the header called the bass/mid/treble ranges
"three fixed ranges (gatekeeper defaults…)", which is both self-contradictory and
wrong given #30 is open; the README claimed a `clang++ -fsyntax-only` check that D-018
abandoned. Five Decision-Log entries were skipped by the first pass **because they are
`Accepted` rather than `Open`** — D-015 carried the same inverted failure geometry that
had been fixed in `.gitattributes`, and D-017 had no update despite D-022 naming it.

**A near-miss worth recording.** Editing `Home.md` via
`(Get-Content -Raw) … | Set-Content -Encoding utf8` **double-encoded every non-ASCII
character and added a BOM** — 18 mangled em-dashes. Caught by inspecting the bytes,
reverted, redone properly. **CI would not have caught it**: the result is still valid
UTF-8, so the renormalize, CRLF, case and secret checks all pass. That gap is
[#33](https://github.com/roguen/holocron/issues/33), with a `CLAUDE.md` note so the
next session does not repeat it.

The lesson generalises past this one bug: **verification found errors the first pass
introduced, and a second pass was needed to find what the first pass's own scoping
missed.** One review is not enough when the review changes the thing being reviewed.

**Check-in 6** — merge, install, receiver checkbox, and #1. `15 min`

### Phase 7 · Blockers cleared, toolchain proven
`12:33:20 → 12:41:24` · 8.07 min

The owner ran both installs and authorised the #1 recommendation.

**Toolchain verified end to end, and one result was not guaranteed.** MSVC 19.44
compiles the contract through an including TU at `/std:c++20 /W4 /WX`, clean, with
`<mmdeviceapi.h>` and `<audioclient.h>` resolving — and **`sizeof(AudioFrame) == 10768`
holds under MSVC.** Struct layout is ABI-dependent and CI had only ever checked g++ and
clang++ on Linux, so the pin surviving the target's own compiler is real evidence rather
than a formality. vcpkg 2026-07-27 bootstrapped, `VCPKG_ROOT` set.

**#1 decided: `AudioSink` is pull/callback**, with latency as a correlated
(frame-position, timestamp) pair and an error enum from `open()`. That was the last of
the four M1 blockers. `SdlSink` gets written before `WasapiSink`, because proving the
interface is not WASAPI-shaped is an M1 exit criterion.

`v0.1.3` tagged, with the version bumped **in the same change that created the tag** —
the ordering #29 exists to enforce, and the one the earlier attempt got wrong.

**Two mistakes worth recording.**

`gh pr merge 24 --squash --delete-branch` deleted `docs/contract-signoff`, which was
PR #31's base — GitHub **auto-closed #31**, and a closed PR whose base branch is gone
cannot be reopened or retargeted. Recovered by rebasing its three commits onto `main`
and opening #34; the squash had produced a tree identical to the old base, so the replay
was clean and nothing was lost. **Lesson: never `--delete-branch` a PR that is the base
of another.**

`Closes #2, #12, #15, #16` in a PR body closed only **#2**. GitHub honours the keyword
per reference, not per list, so the other three had to be closed by hand. Same for
`Closes #25 and #28`. Rule 2 says close through the code — that only works if the
keyword is repeated: `Closes #2, closes #12, closes #15`.

**Check-in 7** — accruing. `15 min`

### Phase 8 · The first code
`→ 15:12:19`

**`main` is now protected by GitHub rather than by convention**, at the owner's
instruction. Pull request required, four required status checks, linear history, no
force-push, no deletion, and `enforce_admins: true` — it binds the owner too.
Verified by attempting a direct push to `main` and having the remote reject it.
`development` is the integration branch. This closes [#19](https://github.com/roguen/holocron/issues/19),
open since session 1.

**Build system and test harness landed**, and with them the first code in the project:

- CMake + Ninja + MSVC, vcpkg manifest mode (D-023). Warning discipline applied
  through an INTERFACE target rather than globally, so third-party headers are never
  compiled under our `-Werror` — a dependency's warnings are not ours to fix and must
  not be able to break the build.
- Catch2 v3 + CTest, **23 tests, green on Windows and Linux**.
- `AudioSink` implementing the O-001 decision — pull model, correlated
  `(frames_played, timestamp)` clock, `SinkError` enum — with `NullSink` behind it.
  `NullSink` is also the foundation of the offline path O-002 wants.
- `kBandLowHz` / `kBandHighHz` as `constexpr`, which
  [#15](https://github.com/roguen/holocron/issues/15) decided but never implemented.

**A test found a real error in the normative spec on its first run.** §3 claimed that
raising `kFftSize` to 4096 leaves bands 0–2 correlated. The true figure is **bands
0–3**, and band 3 clears the threshold by **0.0013 Hz — 0.011% of a bin**. The
boundary sits almost exactly on a band edge, so the count was never stable under any
change to the band edges or `kBands`. Corrected in the doc and the header; the test
now pins the count *and* the margin, so the next edit that flips it fails rather than
drifting.

That is the argument for this kind of test in one example. The claim had been read
many times across two sessions and was wrong by one, in a direction no reviewer would
catch by eye.

**CI now builds for the target.** Until this phase no job built on Windows at all,
which meant CI tested the canary and nothing tested what ships. The first attempt
failed: the `windows-latest` runner has no Visual Studio instance CMake's VS generator
can locate. Rather than chase a generator that may not be present, CI now uses the
**same Ninja preset local development uses** and arranges the MSVC environment through
`vswhere` — one less divergence between what is tested and what is developed against.

Two environment traps hit for real and are now recorded in `CLAUDE.md`:
`vcvars64.bat` **overwrites `VCPKG_ROOT`** with Visual Studio's bundled vcpkg, and
appending to `%PATH%` after vcvars in the same `cmd` line expands the *pre*-vcvars
value and wipes the compiler paths.

Tagged `v0.1.4` — patch, not minor, because M1 is not complete. Opened
[#38](https://github.com/roguen/holocron/issues/38): the version now lives in three
tracked files plus two wiki pages and nothing checks that they agree, which is #29's
drift with more surfaces.

**Check-in 8** — accruing. `15 min`

### Phase 9 · The analysis stage
`→ 16:0x`

**#9 decided and logged on the GitHub issue**, as the owner asked, and mirrored as
D-024. pocketfft for the FFT, libebur128 for loudness, onset detection in-tree.
Availability was verified against the pinned vcpkg baseline **before** the decision was
recorded, rather than committing to a choice the manifest might not satisfy.

The FFTW rejection is the part worth remembering: it was available under D-010, and was
turned down on **cost rather than licence**. A 2048-point real FFT at 93.75 Hz is about
190k points/second. Paying a heavier dependency and a GPL-2.0 obligation to accelerate
that is the wrong trade.

**The spectral analysis stage landed** — `v0.1.5`. Everything derived from the spectrum
is now computed *and verified*: both FFT arrays, the three band arrays, bass/mid/treble
in all variants, levels, stereo fields, spectral descriptors, waveform.

**39 test cases, 52104 assertions**, driven by synthetic signals with answers known in
advance. A tone at bin 43's centre lands in bin 43; a full-scale sine reads exactly 1.0;
silence produces zeros and auto-gain does not amplify it to full scale. The one that
matters most: **pushing one sample at a time and pushing a whole buffer produce
identical frames** — without that property a dumped fixture is not reproducible, and
golden-file comparison, the entire point of O-002, would be meaningless.

Two implementation details that were not obvious from the spec. Bands narrower than one
bin needed **interpolation at the band centre**, not averaging — averaging over an empty
bin range would have produced NaN, and §3's "interpolated from the same two or three
bins" turns out to be a requirement rather than a description. And `fft_smoothed` had to
be **seeded on the first frame** rather than started at zero, or every track would ramp
up over its first second.

**The encoding trap bit a second time, and this time it bit the file that documents
it.** Bumping the version in `CLAUDE.md` with a PowerShell `Get-Content` /
`Set-Content -Encoding utf8` round-trip double-encoded 43 sequences and added a BOM —
within an hour of writing that warning. Caught by counting `0xC3 0xA2` bytes, reverted,
redone with a real editor.

The detail now added to the warning is the one that would have caught it sooner: **the
tell is a one-line edit producing a diff that touches every line in the file.** A
mojibake diff looks entirely plausible at a glance, so the check has to be the byte
count, not the diff summary. [#33](https://github.com/roguen/holocron/issues/33) remains
open for the CI check that would make this automatic rather than a matter of remembering.

**Check-in 9** — accruing. `15 min`

### Phase 10 · Rhythm and loudness — the analysis is complete
`v0.1.6`

**Every `AudioFrame` field is now populated.** §8's rule — a crystal reads from
`AudioFrame` and nothing else — only means something once no field is a stub, and
that is now true.

**Onset detection** is adaptive-threshold spectral flux. One design point worth
recording: the detector uses the **raw rectified flux, not `AudioFrame::spectral_flux`**.
That field is divided by the spectrum sum so it stays in 0..1 for shader binding, and
the division removes exactly the loudness information an onset *is* a change in. Using
the published field would have produced a detector that fires on timbre change and
ignores dynamics.

**Tempo** is autocorrelation of the detection function, searched only across a
musically plausible BPM range — outside it the autocorrelation reliably locks onto
half- and double-time and reports them *confidently*, which is worse than not
answering.

**A real bug, caught by its own test.** The confidence metric normalised the winning
correlation by the **mean correlation across lags**. The series is mean-removed, so
that mean sits near zero and can be negative — the ratio was meaningless or a division
by approximately nothing. It reported **confidence 0.0 while recovering 119.7 BPM from
a 120 BPM click track**: the right answer with a useless number beside it. Now
normalised by the zero-lag autocorrelation, the value a perfectly periodic signal
reaches at its true period.

Worth noting what caught it. Had the test only asserted `bpm ≈ 120`, it would have
passed and the confidence field would have shipped broken — and `bpm_confidence` is
precisely the field crystals are told to gate on before trusting `bpm`.

**Loudness** is libebur128 in `EBUR128_MODE_S`. It returns `-HUGE_VAL` both for silence
and before its 3-second window fills; both are clamped to the contract's −70 floor,
because a shader bound to this must never receive `-inf`.

**Two test bugs were fixed rather than worked around.** The every-field-populated case
asserted `rms > 0` on the *last* frame of a click track — which is mostly silence, so
the final window can legitimately land in a gap between beats. It was testing where the
buffer happened to end. The onset-decay case compared 15 frames after the *first* onset
without checking whether another had fired in between, and while the auto-gain rolling
max was still climbing.

**55 cases, 65,676 assertions**, green on both platforms. Rhythm tests assert
*properties* rather than exact values wherever an exact value would be a lie — counters
monotonic, phases in range, a click track recovered within tolerance.

The encoding trap did **not** bite this time: `CLAUDE.md` was edited with a real editor
and the ASCII-only files with `-Encoding ascii`, then verified by byte count before
commit.

**Check-in 10** — accruing. `15 min`

### Phase 11 · Decoder, harness, triple buffer, and the #44 fixes

**The project got its first executable.** `holocron-analyze` decodes a file, runs
the analysis over it, and reports — no window, no GL, no audio device. That is the
path #3 / O-002 asks for.

`Decoder` (native rate) and `Resampler` (48 kHz tap) are **separate types
deliberately**: the moment they are one type, someone feeds the resampled stream
to the sink and quietly breaks the bit-perfect promise D-004 and §2 rest on.

**The harness earned its place within minutes of existing.** Run over a generated
12 s / 44.1 kHz / 120 BPM file it recovered 119.68 BPM at 0.99 confidence and
exactly 48 onsets (24 kicks + 24 offbeat hats) — and immediately exposed two
start-of-track bugs the whole unit-test suite had missed, because every test
asserted on steady state and none looked at how a track *begins*. Filed as #44,
fixed the same session: tempo now locks in ~1 s instead of 6 (`beat_count` 11 → 21
of 24 on that file), and `_norm` fields no longer flash full-scale on frame 0.

Worth recording that the fix originally proposed in #44 — seeding `rolling_max` to
`agc_floor` — **does not work**: `max(rolling_max*decay, value)` replaces the seed
whenever `value` exceeds it, which is exactly the flashing case. Ramping the
reported output instead leaves the AGC tracking real transients at full speed
underneath.

**The triple buffer** closes the analysis→render boundary §1 specifies. The
invariant `{back, front, middle} == {0,1,2}` holds by construction because both
sides move an index only via an atomic exchange. Verified over 200,000 frames with
a real producer and consumer thread: **zero torn frames, zero sequence
regressions**, and ~28% of frames skipped — the skip figure matters as much as the
zero, because it proves the test exercised the interesting path rather than the
consumer trivially keeping up.

**Two CI problems, one real.** Linux failed in 41 s — not the expected slow FFmpeg
rebuild but `vcpkg` unable to find `nasm`, which Ubuntu does not ship and vcpkg
has no auto-fetch path for on Linux (unlike Windows, where it downloads a portable
binary — which is why the local build never needed it). Windows then took 24 min
building FFmpeg from source, as predicted.

**Left open deliberately: #46.** Loosening the tempo gate for #44 surfaced a
pre-existing octave-lock weakness — the estimator briefly reports exactly half the
true tempo at *full* confidence before self-correcting. It predates the change and
needs a design decision, not a rushed patch; documented with measured numbers
instead.

**Check-in 11** — accruing. `15 min`

---

## 2026-08-02 — Session 3

Times in UTC; the machine reports `-0700`. This session was the release itself,
handed over mid-flight with [#47](https://github.com/roguen/holocron/pull/47)
open and its Windows check still running.

### Phase 12 · Cutting `v0.1.7`
`01:03 → 02:12` · 69 min wall clock

**Tagged `v0.1.7`.** #47 merged at 01:18:52 once Windows went green, closing #44.
The bump went through as [#48](https://github.com/roguen/holocron/pull/48) and
merged at 02:08:46; the tag sits on that commit, per the rule that the bump and
the tag are the same change.

**`v0.1.7` marks two merges, not one.** `v0.1.6` is tagged at `d00a7a7`, and
[#45](https://github.com/roguen/holocron/pull/45) — the FFmpeg decoder and
`holocron-analyze` — landed on `main` after it and was never tagged. The release
therefore covers #45 *and* #47. Worth noting that #38 would not have caught this:
it checks that the three files agree with each other, not that a merge to `main`
ever reaches a tag. Nothing does.

**Squash merges and `strict_up_to_date` interact, and the interaction is a gate.**
Because every PR to `main` is squashed, `development` never contains `main`'s tip
afterwards, and `main` requires branches to be up to date. So #48 sat at
`mergeStateStatus: BEHIND` and was unmergeable until `development` was reset onto
`main` and the bump replayed. **This is not optional and it is not a one-off** —
it is required after every single merge to `main`, and the reset is a force-push.
Verified lossless first: `git diff origin/main development` was empty before the
reset, so the squash had captured everything.

**A new trap, alongside the encoding one: `git tag -F` strips lines beginning
with `#`.** The default cleanup mode treats them as comments. The v0.1.7
annotation referenced `#45` and `#47` at the start of three lines, and all three
sentences were silently deleted — the tag published with paragraphs beginning
mid-sentence. Caught by reading the tag back rather than by any error, because
there is no error. Fixed by re-tagging with `--cleanup=verbatim` and force-pushing
the tag. **Read an annotation back after writing it**, and prefer not to start a
line with `#` at all.

**Windows CI takes ~23 min because the binary cache is being poisoned, not
because FFmpeg is slow.** The #48 job reported `Cache hit` on its primary key and
restored successfully, then **restored 6 of 12 packages and rebuilt the other
six** — `pkgconf` alone cost 43 s before `ffmpeg-*` even started. The cache it hit
had been written by the *cancelled* run superseded minutes earlier: a cancelled
run still executes its post-steps and saves whatever `archives` directory exists
at that moment. `actions/cache` never overwrites an existing key, so the run that
completed properly logged `Cache hit occurred on the primary key, not saving
cache` — the partial cache is pinned to that key for good.

The cache listing corroborates it directly. The **same key** holds **100 MB on
`refs/heads/main` but 75 MB on `refs/pull/47/merge`**, and 52 MB against 26 MB on
an earlier pair. Every restarted or superseded run poisons its own ref's cache and
every later run on that ref pays to rebuild the difference. Measured cost:
**25m41s on #47, 22m43s on #48**, against 61 s for the whole Linux job. The
standard fix is a rolling key — append the run id to the save key and let
`restore-keys` match the prefix — so a partial cache is superseded rather than
pinned.

**Check-in 12** — accruing. `15 min`

### Phase 13 · The spine
`02:15 → 03:35`

**`holocron` plays a file and draws it.** Verified on the rack rather than
asserted: GL 4.5 core on the RX 6800, WASAPI at 441 frames per period, 420
frames drawn against 672 published analysis frames, zero dropouts. Tagged
`v0.1.8`.

**The ~23-minute Windows CI job was never FFmpeg.** A cancelled run still runs
its post-steps, so it saves a *partial* vcpkg archive; `actions/cache` never
overwrites an existing key, so the run that completed properly found its key
taken, logged `not saving cache`, and threw its complete archive away. The
partial one was pinned to that key permanently and every later run rebuilt the
difference. Visible directly in the cache listing: the **same key** held 100 MB
on `refs/heads/main` and 75 MB on `refs/pull/47/merge`. A rolling key fixed it.
**Measured 25.7 min before, 1.7 min after** — the single biggest change to how
fast this project can be worked on, and it was a two-line diff.

**The Linux job paid for itself again.** `SdlSink` compiled clean on MSVC and
failed on GCC: `-Wold-style-cast` fires on the C-style cast inside SDL's own
`SDL_AUDIO_DEVICE_DEFAULT_PLAYBACK` macro, expanded at our use site. MSVC has no
equivalent warning. Exactly what the comment at the top of `ci.yml` claims the
job is for, happening for real.

**Two metrics were written and deleted for saying nothing**, which is worth
recording because both looked reasonable when written. `underrun_frames()` would
have read zero forever, since the sink always satisfies what SDL asks for.
`starved_callbacks()` replaced it and fired on nearly *every* callback against a
real device — SDL's get-callback runs precisely when the stream needs data, so an
empty queue at entry is the normal steady state. SDL exposes no underrun
counter; that layer simply cannot measure it. The producer above it can, and
`PcmRing::silence_padded()` does.

**The honest metric found a real bug within one run**: 12,348 frames of silence
over seven seconds — audible, and invisible before it was counted. Cause is
Windows' ~15.6 ms default timer resolution making a "2 ms" back-pressure sleep
cost fifteen, against a ring only four periods (~40 ms) deep. Sixteen periods
plus a prefill before the device starts pulling took it to zero. **A number that
reports zero because it cannot see anything is worse than no number**, because it
is mistaken for evidence.

**Rendering to a file caught two defects nothing else would have.** `band_env`
drawn as a ghost bar *behind* `band_norm` was completely invisible — the
auto-gained bar is almost always the taller of the two — and the layout left the
bottom third of a 720p window empty. Both found by writing a BMP and looking at
it. This is the `holocron-analyze` argument one layer up: a facet that draws the
wrong thing and one that draws the right thing have identical exit codes, so
`--frames N --shot out.bmp` is in the tool rather than in a throwaway script.

**Left open deliberately: #53.** The analysis tap is at the decode point, not the
playback point §1 specifies, so the visuals lead the sound by the ring depth.
Fixing it needs a real device clock — which is `WasapiSink` — and needs something
other than `TripleBuffer` to select from, since a triple buffer publishes only
the newest value by design. That structural consequence is better known before
`WasapiSink` is written than after.

**Also closed: #13 and #3**, both answered by shipped code and both still open.
#13 still carried the **blocker** label while `CLAUDE.md` said nothing blocks M1.

**Check-in 13** — accruing. `15 min`

### Phase 14 · `WasapiSink`, and holding a tag on purpose
`03:35 → 05:00`

**The bit-perfect path is real and was measured, not asserted.** Exclusive mode
opens at **160 frames per period — about 3.6 ms — against shared mode's 1056**,
with zero dropouts and a genuine `IAudioClock`. Tagged `v0.1.9`.

**The tag was deliberately held one release, and that was the right call.** At
`v0.1.8` the exclusive path was written, compiled, and had never executed: the
theater HDMI endpoint refused exclusive mode by policy, so format negotiation,
the aligned-buffer retry and the event loop under a real exclusive stream were
all implemented on faith. Tagging then would have put a false claim in the one
place nobody re-reads. `CLAUDE.md` carried "implemented and unverified" until it
stopped being true.

**Two decisions were made before the code, not during it.** #36: no integer
passthrough, because binary32's 24-bit significand makes the float round-trip
exact for 16- and 24-bit sources — proved **by exhaustion**, all 65,536 and all
16,777,216 values, with the 32-bit failure pinned as a test that asserts
*inequality* so the stated limit cannot quietly go stale. #32: no automatic rate
fallback, because a sink that quietly resamples has broken the promise with no
way to detect it.

**Exclusive mode needs TWO checkboxes and the second one is not discoverable.**
"Allow applications to take exclusive control" permits it; "Give exclusive mode
applications priority" lets it preempt a stream already running. With only the
first ticked, `open()` returns `kDeviceBusy` whenever anything else is playing —
which on a desktop is most of the time. The first attempt hit exactly that and
looked like a failure when it was progress. Both cases now print which box to
tick.

**The Linux job earned its keep three times in one cycle**, and the third is the
interesting one. It rejected an old-style cast inside an SDL macro that MSVC has
no warning for; it forced the SYSTEM include treatment that followed; and then
it caught a **behavioural divergence that compiled cleanly on both platforms** —
the non-Windows `WasapiSink` stub skipped the argument validation the Windows
path performed, so one interface gave two different answers to "did I pass
something malformed". That is not a compiler difference. It is a logic bug MSVC
compiles and runs happily, found only because the same test ran against the
other build of the same file. **That is the argument for keeping
`wasapi_sink.cpp` in the Linux build rather than excluding it**: a backend
excluded from a build is a backend nobody notices breaking.

**A documented trap bit anyway.** `git tag -F` strips lines beginning with `#`
as comments, and the `v0.1.7` annotation opened three paragraphs with issue
references — all three sentences silently deleted, no error, caught only by
reading the tag back. Now in `CLAUDE.md` next to the PowerShell encoding
warning, with the cost attached. Worth noting the encoding warning was already
three paragraphs long two screens above, and did not prevent
`Out-File -Encoding utf8` putting a BOM at the front of a commit *subject* the
same session. **A warning without a cost attached gets skimmed.**

**Check-in 14** — accruing. `15 min`

### Phase 15 · The tap, and the end of M1's spine
`05:00 → 06:05`

**`holocron` now draws the frame the speakers are producing.** Tagged
`v0.1.10`. Measured on the rack: **51.1 ms of correction** against the old
newest-wins behaviour — about a fifth of a beat at 120 BPM.

**The fix needed a structure `TripleBuffer` deliberately is not.** A triple
buffer answers *"what is the newest frame"*, correctly and by design. Placing
the tap needs *"which frame is the speaker producing now"*, and that requires
frames a newest-wins publication has already thrown away. Nothing about
`TripleBuffer` was wrong — **the player was asking it the wrong question**, which
is a more useful way to describe #53 than calling it a bug.

`FrameHistory` keeps a bounded window and selects by position. Same SPSC
contract, same never-block rule, tearing handled the other way round: every slot
stays readable, so the consumer copies and *then* checks whether the producer
lapped it. A stale frame for one render frame is invisible; a torn one is a
glitch.

**Position is the analysis window's centre, not its start.** Frame *k* covers
samples `[k*kHopSize, k*kHopSize + kFftSize)`, so keying on the start would put
every frame `kFftSize/2` early — 21 ms, a visible lead still present after the
lead had supposedly been fixed. Worth recording because it would have looked
like the fix not working rather than like an off-by-one in the key.

**Three bugs found building it, and each was found by a different thing.**

- An **off-by-one in the safe window**: slot `head-N` is the one the producer may
  be filling right now, since `head` is incremented after the write and the
  indices collide modulo N — so N−1 slots are readable, not N. Every ordinary
  lookup passed. Caught by the single test that drives the ring past its own
  length and then asks for something older than the window, where the fallback
  lands exactly on the contested slot.
- A **stack overflow**: `FrameHistory` stores slots inline, so 128 `AudioFrame`s
  is ~1.38 MB against Windows' 1 MB default stack. Crashed with `0xC00000FD`
  before `main()` ran a statement — no output, no hint. Found only by running it.
- **`SdlSink`'s clock was wrong**, counting app-side frames while reporting the
  device rate. Wrong whenever SDL resampled, and invisible for two releases
  because nothing had ever divided by the rate. Found by being the first caller
  that needed seconds rather than a number to compare against itself.

**A metric that could not lie is what made the release honest.** The player
reports what newest-wins *would* have shown, so "the tap is fixed" is a measured
51.1 ms rather than an assertion. Same pattern as `PcmRing::silence_padded()`
two phases earlier, and the same lesson: the useful number is the one that can
come back bad.

**`v0.1.10` is the first two-digit patch component.** Sorted as strings,
`"0.1.10"` precedes `"0.1.9"`. Anything comparing tags needs
`--sort=v:refname`; plain `sort` will pick the wrong latest.

**Check-in 15** — accruing. `15 min`

### Phase 16 · Closing the backlog that had gone quietly stale
`06:05 → 07:40`

Tagged `v0.1.11`. Six issues closed, and the pattern across them is worth naming:
**every one was something that had drifted out of true while nobody was looking.**

**#46, the tempo octave.** For ~0.7 s the estimator reported exactly half the true
tempo at full confidence. The root cause was not the octave ambiguity everyone
reaches for — it was that a candidate period could win on **less than two periods
of evidence**, and the per-lag normalisation divides by the number of overlapping
terms, so the longest lags were averaged over a handful of samples and were
actively *biased* toward slow tempi. Requiring two periods fixed it and made #44's
warm-up better rather than worse. Confidence is now scaled by evidence, so a thin
estimate says it is thin.

**#33 and #38, the CI checks.** Both would have caught mistakes made the same day.
The mojibake patterns had to be written as **hex escapes** — spelling them
literally put the hunted byte sequences into the workflow, and the first run
flagged `ci.yml` as the sole offender in the tree. The version check refuses to
report success when it cannot find a version at all, because three failed greps
produce three empty strings that compare equal: the naive form passes loudest
exactly when it has stopped working.

**#7, the notices.** This only became a real compliance gap *this session* — the
morning's tree produced no binary anyone could run. The important finding was that
**linkage had to be checked, not inferred**: the Linux link line shows static
archives, and Windows ships DLLs. Getting that backwards in a notices file would
have been worse than having no file, because it reads as authoritative.

**#5, clang-format.** Measured before committing: it wants to change **891 of
9,155 lines**, almost all of it *undoing deliberate hand-work* — regrouping
alignment blocks the author split on purpose, rejoining calls wrapped for
readability. So both config files ship as **descriptive, not enforced**. Gating
would have failed on day one, and the honest options then are "reformat
everything" or "lower the bar".

**#18, the drift checks.** The old secrets check tested **one pattern out of six**
`.gitignore` treats as secret-bearing. A check covering a sixth of what its name
claims is worse than none, because the green tick is read as the full claim.

**The README said the project does not run.** Marked M1 "next", said "Nothing runs
yet", described `WasapiSink` in the future tense, and carried two "Open question"
sections for questions long since answered and shipped. Same failure as the stale
`CLAUDE.md` that nearly cost the last handoff rework, one level further out: a
stale CLAUDE.md misleads the next session, a stale README misleads everyone else.

**A self-inflicted one, recorded because the lesson is cheap here and expensive
later.** Rewriting a block of the README with PowerShell string surgery threw
midway through, and `WriteAllText` then ran with a null — **truncating the file to
zero bytes**. Recovered from git in one command because it was committed, at the
cost of redoing four edits. The rule that follows: use the editing tool for
editing, not `Substring` arithmetic on a whole file.

**Check-in 16** — accruing. `15 min`

### Phase 17 · M2 begins
`07:40 → 09:10`

Tagged `v0.1.12`. **A crystal renders, driven by the music**, with bit-perfect
audio and zero dropouts.

**The format.** A crystal is `<stem>.frag` plus `<stem>.toml`, and the manifest
binds GLSL uniforms to `AudioFrame` fields **by name**. Every name is validated
at load against the binding table — a typo produces an error naming the bad
field, the uniform, and the whole valid vocabulary. Without that the uniform
silently stays zero, the shader compiles, the crystal renders, and nothing moves.
That is the failure worth an afternoon, prevented by a table lookup.

**Three layers, split by what can be proven where**, and the split is the design
rather than a consequence of it. `frame_binding.hpp` answers "what is the value
of the field called X" with no GL and no parser. `crystal.hpp` loads and
validates with no GL. `CrystalFacet` compiles and draws. Everything checkable
without a GPU is checked in CI on both platforms, which leaves the renderer
narrow enough to verify from **one screenshot** — the same argument
`holocron-analyze` made for the analysis stage, one layer up.

**The coverage test is the one worth remembering.** A field on `AudioFrame` that
is missing from the binding table is invisible to every crystal, which from an
author's side is indistinguishable from the feature not existing — and the
obvious response would be to add it to `AudioFrame` *again*. So coverage is
checked against the struct's **bytes**, not a hand-kept list, because a hand-kept
list drifts exactly the way the table would. A second pin on the binding count
caught a hand-count that had forgotten `waveform`, on its first run.

**Looking at the first render found two defects immediately**, and both were
technical rather than aesthetic — a distinction worth holding onto. Bands sampled
with nearest-neighbour produced 32 hard sectors, with visible wedges cut into the
ring wherever adjacent bands differed; they are a coarse sampling of a continuous
spectrum and drawing them as discrete was simply the wrong reading. And a linear
angle mapping put every low band on one side, so on bass-heavy material the whole
shape leaned and read as a bug. Neither was visible from an exit code. **Third
time `--shot` has paid for itself.**

**What was deliberately NOT decided:** whether it looks good. `crystals/pulse` is
honest rather than pretty — it exists so the pipeline can be proven with
something whose correct behaviour is obvious at a glance. The visual language is
the owner's call and is not a screenshot decision.

**Also this phase:** six backlog issues closed (#7, #5, #18, #30, #4) and the
README, which had been telling anyone who found the project that it does not run.

**Check-in 17** — accruing. `15 min`

The second interaction of the session — "how long does this take" — is scored
zero on the same rule that zeroed two interactions in session 1: it was a status
query, not a reaction to something raised. The force-push decision was raised and
answered, and counts.

---

## 2026-08-02 / 08-03 — Session 4

**Agent-active time was not instrumented this session, and none is claimed.**
Turn boundaries were not stamped, so the only defensible wall-clock figure is the
span between merges to `main`, which is reported below as a *span* rather than as
work — it contains long stretches where nothing was running.

### Span, measured from `main`

`2026-08-02 21:45` (first merge, #76) → `2026-08-03 19:05` (v0.1.14, #92)
· **21 h 20 m elapsed**

That number is a bound, not an effort figure. It brackets the work; it does not
measure it, and it must not be read as 21 hours of anything.

| | |
|---|---|
| **Your time** | **165 min** — 11 check-ins × 15 |
| **Background compute** | **zero.** No subagents were used at any point. |
| **Output** | 2 tags (`v0.1.13`, `v0.1.14`) · **12 PRs merged, none open** · 6 issues closed, 2 opened and closed within the session · 137 → **173 tests** |

### What the session actually did

**M2's authoring loop, end to end.** Hot reload (#74), then the vault (#77), then
`gatekeeper.toml` loading and `--calibrate`. The plumbing of M2 is now complete
and only the visual language remains, which is the owner's call.

**The number only the owner could measure got measured.** `--trim-ms` is zero,
bracketed against ±40 on the rack. It had been outstanding since M1 and is the
one item every prior handoff listed as blocked on him.

### Two interactions scored zero

"Summarize what we're talking about related to licenses" was a status query
rather than a reaction to something raised — the same rule that zeroed two
interactions in session 1 and one in session 3. "I am ready to run the test"
arrived unprompted mid-turn and is an unblock, not a reaction.

Both understate the real figure, and the caveat recorded at the bottom of this
page still stands: if unprompted messages should count, this convention needs
adjusting rather than reinterpreting per session.

### The owner's own bench time is NOT in the 165 minutes

He ran the calibration three times against a real track — a baseline and two
bracket runs — and judged each by ear. That is real time at the rack and it is
**unmeasured**, because the convention counts interruptions and has no provision
for the owner doing hands-on work the agent cannot do. It is the first session
where that gap has mattered, and it will matter again for every remaining
owner-only item: judging `pulse`, and deciding M2's visual language.

Worth deciding whether bench time should be logged separately rather than folded
into a 15-minute check-in that does not describe it.

### A note on batching, which did not go well this session

Eleven check-ins is high. Several were unavoidable — the live measurement is
inherently a back-and-forth, and the licence scope was a decision only he could
make. But at least two could have been bundled: the "which of these three next"
question and the "shall I merge to main" question arrived one turn apart and were
the same kind of ask.

---

## 2026-08-04 — Session 5

**Agent-active time was not instrumented and none is claimed.** Turn boundaries
were not stamped, so there is no defensible wall-clock figure for this session
and none is offered. The counts below are exact; the duration is simply not
measured.

| | |
|---|---|
| **Your time** | **~195 min** — approximately 13 check-ins × 15 |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **`v0.1.16`** · **6 PRs merged (#103, #105, #106, #107, #109, and the merge-down #111)** · 3 issues opened, 2 closed on the merge to `main` · 173 → **241 tests** |

### What the session did

**M5's headline result: Holocron is offered as a cast target in Plexamp.**
Confirmed on the phone, and it took the whole session to get there because the
mechanism is not what the prior art implies.

GDM discovery landed first and cleanly — announcement, `/resources`, timeline
endpoints, verified against a real search from the LAN. Then the device did not
appear in Plexamp, and did not appear in Plex Web either, which is what cracked
it: **a browser app cannot do multicast at all**, so its device list is scoped to
the Plex account rather than to the local network. Four things are needed, not
one; see [[Decision-Log]] D-031.

Nothing plays over Plex yet. The session ended holding the exact `playMedia`
request Plexamp sends, captured from the request log, which is what the next
deliverable gets written against.

### Batching did NOT go the way the rule intends, and an earlier version of this
### entry claimed otherwise

This block first read "one check-in, at the very start", written after the first
merge. That was true at the time and wrong by the end: roughly **nine** rounds
followed, most of them the agent asking the owner to try something on the phone
and report back.

**The honest reading is that most of them were unavoidable and one was not.**
Every question the protocol raised could only be answered by a real Plexamp on a
real phone — there is no specification, no conformance suite, and no way to
simulate the client. That is a genuinely interactive measurement, like the trim
in session 4.

The avoidable one: `navigation` was removed from the announced capabilities on
design grounds, and putting it back cost a full round trip that proved nothing.
**Match the reference implementation first and trim later with evidence** — with
no specification, a deviation that looks harmless is indistinguishable from a
protocol mistake.

Two rounds were also spent on a failure that was not a failure at all: a command
copied with a stray trailing backslash was silently ignored, printed usage, and
presented as "Holocron does not appear in Plexamp". Fixed as #104.

### The owner's own bench time is NOT in the ~135 minutes

He ran the player and watched a phone perhaps a dozen times, and pasted several
hundred lines of console output back. Same gap noted in session 4: the
convention counts interruptions and has no provision for hands-on work only he
can do. It is now the second session where that has been the larger share.

### The session kept going, and this block was rewritten twice

It first said "one check-in" and "nothing was merged to `main`". Both were true
when written and neither survived the session. Corrected in place rather than
appended to, because a time log that has to be read chronologically to find the
true number is not a record.

The session ran long enough to cover discovery, the account link, the play
command, the playback-session restructure, timeline reporting, `v0.1.16`, and the
merge to `main`. Treating it as one entry is the honest framing — there was no
natural break.

### Two skills were added, and the reason is this page

`land` and `handoff`, under `.claude/skills/`. Both encode rituals that were
being performed from memory every time, and both cover steps that **fail
silently** when skipped — `--cleanup=verbatim`, resetting `development` after a
squash-merge, reading a tag annotation back, checking for mojibake by byte count.

`handoff`'s first instruction is to verify state with commands rather than recall
it. That is a direct consequence of this entry needing correction twice.

---

## 2026-08-08 — Session 6

**No wall clock is claimed.** Turn boundaries were not stamped, so there is no
defensible duration and none is offered. The counts below are exact.

| | |
|---|---|
| **Your time** | **105 min** — 7 check-ins × 15 |
| **Your bench time** | **six casts, measured by the tracks.** A full play of "Stinkfist" (5:11); an album run with skips and `skipTo`; a scrubbing session across "H." and "Eulogy"; a mixed run over Bob Seger, Skrillex and Breaking Benjamin including a volume drag; a "play next" trial; and a shuffle trial. Counted separately because the convention has no slot for it, and it was **the larger share of his involvement and the thing every fix depended on**. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **4 PRs merged (PR #117, PR #119, PR #123, PR #125)** · **`v0.2.0` tagged — M5 done** · 8 issues opened, 3 closed on the merge to `main` · 249 → **304 tests** |

### The session picked up a handoff and closed the gap it named

The handoff's first instruction was to get one real cast logged before writing
any code, because auto-advance had never been observed working and the previous
run's silence could not distinguish "the branch never ran" from "it ran and did
nothing". That instruction was followed and it was the right one — the log
answered three questions at once and produced two bugs that were not on anyone's
list.

**Batching worked.** Two check-ins for a session that fixed three bugs and landed
a subsystem. The first bundled the cast request with the token-revocation note;
the whole of the palette and the image decoder were built while waiting for the
reply, because neither depended on the answer.

### What the log gave up, and why it took a session last time

`end of track` never printed, which established that the advance branch was not
reached and **nothing more**. The branch was gated on `timeline.state`, a value
printed nowhere — so a shut gate and an unnoticed track end produce byte-for-byte
identical logs.

That is the generalisation of session 5's instrumentation lesson, and it is worth
stating in its stronger form: **a value a branch depends on and no log prints is a
branch that cannot be diagnosed.** Session 5 learned that a log line removed for
readability is an instrument removed. This one learned that an instrument that was
never installed is the same defect, and harder to notice because nothing was taken
away.

Both of the owner's incidental remarks were real bugs. "I had to start on the
first song or it would not render progress" was one cause with two symptoms, and
it is the third time in this project that **a reported symptom has been the
diagnosis**.

### Everything was verified before it was claimed, and the order mattered

The session ran three cast-and-report cycles rather than one, and each was cheap
because each answered a specific question that had been written down first:

1. **Does the end of a track get noticed?** Answered no, with the reason.
2. **Do advance, `skipTo` and the palette work?** Answered yes on all three.
3. **Does seeking work, including while paused and backwards near a track end?**
   Answered yes on all three.

**Nothing was released until the third came back.** `v0.2.0` was held on
`development` through two of those cycles specifically because a tag is a claim, and
at that point three of the four things landed had never been observed working.

### `seekTo` landed the same session it was identified as the last gap

`Decoder` had no seek at all (#108), so a start offset was reached by decoding and
discarding — correct for every source and genuinely slow on a remote track, since
the prefix really is downloaded. Now it seeks when the source allows and winds
forward when it does not, which is the honest split.

The session-level seek is a **restart at an offset** rather than a message to the
decode thread. Seeking has to invalidate the decoder position, the PCM ring, the
analysis history the tap selects from, and the base the device clock is measured
against; `start()` already does all four and is the path every cast exercises. A
second in-place seek would have shared none of that testing to save one device
reopen — the same reopen that already happens between tracks.

### Two bugs found by reading the owner's log rather than by testing

Neither was reported as a symptom; both were visible in the transcript of a
successful run.

**Shuffle is ignored** (#120). `create_play_queue` hardcodes `shuffle=0`, so a
`createPlayQueue` carrying `shuffle=1` still asks the server for an ordered queue.
The server is what shuffles, so the album played in order with shuffle on.

**A queue is never re-read** (#121). This is the one that matters, and it came from
the owner naming his real usage: albums *and* one-off songs queued up next. Adding a
track with "play next" changes the queue server-side and bumps `playQueueVersion` —
which the player already parses and reports and never compares against anything. So
the added track is invisible. Deliberately **not** fixed by guessing: it needs a
captured log of a real "play next" first, which is the discipline that settled the
timeline attributes and #114.

### After the tag: the queue work, and what the logs kept giving up

`v0.2.0` was not the end of the session. Three more fixes followed, and **all
three were found by reading the owner's logs rather than from anything he
reported**:

- **`refreshPlayQueue` is the "play next" mechanism** (#121). The previous entry
  says this was deliberately left unfixed pending a real capture, because two
  mechanisms were plausible and neither was checkable from the protocol's shape.
  The capture arrived and settled it in one line: the controller *tells* the
  player its queue changed. One of the two guesses was wrong. Not writing code
  against a guess was the right call and it cost the owner two minutes.
- **Shuffle was hardcoded off** (#120). The server orders the queue, so
  `shuffle=0` produced an ordered album no matter what the phone asked for.
- **Skipping while paused resumed playback.** Visible as `pause`, `skipNext`,
  `pause` again — Plexamp correcting a player that had started playing.

**A slider drag is one log line plus a count now.** One volume drag produced 44
consecutive `setParameters` lines in a log of about fifty. Collapsed rather than
dropped, which is the distinction this project already learned the hard way.

### One finding that is not a defect, and saying so is the point

The owner reported shuffle as "kind of funky — the shuffle button going straight
into a track rather than toggling". That is **Plexamp**, and it is worth writing
down because it will be re-encountered and re-investigated otherwise: shuffle in
the Plex protocol is a **queue-construction parameter, not a player-side toggle**.
Pressing it builds an entirely new queue and starts it at position 0. Every
shuffle press in the log is a fresh `createPlayQueue` with a new id and no `key`
naming the current track.

Continuing the current track and shuffling around it was considered and rejected:
it would mean playing something the controller is not displaying, which is the
exact divergence that made Plexamp take control back in earlier sessions.

### What is still not done

No artwork cache, so the same sleeve is re-fetched fifteen times an album (#118).
Genre and year are empty — not on a Plex `Track` element, and a second request per
track was judged not worth it. PNG art cannot decode (#116). Phone volume does not
reach the receiver (#126) — logged under M7 and **explicitly deprioritised by the
owner**, which is recorded so it is not re-argued.

Two feature requests arrived and were filed rather than built: lyrics over the
visualization (#122, M6, needs text rendering the project does not have) and a
**stick figure fight choreographed to the music** (#127, M2). The second is filed
under M2 rather than M3 because it does *not* need animation state: figures as
signed distance fields, and choreography as a hash of the bar number, is
deterministic and stateless and therefore expressible as a crystal. Its real
blocker is #94 — a pulse is forgiving of 100 ms of beat drift and a sword clash is
not.

---

## 2026-08-09 — Session 7

**No wall clock is claimed.** Turn boundaries were not stamped. The counts are
exact.

| | |
|---|---|
| **Your time** | **90 min** — 6 check-ins × 15 |
| **Your bench time** | **three casts**, plus a control-page session on the phone. Counted separately, and once again the larger share of his involvement. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **`v0.2.2` tagged** · **6 PRs merged (#131, #132, #134, #135, #136, #137, #138)** · 5 issues opened, 3 closed on the merge to `main` · 304 → **324 tests** |

### The session ran mostly autonomously, at the owner's instruction

> "advance this project as much as you possibly can autonomously before you reach
> back out to me… Follow your own recommendations where there are decision points.
> We can come back and revise later if they don't end up working out."

That changed the shape of the work rather than only its pace. Decisions that would
previously have been a check-in were made and *recorded with their rejected
alternative*, which is what makes them reversible later: D-034 and D-035 both exist
because of this instruction.

The instruction also included "if you run into a roadblock on one stream, start
working on another", and that happened twice — the lyric work is blocked on knowing
whether the library has synced lyrics, and M3 was deliberately not started while
the owner still had two unverified commits to judge.

### What landed

**Issue 94, the beat grid.** The phase was nudged toward the nearest beat by
*every* onset, and ordinary off-beat content dragged it, so the grid settled
wherever the rhythmic figure put it. Replaced by correlating seconds of onset
history against a pulse train. **Measured 0.0 ms median on a real track**, from a
per-track error of up to 100 ms.

**A control surface**, text rendering with no font dependency, an artwork cache,
container tags, and `duel` — the stick-figure fight the owner asked for.

### Two measurements agreeing is what justified a compensation

The flux-lag compensation in the beat fix was **explicitly refused first**, on the
grounds that one measurement cannot distinguish a property of the instrument from a
property of the test signal. A synthetic click track said +25 ms. The real Skrillex
track from the issue report said +32 ms. Two signals with nothing in common but the
analysis that measured them, agreeing on direction and rough size — which is the
standard D-028 held `--trim-ms` to, and the reason that number is trusted.

That sequence is worth keeping: refuse, find a second independent measurement,
then compensate.

### The rendered frame caught what reading could not, five times

A pattern strong enough to state as a rule: **for anything visual, the screenshot
is the test.** All five compiled cleanly and were obvious on sight — both figures
facing outward from an inverted mirror; limbs thicker than the gaps between them;
every strike swinging downward past the opponent's knees; the head detaching from
the body under recoil, because it had only ever been held on by a smooth-union
overlap; and a hard-edged scrim cutting a seam across the fighters' legs.

### And once the instrument was wrong, not the thing measured

A frame in a contact sheet appeared entirely white and was attributed to the
shader, with a NaN guard added for it. **It was the montage script**: PowerShell's
`[int]` does banker's rounding, so `[int]($i/2)` sent one image to the wrong row
and left a cell unwritten — transparent, which renders white. Measuring the frames
gave a mean channel of 11–15 out of 255.

This is the fourth time in this project that a wrong answer came from the
instrument rather than the quantity, after the three `--trim-ms` failures in D-028.
The guard was kept because coincident joints are reachable from any future move,
but it fixed nothing observed and the commit says so.

### The Linux job earned its place again

`std::pow` without `<cmath>` — MSVC pulls it in transitively and GCC does not.
Fixed by using `palette.hpp`'s own tested `linear_to_srgb`, which is the real
piecewise curve and the exact inverse of what the palette applied on the way in.

### What was NOT done

**M3's compositor was deliberately not started.** Its first step reroutes crystals
through a framebuffer, and handing the owner a build with the picture path in flux
while he was judging whether `duel` looked right would have made both harder to
assess. Stated as a judgement call he could overrule.

**Two commits sit on `development` unverified** — the control-page race fix and the
`duel` rework. No release was cut for them, because a tag is a claim.

---

## Notes on the accounting

**~70 minutes were a hard block**, not work — a session limit that reset at 11:40.
Counted separately because folding it into either column would misrepresent both.

**Idle time is still not measured *for session 1*.** No "agent active" figure is
claimed there, because the gap between a turn ending and the next reply was not
recorded. **From session 2 it is:** turn boundaries are timestamped at the top of
each session block, and session 2 turn 1 reports a measured 6 min 15 s of agent-active
time. Idle is the interval between one check-in timestamp and the next
prompt-received timestamp, and it is now a measurement rather than an estimate.

**Two interactions scored zero.** The request to start this wiki arrived unprompted
mid-turn, and "my limit has been reset" was an unblock rather than a reaction. The
rule counts only reactions to something raised, so neither registers — which
understates the real figure. Worth adjusting if unprompted messages should count.

**The batching incentive is working.** Check-in 2 bundled three decisions into one
interruption: 15 minutes instead of 45.

---

## 2026-08-09 — Session 8

**No wall clock is claimed.** Turn boundaries were not stamped. The counts are
exact.

| | |
|---|---|
| **Your time** | **15 min** — 1 check-in, batching three asks into one interruption |
| **Your bench time** | **not yet spent.** Two builds are staged for it; see below. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **3 PRs opened (142, 143, 145), none merged** · 4 issues opened (140, 141, 144, and 139 closed by 142) · **324 tests, unchanged** |

### M3 started, and its first two steps are written and measured

**The compositor (issue 139).** The picture is drawn into a `GL_RGBA16F`
off-screen layer and a compositing pass puts it on the window. Three of the four
decisions the issue carried went the way it recommended; the fourth did not, and
the reason is recorded in D-036.

**The crossfade (issue 140).** Switching crystal now fades over 0.4 s instead of
cutting. That is the layer stack's second user, and the thing that proves the
two-layer path actually runs — a path that has never run is a path that does not
work.

### The compositor's cost was measured, and it settles a worry the issue raised

**0.06 ms per frame at 3840×2160** on the RX 6800, from three repetitions timed as
the slope between 500 and 4000 frames so process startup cancels out. `pulse` went
0.238 → 0.300 ms; `duel` 1.299 → 1.356 ms. The two agreeing on the increment is
what says it is a fixed extra pass rather than something proportional to the
crystal.

**So `--trim-ms` does not need re-measuring**, which both issue 139 and the session
7 handoff said it would. The pass is an extra draw call inside the same frame
before the same swap — no buffering stage, only 0.06 ms of GPU time, against a trim
of −90 ms recorded on a 5 ms grid.

### The measurement was impossible until a config bug was found

Every run came back at exactly 16.7 ms per frame regardless of resolution — 4K and
640×360 both landing on the refresh interval, which is the signature of a
frame-rate measurement that is really measuring the monitor. `gatekeeper.toml`'s
`vsync` and `gl_debug` were parsed, validated, and then never handed to the window.
`CLAUDE.md` listed both as live. Issue 141, fixed inside PR 142.

### A transition cannot be checked with a screenshot, and pretending otherwise cost time

0.4 s is about 24 frames. `--frames N --shot` writes the last one, and the offset
between launching the player and posting a switch to the control page is not
controllable to that precision. Runs a third of a second apart looked identical
enough that "it works" and "it snaps instantly" were indistinguishable.

Two things settled it and neither would have alone: the duration was **temporarily
raised to 3 s**, where the timing slop stops mattering and the blend is
unmistakable, and the **measured length is now printed** — `crossfade done in
400 ms`. The picture proves the mechanism; the number proves the duration.

A tooling trap surfaced in the middle of that: `Copy-Item` carries the *source*
file's timestamp, so restoring a parked copy moves mtime backwards and Ninja does
not rebuild. The 3-second experiment appeared to survive the restore, and the only
tell was the printed duration reading 3002 ms from a source that said 0.40.

### What was deliberately NOT done

**Issue 127, `duel`'s next iteration.** It builds directly on the `duel` rework the
owner has not yet judged. Adding combos and bar structure on top of an unverified
move vocabulary compounds work that may need undoing.

**No new tests, and this is a real gap.** The compositor, the render target and the
crossfade are all GPU code, and CI has no GL context — the Linux job runs without a
GPU and the Windows job has no display. Everything here was verified by screenshot
and by measurement on the rack machine, which is the project's stated position for
renderer code, but it means three new files have no automated coverage at all. A
headless GL job on Mesa's software renderer is the obvious answer and was not
attempted.

### What is blocked

**Merging.** The three PRs are green and cannot be merged from here — the tooling
refused `gh pr merge` on this session. They are stacked in order 142 → 143 → 145,
so merging them in that order needs no conflict resolution.

**Everything on the rack.** Two builds are staged for one sitting:
`Development\holocron-verify` is `development` HEAD, for the two commits from
session 7 that have never been confirmed; `Development\holocron-m3` is the three
stacked PRs, for the compositor and the crossfade.

**Issue 122, lyrics**, still blocked on whether the library has synced lyrics.

---

## 2026-08-09 — Session 8, second half

Continues the block above, after the owner tested both builds on the rack and
cleared the backlog to land.

| | |
|---|---|
| **Your time** | **+15 min** — 1 check-in (the test report and the next set of asks) |
| **Your bench time** | **two builds tested from the phone**, casting a Skrillex album, exercising the control page, both skip directions, seeking and pause. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **6 PRs merged (142, 145, 146, 147, 149) and one open (150)** · 3 more issues opened (144, 148, and 122 unblocked) · **324 → 339 tests** |

### Everything the owner asked to verify was confirmed

Both builds ran on the rack. The control page sticks on the first tap with the
highlight matching, the now-playing toggle works both ways, `duel` was judged
correct, the compositor is invisible as intended — *"Nothing looks different"* —
and the crossfade was judged good.

### The Plex lyrics question was answered without him

Issue 122 had been blocked for a session on a question only his server could
answer. It did not need him: the token in `gatekeeper.toml` and two read-only
requests settled it in five minutes.

**Roughly two tracks in five have SYNCED lyrics.** A 40-track sample spread evenly
across all 50,414 tracks in the Music section: 16 `lrc`, 14 `txt` only, 10 with no
lyric stream at all. That proportion is the design constraint, not a footnote —
three tracks in five cannot feed a scrolling display, so the toggle has to say
*why* it is showing nothing.

**A question that blocks a workstream is worth ten minutes of trying to answer it
yourself before it becomes an interruption.** This one had sat through a whole
session as "only the owner can do this" and was not.

### Six fighters, and every fault came from a rendered frame

`duel` gained everything asked for: a shorter torso, longer arms, strikes that
land on the other body, knockdowns with a fall and a get-up, and six fighters in
three planes — one pair per band, the far pairs on the off-beat.

Three faults were found by looking at contact sheets and by nothing else:

- **A guard is not a block.** Every non-attacking fighter used the block pose,
  which puts both fists against the head, so for most of every bar both figures
  stood covering their faces. The rear guard hand in particular sat at
  `shoulder+0.055`, which is exactly the jaw.
- **A body laid flat from a pivot at the heels puts its head off the frame.** The
  first knockdown looked like the figure had been deleted rather than knocked
  over. It curls first now.
- **Three pairs side by side do not fit.** The outer two ran off the edges, so
  they were staged for depth instead — smaller, higher, cooler.

**Nothing connected for two independent reasons, and finding one would not have
fixed it.** Each move picked its own extension by eye against a gap chosen
separately, so even a perfect punch finished short; *and* the impact test asked
whether the two fighters' contact points were near each other, which answers yes
whenever both happen to be reaching.

### The cost was measured before it was optimised

Six fighters came in at **6.02 ms per frame at 4K** against 1.36 for two — 4.4
times the cost for three times the fighters, because every pixel was solving two
distance fields it could not possibly be inside. Bounding the far pairs takes it
to **3.28 ms** with the picture unchanged.

### What is still not verified

**The lyrics have never been seen over a real cast.** The parsing has 15 tests and
both request paths were exercised by hand against the real server in exactly the
form the code builds them, but the drawing needs the phone.

**The tuning page has never been used for an actual measurement.** It was
exercised end to end against a running player — four deltas moved the trim from
−90 to −100 with the accumulation visible in the log — but whether the beat
instrument is legible enough to tune against from the couch is a question the
couch has to answer.

---

## 2026-08-09 — Session 8, third block: M3 finished

| | |
|---|---|
| **Your time** | **+45 min** — 3 check-ins across the block |
| **Your bench time** | **two builds tested from the phone**, earlier in the session. Nothing since. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **`v0.2.3` and `v0.3.0` both tagged** · **13 PRs merged** · 324 → **356 tests** · M3 finished |

### M3 is done, and every figure in the tag was measured

Seven exit criteria in one block: archives, auto-advance, the render scale, the
final pass, bloom, and the C ABI. Nothing in the `v0.3.0` annotation is asserted —
the compositor at 0.06 ms, `duel` at 3.72/1.89/1.08 ms across three scales, grain
dithering a dark patch from 208 to 288 distinct colours, bloom at 70 µs.

### The instruction sharpened, and it changed the pace

> "Quit stopping to ask me about things that are not important like code commits,
> pull requests and handoff docs"

Fair, and it was costing time. Before that point the session was reporting after
nearly every PR. After it, five PRs went from branch to merged without an
interruption.

### A question that had cost a session did not need him at all

Issue 122 was parked in the previous handoff under "what only the owner can do":
does his library have synced lyrics? Two read-only HTTPS requests answered it in
five minutes. **Worth ten minutes of trying before it becomes an interruption.**

### The fifth instrument failure, and the first one that was somebody else's

A 40-track sweep got 404 on every advertised lyric stream and briefly looked like
proof the feature was broken. The same stream had served a body minutes earlier
and served one again minutes later. The instrument was the *server's* transient
state — a kind that cannot be designed out, only noticed by repeating the
measurement.

### Two faults caught by machines rather than by review

The Linux job noticed a diagnostic had been silently dropped in a refactor — the
unused-uniform count, which separates "this crystal ignores the audio" from "this
uniform is misspelled". And a screenshot caught the now-playing scrim upside down:
fully opaque at its top edge, no darkening under the words, under a comment
asserting the opposite. It had shipped and survived review.

### Dead paths refused twice, on purpose

Blend modes were left unwritten until archives gave them a user; the archive
format was committed without a PR until the player wiring existed. The C ABI has
no implementation at all — M4 is when something exists on the far side of it.

---

## 2026-08-09 — Session 9: M4 finished

| | |
|---|---|
| **Your time** | **15 min** — one report, at the end. Nothing was asked mid-session and no sign-off was waited on: five PRs went from branch to tagged release without an interruption. |
| **Your bench time** | **none, and two milestones are now owed one.** Nothing from `v0.3.0` or `v0.4.0` has been on the projector. Asking for that evening is the one thing the closing report requests. |
| **Background compute** | **zero.** No subagents were used. |
| **Output** | **`v0.4.0` tagged** · **5 PRs merged** · 356 → **383 tests** · M4 finished · 2 bugs found and fixed, 1 of them pre-existing |

### M4 is done, and the two hardest parts were not the ones the Roadmap flagged

The Roadmap expected the risk to be the C ABI. That had already been de-risked at
`v0.3.0` and cost nothing. What actually cost the session were two things nobody
had written down, and neither is guessable from libprojectM's documentation.

**libprojectM never calls `glewInit`.** Its Windows build routes every GL call
through GLEW's function-pointer table and leaves initialisation to the host,
because every projectM host links GLEW itself. Holocron uses glad, so all of
GLEW's pointers were null and `projectm_create` died at `0xC0000005` with nothing
printed at all. Found by reading libprojectM's own source for `glewInit` and
finding the only one in its SDL test UI.

**`projectm_opengl_render_frame` binds framebuffer 0 itself.** The M4 exit
criterion assumes you can point libprojectM at a framebuffer. You cannot, in any
shipped version. That was read out of the 4.1.7 source rather than discovered as a
symptom, which is the only reason it did not cost a second debugging session.

### An hour of CI, two wrong diagnoses, and both were real bugs

A Windows CI job ran for over an hour against the 2m37s every run before it took.
Linux passed in 99 seconds throughout.

**The first diagnosis was the Actions cache**, and it was not wrong about
anything except this. The repo had reached **10.02 GB against a 10 GB limit**, 55
entries, because the cache key embeds `github.run_id` and every run therefore
writes a fresh 258 MB Windows blob. That is issue 169, it was genuinely causing
eviction churn, and it is now fixed — restore and save split, key without the run
id, save gated on `success()` so a cancelled run can never pin a partial archive
set. That last part is what issue 49's `run_id` was working around, solved
directly instead.

**It was still not the cause.** What settled it was a probe branch: the same tree
with `vcpkg.json` reverted so the cache key hit exactly, which stalled anyway,
against a `v0.3.0` tree with the same exact hit that passed in 2m34s. The
difference was the code.

**The actual cause: Windows puts up a modal dialog for some image-load failures.**
A test that deliberately loads a corrupt DLL had the loader waiting for somebody
to dismiss a message box on a machine with no desktop.
`SetThreadErrorMode(SEM_FAILCRITICALERRORS)` turns it into a return code. **It
never reproduced locally, and could not have** — an interactive session has
somebody to dismiss it, so the failure only exists on the machine that cannot
show it.

That is the sixth instrument failure in this project and the second in a row that
belonged to somebody else's system rather than to the code being measured.

### A `v0.3.0` bug that had shipped, found by writing an unrelated archive

**`crystals/storm` has been drawing `drift` and not `duel` since M3 shipped.** An
archive opened at *startup* composited only its bottom layer: `layers_wanted` was
a literal 1 and was only ever raised on the *switch* path.

It looks correct the moment you arrow away and back, because that goes through the
switch. Every interactive check of archives went through a switch; nothing had ever
opened on one. Issue 166.

Found because a projectM-plus-crystal archive drew only projectM, and the cause
turned out to predate the projectM work entirely. **The flagship archive of the
last release was broken in the release, and the only reason it was not noticed is
that nobody has looked at `v0.3.0` on the projector.**

### Rejected alternatives, recorded as D-039 through D-042

Four decisions, each naming what was turned down: linking libprojectM through
vcpkg (rejected — it makes the absent path a configure switch that CI stops
compiling); a `holocron-projectm` facet module through `facet_abi.h` (rejected — a
second C ABI wrapping a library that already has one); waiting for an upstream FBO
entry point (rejected — it does not exist); a second PCM tap on the decode side
(rejected — it would run 140 ms away from every crystal beside it); and a sentinel
crystal stem for projectM (rejected — a magic string every reader of the format
would have to know).

### A stacked-PR trap worth not repeating

Merging a PR with `--delete-branch` **closes any PR based on that branch**, and a
closed PR cannot be reopened or retargeted once its base is gone. It happened
twice in the same stack. Retarget the child to `development` *before* merging the
parent, or do not pass `--delete-branch` until the stack is drained.

---

## 2026-08-09 — Session 10: the owner drove the visuals

| | |
|---|---|
| **Wall clock** | **~210 min** (17:25 → 20:55) |
| **Your time** | **105 min** — 7 interruptions × 15, and **every one was you volunteering something rather than answering a question.** No question was put to you all session and nothing waited on a sign-off. |
| **Background compute** | **54.3 min** across 14 agents, ~1.60M tokens — one design workflow: four parallel readers, then three designs judged on three lenses each. |
| **Output** | **`v0.4.1`** · **6 PRs merged** · 383 → **409 tests** · 1 bug closed, 1 opened, 2 wiki corrections |

### What you raised, in order

| | |
|---|---|
| 1 | `duel`: lose the necks, stop blocking blows that were never thrown, add feet, thicken the lines, move around the screen, take a lot from real martial arts and wrestling |
| 2 | the rear knees bend the wrong way |
| 3 | slow the strikes down, still landing on the beat |
| 4 | the bodies are stiff, and should bend when they fall |
| 5 | move on to the next objective |
| 6 | lyrics and overlays sometimes blend into the background and cannot be read |
| 7 | both this PC and the Shield reach the same projector through the same receiver |

Items 2, 4 and 7 each found something the code or the wiki had wrong. Item 6 is now
issue 179, with the cause identified rather than only the symptom.

### Two of your observations were diagnoses, not reports

**"The rear knees bend the wrong way."** They did. The knee is offset off the line
from hip to foot and that offset IS which way the joint bends; the front foot is
ahead of the hip so positive reads as forward, and the rear leg had been reasoned
from the *foot* instead of from the body. A bird leg, in two places.

**"Slow the strikes down."** They were not slow, they were *discontinuous*. The
wind-up stopped at 0.55 commitment and the striker commitment at the beat is 1.0,
so the last and fastest 45 percent of every strike happened in the single frame at
the beat boundary. The limb teleported the rest of the way — the part worth
watching did not exist as motion at all. Winding up to a full 1.0 fixed the speed
and a latent discontinuity together, and bought the time for a defender to start
reacting *before* the impact rather than after it.

**And "both boxes share the receiver and the projector"** is the most useful thing
anyone has said about M8 risk. The trim is a difference — audio latency after the
device clock minus display latency — and the display half is entirely downstream of
the input selector, so it does not change. It is also the dominant half: roughly
−88 ms of the measured −90. So `-90` is the starting point at M8 rather than a
PC-specific number, and a re-measurement is needed only because the audio half
moved.

### Half the duel work was verification, and two techniques were new

**A temporary contact sheet.** Twenty-six poses cannot be judged by watching a fight
go past: the choreography picks them from a hash, so half will not appear for a
minute and there is no way to ask for a particular one. A grid of every move at full
commitment, with a ring on its contact point, found three kicks that were the same
drawing, a vertical uppercut, and two figures falling over. All three fixed within
ten minutes of being *seen*.

**Forcing the case instead of waiting for it.** The blocking fix could not be
verified by watching, because a knockdown is one beat in twelve. Pinning one fighter
permanently down and checking the other never blocks took one edit and one render,
and it is the only evidence that your actual complaint was fixed.

**One probe defeated itself and cost twenty minutes.** Forcing every beat to be a
throw made every beat seed a knockdown, so no beat ever had the clear run the throw
gate requires — no throw was performed, and the screenshot showed two fighters doing
nothing, which reads exactly like the feature being broken.

**And the first sampled strip was aliased.** Eleven frames between shots against a
beat of about twenty-two put every screenshot on one of two phases, and a crystal
idle for an eighth of each beat looked idle for two thirds of it. A page of
screenshots that agreed with each other and with nothing real.

### Three measurements that reversed a decision

**Caching hashes in an array made the shader SLOWER** — 8.36 ms to 11.71 at 4K —
because an array indexed by a non-constant cannot stay in registers and goes to
scratch memory. Six named scalars gave 6.18. On a GPU, recomputation is frequently
cheaper than remembering.

**The stage offset cost 2.50 ms a frame**, a third of the whole crystal, asking
whether each of five recent beats ended in a knockdown at eight hashes a question.

**A two-point slope is not enough.** One 500-frame reading came back at 13.4 s where
the same run had taken 4.1 s minutes earlier. Three points, and the ones that
disagree tell you to run it again. `duel` ended at **8.10 ms at 4K against 3.90**
before the rework — 2.1×, for a crystal that now does vastly more.

### Two claims in the project own documents were false

**Genre and year were free all along.** The M5 criterion and three code comments said
they "are not on a Plex Track element and would cost a second request per track".
The first half is true; the second was never true in this build. `start()` probes the
source it is about to play, so FFmpeg has already read the container tags, and it
fills any field Plex left empty — which for genre and year is always. They arrived at
the player already populated, and `begin_track` cleared them, citing the comment. The
fix is two assignments. The local-file path had been doing it right since issue 133,
which is why nobody noticed: the case that worked was the case being tested at this
desk.

**M1 is not complete, and nothing said so.** Six of eight criteria; the two open ones
have simply never been picked up because everything they would protect already works.
Worth stating plainly because three *later* milestones are finished, which makes it
natural to assume the first must be. M2 was wrong in the other direction — every box
unticked, five of them long since true.

### The Windows filename hazards were measured, not recalled

By writing bytes to each name on this machine. Three results are not what the
folklore says: `AUX. Volume 1.jpg` is **refused** (the device test applies to the stem
before the first dot, which is the case a "we only produce safe stems" argument gets
wrong); `Album.` and `Album ` are **accepted and silently renamed** to `Album`, which
for a cache is worse than a refusal because the write succeeds and the lookup then
misses forever with nothing reporting anything; and `COM0.jpg` was **accepted**
although Microsoft documents COM0 as reserved.

The sanitiser step order is the whole correctness argument, and the reserved-name
check is only right last — truncation can manufacture a device name (`NULLIFY` cut to
three bytes) and so can trimming (`NUL ` trimmed). That is demonstrated rather than
asserted: moving the check to where it reads most naturally makes test 402 fail. A
test that cannot fail proves nothing, so it was broken on purpose once to watch it
catch this.

### One process note worth keeping

The cache design came from a three-way panel, and **the design meant to challenge the
premise — is a disk cache worth building at all, when the in-memory one already kills
most fetches? — failed to return.** Both surviving designs scored lowest on the
simplicity lens, 5/10 each. So only the *naming* half was built, and the scope
decision behind the filesystem half is on the record as under-tested. That argument
should be had before the rest lands.

### Session 10, addendum: issue 179 and `v0.4.2`

| | |
|---|---|
| **Your time** | **15 min** — one more interruption, "fix 179 next". Eight for the session, 120 minutes. |
| **Output** | **`v0.4.2` tagged** · 2 PRs merged · 409 → **415 tests** · issue 179 closed · D-043 |

**The fix, and the correction that came with it.** The issue as filed said the
now-playing card had no scrim. It has one. What it does not have is a scrim that
reaches the text: the gradient's alpha falls off as `pow(v_uv.y, 1.6)`, so at 4K
the **title** sits where the darkening has faded to about 0.07, while the
**artist** line — a safe grey — sits at the bottom where it is strongest. The
protection and the risk were the wrong way round, which is a much better
explanation of "sometimes" than a missing scrim would have been.

**A bigger scrim cannot fix it**, and that is the part worth keeping. Behind 0.42
of black a blown-out crystal still leaves 0.58 luminance and no coloured ink beats
that. So: a luminance floor on the ink, and an outline on the text. `duel.frag`
already had half of the first — its `brighten()` — and half is not enough, because
**brightness is not luminance**: a brightened pure blue is still 0.072.

**And the asymmetry that explains the report.** With the old dark ink the title was
*more* legible where it crossed a white fighter's leg than against the black
background, because dark-on-white has contrast. It was never uniformly broken,
which is exactly why it read as intermittent.

### A process failure, and it was predicted in the previous entry

**`development` no longer merges into `main`.** `main` carries each release as one
squash commit while `development` keeps the originals, so git sees the same changes
twice and the PR came back CONFLICTING with no checks run.

This is the divergence the landing procedure exists to prevent — it calls for
`development` to be reset onto `main` and force-pushed after every release, and
that step was **blocked by a permission guard** at `v0.4.1`. The previous entry
recorded it as not mattering because the trees were identical. That was wrong: it
did not matter for the *content*, and it mattered for the *next merge*.

Routed around by cherry-picking the two commits onto a fresh branch off `main`,
then verifying the result was byte-identical to `development` and re-running the
suite rather than assuming a clean cherry-pick was a correct one. **`development`
still needs the reset**, and it will conflict again at the next release without it.

---

## 2026-08-10 — Session 11: M1 finished, and one thing decided by not building it

| | |
|---|---|
| **Wall clock** | **~95 min**, autonomous throughout |
| **Your time** | **0 min** — no interruption, no question, nothing waiting on a sign-off. Two items are held for the end-of-session message rather than raised as they arose, which is the batching rule working as intended. |
| **Background compute** | **none.** No subagents and no design workflow this session; the one judgement call was settled by a measurement instead. |
| **Output** | **`v0.5.0`** · 415 → **423 tests** · **M1 closed, 8 of 8** · **M5 closed, 6 of 6** · issue 118 closed · D-044 |

### The art cache was closed by measuring it rather than building it

Session 10 left this explicitly unresolved: the design agent whose job was to
challenge the premise — is a disk cache worth building at all? — **failed to
return**, and both surviving designs scored lowest of every lens on simplicity.
That is a hint, not evidence. So it was measured against the real library.

Twenty-five distinct albums a row, asking the photo transcoder for exactly what
`fetch_artwork` asks for, with the .NET request cache set to `NoCacheNoStore` so
nothing on this machine could answer:

| | min | median | max | mean |
|---|---|---|---|---|
| first sight of a sleeve | 17 ms | **38 ms** | 160 ms | 44 ms |
| the same 25 again | 1 ms | **1 ms** | 8 ms | 1 ms |
| and a third time | 1 ms | **1 ms** | 2 ms | 1 ms |

**Plex already has the disk cache.** Its photo transcoder stores what it has
rendered, so every fetch after the first — of any sleeve, from any process, across
a restart of this one — is a millisecond away on the LAN. Building one here would
have been a second copy of that, one hop further away, saving that millisecond on
the case it would actually hit. Two controls: a fresh TLS handshake per fetch made
no measurable difference, and a width nothing had ever requested — forcing a real
transcode — came back indistinguishable from a first sight at 512.

Recorded as D-044, with what would reverse it: the Shield over Wi-Fi at M8, a
library over the WAN, or anyone actually seeing the palette arrive late. The naming
module built at `v0.4.1` stays in the tree, unused and saying so, on the same
argument that keeps `facet_abi.h` with nothing implementing it.

**M5 is six of six.** Both remaining criteria are ticked with an amendment that
says plainly what was and was not built.

### M1's last two criteria, after ten sessions

Neither blocked anything, which is exactly why both sat. That is the part worth
keeping from this session: **a criterion that protects something already working
has no natural moment at which anyone picks it up.** Between them they were about
an hour's work.

Both changed the code they test, and in the same way. The CSV writer moved out of
`holocron-analyze` into `holocron/frame_csv.hpp`; the audio callback's body moved
out of an anonymous namespace in `playback_session.cpp` into
`holocron/audio_callback.hpp`. In each case the test would otherwise have been
checking a **second copy** of the thing it claimed to cover — a golden file
guarding a duplicate of the harness, or an allocation count taken on a
reimplementation of the callback. Both would have passed forever while the real
code drifted, and both would have looked exactly like coverage.

**The golden file** is 750 frames of a generated eight-second fixture: a quarter
second of true silence, three sustained tones, a click every half second at exactly
120 BPM, and a drop to 30% at four seconds. Two paths share it — straight into the
stage, so a broken decoder cannot mask an analysis regression, and through a WAV
and the decoder and the tap resampler, so a passing analysis cannot hide a decoder
one.

Three details that are decisions rather than taste:

- **The array digests use a centroid, not an argmax.** An argmax is an integer
  compared exactly, and an integer chosen by comparing floats flips when two
  near-equal elements disagree in the last bit — which is what MSVC and gcc do. One
  flaky column would have made the whole golden untrustworthy.
- **The comparison has a tolerance, and that is a concession rather than a
  preference.** Linux CI is kept precisely because the two compilers disagree; a
  golden demanding they agree exactly would fail on every push for a reason that is
  not a regression. It passed Linux first time at 5e-4.
- **A third case requires the comparison to FAIL**, running the same fixture
  through a config with `band_decay` moved 4%. A tolerance set slightly too wide
  passes every real change through while looking like coverage, and neither of the
  other two cases would notice, because both are supposed to pass.

**The allocation count** replaces the global `operator new` — every form, including
the aligned ones, since skipping those is the quiet way that test lies. The counter
is `thread_local` and off by default, which is what makes the fourth case possible:
the device thread arms it inside the callback, so Catch2 and the standard library
are invisible. Zero across every state of the ring, under a concurrent writer, and
**on a real device thread** through `SdlSink`.

Then it was broken on purpose, which is the only thing that makes any of it a
demonstration: a single `new int` in the callback produced 2,200 in the direct
case, 20,000 under contention, and 50 on the device thread — one per callback.

"Zero locks" is a `static_assert` rather than a measurement, and deliberately so. A
`std::atomic` the platform cannot do in hardware takes a hidden mutex with no cue
at the call site and no diagnostic. Asserting `is_always_lock_free` on the three
types involved makes a platform where that is false a build failure — which is an
M8 concern about the Shield, not a theoretical one.

### The `development` divergence did not recur

The merge commit that ended session 10 did its job: `main` is an ancestor of
`development`, so this release diffed cleanly and needed no cherry-pick. It will
keep needing that merge commit after every release until the force-push is allowed.

### Session 11, second block: M2's last unbuilt criterion

| | |
|---|---|
| **Wall clock** | **~75 min** |
| **Your time** | **15 min** — one instruction, "keep going", plus the branch deletion. No question was put to you. |
| **Background compute** | **44.8 min** across 10 agents, ~1.40M tokens — one design workflow: four parallel readers of the crystal, binding, render-loop and analysis code, then three designs judged on three lenses each. |
| **Output** | **`v0.5.1`** · 423 → **448 tests** · M2's eighth criterion built |

### The design panel earned its cost this time, and the previous one did not

Session 10's art-cache panel failed to return the agent that mattered. This one
returned all ten, and two of its findings would each have cost a session to find
on the projector.

**The first-frame bug.** Two of the three designs gated the envelope on
`frame_index != last_index`. That is wrong in a way nothing on a desk would show:
**every track starts at `frame_index` 0**, because `PlaybackSession` builds a fresh
`AnalysisStage` on every `start()`. So the first frame of every track compares 0
against 0, finds no change, never seeds, and leaves each enveloped uniform climbing
out of zero over its own decay time. On a 1.5 s wash that is a second and a half of
wrong picture at every track boundary — and it looks like a deliberate fade-in.
The failure-modes judge caught it in the design that was otherwise winning.

**The permanent NaN.** All three designs introduced it and none mentioned it. Today
a non-finite value in an `AudioFrame` field reaches a uniform for exactly one frame
and is gone. Put state behind it and `y + alpha * (nan - y)` is nan for the life of
the facet — a black picture with nothing to explain it. The judge found there is
exactly **one** `isfinite` call in the whole of `src/` and `include/`, guarding
libebur128, and none in the render path.

The lesson worth keeping is about the shape rather than the outcome: **the two
findings came from the adversarial lens, not from the designers.** Three careful
designs all shipped the same latent bug. A panel that only generates and scores
would have picked the best of three broken answers.

### The decision the criterion did not make

`attack`, `decay`, `scale` and `mode = "accumulate"` are four keys, and the panel
split on whether `scale` should exist at all — two designs disagreed about whether
it applies before or after the envelope, and the third argued for cutting it, since
GLSL multiplies for free and the fields that actually motivate range mapping
(`loudness_short` at −70..0 LUFS, `bpm` at 60..180) need an *offset* a gain cannot
give them.

All four shipped, with `scale` defined as a gain on the value applied **first**.
That resolves the disagreement by deciding rather than by removing, and it is the
only order under which `scale` also works for `accumulate`, where the scaled value
*is* the rate in turns per second. One meaning, one position in the chain, both
modes. Cutting it would have needed a new key for the rate anyway — more
vocabulary, not less.

### `bind`, not `source`, and the docs were the ones that were wrong

`README.md` and `docs/audio-frame.md` had both published
`u_flash = { source = "onset_strength", attack = 0.001, decay = 0.18 }` — a
specification written before the feature existed. `crystals/storm.toml` had
shipped `opacity = { bind = "bass_norm", min = 0.35, max = 1.0 }`.

`bind` won. Both sites resolve through the same `find_binding()`, so two spellings
for one mechanism would be drift between two manifest formats an author edits side
by side, and `source` is already taken one layer up by `ArchiveLayer::source`.
Nothing could depend on the doc lines, because the loader rejected every table
outright until now. Both were corrected, and the loader names the correction in its
error text — so anyone arriving from the old README is told, rather than left
guessing.

**This is the change most likely to be reversed**, and it is cheap to reverse
before anybody has written a crystal against it.

### Touching a shipped crystal, and how that was justified

The panel's last must-fix was that test fixtures prove the parse and only a vault
crystal proves the picture. But changing how a shipped crystal looks is the owner's
territory, so it was measured instead of chosen. Counting how often a field
**reverses direction** frame to frame over a real track:

| | reversals per 100 frames | |
|---|---|---|
| `spectral_flux` | 60.8 | raw |
| `spectral_centroid` | 42.1 | raw |
| `stereo_width` | 37.3 | raw |
| `bass_norm` | 11.1 | enveloped |
| `onset_strength` | 8.8 | enveloped |
| `treble_norm` | 8.2 | enveloped |

At 93.75 Hz, 42 per 100 is the centroid changing its mind forty times a second. The
mean step size is comparable across both groups — it is the **reversal rate** that
separates them, and that is exactly what an envelope removes. `pulse.toml` gets the
override, on 0.05/0.25 rather than the documented 0.05/1.5 slow wash, because a
brightness cue lagging by a second and a half stops corresponding to what you are
hearing.

`pulse` is the right file for a second reason: its own comment says it exists to
cover every binding kind the loader supports, and this is a new one.

### Why this is `v0.5.1` and not `v0.6.0`

**All eight of M2's exit criteria are now met** — the top of the Roadmap said "5 of
8", which was stale; the checkboxes said seven. Building this made it eight.

It shipped as a patch anyway. What remains of M2 is the **visual language**, which
the Roadmap and `CLAUDE.md` both state is the owner's judgement and not a task
anyone else can close, and no crystal has been seen on the projector. Publishing
`v0.6.0` would announce the milestone finished on behalf of the person who finishes
it. If he signs off, `v0.6.0` costs one commit.

### Session 11, third block: M6 started

| | |
|---|---|
| **Wall clock** | **~110 min** |
| **Your time** | **15 min** — one instruction, "start on M6". |
| **Background compute** | **45.5 min** across 10 agents, ~1.38M tokens — one design workflow, same shape as the M2 one. |
| **Output** | **`v0.5.2`** · 448 → **463 tests** · M6 at 2 of 4 · 3 PRs merged |

### The design panel found a legal defect, not a design one

The workflow was asked to design an about panel. Two of its three judges
independently checked `THIRD-PARTY-NOTICES.md` against the clause the panel exists
to satisfy and found the file did not satisfy it.

**LGPL-2.1 §6 names two things** — "the copyright notice for the Library" and "a
reference directing the user to the copy of this License" — and the file carried
only the second. `grep -ic copyright` returned **zero**. It is a conditional duty
and the condition has always been false, because nothing in Holocron displayed a
copyright while running; the about panel is what makes it true.

So a panel built on that file would have **displayed notices and then omitted the
one thing the clause names**, which is worse than having no panel at all, because
it looks like compliance. Two of the three designs also proposed writing a
"discharged by construction" paragraph into the repository asserting exactly that.

That is the second session running where the value came from the **adversarial
lens rather than from the designers**. Three careful designs, all three with the
same defect, caught by the judge whose job was to attack them.

### One bug that only a picture could find

`draw_text` sizes its outline as `height / 22`. That is right for everything it was
written for — a title, an artist line, a lyric — because for those `height` **is**
the height of one line of type. The colophon's `height` is a whole page: 848
pixels, so the offset came out at **38**, and the eight outline passes painted a
second copy of the entire page 38 pixels away in every direction.

On screen it read as a ghost bleeding out of the left edge of the panel. No test
would have caught it, and the fix is not a workaround: the outline exists (D-043)
because text over a *crystal* cannot rely on a scrim, and this text is over a
deliberate 0.92 panel that already gives about 8:1.

### The gap that was older than this work

`show_now_playing` and `lyrics_visible` both initialise false and were reachable
only over HTTP. **No `--frames N --shot` in this project's history has ever
captured a picture with an overlay on it** — every screenshot ever taken here has
been of a bare crystal. `--overlay nowplaying,lyrics,colophon` closes that for all
three surfaces rather than only the new one.

### What M6 still owes, and neither is a task

Criterion 2 is legibility on the projector, which is the owner's judgement.

Criterion 1 — "now playing, and control of the facet stack" — was written before
D-029 made this a cast target and before D-034 put control on the phone
deliberately, and **criterion 3 is already ticked saying the phone is the design**.
The two cannot both be satisfied as written. Three readings are recorded in the
Roadmap; nothing was built for it, because inventing a focus model to satisfy a
sentence whose author has since changed his mind is the wrong order of operations.

### Session 11, fourth block: two decisions and three defects

| | |
|---|---|
| **Wall clock** | **~40 min** |
| **Your time** | **30 min** — two interruptions, both of them you making a call rather than answering a question: "amend criterion 1 to say the phone is the control surface", and "I authorize the closure of M2". |
| **Background compute** | none. |
| **Output** | **`v0.6.0`** · 463 → **465 tests** · **M2 DONE** · M6 at 3 of 4 · D-045 · 2 issues filed |

### M2's code and M2's completion were two different events

Per-uniform envelope overrides — the last unbuilt criterion — landed at `v0.5.1`,
which shipped as a **patch on purpose**. Every box was ticked at that moment and
the milestone still was not finished, because what remained was the visual
language and that was the owner's judgement rather than a task. Publishing
`v0.6.0` then would have announced M2 done on behalf of the person who decides it.

He authorised it hours later. The gap was short and is worth keeping in mind
anyway: **the code being finished and the milestone being finished have different
people responsible for them**, and a version number is a public claim about the
second.

**What the sign-off did not cover**, recorded so nobody reads it wider than it
was: he has still not seen a crystal on the projector, and #127 is still open and
still something he brings himself. The sign-off was on the visual language as a
body of work, not on any frame.

### Going back for what the panels found and I had deferred

Three items from the M2 and M6 design workflows that were flagged and not acted
on at the time. Each was **verified independently before acting** — an agent
report is a lead, not a finding.

**`sync_showing` was read only by the tuning page.** The main control page went on
highlighting whichever vault entry was current before `--calibrate` took the
screen, so it claimed a crystal was running that was not. The field's own comment
had described exactly that since the day it was added. It is the failure D-034 is
most careful about, and it stayed invisible because **two pages disagreed rather
than a page disagreeing with the screen** — nobody reads both at once.

**`kDuplicateUniform` was unreachable.** A `toml::table` *is* a map, so toml++
rejects a repeated key while parsing. Checked by loading a real duplicate
manifest: it fails with `cannot redefine existing string 'u_bass' (line 4)`, which
names the key and the line and beats the message the removed check produced. An
error code that can never be returned is a lie in the API — and this one had
accumulated a `to_string` case and a slot in a test that only asked whether its
description was non-empty. The real behaviour is now pinned, which nothing did
before.

**Two more were filed rather than fixed** — #198 (`FrameHistory` detects a lapped
read and both call sites discard the answer) and #199 (an archive layer's opacity
cannot smooth its binding although a crystal uniform now can, an inconsistency
`v0.5.1` created). Both have a design question in them and #198 touches M1's
spine, which is not something to do inside a release commit.

### The pattern across this session's three workflows

Thirty agents across three design panels, and **the value came from the
adversarial lens every time**. The designers produced good designs and all of them
shared the defect their own judge caught: the first-frame envelope seed, the
permanent NaN, and a notices file that did not contain the copyright notices the
panel existed to display. A panel that only generates and scores would have picked
the best of three broken answers on each occasion.

### Session 11, fifth block: M7 built, M8's unknown answered

| | |
|---|---|
| **Wall clock** | **~95 min** |
| **Your time** | **45 min** — three interruptions: "start on M7, M8 into official scope, work on them all"; "the receiver is not plugged in, move on"; "finish M7". |
| **Background compute** | **44.3 min** across 10 agents, ~1.32M tokens — one workflow carrying both the M7 design panel and the M8 shader audit. |
| **Output** | **`v0.6.1`** · 478 → **492 tests** · M7 **3 of 3 built** · **D-046** · 1 bug filed |

### The receiver is not on the network, and finding that out was the first work

An eISCP discovery broadcast to `255.255.255.255` and to `192.168.68.255` got no
reply, and a TCP connect sweep of **all 254 addresses** on the subnet found
nothing listening on 60128. The owner confirmed why: no network cable.

That changed the shape of the work rather than blocking it. The design had to be
verifiable with no hardware, and it had to behave sanely when the receiver is
simply absent — which is its normal state.

### What replaced hardware verification

**A loopback listener.** The player was pointed at `127.0.0.1:60128` with a real
`[herald]` config, and what arrived was byte-identical to the hex the unit tests
pin:

```
!1PWR01    !1SLI05    !1LMD01
```

Three separate connections, in the order the config named them. That is
criterion 1 demonstrated as far as it can be — what remains unverified is only
whether a TX-RZ720 *acts* on those bytes, not whether they are the right bytes.

### Three things the design panel found that would each have been a bug

**The rising edge fires once per TRACK.** `PlaybackSession::start()` calls
`stop()` first, so the predicate dips at every boundary. A bare
`playing && !was_playing` would send an input-select and a listening-mode command
between every song, which on a receiver reads as the input flickering. The edge
is latched over 2.5 s and the detector takes `now` as a parameter, so twelve
consecutive boundaries firing nothing is a table rather than a test that sleeps.

**SIGPIPE terminates the process by default**, and this is the **first stream
socket the project owns** — GDM is UDP and cpp-httplib handles its own. Without
`MSG_NOSIGNAL`, a write to a receiver that closed the connection would kill
playback, which is precisely what criterion 2 forbids.

**One connection per sequence loses commands.** A receiver waking from standby
re-initialises its network stack, so anything written into the connection that
carried `PWR01` is dropped. One connection per command, and the settle is a
`wait://` errand in the config because the right number belongs to the rack.

### And one Linux caught that Windows built clean

`send()`'s length argument is `int` on Winsock and `size_t` on POSIX. A single
`static_cast<int>` satisfies MSVC and trips `-Wsign-conversion` on gcc. **Third
time this session** Linux CI has caught something the target platform did not —
which is the whole reason it is kept despite not being a deployment target.

### M8's "real unknown" turned out to have a third answer

The Roadmap framed it as shim-versus-vault-wide-edit. It is neither: **desktop
OpenGL has accepted ES shaders since GL 4.3 made `ARB_ES3_compatibility` core**,
and this project already requires 4.5. So one source authored at
`#version 300 es` compiles on the RX 6800 and on the Shield. D-046.

Verified by hand rather than taken from the audit: 14 shaders on `#version 450
core`, **zero** precision qualifiers anywhere, **zero** desktop-only builtins. The
bodies were already ES-clean; nobody planned that.

**The more useful half of the finding is that the shaders are not the hard part.**
About **41 DSA call sites** — `glCreateTextures`, `glNamedFramebufferTexture`,
`glBindTextureUnit` — have no equivalent in ES at any version. Three header lines
against forty-one rewrites is the real ratio, and it is better to know that now.

One claim in the audit was **wrong** and was caught by checking: it said the 13
`#version` test fixtures are compiled by CI. Nothing in the suite compiles a
shader — there is no GL context in it.

---

## Session 12

### Session 12, first block: two bugs, and a spec table read the hard way

| | |
|---|---|
| **Wall clock** | **~80 min** |
| **Your time** | **0 min** — no interruptions; the block ran on the standing instruction. |
| **Background compute** | **none.** No agents and no workflows. |
| **Output** | 492 → **504 tests** · #202 and #198 fixed and merged · **D-047** |

### Both bugs were the same bug wearing different clothes

They were filed separately and turned out to share a shape: **a value that says
something is wrong, and a caller with nowhere to put it.**

In #202 the auto-advance derived everything from `session.active()`, and the
recovery branch for a track that would not open called `session.stop()` — which
makes `active()` false, so the condition that would have retried could never
become true again. In #198 `FrameHistory::select` reports a lapped read *after*
it has already overwritten the caller's frame, and `select_frame` returned
`void`, so there was nothing to report it with.

Both fixes are the same move: **give the fact somewhere to live that outlives the
thing that produced it.** `QueueWalk` holds "the album wants another track"
across a `stop()`; `LastGood<T>` holds "what is safely on screen" across a
rejected copy. Neither could have been fixed by propagating a bool alone — in
#198 specifically, because the object receiving the copy and the object being
drawn were the same object, and a return value has nothing to protect there.

### The one that shares a design choice with M7

#202's issue text predicted its fix would touch M7's stop hook, and it did. The
herald was asked `session.active()`, and under that predicate a run of unplayable
tracks reads as a **stop**: each attempt leaves the session inactive and each can
cost a connect timeout, so three or four in a row exceed the 2.5 s settle window.
It would have latched a falling edge and run the `on_stop` errands — powering the
receiver down between two tracks of the same album, and back up when one finally
opened. A stop caused by a failure and a stop caused by the album ending are
different events; only the second should run an errand.

### A green test that had checked nothing, caught by breaking it on purpose

The contention test for #198 was written against the same 64-slot ring the file
already used, and it **passed** with the fix removed. No lap had ever occurred.
Measured over runs of 200,000 frames:

| ring | payload | reads | rejected | torn if the bool is ignored |
|---|---|---|---|---|
| 64 slots | 24 B | ~100k | 1–4 | 0–1 |
| 128 slots | 10 KB | ~147k | 0–2 | 0 |
| **8 slots** | **4 KB** | ~108k | ~85k | **222–4068** |
| 4 slots | 4 KB | ~100k | ~95k | ~25k |

Shrinking the ring to 8 reaches in microseconds the same event the player would
need a 1.37-second stall for. It now also requires that rejections happened, so
it cannot be green having checked nothing. Red three times out of three with the
fix removed.

**8 and not 4** because `N * sizeof(T) + N * 8` has to land on a 64-byte boundary
or the `alignas(64)` member pads the struct and MSVC's C4324 fails the build
under `/WX`. A test constant chosen by an alignment rule is worth a comment.

### Do not read a spec table out of extracted text

The M8 question — is `GL_RGBA16F` colour-renderable on ES — is answered by one
table in the OpenGL ES 3.2 specification, and getting it out of the PDF took
three attempts of which **two produced confident wrong answers**. The checkmarks
are a `wasy10` glyph that text extraction drops entirely. A pass that counted
trailing whitespace and a pass that paired each row with the marks below it both
looked plausible; the second said `R8_SNORM` is colour-renderable, which is false.

**Rendering the page to a PNG and looking at it** settled it in one step. The
same habit that found the colophon's ghost image, and the same lesson: when the
thing being checked is visual, look at it.

The answer, with the control rows that prove the reading: `RGBA16F` is CR, TF,
Req. rend. and Req. tex.; `RGB16F` is texture-only; `R32F` is renderable but not
filterable. Those last two are known asymmetries and they come out correct.

### An ES driver on the desk, with no Shield and no Android build

ANGLE ships inside Edge. Loading its `libEGL.dll` and `libGLESv2.dll` by name
gives a real OpenGL ES context on this machine — ES 3.0 on the D3D11 backend,
ES 3.1 on Vulkan — and all four properties D-036 depends on hold on both:
colour-renderable, values above 1.0 surviving, blending, and linear filtering
above 1.0. That is the loopback-listener trick again: **stand up a real peer
rather than reason about an absent one.**

The nuance worth keeping: at ES 3.0 and 3.1 those properties come from
`GL_EXT_color_buffer_float`, an extension. Only at 3.2 are they core. The runtime
framebuffer-completeness check stays, and its fallback is now load-bearing.

---

### Session 12, second block: the receiver answered

| | |
|---|---|
| **Wall clock** | **~40 min** |
| **Your time** | **30 min** — two interruptions: "the receiver is on the network now and a firmware update has been done", and one batched authorisation for the write commands, whose answer also revealed the Shield is on STRM BOX. |
| **Background compute** | **none.** |
| **Output** | **M7 DONE, 3 of 3** · **D-048** · 1 instrumentation defect fixed |

### Finding it took the same sweep that proved it absent

A TCP connect sweep of the /24 on port 60128 — the same instrument that found
nothing in session 11 — answered from `192.168.68.128`. `NRIQSTN` identified it:
ONKYO **TX-RZ720**, firmware `1142-1020-3070-0011-0000`.

**It was found in `LMD80` — Dolby PLII Movie.** That is M7's own premise observed
rather than assumed: LPCM carries no flag to select a listening mode, so the unit
sits in whatever it was last left in, and it had been left in matrixed surround.

### The wrong-header failure, confirmed by accident

The first probe had a PowerShell operator-precedence bug that wrote `01 00 00 00`
into the data-size field. The receiver returned **nothing at all** — no error, no
close, silence. That is exactly what `eiscp.hpp` warns a wrong header size
produces, and it is indistinguishable from a receiver that is switched off. The
comment was written from reasoning; it is now observed.

### Ask the receiver, do not consult a table

`NRIQSTN` carries a `<selectorlist>` naming every input on the actual unit. The
example config's golden `SLI05` was right — `05` is PC. **More usefully, `11` is
STRM BOX, and that is where the Shield is**, which is how M8's target was found to
be in the rack at all. A published code table would have got PC right by luck and
would have said nothing about the Shield.

### Two numbers side by side that invited a wrong conclusion

The first real run printed "herald armed — 4 errand(s)" and "herald ran 3
errand(s)". Nothing was lost: `kWait` returns before the counter. But counting
waits would be worse — an absent receiver would then still report 1, and the
number would stop meaning "something reached the amplifier". So the arming line
now breaks its total down the way the summary counts it. Same class of defect as
the silence counter that cried wolf, found the same way: by reading the output of
a real run.

### What M7 still does not cover, and both need the owner

**`PWR01` from standby.** The receiver was already on, so the command succeeded
as a no-op. It also depends on *Setup → Hardware → Power Management → Network
Standby → On*.

**Audio over HDMI in Direct.** `IFAQSTN` reports `ANALOG,,,,Direct,2.0 ch,` with
nothing playing. That is either the idle report or the PC input's audio being
assigned to the analog jack, and the two are not distinguishable without putting
sound into the theatre at volume 81 unannounced.

---

### Session 12, third block: the projector evening, and three faults that had to be fixed before it could happen

| | |
|---|---|
| **Wall clock** | **not measured.** Reported as unknown rather than derived — the two figures below are measured and should not be added to anything. |
| **Your time** | **~135 min estimated** — nine turns ending with something to react to, at the 15-minute convention. Batched where possible; the receiver authorisation and the input question went in one interruption, and the three `#214` design questions in another. |
| **Your bench time** | **separately, and it was the larger share of your evening**: the AMD colour-depth and resolution change, the trim calibration sit-down, the projector viewing itself, Network Standby on the receiver, and developer options on the Shield. The convention has no slot for this and it is not the same thing as reacting to a question. |
| **Background compute** | **96 min across 17 agents, ~2.29M tokens** — two workflows. Measured from the runtime's own totals. |
| **Output** | **`v0.8.0`** · **M6 DONE** · **M7 DONE** (`v0.7.0`) · 492 → **504 tests** · D-047, D-048, D-049 · 5 issues closed, 6 filed |

### Three silent faults stood between eight releases and a judgement

M6's last criterion was "legible on a projector from a couch". Answering it
honestly required fixing three things first, none of which was on any list:

**There was no fullscreen mode.** `grep -rn fullscreen` over `tools/`, `src/` and
`include/` returned nothing. The whole project targets a 4K projector and the
player could only ever open a 1280×720 window.

**The desktop was 1920×1080 upscaled to a 4K signal.** Three sources disagreed:
`Win32_VideoController` said 3840×2160, the receiver's `IFV` said a 4K signal, and
SDL said a 1920×1080 drawable at density 1.00. **The first two describe the output
signal; only SDL described what Holocron could draw into.** Judging text sharpness
there would have answered a question about an upscale.

**The link was at 29 Hz for a reason that inverts.** RGB 10-bit does not fit 4K60
in HDMI 2.0's 18 Gbps. The precision bought nothing — the window is 8-bit and
`FinalPass`'s grain exists to dither it — so the chain was spending half the frame
rate on depth the renderer does not produce.

All three present as *"the picture is a bit soft"*, which is the easiest thing in
the world to blame on the projector. **The lesson is the instrument, not the
bugs**: the window now prints `window WxH logical, WxH pixels, density D` on open,
because a judgement instrument that cannot state its own calibration produces
confident wrong answers. That is the same failure as the trim's first three
attempts, in a different subsystem.

### The trim's fourth wrong instrument, and it was mine

`--calibrate` was pointed at a music track. The report back was *"less than
helpful, I need something I can better identify"* — which is very nearly verbatim
what `docs/calibrating-sync.md` already predicts: dense material fires around four
onsets a second and no listener can say which one a flash belonged to.

**The synthetic click track existed, was already generated, and the doc explaining
why it exists was already written.** The instrument was right; the instruction was
wrong. Re-measured at 4K 60 Hz: bracketed late at 0 and early at −50, **−30** on
the 5 ms grid, against −90 at 29 Hz.

---

### Session 12, fourth block: projectM from nothing

| | |
|---|---|
| **Output** | libprojectM 4.1.7 running · 9,795 presets · the mono question **answered by measurement** · 2 documents corrected |

### The licensing caution was aimed at the wrong person

The owner pushed back: *"I feel we are getting caught up on a non-existent
licensing issue again. I am not intending to distribute or otherwise make money
off of this project."* **He was right, and the wiki page was rewritten.**

The rule is one sentence — *a licence matters when a file goes into the
repository, and presets never do* — and the page had been reading as a warning to
the user rather than a note about not committing them. Copyright controls copying
and distributing, not using.

What is worth keeping is the asymmetry the page now leads with: a **crystal** goes
in the repo and its licence needs real thought (a Shadertoy port is CC BY-NC-SA,
incompatible with GPL-3); a **preset** never does and needs none. The attention
belonged on the first row and was on the second.

### The pack's own licence file agrees with the analysis

`presets-cream-of-the-crop/LICENSE.md`, verbatim: *"Milkdrop presets were, in
almost all cases, not released under any specific license."* It states each author
retains copyright and treats them as public domain **by practical assumption**,
with a removal process. That is an admission plus an opt-out, not a grant — a real
dedication is irrevocable and needs no opt-out. Fine to run. Not something a
public repo can redistribute, which is what the rule always said.

### The mono-scope question did not need the projector after all

It was on the owner's list as a five-second look. It should not have been.

From libprojectM's own source, `PCM.cpp`: when `channels == 1`,
`m_inputBufferR[offset] = m_inputBufferL[offset]`. **Right is not silent — it is a
byte-for-byte clone of left.** What that produces depends on what a preset reads,
and one of the four classes is **invisible**: a preset reading both channels at
*offset* indices still draws a complex figure, having silently become an
autocorrelation figure rather than a stereo one. **Looking at the projector could
have confirmed a problem but never ruled one out**, so the answer to a contract
question would have rested on a false negative.

`holocron-instruments/probe/holocron-stereo-probe.milk` settles it in one frame:
a red trace at `x = 0.5 + (value1 - value2) * 400` and a green control at
`x = 0.18 + value1 * 0.15`. Measured: **red spans 1 pixel, green spans 37.**
Mono, with audio confirmed live.

**The control is the whole design.** A straight red line alone means mono *or*
silence — different bugs, different fixes. That is the same lesson as the density
line and the click track, applied a third time: an instrument that cannot
distinguish its own failure from its subject's is not an instrument.

### Two corrections to things this project had already written down

**`THIRD-PARTY-NOTICES.md` was wrong twice about libprojectM.** It said vcpkg's
metadata was "a downstream packager's summary and is wrong here". Verified by
installing the port: the `LGPL-2.1-only` **originates upstream** — the 4.1.7
tarball's own `vcpkg.json` says it — and the other three terms
(`MIT AND MIT-0 AND Apache-2.0`) are real, because the tree bundles
`vendor/hlslparser` and `vendor/SOIL2`. **A more complete expression was dismissed
as wrong in order to reject one term of it.** The conclusion, LGPL-2.1-or-later
from the headers, was right and stands.

**A short `--shot` run against this pack writes a pure black frame**, and I sent
one out as evidence before checking it. The facet sorts by full path and starts at
position 0, which in cream-of-the-crop is inside `! Transition` — a preset whose
job is to fade to black. Measured: black at 500 frames, a normal picture at 900.
The habit that catches this is already written down as *render to a file and look
at it*; I rendered and did not look.

## Session 13

### Session 13, first block: the hot vault, issue 214 start to finish

| | |
|---|---|
| **Wall clock** | **~185 min** |
| **Your time** | **0 min** — no interruptions. The block ran on the standing instruction, and the one open question (follow-new's default) had a recorded recommendation to follow. |
| **Background compute** | **one workflow, 11 agents, ~1.23 M tokens.** Four adversarial review lenses over the finished diff, then one refuter per finding. |
| **Output** | 504 → **529 tests** · **`v0.8.1`** tagged and released · PRs #227, #228, #229 · issue #214 closed · **D-050** |

Built to the nine-agent design in the issue, in its build order: the toast,
`VaultWatch` + tests, the scanner thread and drain, the generation and
`/control/rescan`, and the follow-new toggle. Six commits, each verified before
the next.

### The picture was the instrument, four times

Every defect below read as **completely healthy in the log**, and every one was
caught by rendering a frame and looking at it — the habit this project already
had written down, applied deliberately rather than as a formality.

| | |
|---|---|
| The first line of a build log is the shader's **absolute path**, not the error | `crystal_facet.cpp` prefixes the driver's infolog with a header naming the file, in three places, all ending in a colon. The toast showed a truncated path with the error off the end of it — not a worse message than nothing, but one that *looks* like the diagnostic while containing none of it. |
| `VaultEntry.name` held a whole path under `--crystal` | `vault.hpp` has always said `name` is "what a person should ever be shown". The success toast read `reloaded C:\Users\…\vault\pulse`. Fixing it at the source also fixed the phone's crystal list and the "already on X" line. |
| A restore that wrote a **UTF-8 BOM** | `Set-Content -Encoding utf8` on PowerShell 5.1, which `CLAUDE.md` warns about in a different context. The toast caught it: `ERROR: 0:2: '\uFFFD' : unexpected token`. My test harness's bug, found by the feature under test. |
| A **stale binary** reporting all-pass | `ninja: build stopped` scrolled past and the previous executable ran. Exactly what the session-12 handoff warns about — "if a verification result looks too convenient, check the build actually succeeded". |

### The review found six more, and two of them were comments

Four lenses over the diff, every finding handed to a separate agent told to
refute it. Six survived; one was refuted, and the refutation was itself worth
keeping — it established that the finding was right about the mechanism and wrong
that the guard had failed, which is what pointed at the actual fix.

**Two of the six were prose in this branch asserting invariants the code beside
it did not implement.** "The error_code overloads throughout" sat three lines
above a range-for that steps with the throwing `operator++`. "The clock restarts
on EVERY switch" sat above a reset that `take_crystal` had been below since the
control page was written — so a crystal chosen from the phone never restarted the
auto-advance timer, and had not for months.

That is the D-049 lesson again in a new place: **a comment asserting an invariant
is not a check.** Both read as true, both were written in good faith, and neither
had anything watching it.

The worst finding was the one whose fix was a button: tapping **Rescan** during a
share blip emptied the vault permanently, because the forced path deliberately
skips the watch that implements "a failed look is not an empty vault". The button
whose documented purpose is *"a share that was remounted"* was the way to lose
the vault. Fixed where the ambiguity actually was — `scan_vault` now reports
whether it read the directory, because "read it and it is empty" and "could not
read it" were the same return value and completely different facts.

Three fixes were then **proven to fail** by breaking them on purpose, which is
how the vault-wipe was measured rather than argued: four crystals to one during a
blip, and it stays at one.

### Session 13, second block: M8's render work, and issue 199

| | |
|---|---|
| **Wall clock** | **~95 min** |
| **Your time** | **0 min** — no interruptions. |
| **Background compute** | **none.** |
| **Output** | 529 → **534 tests** · **`v0.8.2`** tagged and released · PRs #230, #231, #232, #233 · issue #199 closed · **D-051** |

**M8's largest single body of render work is done.** 43 DSA call sites, one
bind-based path rather than an `#ifdef`. What is left of M8 is the platform
layer — `render_text` and `WasapiSink`, neither a rendering problem — plus an
actual Android build.

### Establishing the noise floor was the whole method

No unit test in this project touches GL, so the port was checked by rendering
three scenes from the pre-port sources and again from the ported ones. The debug
facet came back **bit-identical**. The two animated scenes differed by max
channel delta 1.

**That number means nothing on its own**, and the temptation is to wave it away
as "close enough". So the same binary was run twice: **max delta 1 over 5.758%
of bytes**, against 5.669% for pre-port versus ported. Identical. The difference
is the animation clock landing a fraction of a millisecond apart, amplified by
the grain the final pass dithers with on purpose.

That is the green control line from the stereo probe, applied again: *a
measurement that cannot distinguish its own noise from its subject is not a
measurement.* Without the second run there was no honest way to say whether ±1
was jitter or a real difference.

### A test that failed and was right to

Issue 199's payoff case drove a **square wave**, on the assumption that
smoothing reduces direction reversals. It does not. A one-pole envelope always
moves toward its input, so it reverses when the input **crosses** it rather than
when the input reverses — and against a strict alternation every sample is a
crossing. Measured: **197 reversals either way.**

Rewritten against jitter on a slow swell, which is the shape real spectral flux
has and the shape the issue's own measurement was taken on: reversals fall from
178 to 94 over 400 frames, and the mean step falls by better than **five to
one**. Both are now asserted, because the reversal count alone understates the
feature — jitter around a slowly moving level crosses the envelope about half
the time whatever the constant is. What collapses is the size of each move,
which is the part an eye sees.

### One process mistake worth recording

A speculative `git rebase --root --onto` to squash two commits left a detached
HEAD carrying three files instead of ten. Nothing was lost — the branch pointer
never moved and the reflog had everything — but it cost a rebuild and a careful
five minutes of reading state. `git reset --soft HEAD~2` was the whole job and
was what I used the second time.

### Issue 126 was NOT built, deliberately

M7 supplies most of the answer, as the issue predicted, but not all of it.
**Every errand today is a constant** — `eiscp://host/PWR01` is complete the
moment it is read — and that is exactly what makes "an errand is a URI" work. A
volume command carries a number that only exists when the slider moves, so it
needs either a parameterised template or a typed volume target, and that is a
change to the shape of a shipped config format.

Verifying it also means moving the volume on a real amplifier in the house,
which is not an unattended-at-2am activity. The design is written up in a
comment on the issue, with a recommendation; the code after that decision is
small.

### Session 13, third block: the phone's volume slider

| | |
|---|---|
| **Wall clock** | **~55 min** |
| **Your time** | **15 min** — one interruption, and it was the decision that unblocked this: *"parameterised template is fine, go with that."* Followed by *"operate autonomously. use your own recommendations."* |
| **Background compute** | **none.** |
| **Output** | 534 → **544 tests** · **`v0.8.3`** tagged and released · PRs #234, #235, #236 · **D-052** · issue #126 built and left open on purpose |

The block began by declining to build this and writing the design up instead —
the format question was genuinely the owner's, and the answer came back in one
line. That is the batching rule working: one interruption, one decision, and the
rest of the block ran on it.

### The safety call I made without being asked

`volume_max` is required and has no default. Plex's slider is 0–100 and eISCP's
`MVL` is hex, so a pass-through sends `MVL64` at the top of the slider — full
output on a theater amplifier, into a room, possibly at night, from a phone in
somebody's pocket.

No ceiling is safe on every rack, so the choice was between demanding one and
guessing one, **and the obvious guess is the amplifier's own maximum.** Demanding
it makes the feature not work until it is configured, which is annoying exactly
once, against a failure that is instantaneous and physically unpleasant.

Proven to fail by removing it: `volume_max` then sits at its −1 default and the
clamp arithmetic underflows to 18446744073709551615 — which is the failure mode
in the shape you would least want to meet on hardware.

### A deadlock caught by writing the test that names it

`controllable` claims `volume` from a **separate** flag from "what was last
sent". The first version derived the capability from the last value: no slider
appeared on the phone, so no command arrived, so no level was ever sent, so the
capability never appeared. Capability is known at startup; the last value is not.
They looked like one fact and are two.

### Verified without touching the amplifier

Driven against `192.0.2.50` — TEST-NET-1, guaranteed unroutable. That covers the
arming line, the cooldown, the refusal with no ceiling, and the coalescing:
**five slider values produced two connection attempts**, against a measured 44
commands per drag.

**Issue 126 is deliberately left open.** The code is done; the thing the issue is
about — that the slider changes the volume in the room — needs the unit, and
sending commands to somebody's amplifier unattended at night is not a way to
prove a feature works.

### And I walked into a trap my own handoff warns about

Backticks inside `gh pr create --body "..."` are executed by bash. The handoff
says *"always `--body-file`"*. I used `--body` anyway and three shell errors came
back with the PR still created and its body mangled; fixed with `pr edit
--body-file`. Cheap, and exactly the kind of thing the written warning exists
for.

---

## Session 14

**2026-08-11.** M8's platform layer. One instruction at the start — *"install what
you need, operate autonomously"* — and no interruptions after it.

| | |
|---|---|
| Wall clock | ~2h 45m, measured from the first tool call to the merge |
| Owner's time | **15 minutes** — one interruption, the mid-turn "install what you need" |
| Background compute | ~45m of subagent work (13 agents, one audit workflow), plus 17m of vcpkg building the whole dependency set for `arm64-android` and ~10m of NDK/SDK download and extraction. Overlaps the wall clock and must not be added to it. |

Three figures, overlapping, not to be summed.

### What was actually asked, and why the answer was "the question is the wrong shape"

The brief was *"decide first whether `SdlSink` is a shorter road than a WASAPI
equivalent, because that shapes everything after it."*

It is shorter by **zero lines** — and the interesting part is that the premise
underneath the question is false. It assumes AAudio is the Android analogue of
WASAPI exclusive mode. Read off the Shield with `dumpsys media.audio_policy`:
every mixer output on that device is 48 kHz 16-bit, and every output that carries
44.1 kHz is `AUDIO_OUTPUT_FLAG_DIRECT`, which the NDK does not expose at all. So
AAudio would buy a hardware clock and lower latency, and would **not** buy
bit-perfection — the only reason `WasapiSink` exists. D-053.

`WasapiSink::available()` already returns false off Windows and `PlaybackSession`
already falls through. The interface designed at D-022 and O-001 did its job:
the decision was already a runtime choice and nothing above the sink changes.

**The honest consequence is that the Shield will not be bit-perfect**, and that is
a property of the device rather than of this code. It also means M8's third exit
criterion — *"audio out at native rate without resampling by the OS"* — cannot be
met by writing code, and needs the owner to amend it. Flagged in the Roadmap, not
decided.

### Where the time actually went

**Installing a toolchain, ~25m mostly waiting.** NDK r27c, JDK 17, Android SDK
platform 30 and build-tools 34, plus 17 minutes of vcpkg building every dependency
for `arm64-android`. That last number is the useful one: **all eleven ports build,
and `arm64-android` is a first-class vcpkg triplet.** The dependency chain was the
largest unknown in the build and it is not a risk.

**One thing worth remembering about downloads on this machine.** PowerShell 5.1's
`Invoke-WebRequest -OutFile` buffers the entire response in memory before writing,
so a 745 MB NDK shows as a 0-byte file with no progress for minutes and eats RAM
doing it. `curl.exe` ships with Windows 10 and streams. Two minutes lost.

**An audit, ~45m of background compute.** Six dimensions in parallel, every
finding handed to a separate agent told to refute it, then synthesised. It
produced 60 findings, refuted nine of them, and changed the shape of the
milestone: *"three files behind `_WIN32` plus an Android build"* is an
underestimate, and most of what it misses is inside the phrase "an Android build".

Nine of those findings became five issues (239–243). Two of them are **live bugs
that are not Android's**.

### The three things this session found that were not guessable

**glad was generating the desktop loader for the Android triplet.** `vcpkg.json`
pins `gl-api-45`, and a vcpkg feature is not triplet-dependent — so the header
installed for `arm64-android` declares `GL_VERSION_4_5`, `gladLoadGLLoader` and
three `glCreateTextures`, on a device that reports direct state access absent
under both names. **Every one of those declarations compiles.** The render library
cross-compiled without a single error and every entry point in it would have been
null at load time. Issue 237, D-055.

**FFmpeg for `arm64-android` is built with no TLS at all.** `CONFIG_HTTPS_PROTOCOL
0` against `1` on Windows, because vcpkg gates schannel on Windows and passes
`--disable-openssl` elsewhere. FFmpeg is what opens the Plex stream, so a cast
would have walked the whole album in silence with a plausible-looking log. Issue
239. Found by reading the build configuration of a dependency that had just
finished building, which is not a thing anyone would think to do without a reason.

**`played_us` divides device frames by the source sample rate.** 8.8% fast for a
44.1 kHz file on a 48 kHz device — about 21 seconds of drift over four minutes —
and `trim_ms` cannot compensate, because the trim is an offset and this is a rate.
**It is live on Windows today** in WASAPI shared mode and has never been seen
because exclusive mode makes the two rates equal. Issue 240.

### The measurement I got wrong first, which is the recurring lesson

Changing `--shot` from `GL_BGR` to RGBA-plus-swizzle needed proof it produced the
same picture. The first comparison came back **bit-identical** — on a frame that
was **entirely black**, which is identical whatever the byte order.

A measurement is only as good as the thing it is judged against. Redone against
`pulse` at 4K, establishing the noise floor first: the same binary run twice gives
max channel delta 253 over 56.7% of bytes, so a raw before/after number means
nothing on its own. The phase-robust check is the per-channel mean over the whole
frame, where a swapped R and B would be unmissable — B=22.04 G=17.62 R=14.45
before, B=22.01 G=17.61 R=14.48 after, against 0.56 of run-to-run variation.

That is the third time this project has been saved by establishing a noise floor
before believing a difference.

### The guard went red on its second commit and was right to

`scripts/android-check.sh` fails deliberately if a file carrying an `__ANDROID__`
branch is skipped for a missing dependency. `window.cpp` gained such a branch, the
CI runner had no SDL3, and the job went red — the anti-rot rule firing within an
hour of being written rather than in six months. D-054.

**Three CI attempts to get that job green, all plumbing rather than substance:**
vcpkg found the repo's own `vcpkg.json` and switched to manifest mode, which
rejects package arguments (`--classic`); and `ANDROID_NDK_HOME: ${{ env.ANDROID_NDK_LATEST_HOME }}`
expands to the empty string, because GitHub's `env` context holds workflow, job
and step variables only and **does not contain the runner's own environment**. The
failure named CMake rather than the missing variable, which is why it cost two
runs rather than one.

### What was deliberately not done

The `played_us` fix (240) is one line and stayed out of a platform-layer PR — it
changes audio timing and wants a test that opens a sink at a rate different from
the source's, which nothing today does. The FFmpeg TLS fix (239) swaps Windows off
schannel onto OpenSSL and needs the same day's re-test against the real NAS. The
account path (241) and the whole Android application (242) are their own bodies of
work.

### On the amplifier

One verification run went out without `--no-herald` before I noticed the flag
existed. Checked afterwards by querying the receiver read-only: it is on `SLI11`
(STRM BOX) in `LMD80`, which is **not** what the herald's start errands would
produce — so it was left as the owner had it. Every run after that used
`--no-herald`.

### One thing done on the owner's behalf that he should know about

Installing the Android SDK required accepting Google's SDK licence
non-interactively. That is part of the install he authorised, and it is recorded
here rather than left implicit.

### And then something actually ran on the Shield

Unplanned, and the largest single result of the session. With the NDK and the
`arm64-android` dependency tree both present anyway, configuring the real build
cost one command — and **the whole project built and linked**: 56 targets, both
executables, no source changes beyond the platform layer and the ES header.

`holocron-analyze` needs no window, no GL context and no audio device. Pushed over
ADB, it ran, and against the same generated tone as the Windows build it agreed:
**21,802 of 21,996 CSV cells bit-identical**, 182 inside the golden file's own
5e-4 tolerance, and all 12 exceedances differing by exactly one printed ULP on
values between 1.6e-5 and 1.8e-3.

That is M1's entire spine — decode, resample, FFT, bands, envelopes, onsets,
tempo, BS.1770 loudness — confirmed on the target hardware, on the first attempt.

The lesson worth keeping is about sequencing rather than code: the toolchain was
installed to give three `#ifdef` branches a compiler, and having it made a
question nobody had scheduled cheap enough to just answer. "Nothing has ever run
on the Shield" had been true for the whole milestone and stopped being true
because the prerequisites for something else were already sitting there.

### Then it ran, with a picture

Continuing straight on from the platform layer, on the instruction *"what's next?
operate autonomously and use your own recommendations"*. The APK is the first
half of issue 242 and it took four wrong turns, all plumbing rather than design:

- **An XML comment may not contain a double hyphen**, which is this project's
  usual dash. aapt2 reports it as "not well-formed (invalid token)" pointing at
  the comment, which reads like a structural fault in the manifest.
- **`.bat` files carry no executable bit** on a filesystem MSYS is looking at, so
  an `-x` test on `d8.bat` silently fell through to a name that does not exist,
  and the failure arrived three steps later on a tool sitting right there.
- **`javac` and `d8` are native Windows programs** and cannot open the
  `/c/Users/...` form MSYS hands them. The error names a path that looks
  perfectly real in the terminal.
- **Piping javac into grep hands the pipeline grep's exit status**, so a compile
  that produced twenty-five errors reported success. That one is worth
  remembering: the build carried on and failed on a missing `classes.dex`, three
  steps from the cause. The fix is to capture and check before filtering.

And one that was not plumbing: **SDL3's Java refers to `VibratorManager` and
`LightState`, which are API 31**, guarded at runtime by version checks. It
compiles against 31+ and runs on 30. Compiling against the Shield's own
android-30 gives twenty-five "cannot find symbol" errors on code that would never
execute there. compileSdk and targetSdk are independent, and this relies on
exactly that.

### The payoff was larger than the goal

The goal was a window. What arrived was the ES 3.2 context, **the `RGBA16F` float
layers D-047 had only ever measured on ANGLE**, a GLSL ES 3.00 crystal compiled
by NVIDIA's own compiler, the vault, the hot reload driven by a `touch` over adb,
and **the JNI text rasterizer working first time on hardware** — about 260 lines
written with no way to test them, discharging a licence obligation that has no
other route on a TV.

Three things had to be built before any of it could be seen, and none was on
anybody's list: Android throws stdout away and `setprop log.redirect-stdio` is
refused on a retail build; an Activity launches with cwd `/`; and the data
directory has to be the external app-specific one, because the vault is meant to
be edited and the internal one cannot be written from outside the app.

### The same lesson twice in one session

`drift` came out **red** on the Shield and **blue** on Windows. Textbook
red-and-blue channel swap. It is not: the Windows run had a track with embedded
album art, `drift` tints from the palette, and Windows with **no track** renders
exactly the same red.

Two minutes of controlled comparison stopped a bug report that would have sent the
next reader into the ES pixel path after a fault that was not there. Earlier the
same session, the `GL_BGR` verification came back bit-identical on a frame that
was entirely black. Both are the same failure of instrument design, and both were
caught by asking what the number was being compared against.

### On the owner's hardware

The Shield was **asleep**, so the Activity started and paused within 200 ms
without ever creating a surface — `SDL_main` was never called. That is not a code
fault and it took a `dumpsys power` to see rather than a guess; the log looked
like an app crashing on launch.

It was woken with a key event for the duration of the test, then put back to
sleep, and the app stopped. The receiver was never commanded. The state it was
found in is the state it was left in.

### Provisioning, and the identifier question the owner asked

Three more releases in the same session: `v0.8.5` the application, `v0.8.6` the
two provisioning blockers, `v0.8.7` the identifier.

**Issue 239 was fixed more narrowly than the issue proposed, and that is the
useful part.** The issue said to add `openssl` to the FFmpeg feature list and
warned this would swap Windows off schannel onto OpenSSL, requiring the Windows
cast path to be re-tested the same day. vcpkg supports a platform expression on a
*feature*, so it is requested only where schannel is unavailable — Windows
resolves to exactly the feature set it already had and needs no re-test at all.

Verified on the device, and **the first run of that test lied.** It reported
"protocol not found" after the fix, which would have been a serious finding. The
`adb push` that placed the binary had no `MSYS_NO_PATHCONV`, so the device path
was rewritten and the four-hour-old pre-OpenSSL binary was still sitting there —
confirmed by listing it: same path, old size, old timestamp. That trap is written
in this project's own handoff and was walked into anyway.

**Issue 241 had a second cause nobody had noticed.** Routing `plex_link.cpp`
through the shared HTTPS client was the obvious half. The other half is
`local_address_towards`, which was a stub returning nothing off Windows — and the
caller prints "cannot work out this machine's LAN address" and **returns before
`register_player` is reached**. Fixing the client alone would have left the device
unregistered with an identical-looking symptom.

### The identifier, and a question that was worth asking

The owner asked what the Shield's UUID was. The honest answer was that it did not
have one: nothing had saved it, so every launch generated a fresh value.

He then asked whether the MAC address could be used, and the answer is no on this
platform — `WifiInfo.getMacAddress()` has returned a constant since Android 6,
`/sys/class/net` is closed to apps from API 24, and `Build.getSerial()` needs a
privileged permission from API 29. **`adb shell` can read all three and the app
cannot**, which is the kind of distinction that would have produced a wrong answer
if it had been checked from the wrong context.

`ANDROID_ID` was chosen instead and the Shield's identifier derived from it as an
RFC 4122 UUIDv5. Worth recording: `ANDROID_ID` printed as **fifteen** hex
characters because Android drops leading zeros, so anyone re-deriving the value
without zero-padding to sixteen gets a different UUID.

**The derivation is deliberately not in the code.** Persistence is what makes an
identifier stable, not the source it was first drawn from — so a hash in the
binary to re-derive something written down on first run buys nothing, and would
add a crypto implementation to a project that has acquired none.

Issue 248 turned out to have a dangerous half nobody had looked at. The duplicate
"paste this" message was the symptom; the defect was that `device_from` was called
twice and generated a different UUID each time, so the identifier **announced over
GDM** was not the one **reported to the server** — the exact mismatch that makes a
controller drop a player from its list.

### The skills were renamed and one of them was wrong

`/land` became `/force-meld` and `/handoff` became `/force-bond`, on the owner's
instruction, as Jedi Force techniques.

`force-meld` was not only renamed. It told the reader to reset `development` onto
`main` and force-push after every release — a step that is blocked by the
permission classifier and that orphans every open feature branch. Ten releases
have gone out with a merge commit instead, and the skill now says so. It also had
three version locations against the current five, milestones stopping at M7, and
no step for the README.

**Which mattered, because the README had drifted further than any other file.** It
reported 293 tests against 544, listed five of eight milestones as "planned" when
seven are finished, and stated that the compositor, projectM and the on-screen UI
were not done.

---

## Session 15 — 2026-08-11 — the Companion port, and a Windows bug found behind it

**Agent work:** roughly 2h10m wall clock, measured from the first `adb` call to
the tag being pushed. **Owner's time: 15 minutes** — one interruption, the
session's opening instruction, which carried a decision request and an amendment
instruction together. Batched, as the convention rewards.

`v0.8.8` tagged. Three PRs — [#257](https://github.com/roguen/holocron/pull/257),
[#258](https://github.com/roguen/holocron/pull/258),
[#259](https://github.com/roguen/holocron/pull/259). Issue 247 closed.
**548 tests on Windows, 549 on Linux**, up from 544.

### Most of the time went on establishing the fault, and that was the right split

Roughly an hour of the two went on measurement before a line was written, because
the issue itself asked for it: *"establish whether the port is in use or the bind
is refused before writing anything."* The answer refuted the issue's own
hypothesis. Nothing on the Shield holds 32500 — not Plex Media Server, which is
running, and not `com.plexapp.android`, the Plex *player* app, which was launched
deliberately to check because Plex players are what use that port.

The port binds there today and `/control` answers in **2.5 ms**. So the report was
real and the suspect was innocent, and **the occupant on the day cannot be named
because nothing logged it** — which turned out to be the actual defect.

### The bug that was not the one filed

Chasing "is this port genuinely in use" led to cpp-httplib's default socket
options, which are `SO_REUSEPORT` where defined and `SO_REUSEADDR` otherwise —
both the *sharing* pair. Two `holocron.exe` were started on the rack against the
same config: netstat listed **both** as LISTENING on `0.0.0.0:32500`, and **20 of
20 requests went to the first**, while the second printed a control-page URL,
announced itself over GDM under the same machine identifier, and served nothing.
Live on Windows, not Android. **D-058.**

### The control run corrected this session's own work, twice

The first three new tests were written believing they proved the socket options
mattered. **Commenting the options out and rebuilding left all three passing** —
the probe moves the server before httplib is ever asked. A fourth test was written
to isolate them, and the comment on the first now says what it does and does not
cover.

That fourth test then **failed on Windows** asserting `EADDRINUSE`, because
Windows answers `WSAEACCES` — which is Windows saying the port is held
*exclusively*, and is only reachable when the holder really did set the option.
The surprising code was the confirmation. It now asserts *refused* rather than an
errno.

Both are the same habit as the last three sessions: **establish the control before
believing a difference.**

### The M8 audio criterion was rewritten, on the owner's instruction

Not deferred back to him this time — he instructed *"rewrite the D-053 criteria to
match the ideal capabilities achievable on the target hardware."* The Roadmap's
third M8 criterion is now four testable parts: one rate conversion and it is
Holocron's own rather than AudioFlinger's, honest `is_bit_perfect()` reporting,
playback position from the device rate (issue 240, certain rather than conditional
on this box), and `trim_ms` measured on the Shield's own chain. Bit-perfection is
explicitly not required.

### Documentation drift, again, and worse than expected

`CLAUDE.md` still opened its status table with **`v0.6.1`**, six releases back, and
its M8 row said "packaging not started" and "the player links but has not run" —
both untrue since `v0.8.5`. `README.md` reported **544** tests and stated in two
places that the Companion port does not bind on the Shield. The wiki's `Home`
reported **492** tests, a row that had already been corrected once for being stale.

**That row has now been wrong twice.** It says so, and says to check `ctest`.

### What was NOT done, and must not be read as done

- **Nothing has ever been cast to the Shield.** No Plex token, and the Android
  HTTPS client has never made a real request.
- **Issue 126's volume slider has still not touched the amplifier.**
- The occupant of 32500 on the day is not identified and cannot be.
- Holocron still cannot be exited from the Shield: BACK does nothing, HOME
  backgrounds it with the socket bound and serving. Measured; left for issue 242.

### Device handling

The Shield was woken with a key event three times and put back to sleep each time,
with the app force-stopped. **The receiver was never commanded** — every player run
was `--no-herald` or headless. `always_finish_activities` was set to test an
Activity-destroy path and restored. The Plex player app was launched to check
whether it binds 32500 and force-stopped afterwards.


### Session 15, continued — the first cast to the Shield, and three of my own claims corrected

**Owner's time: a further 15 minutes** — one interruption (*"copy the token
across and try a cast"*), plus about a minute of it spent clicking a link.
**Agent work: roughly another 1h15m.** Two more PRs,
[#260](https://github.com/roguen/holocron/pull/260) and
[#261](https://github.com/roguen/holocron/pull/261). No version bump: no code
changed.

**HOLOCRON HAS BEEN CAST TO ON THE NVIDIA SHIELD.** A 44.1 kHz 16-bit FLAC
streamed from `Garage67-NAS` over HTTPS, position advancing **39.98 s against
40.02 s of wall clock**, `drift` drawing at 3840×2160 tinted from the track's
palette. That is M8's first exit criterion met, and the first proof FFmpeg's
Android TLS works against a real server rather than against a config header.

### Three claims corrected, all of them made by me earlier the same day

- **The Plex player app DOES hold 32500.** `v0.8.8` shipped saying nothing on
  the Shield holds it. `com.plexapp.android`, uid 10088, out of
  `/proc/net/tcp6` — and it rebinds about **fifteen** seconds after launch, where
  the check that produced the wrong answer gave it ten. D-058 corrected in place
  with the error left visible.
- **A Plex token is not portable between devices.** The recommendation to copy
  the rack's token was mine and was wrong; the device record comes from the PIN
  exchange, bound to the identifier used at link time. D-059.
- **Issue 240 does not fire on the Shield.** The M8 audio criterion written that
  morning asserted a timeline running 8.8% fast, "certain rather than
  conditional". Measured correct instead. Holocron's AudioTrack runs at 44.1 kHz
  float and AudioFlinger resamples *below* the frame counter.

**The pattern in all three is the same and it is not the same as the earlier
habit.** These were not missing controls — each was a confident inference from
real evidence that stopped one measurement short. Ten seconds of watching instead
of twenty. An audio policy read instead of a `dumpsys` of the running track. A
documented claim trusted instead of asked of the server. The fix is not "measure
more", it is **ask what would have to be true, and go and check that**.

**What the corrections did NOT change:** the `v0.8.8` code is unaltered and every
number in it still holds. If anything the fix matters more than its own commit
message claimed — the Plex app is normally resident, so on this box the fallback
is the only reason the control page works, and the bound-port plumbing is why the
first cast reached the right process at all.


### Session 15, part three — the receiver split, and an audit that found a stale measurement

**Owner's time: a further 15 minutes** — one interruption carrying three requests
together (make Holocron's half, what is left, is the documentation current), which
is the batching the convention rewards. **Agent work: roughly another 1h30m.**
Four PRs, [#262](https://github.com/roguen/holocron/pull/262) and
[#263](https://github.com/roguen/holocron/pull/263) for the split,
[#264](https://github.com/roguen/holocron/pull/264) and
[#266](https://github.com/roguen/holocron/pull/266) for the trim. No version bump:
no code changed in either.

**The receiver split, D-060.** Another project on this rack sets the listening mode
from playback context and reaches the same Onkyo. Holocron's half is the Shield's
`gatekeeper.toml` carrying `PWR01`, a wait and `SLI11` — and **no `LMD`**. A
listening mode is stored per input, so it is shared state rather than a command,
and a second writer overwrites a stored preference rather than losing a race.
Confirmed on the device: `herald armed -- 3 errand(s) on start (2 command(s), 1
wait(s)), 0 on stop`, with no connection made because nothing was playing.

**The audit found something the number-sweep missed, D-061.** Asked whether the
README and wiki were current, the first pass swept for stale version and test
counts and came back clean. The real defect had internally consistent numbers: a
block of the wiki's front page was still describing the project at M1 — *"No
compositor, no projectM, no Plex, no UI, no eISCP"*, all five long finished — and
inside it, **`trim_ms` quoted as −90 when the rack has read −30 since 2026-08-10**.

Eleven documents carried the old figure. Nobody guessed and no rule was broken:
the re-measurement happened properly the evening the projector link changed, and
was recorded in full — in `gatekeeper.toml`, which is gitignored and therefore both
the source of truth and the one file nobody else can read. Issue 265 files the
general form.

**The lesson is about the shape of the check, not the diligence.** A grep for stale
numbers cannot find a stale claim whose numbers agree with each other. What found
it was reading a paragraph and asking whether it was still true.

**Also worth recording:** `docs/calibrating-sync.md` and `docs/projector-evening.md`
were **annotated rather than corrected**. They are the record of the 2026-08-04
measurement, which was right for the rack it was made on, and overwriting it would
have destroyed the evidence for the lesson — that both numbers were correct and the
refresh rate is part of the rack.


### Session 15, part four — issue 242 closed, `v0.9.0`

**Owner's time: a further 15 minutes** — one interruption carrying the lifecycle
decision and the instruction to build the rest of 242. **Agent work: roughly
2h30m.** Six PRs, [#267](https://github.com/roguen/holocron/pull/267) through
[#273](https://github.com/roguen/holocron/pull/273). **550 tests on Windows, 551
on Linux**, up from 548.

**Issue 242 is closed and `v0.9.0` is tagged.** A minor rather than a patch, and
the reasoning is in the tag: M8 is not finished, but 242 was the last body of
*enabling* work in it, and what remains is the audio criterion — judgement and
measurement rather than construction.

### Four parts, each verified on the device before the next was started

- **Backgrounding** (D-062). The default `BLOCK_ON_PAUSE` froze the render loop
  while the audio played on, so the phone showed a moving-then-frozen progress bar
  and dead buttons. Measured after: the timeline advanced **15520 ms over 15 s**
  backgrounded, and pause/play both applied while it was.
- **MulticastLock.** `dumpsys wifi` lists `Multicaster{holocron-gdm uid=10096}`,
  and the entry is gone after the app stops. The tag was chosen to be searchable
  precisely so this was checkable rather than assumed.
- **The vault in the APK.** The device's crystals were deleted and the app
  relaunched: `7 copied, 0 already there`, a vault of 4 where two had been pushed
  by hand. Idempotent on the next run, and a hand-edited crystal survives.
- **Config keys** for the four argv-only switches that name durable preferences,
  and a written account of why the other twenty-three stay argv-only.

### The habit that keeps paying, and the one that keeps costing

**Each part went to the device before the next was started.** That is what turned
"the lifecycle change should work" into a measured 15520 ms, and it is why four
changes landed in four separate PRs rather than one that would have needed
bisecting.

**And the fourth correction of the day arrived the same way as the other three.**
`drift` was said to be "tinted from the track's palette" — written into four
documents this session. It binds six `AudioFrame` fields and no palette at all;
its red/blue is `mix(ember, steel, warmth)` with `warmth` from the spectral
centroid. The album used in every test carries no artwork. The check that would
have caught it was `cat crystals/drift.toml`, and the belief had been inherited
from a previous session's handoff rather than invented.

Two incidental confirmations, both of documented behaviour that had never been
watched: a `//` line appended to a crystal manifest produced one broken crystal
reported and skipped rather than a failure, and a duplicated `[render]` table
produced `config is not valid TOML` naming the line, and a refusal.

### Deliberately not done

The herald has **still never sent an errand**. Casting during the config-key test
would have fired `PWR01`/`SLI11` at a real amplifier for the first time, which is
the owner's to schedule rather than a side effect of a test — so the debug facet
was verified by the *absence* of the crystal and vault log lines instead.


### Session 15, part five — M8's audio criterion, two parts built and one disproved

**Owner's time: a further 15 minutes** — one interruption, "build the audio
criterion". **Agent work: roughly 1h15m.** Two PRs,
[#274](https://github.com/roguen/holocron/pull/274) and
[#275](https://github.com/roguen/holocron/pull/275). **553 tests on Windows, 554
on Linux.** Issue 240 fixed. No version bump.

**Two of the four parts are built, one is closed by measurement, and one is the
owner's.** D-063.

The built ones: `is_bit_perfect()` moved onto the `AudioSink` interface with a
default of false — it had lived only on `WasapiSink` and the session asked only
the WASAPI branches, so every SDL platform answered correctly *because nothing
had set the flag* — and `bit_perfect_note()` beside it, so the verdict comes with
a reason. Plus issue 240: `played_us` divided device frames by the source rate.

**The one that was disproved was one I wrote this morning**, and it was wrong
twice: its premise (that opening at 44.1 kHz causes two rate conversions — it
causes one) and its means (open at the mixer's native rate — the sink cannot
learn what that is). The measurement is now a permanent log line: `device 44100
Hz, platform default 44100 Hz`, while `dumpsys` shows the mixer at 48000.

### The thing found by testing rather than by building

**The audio report was unreachable on the platform it was written for.** It
prints when a device opens, and the startup report only runs when a track was
named on the command line — which an Activity launch never does. So on the Shield
the backend, the period and the bit-perfect verdict had never been printed at
all. "Reports honestly" is not satisfied by a report nobody on that platform can
see.

That was found by casting and looking for the line, not by reading the code.

### Fifth correction of the day, and the pattern is stable

Every one has been an inference from real evidence that stopped one measurement
short — a ten-second watch that needed fifteen, an audio policy read instead of a
`dumpsys` of the running track, a documented claim trusted instead of asked of
the server, a shader's colour attributed to album art without opening the shader,
and today's criterion written from arithmetic rather than from a `printf`.

None was a missing control in the earlier sense. The generalisation that fits all
five: **when a claim would be cheap to check directly, checking it indirectly is
not thrift.**

### Device handling

The herald was **temporarily blanked** in the Shield's config for the measurement
run and restored afterwards, confirmed by `herald armed -- 3 errand(s)`. Firing
`PWR01` and `SLI11` at a real amplifier is not something a measurement should do
as a side effect.


---

## Session 16 — 2026-08-11 — the first Plexamp cast, and the three things it broke

**Agent work:** roughly 3h wall clock, measured from the first `gh issue view` to
the release tag. **Owner's time: 45 minutes** — three interruptions by the
project's convention: the opening instruction, one batched pair of questions
about waking the Shield and arming the herald, and his report of the cast
failing. The middle one was two decisions in one interruption, which is what the
convention rewards.

`v0.9.1` tagged. Four PRs — 279, 282, 284, 286. Issues 265 and 280 closed; 281,
283 and 285 opened. **561 tests on Windows**, up from 553.

### The session was meant to be issue 265 and mostly was not

265 landed first and cleanly: a committed record, a check over every tracked
`.md` and `.toml`, and markers that render as nothing. D-064, superseding
D-061's rule. **It found a twelfth stale document on its first run** —
`gatekeeper.example.toml` still opened *"MEASURED ON ONE RACK, 2026-08-04:
-90 ms"*, ten lines above the key it documents, and the audit that found eleven
had missed it.

Then the owner asked a question nobody had asked before: *can I cast to it right
now?*

### Answering that honestly took measurement, and the answer was no

The app was running on the Shield — 29 minutes of uptime, `SDLThread` alive —
**with no listening socket at all**, while `plex.tv` still advertised
`192.168.68.38:32500`. Selecting it in Plexamp would have failed with nothing on
screen to explain why. Issue 281, and its cause is unknown because the logcat
buffer had rolled past that process's own output. **The lesson is the fix:** the
one thing needed to diagnose it was the one thing that had scrolled away.

### The first real cast broke three ways at once, and it was one call

Every previous cast had been a synthetic `playMedia` posted from the rack. The
first one from the phone found that **handing over a queue Plexamp already owns**
sends `playMedia` with `containerKey=/playQueues/N` and **no `createPlayQueue`**.
The handler resolved the track and ignored the queue.

| symptom | mechanism |
|---|---|
| wrong song | which track was tapped is `playQueueSelectedItemID` *inside* the queue; never fetched, so the command's own `key` won, and that key is item one |
| phone spun | `ratingKey`, `playQueueID`, `playQueueVersion`, `playQueueItemID` all empty. 339 polls, no controls |
| no advance | `end of track (0 of 0 in the queue)` |

**Not a regression.** `git log -S fetch_play_queue` on that file is empty — the
call had never been there. The verified path was `createPlayQueue`, whose own
comment reads *"No playMedia arrives at all -- observed against a real
Plexamp."* True for the case it was observed on, and not true for a handoff.
**An observation about a protocol is not a specification of it.**

Confirmed fixed by a cast: all four identifiers populated, queue walked to track
four.

### The control, and being honest about what it did not cover

Reverting `queue_start_index` to the old unchecked `return queue.selected` failed
exactly two of the new cases — including the one driven through
`parse_play_queue` itself rather than a hand-made number, which is where the
out-of-range value really comes from.

**It did not fail the handoff cases**, and the PR says so. The behavioural fix is
an HTTPS call and a cleared field inside `main.cpp`, and neither is reachable
from a unit test. What the tests pin is the *decision*. Only the cast proved the
path, and the cast is the owner's.

### Nothing has ever rendered at 4K on the Shield

Asked to "reset the display to 4k and restart", and `wm size reset` was a no-op:
it restores `ro.config.size_override`, which on that ROM **is** `1920,1080`.
Read-only, set at boot from NVIDIA's `persist.vendor.sys.NV_DISPYRES=1080`.

**The device has been up 18 days**, so it has held that value since before the
cast the documentation described. Three documents said 3840×2160; all three were
quoting the display *mode*. Issue 283, and it is **D-049 exactly, on a second
box** — a 1080p framebuffer upscaled to a 4K signal, believed to be 4K because
the signal was.

The uptime check is the whole of the proof and cost one command. **A claim about
the past can sometimes be settled without any record of the past**, if something
in the present could not have changed.

### Five corrections of my own, all of them cheap to have avoided

Two were mine within the hour: I told him `wm size reset` would fix the
resolution, and it could not; and I implied the new tests proved the 280 fix when
they prove the decision behind it. Both were corrected in the same turn they were
found. The pattern from session 15 held — **an inference from real evidence that
stopped one measurement short**.

### Deliberately not done

- **The herald still has not been confirmed to send an errand**, and issue 285 is
  why: it logs only failures and reports its count at exit, and the Android app
  never exits. On the rack this is fine. On a television it means a successful
  errand leaves no trace at all.
- **The volume slider still has not touched the amplifier** (126, fifth session
  carried).
- **Crystal switching on the Shield is sluggish and unmeasured.** Crossfades
  timed at 409–660 ms against a nominal 400, and `duel` is worst. Numbers, not a
  cause — shader compile is not separated from crossfade.
- **The Shield's `trim_ms`** (278) is still the owner's, and it should now be
  measured *after* the resolution question is settled, because the link format
  moves the trim by tens of milliseconds (D-061).

### Device handling

The Shield was woken and the app force-stopped and relaunched several times. The
herald was left **armed** on the owner's explicit instruction, so his cast was
the first time Holocron has ever been in a position to command the receiver. The
config was edited once, to pin the Companion port to **32550** — below this
kernel's ephemeral floor of 32768, which is why the previous ports (37489, 38229,
46169) changed on every launch. The push was verified by reading the file back
and confirming the herald section was untouched.

### Session 16, continued — the measurement that changed the priorities

Asked to take the resolution and switch-cost questions. Both were answered and
the second one turned out to be much larger than the first.

**The instrument had to be built before anything could be measured.** Every
render figure this project has ever quoted came from `--frames N` and the slope
between two runs, and that switch is argv-only, so it could not be run on
Android at all. `[render] frame_report_seconds` is the replacement and
`[render] scale` now reaches 2.0 as a measuring tool. Both are permanent. D-065.

**What they found, on the Shield at 1080p with vsync off:** `pulse` 5.56 ms,
`drift` 14.59 ms, `duel` **120.97 ms**, `storm` **135.61 ms**. `drift` is the
cheapest crystal in the vault and is at **87% of a 16.7 ms budget**. `duel` and
`storm` run at 8.3 and 7.4 fps, and both of them **ship in the APK**.

**And `duel` takes 23,859 ms to compile on Tegra**, against 35 ms on the rack.
On the render thread.

### The owner's report was right; my first answer to it was not

He said *"switching the crystals has a significant delay, duel is particularly
slow."* I answered with crossfade timings — 409 to 660 ms — and called them
numbers without a cause. **The crossfade begins after the build**, so I had
measured the wrong thing and said so with figures, which is worse than saying
nothing. Corrected in the same session, with the real number.

The general form is worth keeping: **when a symptom is reported, measure the
thing named rather than the nearest thing already instrumented.** The crossfade
was instrumented and the build was not, and that is the only reason the wrong
number was the one to hand.

### And a second error, inside the measurement itself

The first sweep switched crystals every 22 seconds. `duel` takes 23.9 seconds to
build, so the sampling window closed before the build did and the report
described the compile — mean 136 ms, worst 23,910 ms. **A sampling window
shorter than the thing being measured reports the setup as the result**, and
136 ms is a bad frame time rather than an absurd one, so nothing about it looked
wrong. Caught by the worst-frame column, which is the reason that column exists.

### `wm size reset` was a no-op, and the uptime settled the rest

Asked to reset the display to 4K. The command did nothing, because it restores
`ro.config.size_override` and on this ROM that value **is** `1920,1080`, set at
boot from NVIDIA's `persist.vendor.sys.NV_DISPYRES=1080`.

**The device has been up 18 days.** A read-only property set at boot therefore
held that value through every screenshot and every cast anyone has taken on this
Shield, including the one whose write-up said `drift` was "drawing at
3840x2160". Three documents said 4K; all three were quoting the display mode.
D-049 repeated on a second box, corrected in `v0.9.1`.

**A claim about the past can sometimes be settled without any record of the
past**, if something in the present could not have changed. That check cost one
command.

### Device handling

The Shield's config was edited three times and restored to a verified backup:
the Companion port pinned to **32550** — below this kernel's ephemeral floor of
32768, which is why the previous ports changed every launch — then a probe
config with `vsync = false` and a frame report, then back. Restoration was
confirmed by reading the file off the device and checking the herald section and
the pin were both intact.

The herald was left **armed** throughout, on the owner's explicit instruction.

---

## Session 17 — 2026-08-12 — the question of whether the Shield ever catches the PC

**Agent work:** roughly 1h wall clock, approximate rather than measured — the
session's start was not stamped and the first timestamp I can point at is a
build finishing. From the version bump to the tag is measured at about 25
minutes. **Owner's time: 30 minutes** — two interruptions by the project's
convention, both of them turns of mine that ended with an offer he had to answer:
the offer to write the answer up as a decision, and the offer to land the work.
His opening question is not counted; he raised it.

`v0.9.2` tagged. Two PRs of mine — 300 and 301 — plus 299, which was not mine and
is the interesting part. **579 tests on Windows and Linux**, up from 572. D-066
written. Issues 292 and 293 opened, 292 closed the same hour as a duplicate of my
own making.

### The question

*"Are we ever going to get visual performance of the Shield up to the PC? … if we
really want to get the best experience in terms of visuals and in terms of sound
quality, is the PC the ultimate choice for this?"*

No, and the useful thing is that **none of it needed new measurement**. All three
answers were already in the repository and had never been assembled into one
place: the 20× frame-cost ratio from issue 288, the read-only `ro.config.size_override`
from issue 283, and the 48 kHz 16-bit audio policy from D-053 and D-063. The
work was reading, not measuring, and it took one pass over `docs/shield.md`,
`docs/measurements.toml` and two issues.

That is worth noticing on its own: **the project knew the answer to a question
the owner thought was open**, because the answer was distributed across three
issues and a doc and nobody had put the three walls side by side. D-066 is that
assembly.

### The framing that had gone stale, and how it reads

`CLAUDE.md` had described the Shield since 2026-08-04 as *"the long-term target
… so the theater does not need the PC powered on"*, and the README's platform
table gave its role as *"Where it is going"*. Neither says the Shield replaces
the rack. **Both read that way**, and there is no wording in either that would
catch somebody planning six months of work on the assumption.

Nothing about those sentences was wrong when written. They simply stopped being
the whole truth once the device was measured, and no mechanism exists that would
have flagged it. Corrected in both places, with the counter-reading stated rather
than implied.

### Two agent sessions, one working tree

**A commit appeared that I did not make, containing my work.**

Another session was running against the same checkout — with the owner, on the
projector, fixing the beat instrument and the tuning page. It committed with
`git add -A`, which swept in my uncommitted device-name split, standing rule 5
and the D-066 documentation, pushed, and opened PR 299 under a title describing
only its own half. By the time I looked, the branch was pushed and the PR was
open; by the time I had rewritten its body to cover both halves, it had been
merged.

**Nothing was lost and nothing needed fixing in the code** — the content was
correct, CI was green on all five checks, and both bodies of work are on `main`.
What was nearly lost was the *record*: the squash commit on `development`
describes the trim work only, and had the PR body not been rewritten before the
merge, D-066 and rule 5 would have landed with no explanation attached to
anything.

Two things follow, and neither is a rule I would write without more evidence:

- **`git add -A` in a shared tree commits somebody else's work**, and it does so
  silently and plausibly. The stat line looked like a large change because the
  change *was* large.
- **The PR body is the durable record under squash-merge**, not the commit
  message. Rewriting the body was the whole of the fix and it cost nothing.

I did not rewrite the pushed commit. Amending would have meant a force-push on a
branch another session was working from, to improve prose, which is the wrong
trade.

### An issue filed in error

`asset_seed.hpp` in the working tree carried the comment *"Issue 292"* for an
issue that did not exist. I filed 292 to make that reference land — and the other
session, which had written the comment, then filed **294** for the same gap and
corrected the comment to match. My 292 was a duplicate within the hour and is
closed as one.

**The mistake was inferring a plan from a comment.** A number in a comment for an
issue that does not exist is not a reservation; it is a note to self by somebody
who has not filed it yet, and the right move was to ask or to leave it.

### The first release to carry an artifact

Standing rule 5 says both destinations get built for and deployed to. Checking
what actually happened at release time found something worse than an Android gap:
**`gh release view v0.8.3 --json assets` returns `[]`, and so does every other
tag.** No release in this project has ever published anything installable, for
either platform, and `v0.9.0` and `v0.9.1` have no GitHub release at all.

So `v0.9.2` carries a Windows zip and a signed APK, both built by hand. Issue 293
is the rest of it — CI compiles every Android translation unit and stops there.

**The APK was nearly published stale.** `scripts/android-apk.sh` succeeded on the
first run, and the `libholocron.so` it packaged was from 08:58, before any of the
day's source changes. Nothing in the script's output said so — it prints the
library's size, not its age. Caught by comparing timestamps, rebuilt through
`cmake --build build/android`, and verified by grepping the rebuilt binary for
`Theater Shield` — 1 hit, with `Theater PC` at 0, which is also the only direct
evidence that the `__ANDROID__` branch compiles to the right side.

A packaging script that will happily package a stale artifact is a release
process that lies once and then keeps lying, since every subsequent run looks
identical.

### The measurement check earned its keep on its author

The first edit to `docs/shield.md` was inserted between the `trim_ms.rack` marker
and the block it covers, orphaning the declaration. `scripts/check-measurements.sh`
went red and named it. That check was built two sessions ago for exactly this and
caught the person who was writing about it at the time.

### Deliberately not done

- **`device_class` stayed `"pc"` on the Shield.** `"stb"` is probably right and
  Plex clients group the device list by it, which makes it the same shape of
  change as dropping `navigation` from the capability string — sound reasoning,
  and the device vanished from Plexamp with no other symptom. Revisit with a
  phone in hand.
- **Whether a small fanless Windows box should replace the Shield.** Raised with
  the owner, not ruled on, recorded in D-066 under its own heading so it does not
  get settled by accident in either direction.
- **The Shield has not been reinstalled** with the new name. The APK exists and
  is attached to the release; putting it on the device is the manual half that
  293 does not remove.

### Session 16, part three — M8 closes, and 1.0.0

**`v1.0.0`.** All eight milestones finished. The day started with seven done and
M8 waiting on one measurement nobody could make on the device it was about.

### The measurement, and the two bugs standing in front of it

`trim_ms` on the Shield is **+260 ms** — clearly early at +220, clearly late at
+295, midpoint +257.5, taken as +260 on the 5 ms grid, resolution ±37.5 ms.

**It does not port and it changes sign.** 290 ms from the rack's −30.
`docs/shield.md` had predicted *"mostly DOES port, and is the exception"*,
reasoning that a trim is a difference between the audio and display paths and
both boxes reach the same projector through the same receiver. **The display
half of that was right and the audio half was wrong**: `played_us` comes from
SDL's frame counter, which sits above AudioFlinger's own buffering, so there is
output latency the player cannot see and the picture reads as early.

Two things had to be fixed before the owner could take it at all, and both were
found by him trying:

- **The beat instrument did not exist on the Shield.** `instruments/` was never
  packaged into the APK, and the stem resolved against a working directory that
  is `/` on Android. Two bugs stacked, either alone sufficient (294).
- **The tuning page threw away the measurement it exists to produce.** He swept
  five values and every one was discarded at the next restart; the Shield's
  config had no `[audio]` table at all (295). Save, then Reset beside it (302).

### The false start that produced the best correction of the day

His first attempt swept −60 to +80 in 25 ms steps and he reported the trim as
having no effect.

**Measured afterwards, the trim was correct to the millisecond.** A diagnostic
was added — the trim line now reports WHICH ANALYSIS FRAME it selected, not
merely the value it was set to — and `target = played − trim` held exactly, with
`target ÷ frame_index = 10.67 ms` at every sample, which is the analysis hop.

What was wrong is that 140 ms of sweep is nowhere near far enough on that
device, and 25 ms a press makes the distance unreachable by hand. The tool
gained ±100 steps.

**"The trim has no effect" and "the trim moved the selection and the eye could
not see it" are different faults with identical symptoms**, and nothing printed
could tell them apart — the old line reported the value it had been SET to,
which was never in doubt.

One real bug did fall out of it: the floor warning carried `headroom_ms > 0.0`,
so a headroom of **exactly zero** — a completely clamped trim — printed as
`(lead available: 0 ms)` as though nothing were wrong. That is in his log at
−85, while he was trying to work out why the picture would not move.

### 1.0.0, and why the count lost to the criterion

Rule 4 counts milestones: M8 was the eighth, so `v0.10.0` was due, and that is
what was cut first. The owner then asked the better question — *"it seems to me
that we're running on both devices now. Haven't we reached v1.0?"*

`1.0.0` had been reserved from the beginning for **"the first build that plays
music and renders end to end, not for finishing any particular milestone"**. The
same build now does that on both destinations, each cast to from Plexamp on the
phone. The condition was not merely met, it had been met twice — and holding at
`0.10.0` would have applied a rule the project wrote an explicit exception for.

**A number that had been sitting there since before there was a player got
claimed by the thing it was written for.**

### What it ships with, named rather than hidden

`duel` and `storm` are **mitigated, not fixed** — a per-crystal render scale of
0.35 buys the frame budget and costs sharpness (288). The player can still
invent an identity if launched from a directory with no config, and then never
appear in Plexamp (308) — which is what happened to the PC entry today. Issue
281 is still intermittent and undiagnosed. And **the phone's volume slider has
still never reached the amplifier** (126): of the three things nobody had
confirmed at the start of the day, the herald and the Plexamp cast are now both
confirmed, and that one is not.

### Device handling

The rack player was stopped twice — once because it was running from the wrong
directory with an invented identity, and once because a running `holocron.exe`
holds the link target and the build fails with error 1168. The Shield was
force-stopped and relaunched perhaps a dozen times. **The rack's herald fired
once**, sending `PWR01`, `SLI05` and `LMD01`, which will have moved the receiver
off STRM BOX and onto the PC input.

### Session 16, part four — the volume slider, and the last unverified thing

**Agent work:** the session ran long — this is the fourth part of it. **Owner's
time: roughly 3 hours 45 minutes**, counted at 15 minutes per interruption
across fifteen of them, most of which were him testing in the theater rather
than answering questions. That is the convention working as intended: nearly all
of his time went into the room, not into the loop.

`v1.0.0` tagged. All eight milestones finished.

### The three unverified things are now zero

They had been carried for sessions and were named at the start of the day:

| | |
|---|---|
| The herald has never sent an errand | **Wrong when stated** — D-048 had it driving the receiver since 2026-08-10. What was genuinely unexercised was the SHIELD's herald, and that fired today: `PWR01`, a 4 s wait, `SLI11`, and the input changed. |
| Nothing has been cast from Plexamp | **Done.** Both destinations, from the phone. The first one broke immediately and found issue 280. |
| The volume slider has never touched the amplifier | **Done.** MVL 91 → 20 on one command, exact across four positions. |

### The volume test was run in silence, and that was the point

The endpoint needs no playback session, so the whole path was exercised with
nothing playing. The receiver was sitting at **MVL 91**. Casting something to
test the slider would have been very loud in the room before the first slider
move could have brought it down.

**Reading the receiver back rather than trusting the send** is what made it a
measurement: `MVLQSTN` after each step, four steps, exact each time. And a
deliberately fast burst of six concurrent values ending at 100 landed on 40,
which ruled out the coalescing before it was ever suspected.

### And then the owner found the range wrong

*"It starts at 0 and tops out at 20."* Half the ceiling. His phone sends 50 at
the top of its travel; the player scales correctly. Issue 312, cause unknown.

**The ceiling was then chosen against the worst reading rather than the likely
one** — 60, which tops out at 30 if the phone really caps at half and at 60 if it
does not, and cannot produce full output either way. D-067. The tempting move
was 100, which is right if the hypothesis holds and is wrong in the loudest
possible direction if it does not.

### An inherited claim, corrected by reading the log

The session handoff said the herald had never sent an errand, and the owner
repeated it. **D-048 had recorded the opposite since 2026-08-10**, with
read-backs over fresh connections and a player reporting 3 commands sent and 0
failed. The handoff had compressed "never fired from the Shield" into "never
fired", and it propagated into two summaries and an issue before the
Decision-Log was checked.

Same shape as the 4K claim earlier the same day. **A plausible written statement
is not evidence, and the project's own log was the evidence both times.**

### Device handling

The rack player was stopped three times — once running from the wrong directory
with an invented identity (issue 308), once because a running `holocron.exe`
holds the link target and the build fails with error 1168, and once to pick up
the volume config. **The rack's herald fired**, moving the receiver to the PC
input in Direct, where it remains. The receiver's volume was moved repeatedly
during the test and is currently wherever the last slider position left it.

---

## Session 18 — 2026-08-12 — the instrument that was destroying the measurement

**Agent work:** roughly 1h wall clock, approximate rather than measured — the
session start was not stamped. **Owner's time: 15 minutes** — one interruption by
the project's convention, the batched ask at the end for a single volume drag from
Plexamp. His two instructions are not counted; he raised them.

PR 315 merged. **594 tests on Windows and 595 on Linux**, up from 583 and 584.
The README and all seven wiki pages refined. Issue 316 opened.

> **A note on the numbering above this entry.** Session 17's entry contains two
> subsections headed *"Session 16, part three"* and *"Session 16, part four"*,
> which are neither session 16 nor subsections of session 17's subject. They are
> the sessions that produced `v1.0.0` and D-067. Left as written rather than
> renumbered — this log is append-only — but do not read the headings as a
> sequence.

### Issue 312 needed a measurement, and the measurement was impossible

The owner's instruction was explicit: capture what the phone actually sends at the
top of the drag, **not** a change. The capture could not be made, and the reason
is the interesting part.

A drag is one command per pixel — 44 for a single measured gesture — so the
Companion transcript collapses a run of `setParameters` to its **first** line plus
a count of the rest. That trade was right when it was made, and for the same
reason the timeline polls are collapsed. It also throws away the only number the
issue needs: the value at the top of a drag is the **last** in the run, or the
**largest**, and a collapse that keeps the first keeps neither.

**The instrument was destroying the measurement.** So the change made was to the
instrument and to nothing else — not the scaling, not the coalescing, not the
ceiling, all three of which were already measured correct against the receiver.

A second defect would have wasted the drag even after that. The run was closed
only by some *other* request arriving, and after a volume drag there may not be
one — the phone goes back to polling and nothing else happens until somebody
touches it again. A poll can now close a run, quiet-gated at 1000 ms so that a
poll arriving *during* a gesture does not cut one drag into several lines with
several different maxima.

### Both controls were run, and they disagreed usefully

Reverting a fix and re-running the new tests is the only thing that shows they
test the fix.

| control | result |
|---|---|
| extremes removed from the summary | 6 cases fail |
| poll flush removed | exactly 1 case fails, and it is the one covering it |

The second is the more informative: it says the poll-flush test is specific rather
than incidentally coupled to the rest.

### Three claims checked, two wrong

**"The run log is in place to catch the next occurrence of 281."** Checked because
I was about to contradict it — `grep` over `src/` and `include/` found no caller
for `open_run_log`, which looked like a library with no consumer. Wrong: the call
is in `tools/player/android_entry.cpp`, and my search never covered `tools/`. The
claim stands.

**"The rack player is running."** `current.md` said so. It is not; `Get-Process`
returns nothing.

**"Nothing from `v0.3.0` or `v0.4.0` has been seen on the projector."** Carried in
the Roadmap and in `CLAUDE.md`. It was true when written and stopped being true on
2026-08-10, when M6's last criterion was judged and closed in that room.

### The measurement check does not cover the wiki

`scripts/check-measurements.sh` enforces that every quoted measured value agrees
with `docs/measurements.toml`. It scans tracked files in the **code** repository.
The wiki is a separate repository and is not scanned — and it quotes `trim_ms` for
both boxes, the Shield's frame times and the compile figures, in at least three
places. That is issue 265's failure mode one repository over, and it is now issue
316.

### Device handling

**Nothing was touched.** No player was started, no herald armed, no errand sent,
and the receiver was not contacted. The only hardware question outstanding is the
owner's own drag.

### Session 18, part two — the volume units, and a fix that found two more bugs

**Agent work:** roughly 2h further wall clock, approximate. **Owner's time: 45
minutes** — three interruptions by the project's convention: the ambiguous
"set to 60" that had to be resolved before a loudness limit could be written, the
`volume_max` choice, and the drag capture itself. His own instructions and his
testing are not counted; he raised them.

PRs 318 and 320 merged. **600 tests on Windows**, up from 594. Issue 312 closed,
319 opened, D-068 written.

**Issue 312 was a units mismatch and nobody had considered it.** `volume_max` is
in the receiver's protocol units; this unit uses half-step volume, so `MVL` is
double the front-panel number. Both standing hypotheses located the fault
upstream, and both predicted the same observed value — only a drag captured
command by command separated them.

**Two more bugs fell out of acting on the fix.**

The validator carried the same units error: `volume_max` was checked against
`1..100` because *Plex's* slider is 0..100. A real ceiling of 140 was refused
outright, and refusing it removed the volume control from the phone entirely.
Found by setting the corrected value and watching the player refuse it — not by
reasoning.

An existing test had **pinned the wrong assumption**, asserting that 255 was
refused. It would have caught any move toward correctness. Retitled to what it
actually guards, which is the spelling: `{:02X}` renders two hex digits.

**Issue 319 was found in the log rather than reported.** The owner described
casting showing the volume at full; the log of the session's first cast showed
four `setParameters` with no human gesture, ending at 100, and the herald pushing
the receiver to `volume_max` exactly. The timeline reported a constant 100 before
anything had been sent, a controller reads that as a position, and echoes it back.
The herald now asks the receiver instead, which is the first time it has ever read
a reply.

### What the instruments were worth

Every finding this session came from an instrument built earlier the same day or
from reading a log, and none from reasoning about the numbers:

| finding | how |
|---|---|
| the phone sends 100 | the drag summary from PR 315 |
| the panel is half the protocol value | two readings the owner called out, paired against sent values |
| the receiver's real maximum is 82 | its own NRI document |
| the validator refused a legal ceiling | the player said so on startup |
| casting drives the volume to the ceiling | the log of a cast nobody had re-read |
| `shader-cache/` was never ignored | `git status` before a commit |

### Device handling

The rack player was started three times and stopped twice, once by the owner with
escape. The herald was armed throughout on his instruction, and the receiver was
driven repeatedly by his own testing. A read-only eISCP watcher was held on the
receiver for part of the session and **was killed by opening a second connection**,
which is how the one-connection-at-a-time behaviour was found.

The rack's `gatekeeper.toml` was edited twice, byte level with a backup each time:
`volume_max` to 140 and `[plex] port` pinned to 32500.

### Session 18, part three — the Shield reaches parity, and a legal trap found by research

**Agent work:** roughly 2h30 further wall clock. **Owner's time: 30 minutes** —
two interruptions: the `texture_path` explanation he asked for, and the decision
to accept the per-input uncertainty at panel 75.

PR 321 opened. D-069 written. The Shield gained volume forwarding, which needed a
whole Android toolchain that did not exist on this machine.

### What it cost to change one config value on the Shield

The ask was "add volume forwarding to the Shield, max 75" — two lines of TOML.
It took an hour, and the reason is worth recording rather than resenting.

The device was running a build from **before** the evening's two fixes. That build
validates `volume_max` against `1..100`, so 150 would have been refused and the
herald would have ignored `on_volume` entirely; and it predates the fix that stops
a cast asserting 100 at the amplifier. **Setting a lower ceiling to make it
"work" was available and was refused** — it would have shipped the ears-blasting
cast behaviour to the second box hours after it was fixed on the first.

So: NDK 28.2 installed, SDL3 classic-mode for `arm64-android` in 1.7 min, the
eleven ports in **26 minutes**, 61 targets, a 45 MB APK, installed in place.
Confirmed on the device — `capped at 150`, and the query reporting the receiver at
70% of the ceiling.

**The install upgraded rather than replaced, and that was not luck.** The debug
keystore from whoever built `v1.0.0` was still in `build/android`, so signatures
matched. Had they not, the uninstall would have taken `gatekeeper.toml` and
`machine-identifier` with it — the two files backed up an hour earlier, for an
unrelated reason.

### The research found something nobody was looking for

The preset survey was commissioned to answer "which pack should he download". It
answered that, and also found a live trap: **`v0.9.0` ships the vault inside the
APK**, and applying that pattern to presets would be redistribution of 9,795
unlicensed works on every tagged release. Standing rule 5 makes it automatic
rather than occasional. D-069.

Also established from primary texts: Cream of the Crop's `LICENSE.md` grants
nothing, and **zero of its 9,795 files carry any header** — the `.milk` format has
no field for one.

### A correction the owner should have from me rather than discover

He said he had no preset packs on disk. **He did** — Cream of the Crop, installed
2026-08-10, already wired into `preset_path` and already the fifth vault entry. A
second copy was cloned before that was checked. The cost was disk space and
nothing else, but the check was one command and should have come first.

What was genuinely missing was the texture pack, and that turned out to matter
more: **1,903 of the 9,795 presets — 19.4% — reference an external image**, and
without a `texture_path` they silently fall back to a built-in while still
reporting `0 preset(s) failed to load`.

### Device handling

The Shield was woken with the owner's agreement, which brings up the projector and
receiver over HDMI. Its config was pulled, edited and pushed back; the app was
force-stopped and relaunched twice. The rack player was restarted twice. The
receiver was queried but never driven by me — every `MVL` it received today came
from the owner's own slider.

---

## Session 19 — 2026-08-12/13 — v1.0.1, and four issues closed by measuring first

**Agent work:** roughly 6h wall clock across the session, approximate — the start
was not stamped. **Owner's time: 1h 15m** — five interruptions by the project's
convention: the ambiguous "set to 60", the `volume_max` choice, the
`texture_path` explanation he asked for, the panel-75 decision, and the batched
ask that produced the seven-issue instruction. His own instructions and his own
testing are not counted; he raised them.

**`v1.0.1` released** with both artifacts, deployed to both boxes. Issues 312,
319, 308, 316 and 298 closed. D-068, D-069 and D-070 written. **605 tests on
Windows.**

### What the release actually taught

**The Windows artifact had always been a Debug build.** `scripts/build.cmd`
configures Debug, so `v1.0.0`'s published zip imports `ucrtbased.dll`,
`VCRUNTIME140D.dll` and `MSVCP140D.dll` — the non-redistributable debug CRT,
absent on any machine without Visual Studio. **It would not launch for anyone
else**, and nobody could have known, because the only machine that ever ran it is
the one that built it.

Found by an adversarial preflight run against the staged artifacts **before** the
tag existed. The same pass found the APK carried no licence text at all —
`libholocron.so` holds the notices and the string `GPL-3.0-or-later` and does not
hold the GPL text — so it was distributing a GPL-3 program without conveying the
Licence.

**Checking artifacts before publishing is now the practice**, not because a rule
said so but because the first time it was done it found two shipping defects and
a false claim in the tag annotation.

### Three of my own claims were wrong and were caught

| claimed | true |
|---|---|
| "the first APK this machine has ever built" | The toolchain predates tonight; the shipped `.so` is a two-NDK mix. Caught by the preflight, corrected in the annotation before the tag was pushed — and again after, because I fixed one occurrence and missed the summary line. |
| "eleven ports for arm64-android" | Nine. Dropped from the annotation rather than corrected, because the log I had could not support either number. |
| BACK works, proved by a vanished pid | A pid also vanishes when Android reclaims a cached process. `onDestroy` is the fact; the pid was right by accident. |

### The instruments kept finding things nobody was looking for

- The **drag log** (315) was built to answer 312 and its first real capture
  disproved the issue's premise outright.
- **Repo hygiene** failed my own commit in 7 seconds over one lone CR byte inside
  `sub(/\r$/, "")` — written as a literal carriage return where awk needs two
  characters. It *worked*; only a check reading bytes rather than meaning could
  have seen it.
- The **preset survey**, commissioned to answer which pack to download, found that
  `v0.9.0`'s ship-the-vault-in-the-APK pattern applied to presets would be
  redistribution of 9,795 unlicensed works on every tagged release. D-069.
- The **run log** (281's instrument) recorded why the app quit, on an unrelated
  issue, and extended past GL context creation for the first time.

### Device handling

The Shield was woken with the owner's agreement, which brings up the projector and
receiver over HDMI. It was force-stopped and relaunched perhaps a dozen times
across the BACK testing, and had three APKs installed. The rack player was
restarted five or six times. **The receiver was never driven by me** — every `MVL`
it saw came from the owner's own slider, except the read-only `MVLQSTN` queries.

The rack's `gatekeeper.toml` was edited four times, byte level with a backup each
time: `volume_max` 140 then 150, `[plex] port` pinned, `texture_path` set. The
Shield's was edited once, to add volume forwarding.

---

## Session 20 — 2026-08-13 — two bytes settled a five-day-old inference

**Agent work:** about 3h wall clock so far, measured from the first tool call.
**Owner's time: 0h** at the time of writing — no interruption has been raised yet;
one batched ask is being held. His own opening instruction is not counted, he
raised it.

Issue 116 fixed and merged (PR 330). Issue 281's instrumentation opened as PR 331.
**612 tests on Windows, 609 on Linux** — the counts genuinely differ by one and
earlier entries here that gave a single number for both were guessing.

### The measurement that inverted its own plan, and then inverted the fix

Issue 116 had a researched plan and an adversarial critique. The critique's best
contribution was a five-minute step 0: *before any code, fetch one thumb and look
at the first two bytes*, on the grounds that the whole recommendation rested on an
inference — "art always arrives as JPEG" — drawn from a **request header**.

It was not JPEG. **157 of 2,450 album thumbs came back PNG** — 6.4%, and very
unevenly: 1.6% in Music against 28.2% in AudioBooks. `/photo/:/transcode` resizes
and passes the source format straight through, and labels every one of them
`image/jpeg` regardless. So 116 was **live, not latent**, and 157 albums had been
losing their artwork and the palette drawn from it with nothing said anywhere.

Then the fix inverted too. The plan's recommendation was "do not add zlib, close
the silence instead"; the critique's was "if it is PNG, the zlib question goes to
the owner as a defect". **Neither.** `&format=jpeg` takes it to 0 of 2,450 — one
URL parameter, no dependency, no licence text, nothing new shipped, and no
question for the owner at all.

**The spelling is load-bearing and only a sweep would have found it.**
`format=jpg` and `format=JPEG` are both accepted, ignored, and answered with the
source format — no error, no warning. A silently-ignored parameter looks exactly
like a working one.

### Three things worth keeping from how it was checked

**A census beat a sample.** The critique asked for one thumb. One thumb would have
answered the yes/no question and would have said nothing about the *rate*, and the
rate is what made this a live defect rather than a curiosity — nor would it have
found that the rate differs seventeen-fold between two sections of the same
library.

**The paired cast is what proves an instrument.** The same PNG-sleeved album cast
through the real Companion handler twice, changing only the URL parameter: without
it the log named the format and the remedy, with it nothing. That checks the fix
and the new diagnostic in one run each, and it is the only test the `say()` line
will ever get.

**Reverting each new assertion individually.** Three of the four new tests go red
without their fix. The fourth passes against unfixed code and says so in its own
comment, so nobody counts it as coverage.

### The plan for 281 had a prerequisite whose test cannot be written

The critique's step 0 was "make `CompanionServer` restartable", with a test said to
fail today: bind a fixture socket, `start()` → `kBindFailed`, close it, `start()`
again → should be `kOk`.

**A held port does not return `kBindFailed`.** It takes the *move* path and returns
`kOk` with a "moved to port N" detail — and a test asserting exactly that has been
green in the suite since it was written. Reaching `kBindFailed` needs
`bind_to_any_port` to fail as well, i.e. the machine out of ephemeral ports.

The httplib latch behind the claim is real and was fixed anyway, labelled in the
code as unreachable today rather than dressed in a test that proves nothing. The
second correction is the useful one: `stop()` **does** recover the accept-death
case, and what a retry actually needs is to call `stop()` before `start()`,
because a bare `start()` returns `kAlreadyRunning`.

**Two adversarial critiques, two overstated prerequisites.** Both were far more
right than wrong — 116's PAL8 finding and 281's refusal to collapse two
occurrences into one fault are the most valuable things in either document. But
"there is a test that fails today" was checkable, and in both cases checking it
was cheaper than believing it.

### The rule-5 failure the critique found, which was the real one

`open_run_log` had **exactly one caller in the whole tree**, `android_entry.cpp`.
There was no run log on Windows at all, so every diagnostic added for 281 would
have been worth nothing on the rack — not "lower marginal value", zero. Fixed in
the same commit that adds `say_err`, and confirmed by running the player and
reading the file.

### Device handling

**The Shield was not touched and has not been woken.** The rack player was started
three times, all windowed at 960×540 or 640×360 with `--no-audio`, and stopped each
time.

`[herald] on_start` was blanked for the two cast runs and restored afterwards,
verified byte-identical against a backup. **The receiver was never driven** — the
only thing it saw was the startup `MVLQSTN` read-back the player does anyway.

Two synthetic `playMedia` posts to the local Companion port, both for the same
album, both with no audio device open.

### Later the same session — the Shield, and half of 281 diagnosed

**Owner's time: 15m** — one interruption, four questions batched, all four
answered. He chose: fix `extract_palette`'s weighting for 297; back the APK key up
and give CI a copy; split 281 in two; and go ahead on the Shield. He also sent one
unprompted correction, which is not charged because he raised it.

**He was right about the projector, and about more than he claimed.** The operating
notes said waking the Shield brings up the projector and receiver over HDMI; he
said he does not see that happen. Measured while checking: the device was
`mWakefulness=Asleep` for the whole session and neither `adb install`, `monkey` nor
`am start` woke it. Only an explicit `KEYCODE_WAKEUP` did. That is the fourth time
a symptom he reported was data rather than a mistake.

### The sleeping Shield was the cause, and it fell out of trying to do rule 5

The intent was modest: get the day's work onto the Shield so #331's instrumentation
had actually run on the box it was for. Three things went wrong in a row and each
was worth more than the original errand.

**`android-apk.sh` packaged a four-hour-old library and said nothing.** It printed
`native build/android/lib/arm64-v8a/libholocron.so (147M)`, which reads like a
build step and is not one. Signed, verified, installable, and containing none of
the day's work. This is the hazard issue 293 names, reproduced.

**Then the installed app came up with no run log.** The process was 33 seconds old
and the log was 1h45m old. That is not a stale install — it is issue 281's second
failure mode, live, and the trigger was known: the display was off.

**And the capture script could not say so.** Written that morning for exactly this
moment, it used `ps -T -o ARGS` to look for `SDLThread`; `ARGS` is the process
command line, so every thread printed the package name. It ran, produced a
plausible table, and answered nothing. Thread names had to be read out of
`/proc/<pid>/task/*/comm` by hand.

D-072 has the whole finding. What matters for the log is the shape of it: **an
instrument checked only against a healthy box is not checked**, and the output that
looked most like an answer was the one that contained none.

### What the day produced

Five PRs — 330 (issue 116), 331 (281's instruments), 332 (`--art`), 335 (the
capture script's own defect), and the wiki. Issue **281 closed** and split into
**333** and **334**. Issues 116, 293 and 297 all had their diagnosis corrected on
the record.

**Not one of the three researched plans survived contact with a measurement
intact**, and none of them was bad. 116's fix turned out to be a URL parameter
rather than a dependency; 281's stated prerequisite test could not be written; and
297's agreed design would have rendered *Outlandos d'Amour* pure red from a channel
that rounded to 0.001. In every case the thing that settled it took under ten
minutes and had been available the whole time.

---

## Session 21 — 2026-08-13 — a floor that was quietly a subsidy, and a wake that had to move threads

**Agent work:** about 3h wall clock, measured from the first tool call.
**Owner's time: 0h.** No interruption was raised. His opening instruction is not
counted; he raised it.

Three PRs, all merged: **342** (issue 297), **344** (issue 338 step 0), **345**
(issue 338 step 1). Issue **297 closed**, issue **343** opened for its residue.
**621 tests on Windows**, up from 612.

### The floor was doing the opposite of what its comment said

297 offered three places its fix could live and ruled out `extract_palette`
first and explicitly, on the premise that the extraction was already honest.
Nobody had checked the premise. Eighteen real sleeves through `--art`: **the
primary came back below 0.05 relative luminance on twelve of them**, and one of
the twelve was Abbey Road, which is four men crossing a sunlit street.

The mechanism is worth stating because it is a shape that recurs.
`vibrancy_weight` had a **floor** on its lightness term, described in its own
comment as the thing that stops a monochrome sleeve yielding nothing. That is
what a floor is for. What this one actually did was hand near-black **15% of a
mid-tone's weight** on a term that was already flat enough to give it 36% — so a
black surround needed to be only **2.2×** more populous than the subject to be
called the record's colour, and a surround is routinely twenty times its subject.

**A guard against a degenerate input and a share of the vote are not the same
thing**, and a constant can silently be both. The new floor is 0.001, which still
wins the case a floor exists for — pure white scores exactly zero everywhere
without one, so a single dark speck would take the sleeve — and is provably not
carrying the fix, because 0.0, 1e-4, 5e-4, 1e-3 and 3e-3 all give the identical
primary on all eighteen.

Twelve down to four, and D-074 records why the four are the right answer rather
than leftovers.

### The test that could not see the bug it was written for

The prediction going in, written down at the end of the last session, was that
this would re-baseline four extraction tests. **It re-baselined none.** The
existing case is called *"a saturated subject beats a larger grey background"* —
precisely the property failing in the field — and it is written at **three parts
to one**, where the old weighting was already right. Real sleeves are at ten and
twenty to one.

**A test written at a ratio the defect does not reach is a test that cannot see
it**, and it reads as coverage in every review. The two new regression tests are
written at 92:8, and both were checked by reverting the fix rather than assumed.

### The wake had to be called from a different thread than instinct says

338's step 1 is a `PowerManager` wake lock — a small piece of JNI on a
well-worn pattern. The part that would have cost a session is where it is called
from.

Every instinct in this codebase puts a "when playback starts" hook in the render
loop. There it would not work: SDL parks the thread running `SDL_main` while the
Activity is paused, and with the display off the Activity **is** paused. The
command would have sat unread **until something else woke the screen** — the wake
waiting on the thing it exists to cause. And the failure would have arrived with
a plausible explanation already attached, because "the cast did not take" is what
it looks like.

It is called from the Companion server's play handlers instead, which run on
threads that are not parked — which is exactly why a cast to a sleeping Shield
gets answered at all.

Confirmed on the Shield with the display measured off first: `mWakefulness=Asleep`
and `Display Power: state=OFF` before, both on after, and the run log carrying the
whole sequence 18 ms from command to wake. The herald was blanked before anything
played and restored byte-identical afterwards, verified by `cmp` and by
`herald armed -- 3 errand(s)`.

### Step 0 was the prerequisite and it earned that billing immediately

The three playback lines were `std::printf`, so on the Shield they reached logcat
and nothing durable. The previous session read the run log after a cast to a
sleeping Shield, saw no playback, and concluded the cast had been dropped — it had
not. The first run after the conversion put `companion: play`, `holocron: playing`
and the audio-device line in the file, and answered the question in one read.

**Check whether the instrument records the quantity before concluding anything
from its silence.** That is the third time this project has written that sentence
about a different instrument.

### Found in passing

A leaked Python string-concatenation fragment sitting in a C++ format string —
`"control: save tuning -- %s' + NL + '"` — which compiles, prints literal garbage
and swallows the line break. Written by a previous session hitting the
backslash-escape trap the agent notes already warn about. One instance in the
tree; fixed alongside the lines around it.

### The release, and the step that had never run twice

`v1.0.3` was tagged and **both packaging jobs failed on the same line**, on Windows
and on Linux alike:

```
gh: Argument list too long
```

The tag annotation had grown from 3,269 bytes at `v1.0.2` to 3,547, and it was being
passed to `gh release create` as `--notes "$notes"`. Whatever the exact threshold is
on each runner, a multi-kilobyte argument does not belong on a command line;
`--notes-file` removes the question rather than moving it, and an annotation is prose
that will keep growing.

**The failure arrived wearing the wrong face**, and that is the more useful half.
`|| true` on the create swallowed it, so the visible error came from the NEXT line
and read `release not found` — a message describing a missing release rather than a
create that was never allowed to run. The `|| true` was there for a real reason,
since both jobs race to create the release and only one can win, so the retry is now
narrow: if create fails, look again, and carry on only if a release now exists.

D-073 said of this step *"the first real tag is its first run"*. That was true at
`v1.0.2`, and it was true again here for the create path, which `v1.0.2` never
reached — a human had made that release about twenty minutes before CI got to it.
**A step that has run once has not been tested; it has been sampled.**

The release itself is published with both artifacts. The jobs had built and kept
them — which is what the `Keep it whatever happens` step exists for — so the repair
was an upload rather than a rebuild.

## Session 22 — 2026-08-13/14 — a v1.0.0 asset repaired, and a PATH fix that failed on the first try

**Agent work: roughly 3h wall clock, estimated rather than measured** — no
timer was started at the first tool call this session, so this is read off
the shape of the work (two CI-watched PR cycles, a full worktree build from
the `v1.0.0` tag, several full test runs) rather than a clock.
**Owner's time: 30 minutes, two interruptions.** One batched pair of
decisions (the `v1.0.0` asset, issue 343); one still-open question (whether
to close a stray `holocron.exe`) raised at the end of the session and not
yet answered.

Two PRs merged: **351** (issue 333/338 step 2, first slice) and **352** (the
`holocron` PATH wrapper). Issue **343 closed** on the owner's instruction.
**625 tests on Windows**, up from 621.

### 334's evidence checked, not explained

The session opened by tracing 334's "no socket" finding back to its source —
#281's opening report — rather than trusting the tcp6-blind-spot theory
session 21 had raised as a possible explanation. The original command reads
`/proc/net/tcp` and `/proc/net/tcp6` **concatenated**, before filtering, so
it already covered the table Holocron actually binds on. **The theory does
not hold.** 334's cause is unchanged: unknown. Ruling out a wrong explanation
is not the same as finding the right one, and the issue comment says so
rather than implying otherwise.

### 333's design was written up, not built blind

The Android Service work 338 names as "the large one" got a full design
comment on #333 instead of an implementation: a new native entry point
reachable from a Java `HolocronService` rather than through `SDL_main`
(`GdmResponder`/`CompanionServer` have no SDL dependency — what actually
gates them today is `SDL_main` only being entered once `SDLActivity` reaches
its RESUMED branch, which is 333's own finding), a foreground service in the
same process as the Activity so the handoff is a mutex rather than IPC, and
an explicit statement that **this cannot make Holocron survive a
force-stop** — Android disables a force-stopped app's services and receivers
by policy, and no service architecture changes that. Only the extraction the
design depends on was built (PR 351): `device_from`, `start_discovery` and
the machine-identifier sidecar moved out of `main.cpp`'s anonymous namespace
into `holocron/plex_bootstrap.hpp` / `src/plex/plex_bootstrap.cpp`, pure
move, verified by the full suite and `android-check.sh` (47 compiled, 0
skipped, 0 failed) with no device needed. The Service and the handoff
themselves are not built — they need the Shield free to verify
Activity/Service lifecycle behaviour, and the Shield was correctly
off-limits this session (see below).

### The two decisions batched together, and both landed clean

**The `v1.0.0` Windows asset** — replaced, on the owner's instruction. Built
in a `git worktree` checked out at the `v1.0.0` tag itself, not at
`development`'s current source, so the artifact matches what that tag
actually was. `dumpbin /IMPORTS` confirmed no debug-CRT import and the
redistributable runtime present, the same pattern CI now checks on every
tag. Uploaded as `holocron-1.0.0-windows-x64.zip`, 9,737,609 bytes. The
release notes' removal banner was rewritten to record what happened rather
than deleted outright — the 2026-08-12 deletion is real history and stays on
the page.

**Issue 343** — closed. His call, against adding a brightening step to
`pulse`: leave it as-is. Closed with the decision recorded on the issue
rather than left open with nothing planned against it.

### The PATH fix that needed a second attempt, live

Pointing PATH at `build\windows\bin` directly makes the bare word `holocron`
resolve, and that was reported back as fixed. It was not: `gatekeeper.toml`
resolves against the **caller's** working directory, not the exe's, so
typing `holocron` from anywhere outside the repo reproduces issue 308 in
full — a temporary identity, no token, "NOT A CAST TARGET" — loudly and
correctly, which is exactly the wrong outcome for someone who typed a short
command expecting their configured player. Caught live, by the owner, with
the actual output pasted in.

The fix is `scripts\holocron.cmd`, a wrapper that pins the working directory
to the repo root before launching the real exe — verified by running it from
`C:\Users\rogue` directly and getting `"Theater PC" is offered as a cast
target` rather than the warning. **PATH should point at `scripts\`, not
`build\windows\bin`.** Documented in `CLAUDE.md`'s "Running the player"
section so the distinction survives past this session.

One loose end: the misconfigured `holocron.exe` from the failed first
attempt was still running when this was found (PID 8516, holding port
32500, throwaway identity) and was still running when this session's work
was handed off. Asked whether to close it; not yet answered.

## Session 22, second block — the Shield came free and issue 333's Service got built

**Agent work: roughly 2h further wall clock, estimated.** **Owner's time: 0h**
for this block — he released the Shield unprompted and asked for the work to
continue, which is not a check-in the agent raised.

Two more PRs merged: **353** (a defect in `shield-capture.sh`) and **354**
(the Service itself). **625 tests on Windows**, unchanged, because none of
this is desktop behaviour.

### The instrument lied first, and it took ten minutes to catch

The block opened by pointing `shield-capture.sh` at the Shield, and its
verdict said `SDLThread PRESENT -- native code ran... this is the 2026-08-11
shape, which is the one still unexplained` — i.e. a live recurrence of the
one open unexplained fault. It was not. The owner had pressed Escape.

A deliberate quit produces exactly that state: the process lingers with
`SDLThread` in it, because Android caches it after the Activity ends
(D-070), and the sockets are gone because the app genuinely closed them.
**Bit-for-bit the shape the verdict attributes to the fault.**

This is the same misreading already recorded from 2026-08-13, where a quit
was read as a fault and Holocron was relaunched over somebody watching a
film. Written down twice and repeated anyway on the third occasion — so the
check moved into the instrument rather than into a third paragraph. The
verdict now prints the run log's last line and says *"do not relaunch it
without asking"*.

**The general form is worth keeping: a verdict that names one cause for a
state should be asked whether a benign cause produces the same state.** This
one had never been run against a cleanly-quit app.

### The Service works, and the run log is the proof

```
holocron: the Service gave the sockets up
holocron: GDM on UDP 32412, Companion on TCP 32550
holocron: quit requested by AC Back
service: took the sockets back on companion tcp 32550
```

Same port, no move, no gap. After the BACK the Activity is gone from
`dumpsys activities`, the launcher has focus, and `/resources` still answers
as `Theater Shield`. **Pressing BACK used to take the box off the network
until somebody launched Holocron again.**

### Ownership was the part the design had not seen

The design comment written earlier in the session held its shape, and missed
one thing that only appeared on contact: two components in one process can
each bind the same port, and **the loser does not fail**. `CompanionServer`
moves to a free port rather than refuse (issue 247, right for its own
reasons). The device would then announce — over GDM *and* to plex.tv — a
port about to stop answering. Discoverable but not castable, one launch
later, with nothing in any log.

So there is one owner at a time and the player always wins, because the
player is the thing that can actually play something.

**A second bug in the same area was caught by reasoning rather than by a
test, and no test was available to catch it**: the resume was written before
the player's own sockets closed, and `gdm` and `companion` are locals whose
destructors run *after* that call — so the Service would have rebound onto a
live listener and moved. Stopped explicitly first now.

### The Service had no run log, which is this project's recurring failure

It came up correctly, bound the port, answered — and the durable file still
ended with the previous Activity run's last line. Everything the Service had
to say about itself went nowhere, on the one device with no terminal.
`open_run_log` is called before anything that can fail now, per issue 281.

Third time this project has written down *check whether the instrument
records the quantity before concluding from its silence*, and the first time
it was caught within minutes rather than after a wrong conclusion.

### D-076 was written ahead of the evidence and then checked

The force-stop claim was authored from Android's documented policy while the
Shield was unavailable. It held: force-stop, wait 25 s, and there is no pid,
no `ServiceRecord`, dead port.

**One reading nearly said the opposite.** Minutes earlier `/resources`
answered 200 shortly after a force-stop, which reads as survival. An
`adb install -r` immediately beforehand had re-enabled the package — which
clears the force-stopped flag and restarts sticky services. **A force-stop
test is only valid if nothing re-installed the app first**, and neither
command hints at that.

### What is left on 333

A cast arriving at the Service is answered but does not start the Activity,
so nothing plays yet — that handoff is the remaining work and is the actual
experience #338 asks for. The reboot path is built (`BootReceiver`,
`RECEIVE_BOOT_COMPLETED`) and **not verified**: rebooting the owner's
television to prove it was not something to do unasked.

## Session 22, third block — `v1.0.4`, and the reboot proved out

**Agent work: roughly 1h30 further wall clock, estimated.** **Owner's time:
0h** — he sent *"Reboot the shield"* and *"then publish the latest to it"* as
instructions, not as answers to questions the agent raised.

Two PRs merged (**355** the version bump, **357** a CI fix), `v1.0.4` tagged
and released with **both** artifacts, and **both destinations deployed**.

### The reboot path works, and that was the last unverified piece

He asked for the reboot #354 had left undone. The chain, out of logcat and
the run log, with nothing touched afterwards:

```
ActivityManager: Start proc 7702 for broadcast {.BootReceiver}
holocron: boot: asked the discovery service to start
service: network up with no Activity -- companion tcp 32550
```

Launcher in focus, **zero** `SDLThread`, `/resources` answering 200. A
power-cycled Shield now puts itself back on the network by itself.

That run log line is itself #354's fix proving out — the service had been
writing nowhere, and its own startup is now in the durable file.

### The release step failed again, differently, and PR 349 earned its keep

**Both packaging jobs died on `HTTP 422: body is too long (maximum is 125000
characters)`.** No release was created; it was made by hand from the kept
artifacts, exactly as at `v1.0.3`.

**The tag annotation is 3,075 bytes.** The whole tag set is **148,604**. So
what CI fed the API was every annotation rather than one — and the command is
`git tag -l "${GITHUB_REF_NAME}" --format='%(contents)'`, which locally
returns 3,075 for that tag and *nothing* for an empty or unmatched pattern.
**The mechanism is not pinned**, and the fix says so rather than claiming a
diagnosis: `for-each-ref` on an exact ref removes the globbing, and a
**60,000-byte cap** is the part that works without knowing the cause.

**What did work is worth recording as loudly as the failure.** PR 349's
narrow retry behaved exactly as designed — it saw the create fail, checked
whether a release existed anyway, found none, and stopped with
`::error::could not create the release`. At `v1.0.3` the same underlying
problem surfaced as `release not found` from the line *below* and cost real
time. This time the diagnosis was one log read.

**Third tag in a row where this step failed, each for a different reason.**
D-073's *"a step that has run once has been sampled, not tested"* now has
three data points.

### Deployed to both, and the Windows artifact checked rather than trusted

Shield: `versionCode=13`, `versionName=1.0.4`, `gatekeeper.toml` (4,602 bytes)
and `machine-identifier` both intact across the `-r` install, service back up
and answering.

Rack: the published zip unpacked and run through `dumpbin /IMPORTS` — **26
DLLs, no debug CRT, `MSVCP140.dll` and `VCRUNTIME140.dll` present**. That is
the check `v1.0.0` failed, and it is not skipped just because CI now has its
own version of it.

## Session 22, fourth block — issue 116, and a stale blocker nobody re-checked

**Agent work: roughly 2h further wall clock, estimated**, most of it FFmpeg
rebuilding — 19m52s in CI on Windows alone, plus two local rebuilds and the
arm64-android one. **Owner's time: 0h.** He said "work on 116" and nothing
needed a decision: the approach was already recorded on the issue in his own
recipe.

PR **358** merged, issue **116 closed**. **626 tests on Windows, 627 on Linux.**

### The blocker was a claim about the rest of the codebase, and nothing
### re-checks those

116 had been held open on one sentence: *"Nothing reads art from a local file
today, so there is no trigger yet."*

**That stopped being true in the session it was written.** `--art PATH`
landed the same day, reads a file straight off disk, and decodes through the
exact function the issue is about — and `main.cpp`'s own comment beside the
call already said *"this FFmpeg has no PNG decoder (issue 116), and `--art
cover.png` has to say so"*. The trigger was in the tree, named, pointing at
the issue by number.

Since `--art` is now the instrument every palette question goes through, and
**6.4% of the reference library's sleeves are PNG**, the tool for judging
palettes could not open one sleeve in sixteen.

Worth generalising: an issue parked on "nothing needs this yet" is parked on
a claim about *other* code, and nothing re-evaluates it when that code moves.

### The test passed while testing nothing, and the fixture's own header said so

The first version added PAL8 support and a green test. **The test could not
see PAL8 at all**: `sleeve.png` is colour type 6 — RGBA — so it exercised
zlib and the pre-existing branch and never reached the new code. Caught by
reading the fixture's IHDR byte, not by anything going red.

A second fixture followed: 92 bytes, colour type 3, same two halves at the
same size, generated by a readable script rather than exported from an
editor. **The control was run**, and it is the whole justification for a
second fixture: swapping the palette read makes the indexed test fail while
the RGBA test still passes.

The trap it guards is real — FFmpeg hands PAL8 back with a palette of
native-endian `RGB32`, so the bytes are **B, G, R, A**. Reading them in order
compiles, runs, raises nothing, and yields a different album cover.

### The Android link failure, which is rule 5 working exactly as intended

**Two commits were green on Windows and already pushed** when the Android
build failed with fifteen undefined symbols — `inflateReset`, `inflate`,
`deflateBound`, `zlibCompileFlags`.

vcpkg's `FindFFMPEG` fills `FFMPEG_LIBRARIES` with the av\* libraries and
**not their transitive dependencies**. On Windows that is invisible: avcodec
is a DLL and resolves zlib against `z.dll` at load time. On Android
everything is static, so the same omission is fatal and takes
`holocron-analyze` down with the `.so`.

Caught by building for the device rather than by reasoning about it.

### A fast green check that deserved a second look

Linux passed in **2m12s** against Windows' **19m52s** on a change that
rebuilds FFmpeg. That asymmetry is the shape of a stale cache, so the log was
read rather than the tick trusted: Linux genuinely installed
`ffmpeg[...,zlib]`, found ZLIB, and ran both PNG tests. It was vcpkg's binary
cache restoring a prebuilt package, not a skip.

### What is NOT verified, recorded rather than papered over

**A PNG decoding at runtime on the Shield.** There is no argv on Android
(#242) so `--art` cannot be reached there, and the Plex path deliberately
asks for `format=jpeg`. What was confirmed on the device: the `.so` links,
carries zlib's `inflate` and FFmpeg's PNG decoder as defined symbols, and the
app runs. The Android-specific risk here was **linkage rather than
behaviour**, so the gap is real and narrow.

**`kNoDecoder` is now unreachable** from any input `decode_image` accepts,
and its row left the "every refusal says why" table with nothing replacing
it. The branch stays but no longer asserts the old cause — which would have
become a confident lie in the one place somebody looks when art does not
appear.

## Session 22, fifth block — the cold cast plays, and the owner caught a claim I had not measured

**Agent work: roughly 4h further wall clock, estimated** — most of it device
cycles, since every attempt needed a reboot, a sleep, a cast and a log read.
**Owner's time: about 1h15**, five interruptions, all of them his own
initiative rather than questions I raised: *"go ahead and merge it"*, *"grant
SYSTEM_ALERT_WINDOW and test it"*, two on whether he could stop the Shield,
and the one that mattered — *"I turned it off, try it now"*.

PRs **359** (the handoff) and **360** (the corrected doc) merged.
**634 tests on Windows.** Issue 333's last step is done.

### The cold cast works

From a rebooted, never-launched, sleeping Shield with only the Service up:

```
service: network up with no Activity -- companion tcp 32550
companion: play "Kryptonite" -- 3 Doors Down, Another 700 Miles
service: cast parked and the player asked for -- ...
holocron: the Service gave the sockets up
holocron: playing a cast that arrived before the window did -- "Kryptonite"
```

Display on, `HolocronActivity` focused, and the stash surviving because the
Activity starts in the Service's own process.

### Three mechanisms, and only the third works

Plain `startActivity` from the foreground service is **refused** — a
foreground service is not an exemption from Android 10's background-activity
-start restriction, and the call returns without throwing so nothing on our
side can see it. A **full-screen-intent notification**, the mechanism alarm
clocks use, **posts and is never consumed**: no `NotificationService` or
`StatusBar` line appears at all, which is what an Android TV with no
notification shade looks like. **`SYSTEM_ALERT_WINDOW`** works, and Android
names it in the log.

### The thing worth carrying forward: right for the wrong reason

I wrote "this needs one manual grant per device" into `docs/shield.md` from a
run where **the manifest declaration and the appop grant had landed
together**. Only the pair was ever tested, so the conclusion did not follow
from the evidence — and the write-up did not say so.

The owner then reported the toggle was already on without him touching it,
which is exactly what that mistake looks like from the other side. He turned
it **off** and asked for the test, and it settled in one run:

```
E ActivityTaskManager: Abort background activity starts from 10096
```

**The claim was right. The reasoning was not.** Both are now in D-077,
because being right for the wrong reason is the state that survives longest
undetected — nothing fails, so nothing prompts a second look.

Still not established, and said so in the doc: whether a never-touched fresh
install sits at `allow` or `deny`. The A/B was explicit-allow against
explicit-deny. Hence *check it, and grant it if it is not on*, which is
correct either way.

### The failure shape is the worst available one

With the permission off, **the theater lights up and nothing plays**.
`wake_screen()` is an ordinary wake lock, untouched by the activity-start
restriction, so the display comes on and the box looks like it is
responding while the refusal exists only in logcat.

### A test scenario that produced a convincing wrong answer

Quitting with BACK and then casting **kills the process on relaunch** — SDL
has already run `SDL_main` to completion in it — so the parked cast dies with
the process and it looks exactly like the in-process stash being broken.
After a reboot the Service has no SDL history and it survives as designed.
**Reboot before testing this rather than quitting.** An hour went into
chasing a stash bug that did not exist.

### Not confirmed: audio

The track 503s from the media server. Not this change — a **warm** cast of the
same track to an already-running player gets the identical 503, and the same
URL fetches 206 from the rack. A real Plexamp cast is the only thing that
settles it, and that is the owner's phone.

## Session 22, sixth block — the real cast, and the defect only it could find

**Agent work: roughly 2h further wall clock, estimated.** **Owner's time: about
1h**, four interruptions, all his own initiative — and this block exists
entirely because of them.

PRs **361's fix (362)** merged. Issues **338** and **361** closed.
**637 tests on Windows.**

### The cast worked, and then did not quite

He rebooted the Shield and cast from Plexamp. **It played — sound, picture,
crystals switchable from the phone.** That answered #338's last open question
and closed it.

Then: *"progress bar is not moving. From ipad volume change on device did not
work."*

### The confound I nearly reasoned past

The player side was provably fine — I polled the timeline twice and watched it
advance through a track boundary and auto-advance to the next, every
identifier populated, `controllable` listing volume. So the controller was not
consuming what it was given, and the obvious conclusion was **iPad-specific**.

**It was not, and only he could have shown that.** The iPad cast was COLD and
the phone cast was WARM — two variables had moved together. Casting **cold
from the phone** reproduced it exactly: first attempt played but never
registered, second attempt worked completely.

Worth keeping as a shape: *the first difference you observe between two
working setups is rarely the only difference.* Naming the confound out loud is
what got the right test run instead of an issue filed against the wrong
component.

### The cause, and it was in what had merged that morning

The Activity takes up to **27 seconds** to cold-start, and the Service serves
the Companion port throughout — **while never calling `set_timeline`**. So it
answered every poll from a default `TimelineState`: `stopped`, no identifiers.
Plexamp cast, got its 200, polled for half a minute, was told nothing was
playing, and dropped the session.

Now reported as **`buffering`**, which is true rather than convenient:
`playing` would leave the position at zero for half a minute, which is its own
broken-looking bar. `TransportState` gained `kBuffering`.

### A second defect found by reading the same log

A real cast sends **both** commands, 25 ms apart:

```
companion: play "Cherry Twist" ... (441 ms in, paused)
companion: queue 11641 handed over -- 23 track(s), on 4
```

The stash replaced wholesale, so the **offset** and the **paused flag** — which
exist only on the `playMedia` — were lost. Casting something paused half way
through would have restarted it from zero, playing. That is the third time
this project has been bitten by the `playMedia` carrying the only record of
something (#115, #280).

### What I could prove, and what only he could

On the device I could show `state="buffering"` at t+1s. I could **not** show
the handover completing, because my synthetic cast 503s from the media server
— the log says `cannot open the track`, and the same FLAC plays fine for him.

His confirmation supplied it: *"played music, progress bar, physical keys
worked — on the first attempt."* **"On the first attempt" is the entire
signature of the bug**, and its absence is the proof.

### Observed and deliberately NOT treated as a defect

*"It took a little while to get there."* That is the ~27 second cold start — a
147 MB library, SDL, GL — and it is inherent. What changed is that the phone
now **shows** something during it rather than appearing dead. Worth its own
issue only if it becomes annoying in use, and it would be about startup cost
rather than the handoff.

## Session 22, seventh block — `v1.0.5`, and the release step finally worked

**Agent work: roughly 2h wall clock, most of it waiting on three FFmpeg
rebuilds.** **Owner's time: 15 minutes**, one instruction — *"cut the release
/force-meld /force-bond"* — and two brief status questions.

### The release

`v1.0.5`, tagged from `main` at `f380d39`, **both artifacts attached by CI
without a hand upload** — `holocron-1.0.5-arm64-android.apk` (46,245,279 bytes)
and `holocron-1.0.5-windows-x64.zip` (10,313,648 bytes). Deployed to both boxes
and verified on each.

**That is the headline for the process rather than the product.** The release
step had failed on the previous three tags, each time for a different reason:
`gh: Argument list too long` at `v1.0.3`, `HTTP 422: body is too long` at
`v1.0.4`, and before that a create that never ran while the error came from the
line below it. **PR 357 was its first real exercise and it held.** D-073's
*"a step that has run once has been sampled, not tested"* now has its
counter-example.

### Verified rather than assumed, on both destinations

Shield: `versionCode=14`, `versionName=1.0.5`, `gatekeeper.toml` and
`machine-identifier` intact across the `-r` install, service up and the port
answering. **`SYSTEM_ALERT_WINDOW` survived the upgrade** — which is what
`docs/shield.md` §9 claims and had not previously been checked across a version
bump.

Rack: the published zip unpacked and run through `dumpbin /IMPORTS` — **26
DLLs, no debug CRT**, `MSVCP140` and `VCRUNTIME140` present. **And `z.dll`
ships**, with `avcodec-62.dll` importing it, which is what makes issue 116's
PNG decoding work on a machine that is not this one. `holocron.exe` does not
import zlib directly, so checking the executable alone would have said nothing.

### The handoff folder was trimmed rather than grown

`current.md` had reached **61 KB**, which is too much for a new instance to read
as its second file. The six-block session narrative moved out — the account
above is the canonical one — leaving state, standing cautions, and the five
findings that would actually cost time to rediscover. **52 KB now.**

Three things were promoted into `AGENTS.md`, which is the stable half: reboot
the Shield rather than quitting it when testing the cold path, the
`SYSTEM_ALERT_WINDOW` requirement and that it does not survive an uninstall, and
two habits — **name the confound out loud**, and **say which half of a claim was
measured and which was reasoned**.

---

## Session 23, first block — PR 365 merged, and a flaky test that was a real defect

**Agent work: roughly 1h wall clock. Owner's time: 0** — nothing was raised.

**PR 365 merged** — the `holocron` command prefers an installed release over the
Debug dev build. All five required checks green; squash-merged to `development`
at `522a3de`. Verified afterwards from a different working directory: typing
`holocron --notices` from the home directory resolves, runs, and produces the
notices, with `..\holocron-dist\v1.0.5\` the only installed release.

**Then the whole test binary was run, and it failed — on a clean tree.**

```
run 1: test cases:    637 |    635 passed | 2 failed
run 2: test cases:    637 |    636 passed | 1 failed
run 3: test cases:    637 |    635 passed | 2 failed
```

Always the same two assertions, both `CHECK(run_log_path().empty())`. **The first
control run passed and that was luck** — one green run of a flaky test is the
most misleading result available, and it nearly ended the investigation.

`close_run_log()` closed the handle and left `state().path`, so `run_log_path()`
went on naming a log nothing was writing to. `run_log.hpp` says it is *"where it
ended up, or empty when there is none"*, so this is a contract violation and not
a test artefact — and the only reader outside the tests, `android_entry.cpp`,
asks whether it is empty in order to decide whether to print the location, which
is precisely the question a stale value gets wrong.

**Why CI has never seen it in five months.** `catch_discover_tests` registers one
ctest test per `TEST_CASE`, each in its own process, so nothing another case did
can reach those two. The contamination exists only when the binary is run whole
— which is what a person checking a change locally does. It is intermittent
rather than ordered because `open_run_log` is also called off the render thread
by `service_network.cpp`.

Issue 366 filed, PR 367 merged. **The control was run**: the new test asserts the
contract directly and fails on the old code *in isolation*, so it does not lean
on the contamination that surfaced it.

---

## Session 23, second block — issue 296's measurement, and four things about Plex's lyric endpoint

**Agent work: roughly 2h wall clock, much of it waiting on a server that answers
about five lyric requests per quarter hour. Owner's time: 0.**

Issue 296 could not be built until somebody measured how many of the library's
synced lyrics carry word-level timing. Taking that measurement turned up four
things about the endpoint that were not known, and one of them changes what the
issue's *first* half has to do.

**1. The server picks the document off the `Accept` header.** `text/plain` gives
the LRC `fetch_lyrics` asks for; `application/xml` gives a Plex `<Lyrics>`
document with `<Line startOffset endOffset>` and `<Span text startOffset
endOffset>` children; `text/html` and `*/*` both **404** on a stream that serves
fine to `text/plain` in the same second. So an experiment run with a browser's
header set concludes the library has no lyrics at all.

**2. The XML's `endOffset` is not a line's end.** It looks exactly like the field
issue 296 needs. **73 of the 73 lines with a following line end precisely on that
line's `startOffset`**, and none earlier. It is the next start restated, so the
richer document carries no extra information and a line's end has to be derived.

**3. No word-level timing anywhere — 0 of 293 lines.** Every `<Line>` collected
carries exactly one `<Span>`, whose text is the whole line and whose offsets are
the line's own, and no LRC body carries `<mm:ss.xx>` word tags. All 381 lrc
streams in a 1,200-track sample come from one provider, so this is a property of
the source rather than of eight particular records. **The schema has a place for
word timing and this provider leaves it empty** — which is what makes a corpus of
eight worth quoting for a question about the source.

**4. The lyric-body 404s are a budget on the token.** Global across streams — one
that served a minute ago refuses in the same burst as one never asked for — and
unaffected by request shape: `download=1`, `format=lrc`, a Plexamp-shaped header
set and dropping the client identifier all 404 identically inside a stretch.

**What the budget is has not been pinned, and I wrote twice that it had.** From
two observations I recorded *"it refills at roughly one per five minutes"*; the
third contradicted it. I replaced that with *"silence buys requests"*; the fifth
contradicted that. Every observation, in order: ten minutes of silence then a
burst gave **3**; five minutes gave **1**; once every five minutes gave **404,
404**; fifteen minutes then a burst gave **5 of 5**; fifteen minutes again gave
**404 on the first request**. About **14 bodies over 90 minutes** is the only
summary the evidence supports, and `lyrics.hpp` now says to build nothing on a
model of it.

Both wrong readings were corrected in place before anything was published, which
is the only reason this is a paragraph rather than an issue. **Two observations
agreeing is not a model** — it is the smallest number of points that can draw a
line through anything.

It is deliberately **not** in `docs/measurements.toml`. Its natural spelling —
"about three" — collides with ordinary prose in four tracked documents, which is
the exact trap that file warns about for values that are not distinctive tokens.
The census figures that *are* distinctive went in: `lyrics.advertised` at **381
of 1,200** and `lyrics.line_end` at **73 of 73**.

**A side effect worth its own line: of 1,200 random Music tracks, 381 advertise a
synced `lrc` stream (31.8%), 357 are text-only, 462 have none.** `lyrics.hpp`
had carried "16 / 14 / 10" from a 40-track sample since issue 122. The shape held
and the sample is 30x bigger.

---

## Session 23, third block — a lyric line leaves when it has been sung, and the flag that made it visible

**Agent work: inside the two hours above. Owner's time: 0.**

Issue 296's first half, built. A line was drawn until the next one replaced it,
so the last line of a verse sat there through the instrumental after it — 20 to
25 seconds on the tracks measured.

**Derived from the track's own rhythm, because nothing serves it.** The rule is
`clamp(2.5 x that track's median line gap, 3 s, 12 s)`, computed once in
`parse_lyrics`. The factor is picked off the knee rather than fitted: across the
tracks measured, **14.7%** of gaps exceed 1.5x that track's median and only
**6.7%** exceed 2.0x, with 6.3% at 2.5x — above 2.0 the only gaps left are the
real instrumentals.

**What it does, which is the number worth keeping.** The rule fires on 15 gaps
across the corpus, and **none of them was a line the LRC had already marked as
instrumental** — so the file's own markers do not cover these cases. Each removes
a stale line that would otherwise have sat there: median **10.1 s**, p90
**30.5 s**, maximum **198 s**. That is **about 47 seconds of stale lyric per
track.** The median rather than the mean, because one long
instrumental moves a mean to a value that describes no line in the song; there is
a test that pushes half a track out by two minutes and requires the answer not to
move. Fewer than six lines returns zero — never clear — because a line cleared
early is a missing lyric and a line cleared late is only a blemish. **D-078.**

**`--lyrics PATH`, and it is the reason any of this could be judged.** `song` was
assigned in exactly one place — the cast's lyric fetch — so the lyric overlay
could only ever be looked at by casting to the machine from a phone. Same blind
spot `--art PATH` closed for album art, one overlay along. It loads an LRC
through the real `parse_lyrics`, turns the overlay on, and falls back to the
analysis clock when there is no audio device, so `--no-audio --frames N --shot`
works.

**The control it made possible.** Two binaries differing only in whether the
dwell is applied, same LRC, same frame, 52.3 s into a track whose line *"Or I'm
out of my mind"* is stamped at 40.54 s with the next line 25.6 s later: the old
one still draws it, the new one is clear.

**Linux CI caught what MSVC cannot see.** `gaps.begin() + gaps.size() / 2` adds
an unsigned to a signed iterator difference — `-Wsign-conversion`, `-Werror` on
GCC, and no warning at all on the compiler the work happens on. That job exists
for exactly this and it earned its keep on the first push.

---

## Session 23, fourth block — `v1.0.6`, and the release notes have been wrong twice

**Agent work: roughly 1h wall clock, most of it the Android packaging job.
Owner's time: 0.**

`v1.0.6` tagged from `main` at `fc9852a`, **both artifacts attached by CI** —
`holocron-1.0.6-windows-x64.zip` (10,317,627) and
`holocron-1.0.6-arm64-android.apk` (46,249,375). Version bumped in all five
places, `versionCode` 14 to 15, `ctest` 647/647 after a full reconfigure.

**Deployed to the rack only, and that is standing rule 5 unmet rather than
skipped.** The zip is unpacked at `holocron-dist\v1.0.6\` beside `v1.0.5`, so the
launcher from PR 365 picks it; verified 26 DLLs, release CRT, no debug CRT, and
the `1.0.6` string present in the shipped executable.

**The Shield was not touched, deliberately.** At deploy time it was
`mWakefulness=Awake` with `com.plexapp.android/…PlayerActivity` in focus — the
owner watching something — and `adb install -r` restarts Holocron's foreground
service. Read-only checks only: `versionCode=14`, pid alive, port 32550
answering 200. It is one command when the box is free, and `-r` preserves the
config and the machine identifier.

### The release notes have never been the tag annotation

Checked because the body looked long, and it was the wrong text entirely.

`v1.0.6`'s tag annotation is **53 lines, 2,653 bytes**. Its published body was
**1,110 lines, 60,059 bytes**, ending in the workflow's own truncation marker.
`v1.0.5`'s body was **the same 1,110 lines** — the two releases shipped
identical notes.

**The discriminator is line 1.** The body opened with
`v1.0.6 -- a lyric line ... (#370)`. The annotation has no `(#370)`; that suffix
is GitHub's, added to the **squash commit subject**. So the notes are the commit.

Two causes that compound. `git for-each-ref refs/tags/X --format='%(contents)'`
gives the annotation when the tag OBJECT is present and the **commit message**
when it is not, and `actions/checkout` does not fetch tag objects. And
`gh pr merge --squash` with no `--body-file` uses every commit message in the PR
as the body, which is why `main`'s release commits are **7,352 and 7,222 lines**.

**`ci.yml` already says "THE MECHANISM IS NOT PINNED"** about this step and capped
the output at 60 KB rather than diagnosing it. That cap is why it survived two
releases: it turned *"the notes are the wrong text"* into *"the notes are long"*.
**A cap that hides a wrong answer is worse than the failure it prevents** — the
job should assert the notes begin with the tag's own subject and fail if not.

Issue 371 filed with the evidence. `v1.0.6`'s notes corrected by hand;
`v1.0.5`'s left as they are, because they are real history now.

---

## Session 23, fifth block — storm off the Shield, geiss refused, and six hours of a hung apt

**Agent work: roughly 1.5h wall clock. Owner's time: 15 minutes**, one
instruction — *"Add geiss to the visualization list for both devices. Remove
storm from the shield visualization list."*

### storm off the Shield — a build change, not a deleted file

The vault has no include/exclude list: `scan_vault` walks a directory and takes
what is there, so "the Shield's list" is whatever the APK seeds, and
`android-apk.sh` did `cp crystals/*`. `ANDROID_VAULT_EXCLUDE` now names the
entries shipped on Windows and deliberately not on Android.

**The exclusion lives in the thing that builds the Android artifact rather than
in the vault**, because the vault is one directory and the two destinations are
not. First place standing rule 5's "two tiers" stopped being a caution and
became a build step. Issue 288 is the reason: **135.61 ms a frame**, 7.4 fps.

**It does not remove it from a device that already has it.** `asset_seed` never
overwrites and never deletes — deliberately, so an upgrade cannot revert an
edited crystal — so the copy unpacked on first run stays until somebody removes
it. Done by hand; the command is in `docs/shield.md`.

**Verified inside a real APK rather than by dry run**, because this step had run
zero times before now — `unzip -l` shows drift, duel and pulse, no storm. D-073's
*"a step that has run once has been sampled, not tested"* cuts both ways.

### geiss cannot be a vault entry, and the licence was the one thing that was fine

**3-Clause BSD, Ryan Geiss's own source** — GPL-3 compatible, the rare case where
vendoring would be allowed. Everything else disqualifies it: Win32, **DirectDraw**,
and an effect engine (`proc_map.cpp`) that is a **runtime x86 code generator** —
it `VirtualAlloc`s a `PAGE_EXECUTE_READWRITE` buffer, pastes hand-written MMX
fragments together, patches the jump targets, and calls the result. 22 `__asm`
blocks, `cmake -A Win32`, **32-bit only**. The `if (iDispBits == 8) ... else
//32-bit case` split is **colour depth, not word size** — both branches are x86.

So it cannot load into x64 Holocron on the rack, and on aarch64 it cannot execute
at all. Issue 373 costs three routes; the useful finding is that **the cheap one
is blocked by the crystal contract's own no-feedback-no-history rule**, and Geiss
is entirely a feedback visualizer. **The request is really for feedback buffers in
the compositor** — which `docs/cutting-crystals.md` already names as the single
biggest gap versus the MilkDrop lineage.

### A wiki push turned CI red in the main repo

The `v1.0.6` row quoted `285 of 285` and `0 of 293` verbatim, and
`check-measurements.sh` demands a marker above any block quoting a recorded
value. **A Markdown table cannot carry one** — an HTML comment on its own line
inside a table body ends the table.

**And the check covers the wiki**, which is easy to forget because the wiki is a
separate clone: `ci.yml` clones it and runs the same script. `Time-Log` and
`Decision-Log` are exempt as append-only history; `Working-Agreement` and `Home`
are not. So a wiki push turned every CI run in the main repo red without a line
of the repo changing, and the failing job was the last of eleven steps.

### Six hours of a hung apt, and nothing in CI had a timeout

`Contract headers compile` — 20 to 33 seconds normally — ran **6h0m15s** and was
killed by GitHub's 360-minute default. The step timings name it exactly:
`apt-get update && apt-get install -y libglm-dev`, 01:30:50 to 07:31:01, every
compile step skipped after it. A stalled Ubuntu mirror, and **apt retries a dead
mirror rather than failing**.

`grep -c timeout-minutes` returned **0** across seven jobs. Issue 374, fixed in
PR 375: six jobs now carry one, and all three `apt-get` sites retry three times
with each command bounded by `timeout 120`.

**The two numbers were made to agree, and that is the part worth keeping.**
Worst case for the apt step is 3 x (120 + 120) + 30 s of backoff = **12.5 min**,
so the contract job is **15**, not the 10 its runtime would suggest — sized to
the retry rather than to the work. At 10 the job cap would kill the retry
mid-flight and the retry would be decoration. **A guard whose own worst case
exceeds the guard above it does nothing, and nothing would have reported that.**

The retry was tested against four shapes before landing — clean first attempt,
two transient failures then success, permanent failure, and install-fails-after-
update-succeeds — and the workflow parsed with PyYAML, because a `grep` would
have counted the word in a comment. The happy path is unaffected: **19 s** on the
merge.

---

## Session 23, sixth block — feedback lands, and `v1.0.7`

**Wall clock:** about 2h10m, measured. **Owner's time:** 15 minutes by the
convention — one interruption, the vault change that started all of this.
**Background compute:** three CI runs plus the tag build, roughly 45 minutes of
runner time, overlapping the above and not to be summed with it.

### What the vault request turned into

The ask was two lines: add Geiss to the visualization list for both devices, and
take `storm` off the Shield's. The second was packaging and shipped as PR 372.
The first could not be done as asked, and finding out why was most of the block.

There is nothing of Geiss's to leverage — one repository on the account,
thirteen forks, none of them a port — and the engine cannot run on either
destination. It is a **runtime x86 code generator**: it allocates an executable
buffer, pastes hand-written MMX fragments together and patches the jump targets.
32-bit only, so it cannot load into x64 Holocron and cannot execute on the
Shield's aarch64 at all. The licence was the one thing that was fine.

**What made this worth the time is that the answer was in his own description of
the algorithm**, which is two steps and neither of them is hard on a GPU. Every
difficult thing in that repository exists to make one bilinear sample fast on a
Pentium. Here that sample is `texture()` with `GL_LINEAR`, and the only thing
actually missing was the previous frame — which `docs/cutting-crystals.md` had
already named as the format's single biggest limit, and named correctly as a
compositor concern. So the request resolved to a compositor feature that had been
written down as wanted long before anybody asked for Geiss.

### What that cost, and what it did not

Feedback buffers, `feedback = true`, `u_feedback` and `u_has_feedback`, three
tests, the docs section that replaced the "no feedback, and no history" entry, and
`crystals/geiss` clean-room from the description. D-079.

**Two things it deliberately did not do**, both recorded rather than discovered
later: `geiss` does not draw a waveform, because a manifest binds scalar fields
and `waveform` is unreachable from a shader — the figure is driven by the bands
and the warp is the faithful part. And it has **no Shield frame time**, so by
standing rule 5 it is not verified there even though it ships in the APK.

### The release, and a step that had been skipped once

`v1.0.7` came up **DIRTY** on the release pull request, and the cause was one
release old: the `v1.0.6` squash commit had never been merged back into
`development`, so that branch did not contain its own tag. force-meld step 3
exists for exactly this. Repaired with a merge commit rather than a reset, which
kept every open branch; all four conflicts were the version pin and nothing else.

Both artifacts attached by themselves. **The release notes were wrong again** —
issue 371, third tag running — and were corrected by hand afterwards, which works
and is not a fix, because it depends on somebody noticing.

The rack is on `v1.0.7` and `geiss` was rendered there against a real track: the
fanned repeats of the figure are previous frames, warped and decayed. **The Shield
is still on `v1.0.5`** and needs one `adb install -r` when the television is free.

---

## Session 23, seventh block -- the Shield gets `v1.0.7`, and geiss gets measured

**Wall clock:** about 1h05m, measured. **Owner's time:** 15 minutes by the
convention -- one interruption, him telling me the television was free.
**Background compute:** three CI runs, roughly 20 minutes of runner time.

### The install

Checked before touching anything: `mWakefulness=Asleep`, focus on the launcher's
`BootHelperEmptyActivity`. Nothing playing, so the install was safe to do.
`adb install -r` over versionCode 14, and `gatekeeper.toml` came through at the
same 4,602 bytes with the machine identifier intact.

**`geiss` was not in the device's vault afterwards, and the reason is worth
knowing.** The vault ships in the APK and unpacks itself, but the unpack runs in
the PLAYER's startup path, below the point where GL comes up. Launching the app
with the display asleep started the Activity and got as far as the service line
in the run log and no further, so the vault stayed as it was. Waking the display
and starting it again unpacked `geiss` immediately. **This is not a defect in
practice** -- a real cold cast wakes the display before starting the player, which
is the whole of the `v1.0.5` work -- but it does mean an install verified with the
screen off tells you nothing about the vault.

`storm` is correctly absent, which is the other half of issue 288 confirmed on the
device rather than in the build script.

### The measurement

**5.56 ms mean at 1920x1080, scale 1.0, vsync off.** `geiss` holds the 16.7 ms
budget at full scale with about 3x margin and needs no scale override.

**The first reading was 16.68 ms and was thrown away**, because that is the
refresh interval rather than the crystal -- the published table for this box was
taken vsync off, so the comparison had to be too. Keeping it would have said
"holds 60 fps", which is true, and implied "and here is the headroom", which it
cannot.

**Two crystals with a prior figure were re-measured as a control, and both
reproduced**: `drift` 14.64 against 14.59, `duel` 15.89 at scale 0.35 against
15.85. That is what makes the new number worth anything -- without it, a settled
reading proves the instrument is steady, not that it is right.

**`pulse` did not reproduce.** 2.49 ms today against the 5.56 ms several
documents publish, under the stated conditions. It is recorded as an unresolved
disagreement rather than averaged away or quietly corrected, with the leading
hypothesis written down as untested: whether a track was playing. `pulse` is
cheap enough that fixed per-frame CPU cost dominates it, so analysis running
would surface there while hiding inside the GPU time of the two heavy crystals.

**And `geiss` landed on exactly the published `pulse` figure**, which is a
coincidence and is called out in both records so nobody later reads them as one
number copied twice. The back-to-back gap between the two on one run is 3.07 ms,
which is what the feedback buffer costs on this hardware.

### The thing that broke, and it was mine

The measurement record went onto `development` and the marker declaring it went
onto the WIKI, which has no branches. `development` went green and **`main` went
latently red** -- a marker naming a key `main` did not have. Nothing on the board
showed it, because `main`'s last run was the `v1.0.7` tag build and that passed
before the wiki was pushed; the failure would have surfaced attached to whatever
was pushed next. Closed by merging the record to `main` as a docs-only change,
and filed as issue 381 because the coupling is structural and will recur.

The same coupling bit differently in block four, when a table row could not carry
a marker. **A Markdown table row still cannot**, which is why two of the four
colliding quotations lost their number and kept their claim.

### Left in a good state

HOME rather than BACK -- BACK is the path that kills the process for a later cast
-- then the display back to sleep. Control page answering 200 with the screen off,
which is the intended resting state. The config edits made for the measurement
were reverted from a backup taken first, and the file is back to 4,602 bytes.

---

## Session 23, eighth block -- casting to look at geiss, and what that found

**Wall clock:** about 1h40m, measured. **Owner's time:** 45 minutes by the
convention -- three interruptions, and all three were him reporting a symptom
while watching the television. **Background compute:** four CI runs plus the tag
build, roughly 35 minutes of runner time.

### Casting by hand, and two things that cost time

There is no cast helper in the repo, so the `playMedia` was built by hand
against the real media server. Two obstacles, neither guessable:

**Git Bash rewrote the key.** `/library/metadata/92210` arrived as
`C:/Program Files/Git/library/metadata/92210` -- MSYS path conversion, silent,
and only caught because the player's own error message quoted what it received.
`MSYS_NO_PATHCONV=1` is the fix.

**A raw IP over HTTPS fails on the device and not on the rack.** The rack's
`curl -k` skips certificate validation; the Shield's `https_client` validates
against the system trust store, and Plex's certificate is for
`<hash>.<machineid>.plex.direct`, not for an address. The `uri` field on the
account's connection list is the thing to use. **The device being stricter than
the desk is the correct direction** and it is worth noticing rather than
working around.

### Three symptoms, reported live, all of them data

**"I am hearing music, but I see no visualization."** The capture showed the
Android TV launcher. The Activity was PAUSED while audio played -- a real defect
and a new one, filed as 382 and fixed the same session.

**"I see a visualization now, but it is not geiss."** He was right and I was
wrong: I had checked the control page BEFORE the cast, seen geiss selected, and
assumed it held. Auto-advance was on `track`, so starting the cast advanced to
the next vault entry. The picture I had just described as geiss was `pulse`.

**"The beat is way off."** Filed as 383 with four separable candidates rather
than a guess, and deferred to a focused pass on his instruction. The one I would
test first is `geiss` binding `beat_phase` in `accumulate` mode: an accumulator
INTEGRATES error rather than tracking it, which would explain why the complaint
arrived with this crystal and not with `pulse`.

### The fix, and the test that improved it

Issue 382's fix is small -- an arriving cast asks for the foreground when there
is no picture, using machinery `HolocronService` already had and nothing in the
player was calling.

**What is worth recording is what happened when it was made testable.** The rule
started as two atomics in the render loop and looked correct; it was moved behind
a type so it could be tested at a desk rather than only on a television in
another room, and the contention test then failed about HALF THE TIME. The cause
was real: `observe_picture(true)` stored the flag and then cleared the latch, so
a handler could read still-down and perform its exchange after the clear, asking
twice for one episode. One atomic moved only by compare-exchange fixed it, and
25 of 25 runs green against roughly half before is the control.

The consequence of that race would have been one extra notification on a
television that has no notification shade to show it. It was fixed anyway because
the fix is three compare-exchanges -- but the reason it was FOUND is that the
logic left the render loop, and that is the general lesson rather than anything
about atomics.

**A test that fails half the time is a finding, not an inconvenience.** The first
instinct was to weaken the assertion, and the assertion was right.

### The release

`v1.0.8`, both artifacts, both destinations. The reproducer was run against the
PUBLISHED APK afterwards rather than trusting the local build that had already
passed it -- the Shield had been carrying a hand-built APK for the duration of
the testing, and leaving it there would have meant a box running something no
tag describes.

Issue 371 wrong for the fourth tag running; corrected by hand again.
