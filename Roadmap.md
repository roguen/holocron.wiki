The README lists M1–M8 in one line each. This page is the version with **exit
criteria** — what has to be true to call a milestone done — and what each one
assumes the previous one delivered.

**All eight are closed.** The per-milestone sections below are kept rather than
collapsed, because the exit criteria are the reason the claims elsewhere can be
trusted: they record what was actually required, what was amended and by whom,
and what was closed by a measurement rather than by building the thing.

Version mapping and the branch/PR rules are in [[Working-Agreement]].

---

## Where every milestone stands

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.shield -->
`v1.0.2`. **ALL EIGHT MILESTONES ARE FINISHED — M1, M2, M3, M4, M5, M6, M7 and
M8.** M8 closed 2026-08-12, on the owner's word, when `trim_ms` was measured on
the Shield's own chain — **+260 ms**, against the rack's −30, a difference of
290 ms and a change of sign.

**`1.0.0` was taken the same day.** It had been reserved since the beginning for
"the first build that plays music and renders end to end, not for finishing any
particular milestone" — and the same build now does that on BOTH destinations,
each cast to from Plexamp on the phone. The milestone count and that criterion
pointed at different releases (`v0.10.0` by the count) and the criterion won,
which is what it was written to do.

M1 and M2 both closed 2026-08-10 — M1 after ten sessions of its
last two criteria sitting untouched, M2 by the owner authorising it once the code
was done. M7 closed the same day when the receiver went on the network for the
first time, and M6 closed the same day again, on the projector.

**M8's rendering, platform layer, packaging and provisioning are all done.**
Holocron runs on the Shield, draws a crystal there, and has been cast to from
Plexamp — including the first real hand-off from the phone, which broke on its
first attempt and was fixed the same day (issue 280). `v0.9.0` closed the
provisioning work (issue 242, **D-062**): it keeps playing and stays controllable
while backgrounded, GDM holds a `MulticastLock`, the vault ships inside the APK,
and the argv-only switches that mattered got config keys.

**M8 is no longer a milestone that ends with the Shield replacing the rack**
(**D-066**, 2026-08-12). The owner asked whether the Shield will ever match the PC
on visuals and on sound; it will not, and the three walls are measured — 20× on
memory bandwidth, a ROM that caps the framebuffer at 1080p with no headroom to use
more, and an audio policy putting every mixer output at 48 kHz 16-bit. **The two
are two tiers**: the PC is the reference, the Shield is the convenience tier at
about 10 W with the desktop off. That does not change any exit criterion below —
it changes what finishing them means, and it is why **standing rule 5** now
requires both destinations to be built for and deployed to on every release.
`v0.9.2` is the first release to carry an artifact for either (issue 293 is the
rest of it: CI does not package the APK).

**The last thing left on M8 was the audio criterion below**, and it closed
2026-08-12 with `trim_ms` measured on the Shield's own chain (issue 278).
`v0.9.2` is what unblocked that measurement: the beat instrument was not in the
APK at all and the tuning page discarded every value swept on it (issues 294 and
295), so the calibration could not be performed on the device it is about, let
alone kept. The criterion's wording had been rewritten 2026-08-11 on the owner's
instruction, because the original ("audio out at native rate without resampling
by the OS") is not achievable on this hardware by writing code — see the M8
section for why.

**Nothing is left on any milestone.** The table's last column used to say what
each one still owed; with all eight closed it now records how each was closed,
which is the more useful thing to keep. What remains is the issue list, which
`1.0.0` never claimed to have emptied.

Separately, and **not** one of M8's exit criteria: the Shield does not hold its
render budget on two of the four shipped crystals (**D-065**, issue 288) — see
the M8 section.

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.shield -->
| | Milestone | State | Shipped as | How it closed |
|---|---|---|---|---|
| ☑ | **M1** · Spine and audio | **DONE — 8 of 8** | `v0.5.0` | closed 2026-08-10. The two criteria that had never been picked up in ten sessions both landed: the golden-file diff for the headless analysis, and the audio callback's allocations **counted** rather than assumed. |
| ☑ | **M2** · Crystals | **DONE — 8 of 8, two amended** | `v0.6.0` | the last unbuilt criterion, per-uniform envelope overrides, landed 2026-08-10. **Closed the same day by the owner**, who authorised it directly — the visual language was his judgement and nobody else's, which is why it stayed open after the code was finished. |
| ☑ | **M3** · Compositor | **DONE** | `v0.3.0` | — |
| ☑ | **M4** · projectM | **DONE** | `v0.4.0` | — |
| ☑ | **M5** · Plex cast target | **DONE — all 6, one amended** | `v0.2.0` | every behaviour is confirmed on the rack. The last debt closed 2026-08-10: **D-044** amends the art-cache criterion to in-memory, because the NAS answers a repeat sleeve in 1 ms and already keeps the disk cache this was asking for a second copy of. |
| ☑ | **M6** · On-screen UI | **DONE — 4 of 4, one amended** | `v0.8.0` | closed 2026-08-10 by the owner, on the projector. The last criterion was a judgement and not a task: legibility from the couch. Criterion 1 was amended earlier the same day (**D-045**: the phone IS the control surface). |
| ☑ | **M7** · eISCP receiver hook | **DONE — 3 of 3** | `v0.7.0` | closed 2026-08-10. The receiver went on the network and the herald drove it: ONKYO TX-RZ720 at `192.168.68.128`, `SLI11 → SLI05` and `LMD80 → LMD01` read back, and the player reporting 3 commands sent and 0 failed. **It was found in `LMD80`, Dolby PLII Movie** — the milestone's own premise, observed. **D-048.** Two things still need the owner: `PWR01` from standby, and audio over HDMI in Direct. |
| ☑ | **M8** · Android TV | **DONE, 3 of 3, 2026-08-12 — closed by the owner.** Rendering, platform layer, packaging, provisioning and the audio criterion all met. | `v1.0.0` | **Rendering** — the DSA port (**D-051**, 43 call sites, one bind-based path) and the NDK ES header (**D-055**, issue 237: glad's desktop loader would have resolved every entry point to null on Android). 61 GL commands and 57 enums checked against Khronos' `gl.xml` for ES ≤ 3.2; one missing, `GL_BGR`, fixed. **Platform layer** — `render_text` and `https_client` through JNI, and the audio sink needed no code at all (**D-053**); every TU in `src/` cross-compiles for `aarch64-linux-android30` in CI (**D-054**). **Packaging** (**D-056**): a shared library, an Activity, a sixty-line APK script with no Gradle. **It draws there** — ES 3.2 on Tegra, `RGBA16F` compositing, hot reload, the colophon legible — **at 1920×1080 upscaled to a 4K signal, not at 4K**; the ROM caps the UI framebuffer and `wm size reset` cannot lift it (issue 283, D-049 repeated). `v0.8.6`–`v0.8.8` gave FFmpeg TLS (239), a portable account path (241), a machine identifier that sticks (248, **D-057**), and a Companion port that binds honestly and moves rather than dying (247, **D-058** — the occupant is `com.plexapp.android`, the Plex player app, not Plex Media Server). **Cast to, 2026-08-11**: a 44.1 kHz FLAC over HTTPS from the NAS, position accurate to 40 ms over 40 seconds, `drift` driven by the audio. The token needed `--link` run against the Shield's own identifier (**D-059** — a token is not portable between devices). `v0.9.0` closed provisioning (issue 242, **D-062**): backgrounding keeps it playing and controllable, a `MulticastLock` is held, the vault ships in the APK, and four argv-only switches got config keys. `v0.9.1` was the first hand-off *from Plexamp* rather than posted from the rack, and it broke immediately — a handed-over queue arrives as `playMedia` with a `containerKey` and no `createPlayQueue`, which the handler ignored (issue 280) — fixed and confirmed by a cast the same day. `holocron-analyze` has run on the Shield: against the same tone through Windows/MSVC and Tegra/clang, 21,802 of 21,996 CSV cells were bit-identical and all 12 exceedances differed by exactly one printed ULP — M1's whole spine confirmed on the target.<br><br>**Separately, not a formal exit criterion: the device does not hold its render budget** (**D-065**, issue 288). At 1080p, vsync off, `pulse` and `drift` (87% of budget) are watchable; `duel` (120.97 ms, 8.3 fps) and `storm` (135.61 ms, 7.4 fps) are not, and `duel` takes 23.9 s to compile on the render thread — the freeze the owner had reported as sluggish switching. 4K is closed by this measurement: no headroom for four times the pixels.<br><br>**The audio criterion closed 2026-08-12** with `trim_ms` measured on the Shield's own chain: **+260 ms**, against the rack's −30 — it does not port and it changes sign, because SDL's frame counter sits above AudioFlinger's buffering (issue 278). See below. |

### M1 was the oldest open milestone, and it closed on 2026-08-10

Six of its eight exit criteria had been met for a long time. The other two had
simply never been picked up — for ten sessions — because everything they would
protect already worked:

- **Headless analysis diffable against a golden file.** `holocron-analyze --csv`
  existed and was the harness the criterion asked for; what was missing was a
  committed golden file and a test that diffs against it. The analysis was
  *checkable* by hand and not *checked* by CI.
- **Zero allocation and zero locks in the audio callback, demonstrated not
  assumed.** The callback was written to that rule and `PcmRing` exists precisely
  to keep it, but nothing proved it. "Demonstrated not assumed" was the whole point
  of the criterion and it was the half that was missing.

Neither blocked anything, which is exactly why both sat. **That is the lesson worth
keeping from M1, not the code:** a criterion that protects something already
working has no natural moment at which anyone picks it up, and stays open forever
unless it is written down as open and then deliberately closed. Both turned out to
be a session's work between them.

Both also changed the code they test, and in the same way. The CSV writer moved out
of the harness and the callback body moved out of `playback_session.cpp`, because
in each case the test would otherwise have been checking a **second copy** of the
thing it claimed to cover — and a golden file that guards a copy of the harness, or
an allocation count taken on a reimplementation of the callback, demonstrates
nothing while looking exactly like coverage.

### The old per-milestone version arrows are not predictions

Each heading below carries an arrow like `→ v0.6.0` from when this page assumed
in-order completion. **The minor number counts milestones FINISHED, not milestone
numbers** — `v0.2.0` was M5, taken out of order on purpose (D-029); `v0.3.0` was
M3; `v0.4.0` was M4; `v0.5.0` is M1, the fourth finished. Read the table above for
status and the arrows as history.
See [[Working-Agreement]] §4.

---

## What each milestone actually delivered

**M5** — cast an album from Plexamp and it plays. Confirmed on the rack, all of it
audible and all of it driven from the phone: bit-perfect through the Onkyo,
auto-advance through the queue, pause, skip both ways, `skipTo`, seeking by
dragging the scrubber, a live progress bar, and the visuals taking their colours
from the album art.

**M3** — the compositor. All seven exit criteria met, every figure measured rather
than asserted.

**M4** — projectM. All seven met, against libprojectM 4.1.7. It is neither linked
nor shipped: opened at runtime through its C API, so a machine without it runs one
vault entry short.

**M2** — crystals. Its plumbing had been done since `v0.1.13`, but per-uniform
envelope overrides were never built until 2026-08-10, and the **visual language**
was the owner's judgement rather than a task. He closed it the same day the last
criterion landed. Its criteria were every one of them unticked until 2026-08-09
despite most being long since met.

**M1** — the spine. The oldest open milestone and the fourth to finish; its last
two criteria had sat untouched for ten sessions because neither blocked anything.

**M6** — the on-screen UI, closed on the projector rather than at the desk.

**M7** — the herald, closed the day the receiver went on the network.

**M8** — Holocron on the Shield, and the last to close.

### The projector evening happened, and it is why M6 could close

This section used to read "**nothing from `v0.3.0` or `v0.4.0` has been seen on
the projector**", which was true when it was written and stopped being true on
2026-08-10. Eight releases had been verified by screenshot, measurement and CI on
a desk; that evening was the first time any of it was in the room it was built
for, and **M6's last criterion — legibility from the couch — was judged and
closed there**.

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.rack@2026-08-04 -->
**Three things were silently wrong and had to be fixed before the question could
honestly be asked** (D-049): there was no fullscreen mode at all, the desktop was
1920×1080 upscaled to a 4K signal, and the link was negotiating 29 Hz to carry
RGB 10-bit that the 8-bit renderer never produces. Two of the three looked
healthy. The trim was re-measured afterwards and moved from −90 to −30, because
**the refresh rate is part of the rack**.

`docs/projector-evening.md` is the procedure that evening followed. What it does
**not** record is a verdict on every individual feature — projectM in particular
has no recorded judgement from the room — so "seen on the projector" should be
read as M6's criterion and the display chain, not as a sign-off on each of the
eight releases.

**M7 and M8 both started on 2026-08-10**, when the owner un-deprioritised the
receiver hook and moved Android TV from "possible, not committed" into official
scope. M7 closed the same day.

**The hard-won finding of M5**, recorded as D-031: appearing in a cast list takes
four things and GDM is only the first. Plex Web cannot do multicast at all, so a
controller's device list is scoped to the *account*, not the LAN.

---

## M1 · Spine and audio — ☑ DONE at `v0.5.0`, all 8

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

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.rack@2026-08-04 -->
- [x] `--file path.flac` plays a local file end to end, bit-perfect at its native rate where the endpoint accepts it — see the §2 platform qualifier and [#32](https://github.com/roguen/holocron/issues/32)
- [x] The `--file` path is permanent, not scaffolding — it is how every future crystal gets cut
- [x] `AudioFrame` is fully populated; no field is a stub
- [x] Analysis runs headless against a fixture and produces output diffable against a golden file — *`tests/fixtures/analysis-golden.csv`, 750 frames of a generated 8-second fixture. The CSV writer lives in `holocron/frame_csv.hpp` so the golden guards **`holocron-analyze`'s own output** rather than a second copy of it that could drift. Two paths share one golden: straight into the stage, so a broken decoder cannot mask an analysis regression, and through a WAV + `Decoder` + `Resampler`, so a passing analysis cannot hide a decoder one. Compared with a 5e-4 relative tolerance because MSVC and gcc disagree in the last bit — and a third case moves `band_decay` 4% and **requires the comparison to reject it**, so a tolerance widened past usefulness goes red*
- [x] Measured output latency, and a working manual trim in `gatekeeper.toml` -- *-90 ms when this was ticked, bracketed on the rack (D-028); the rack has read -30 since 2026-08-10, at 4K 60 Hz 8-bit rather than 4K 29 Hz 10-bit*
- [x] The debug facet draws every field: FFT bars, waveform, onset flashes, numeric readout
- [x] Zero allocation and zero locks in the audio callback, demonstrated not assumed — *`tests/test_audio_callback.cpp` **replaces the global `operator new`**, every form including the aligned ones, with a `thread_local` counter. Zero across every state of the ring, under a concurrent writer, and **on a real device thread** through `SdlSink`. Confirmed to fail on a single `new int` added to the callback. The callback body moved to `holocron/audio_callback.hpp` first, because a test that reimplements the callback demonstrates nothing. Zero locks is `static_assert`ed as `is_always_lock_free`, since a `std::atomic` that is not takes a hidden mutex with no diagnostic*
- [x] At least two `AudioSink` implementations exist, to prove the interface is not WASAPI-shaped

**Assumes:** nothing. This is the foundation.

---

## M2 · Crystals — ☑ DONE at `v0.6.0`, all 8

The milestone the whole project is really for. Success is measured by friction, not
features: **cutting a new crystal must be exactly two files dropped into the vault,
with no C++, no recompile, and no restart.**

**Exit criteria**

Checked against the tree on 2026-08-09. **Every box here was unticked**, which had
stopped being true a long time ago — and the reverse of M1, where the page implied
completion that was not there.

- [x] `CrystalFacet` loads a `.frag` + `.toml` pair from the vault
- [x] Manifest uniform binding resolves every `AudioFrame` and `TrackContext` field by name — **ticked with an amendment.** `AudioFrame` fields resolve **by name from the manifest**, validated at load, which is the part that mattered. `TrackContext` does not work that way and should not: `u_palette_primary`, `u_palette_accent`, `u_has_art` and `u_album_art` are **well-known uniforms** `CrystalFacet` sets by convention, because a GL texture handle is not a value a manifest can name. See `include/holocron/crystal_facet.hpp`.
- [x] Per-uniform envelope overrides (`attack`, `decay`, `scale`, `mode = "accumulate"`) work — *built 2026-08-10, all four keys. A binding may be a table: `u_wash = { bind = "spectral_centroid", attack = 0.05, decay = 1.5 }`. **The step is one analysis hop, not one drawn frame** — the render thread skips and repeats analysis frames constantly, so a per-frame envelope would run at a rate set by the monitor and a nominal 0.4 s decay would really be 0.26 s at 144 Hz. `accumulate` integrates into a phase in [0,1), which is the only music-driven clock the format has. **The key is `bind`, not `source`** — README.md and docs/audio-frame.md published `source` before it existed and were corrected; `bind` is what shipped in `crystals/storm.toml`. `crystals/pulse.toml` is the first real user, and the reason is measured: raw fields reverse direction 37–61 times per 100 frames against 8–11 for the analysis's own enveloped ones*
- [x] Hot reload: saving the shader updates the running output, no restart — `CrystalWatch`, on by default with `--crystal`
- [x] A shader compile error shows on screen and does not take the app down — the running crystal keeps drawing and `u_time` carries across
- [x] Three visually distinct example crystals — **ticked with an amendment.** Three ship and they are distinct: `pulse` (geometric), `drift` (weather), `duel` (two figures fighting on the beat). But **"feedback-based" is not expressible** and was never achievable as written — a crystal is a pure function of `(v_uv, u_time, audio)` with no previous-frame texture, which `docs/cutting-crystals.md` records as the single biggest limit against the MilkDrop lineage. The criterion named a technique the format does not offer.
- [x] `docs/cutting-crystals.md`, written for someone who knows GLSL and nothing about this codebase — exists, and gained the verification and performance sections on 2026-08-09
- [x] Provenance keys reserved in the manifest schema ([#10](https://github.com/roguen/holocron/issues/10)) — `author`, `license`, `source_url`

**The unbuilt feature was built, and then the judgement was made.** Every box above
was ticked on 2026-08-10 when per-uniform envelope overrides landed, and the
milestone stayed open a few hours longer because what was left — the **visual
language** — was the owner's call and not a task anyone else could close. **He
authorised the closure the same day.**

That gap, short as it was, is worth keeping in mind: the code being finished and
the milestone being finished were two different events with two different people
responsible, and collapsing them would have meant announcing M2 done on behalf of
the person who decides it. `pulse` is deliberately honest rather than pretty, and
nothing inherits from the debug facet, which is an instrument panel.

**The envelope work itself shipped as `v0.5.1`, a patch — `v0.6.0` is the tag for
M2 as a whole**, per the versioning rule in [[Working-Agreement]] §4.

**He has still not seen a crystal on the projector**, and closing the milestone does
not change that. The sign-off was on the visual language as a body of work, not on
any particular frame; `duel` feedback (#127) is still open and he brings it himself.

**Assumes:** M1's `AudioFrame` is real and trustworthy. A crystal authored against
wrong numbers is worse than no crystal, because it encodes the error.

---

## M3 · Compositor — ☑ DONE at `v0.3.0`

**Exit criteria**

- [x] Facets render to their own FBO and composite in an ordered stack — *`v0.2.3`. The layers belong to the `Compositor` rather than to the facets (D-036), which is why `CrystalFacet` and `DebugFacet` were unchanged by the move. Measured at 0.06 ms per frame at 4K, which is also what settles the worry that it would invalidate `--trim-ms`: it does not.*
- [x] Blend modes: normal, add, screen, multiply, overlay, difference — *all seven at `v0.3.0`. The last four cannot be expressed by GL’s blend unit, so they read the destination through a canvas nothing allocates until one is named.*
- [x] Opacity and blend parameters bindable to `AudioFrame` fields from the manifest — *on the ARCHIVE’s layer rather than the crystal’s manifest: a crystal cannot know its opacity in a stack it has never heard of.*
- [x] Archives save and load a full stack; auto-advance on track change or timer, with crossfade — *all three at `v0.3.0`. An archive is a `.toml` of `[[layer]]` entries; a crystal is an archive of one, so opening, switching, reloading and crossfading have a single code path. `crystals/storm` is the first. Auto-advance defaults to **track** rather than timer, because a track change is a real boundary in the music and a timer is an arbitrary one.*
- [x] Internal render resolution decoupled from output, with an upscale pass — *`[render] scale`. `duel` at 4K: 3.72 ms at 1.0, 1.89 at 0.71, 1.08 at 0.5.*
- [x] Final pass: bloom, grain, vignette, projector safe-area mask — *chromatic aberration deliberately not done; it is a look nobody asked for. Grain dithers a dark patch of `drift` from 208 to 288 distinct colours; bloom costs 70 µs at 4K and is what the float layers were chosen for.*
- [x] **The facet interface is expressible across a C ABI boundary** ([#11](https://github.com/roguen/holocron/issues/11)) — *checked by a compiler: CI builds `facet_abi.h` as C11 and C++20 under `-Werror`. `AudioFrame` crosses unchanged; `TrackContext` does not, so the ABI takes a flattened borrowed view.*

**Assumes:** M2 produced more than one thing worth layering.

---

## M4 · projectM — ☑ DONE at `v0.4.0`, 2026-08-09

Verified against **libprojectM 4.1.7**, the newest release. Two criteria are
ticked with an amendment rather than as written, and both amendments are recorded
rather than glossed.

**Exit criteria**

- [x] libprojectM 4.x renders **to a texture**, not the default framebuffer, and composites like any other facet — **by a route the criterion did not anticipate.** `projectm_opengl_render_frame` binds framebuffer 0 *itself* and no shipped version has an FBO entry point, so it renders into the back buffer at layer size and the result is blitted into the layer. The back buffer is scratch until the swap and the compositor clears it before assembling, so nothing projectM leaves there is seen. **0.19 ms round trip at 4K**, of which 0.06 ms is the composite pass. See D-040.
- [x] PCM fed **through its audio input API** — but **not from the ring buffer**, which is what this line said and is the wrong source. `PcmRing`'s consumer is already the audio callback, and a second decode-side tap would be uncorrected: projectM would react about 140 ms away from every crystal beside it. It is fed from `AudioFrame::waveform` instead, off the frame `FrameHistory` already selected by position, so it shares the clock with everything else. See D-041.
- [x] Preset selection, shuffle, lock and transition duration exposed as facet parameters — in `[projectm]` and on the control page.
- [x] Preset path is user-configurable and **separate from the vault** — `[projectm] preset_path`, its own section, pointing outside the repository.
- [x] Dynamically linked, C API only, LGPL boundary intact — **stronger: not linked at all.** Opened with `LoadLibrary`/`dlopen` at startup, 39 entry points resolved by name, no projectM header in the tree and no vcpkg dependency. See D-039.
- [x] `THIRD-PARTY-NOTICES.md` gains its libprojectM section ([#7](https://github.com/roguen/holocron/issues/7))
- [x] A build with libprojectM absent still runs, one facet type short — and it is exercised on **every** CI run, because no runner has libprojectM on it.

**Assumed correctly:** M3's compositor does treat a facet as an opaque texture
source, and GL 4.5 core is one libprojectM supports.

**One obligation this dissolved rather than met.** The previous handoff flagged an
about panel surfacing `THIRD-PARTY-NOTICES.md` as a licence obligation the moment
libprojectM landed under LGPL §6. It is not: Holocron neither links nor ships
libprojectM, so §6 does not attach. The about panel stays an M6 nicety.

**The licence identifier this milestone owed:** **LGPL-2.1-or-later**, read out of
the 4.1.7 C headers. vcpkg's port metadata says `LGPL-2.1-only` and is wrong. Moot
here, since nothing is linked or shipped.

**Two findings that cost real time and are not guessable:**

- **libprojectM never calls `glewInit`.** Its Windows build routes every GL call
  through GLEW's pointer table and leaves initialisation to the host, because
  every projectM host links GLEW itself. Holocron uses glad, so the pointers were
  null and `projectm_create` died at `0xC0000005` with nothing printed.
- **Windows shows a modal dialog for some image-load failures.** A test that
  deliberately loads a corrupt DLL took the Windows CI job from 2m34s to over an
  hour — a message box on a machine with no desktop.
  `SetThreadErrorMode(SEM_FAILCRITICALERRORS)` turns it into a return code, and it
  never reproduced locally because an interactive session has somebody to dismiss
  it.

**Deferred, deliberately:** the audio is **mono**, because that is what the
contract carries, so presets drawing separate left and right scopes draw them on
top of each other. `waveform_left` / `waveform_right` on `AudioFrame` is the
sanctioned fix and adding a field later is explicitly safe — the simple version
should be judged on the projector first.

**Not confirmed in the theatre.** Everything above was verified by screenshot,
measurement and CI on the desk.

---

## M5 · Plex playback target — ☑ DONE at `v0.2.0`, with recorded debt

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
- [x] Metadata and album art fetched and cached; cache path configurable and gitignored — ***AMENDED, D-044: the cache is in memory and there is no cache path.*** Four sleeves, which collapses an album to one fetch. Measured 2026-08-10 against the real library: a sleeve the NAS has rendered before comes back in **1 ms**, because the Plex photo transcoder already keeps on disk exactly what this criterion was asking Holocron to keep a second copy of. First sight is 38 ms median, on a worker thread that never touches a frame. Metadata is title, artist, album, genre and year*
- [x] Palette extraction fills `TrackContext` — five swatches, primary and accent — *D-032. Linear RGB, weighted so "dominant" is not "most common", accent chosen for contrast rather than by rank. **Not yet seen against a real sleeve on the rack.***
- [x] Filenames derived from track metadata are sanitized for Windows before they ever hit disk — *`artwork_cache.hpp`, shipped `v0.4.1`. The Windows naming rules in its header were established by writing bytes to each name on the rack, and three results contradicted the folklore. **Deliberately unused**, since D-044 means nothing derived from metadata hits disk — kept for the same reason `facet_abi.h` is kept with nothing implementing it*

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

## M6 · On-screen UI — ☑ DONE at `v0.8.0`, 4 of 4, one amended

Closed 2026-08-10, the same day it started, when the owner judged legibility from
the couch on the projector — the first time anything from `v0.3.0` through
`v0.7.0` had been seen in the room it was built for. Criterion 1 was amended
rather than built (**D-045**: the phone is the control surface) — see below.

**Exit criteria**

- [x] Now playing, and control of the facet stack — **not a library browser** — ***AMENDED 2026-08-10, D-045: the phone IS the control surface.*** Now playing is on screen (the card, the lyric line, the colophon); **control of the facet stack is the phone's control page and that is the design, not a shortfall**. The original wording asked for in-app control of the thing criterion 3 below says is controlled from the phone, and the two could not both be satisfied — the sentence predates D-029 and D-034, which between them removed its premise. What is on screen are **displays**: they answer a question without accepting an answer, which is what lets this close with no focus model, no keymap and no HID remote.*
- [x] Legible on a projector from a couch: this is the actual design constraint — ***CLOSED BY THE OWNER 2026-08-10, on the projector.*** The card, the lyric line and the colophon's seven pages of licence text all read from his seat. **This is the first time anything from `v0.3.0` through `v0.7.0` had been seen in the room it was built for** — eight releases judged on a desk until that evening. Judged at 4K 60 Hz full screen, which took its own work to make possible: there was no fullscreen mode at all (#219), and the desktop had been 1920×1080 upscaled to a 4K signal at 29 Hz because the HDMI link was carrying RGB 10-bit (#211). Judging legibility before either was fixed would have answered a different question. The **text outline** was judged separately and twice — it reads as an outline rather than a smudge, which closes what `readable_ink` and the eight-pass mask were built for (#179, D-043) and had only ever been checked at 100% on a monitor, where it could not fail.*
- [x] Deliberately sparse; the phone remains the primary interaction path — *D-034 chose the phone deliberately over an on-screen menu, so this is now the design rather than a restraint*
- [x] An about panel surfacing `THIRD-PARTY-NOTICES.md`, since displaying copyright notices triggers the LGPL §6 credit duty — *built 2026-08-10. The **colophon**: Holocron's own GPL-3 notice on page one, then the notices file flattened out of Markdown and paged, seven pages at 1920×1080. Summoned from the phone's control page **and** from F1, because the phone route runs through the Companion port and a licence notice with a single point of failure is not reliably available. Also `holocron --notices`, which needs no window at all and doubles as a CI check through the shipped binary.*<br><br>**Building it found that the file it displays had no copyright notice in it.** §6 names two things — "the copyright notice for the Library" and "a reference directing the user to the copy of this License" — and `THIRD-PARTY-NOTICES.md` carried only the second. `grep -ic copyright` returned 0. A panel built on it would have displayed notices while omitting the thing the clause names, which looks like compliance. Six copyright lines added verbatim from `licenses/`, and the notices are now **compiled into the binary**: an obligation met only when a file happens to sit beside the executable is not met.

**Text rendering is no longer a blocker for any of this** (D-035). It uses the
platform rasterizer behind `_WIN32` rather than a font dependency — the same trade
as WASAPI and WinHTTP, and it needs a platform layer at M8 for the same reason they
do. `render_text` returns white with the coverage in alpha so the caller tints it,
which is what lets the record's palette colour the words for free.

**Lyrics (#122) shipped in `v0.2.3`**, and the question that blocked them was
answered by querying the server rather than by asking the owner. It has **both**:
synced `lrc` from LyricFind through Plex Pass, and unsynced `txt`. A 40-track
sample spread evenly across all 50,414 tracks in Music advertised 16 synced, 14
text-only and 10 with nothing.

**Advertised is not the same as fetchable**, which is the part worth carrying
forward: the metadata lists lyric streams whose bodies return 404, sometimes for a
stream that served a body minutes earlier. So two in five is the ceiling and not
the rate, and a 404 is treated as "no lyrics" rather than as an error.

One line at a time, centred, rather than a scrolling column with one line
highlighted — on a projector from a couch the line being sung has to be findable
in a glance, and a block of text makes that a search rather than a read.

**Library browsing was removed from this milestone on 2026-08-04.** It used to
read "artists, albums, playlists, navigable by keyboard or HID remote". Plexamp
is a better browser than this project would build, it is the one already in use,
and it is where playback now starts. A second browser on the projector would be a
worse copy of the tool sitting in the owner's hand.

### Two alternatives to criterion 1's amendment were rejected — D-045

A transient banner naming the crystal when it changes, which is small and
attractive and answers a question nobody has reported having; and Option B, the
focus-model UI D-034 deferred, which nobody has asked for since.

**Assumes:** M5 delivers a now-playing session to describe.

---

## M7 · eISCP receiver hook — ☑ DONE at `v0.7.0`, all 3

**Exit criteria**

- [x] Onkyo eISCP over TCP 60128: power on, input select, listening mode — *built 2026-08-10. Verified end to end against a loopback listener: three separate connections carrying exactly the golden bytes the unit tests pin — `!1PWR01`, `!1SLI05`, `!1LMD01`. **Confirmed against the receiver 2026-08-10** — ONKYO TX-RZ720 at `192.168.68.128`, firmware `1142-1020-3070-0011-0000`. `SLI11 → SLI05` and `LMD80 → LMD01` read back from fresh connections, and the player itself reported 3 commands sent and 0 failed. The input codes came out of the unit's own `NRIQSTN` `<selectorlist>` rather than a published table — `05` is PC and `11` is STRM BOX, which is where the Shield turned out to be. **Two gaps remain and both need the owner**: `PWR01` was a no-op because the receiver was already on, and audio over HDMI in Direct is unverified. See D-048.*
- [x] Isolated and disable-able; a failure here never blocks playback — *everything runs on a worker thread and `observe()` only takes a lock and returns. Bounded non-blocking connect, because a receiver that is off does not refuse — it ignores, and the OS default is ~21 s. **Two ways this could have killed the player, both closed**: `MSG_NOSIGNAL` on every send, since a write to a closed peer raises SIGPIPE whose default disposition terminates — this is the first stream socket the project owns — and `catch(...)` around the worker, since an exception escaping a `std::thread` is `std::terminate`. Measured by a test that keeps calling `observe()` while the worker is stuck on an unroutable address. `--no-herald`, and empty lists are the off switch.*
- [x] Generalized as a run-on-start/stop facility, so a Home Assistant webhook can replace it without touching anything else — *an errand is a **URI**, so replacing eISCP is an edit to a value rather than a change of shape: `on_start = ["http://.../api/webhook/holocron_start"]`. No new key, no second section, no rebuild. `http` is refused **by name** with a message saying the shape is right and only the encoder is missing, rather than being accepted and silently ignored.*

**Assumes:** nothing. Deliberately last and deliberately optional — it exists
because LPCM will not auto-select a listening mode the way a compressed bitstream
does. See [[Theater-and-Signal-Chain]].

---

## M8 · Android TV — ☑ DONE at `v1.0.0`, all 3, one rewritten

**Committed 2026-08-10**, when the owner moved this from "possible, not committed"
into official scope. **Closed 2026-08-12 on his word**, when the last sub-criterion
— `trim_ms` on the Shield's own chain — was measured. Holocron on the **NVIDIA
Shield Android TV Pro**, so the theater does not need the PC powered on.

**It did not turn out to make the PC unnecessary**, which is worth stating here
because the milestone's own framing implies it might. D-066 settled that the two
boxes are two permanent tiers rather than one converging target; standing rule 5
follows from it.

**Exit criteria** — the third was **rewritten on the owner's instruction,
2026-08-11**, to match what the hardware can actually deliver. See below for what
it said, why it could not be met, and what replaced it.

- [x] **Runs on the Shield as a Plex cast target, playing and drawing.** *Met
  2026-08-11. A 44.1 kHz FLAC streamed from the NAS **over HTTPS**, position
  advancing **39.98 s against 40.02 s of wall clock**, `drift` drawing at
  **1920×1080** — the ROM caps the UI framebuffer at that and upscales to the 4K
  signal (issue 283) — its colour driven by the track's spectral centroid, not
  the palette. The device is in `/api/v2/resources` with `platform` Android and
  the connection at the port actually bound. Also the first proof FFmpeg's
  Android TLS (239) works against a real server. The token had to come from
  `--link` run on the rack carrying the Shield's identifier — **D-059**, a token
  is not portable between devices.*
- [x] **Crystals from the vault render unchanged, or the format's ES differences
  are documented.** *Met 2026-08-11. `drift` was opened from the device's own
  vault, six uniforms bound, compositing one `RGBA16F` layer, and hot reload
  worked over adb. The ES differences are normative in `docs/shield.md` §1, and
  `docs/cutting-crystals.md` was handing authors `#version 450 core` — a header
  that cannot compile on the target — until issue 243.*
- [x] **The audio path is as good as this device permits, and the player says
  exactly how good.** *Met 2026-08-12, when the last of its four parts was
  measured; this is the criterion that closed the milestone. Replaces "audio out
  at native rate without resampling by the OS", which is unachievable here and
  not because of any code. Four parts, all testable:*
  - [x] *~~Exactly one rate conversion, and it is Holocron's own rather than
    AudioFlinger's — the device opened at the mixer's native 48 kHz.~~
    **AMENDED 2026-08-11, and this sub-criterion was wrong twice over.** Its
    premise was that the current path does TWO conversions; it does one, by
    AudioFlinger, because SDL opens the AudioTrack at the source rate. And its
    means are unreachable: opening at the mixer's rate requires knowing it, and
    the sink cannot. Measured on the device and now printed on every run —
    `device 44100 Hz, platform default 44100 Hz` — while `dumpsys
    media.audio_flinger` shows the mixer at 48000. SDL reports what the
    AudioTrack was opened at, not what runs beneath it. Reaching 48000 would mean
    hardcoding it, wrong on any device that differs, or a second backend on
    AAudio, which **D-053** already rejected. **What replaces it is the honest
    reporting below**: the conversion is unavoidable, Holocron cannot see it, and
    the player says so.*
  - [x] *`is_bit_perfect()` answers **false** on the Shield and says why. **Met
    2026-08-11.** It is on the `AudioSink` interface now and defaults to false,
    because it used to live only on `WasapiSink` and the session asked only the
    WASAPI branches — so every SDL platform answered "not bit-perfect" because
    nothing had set the flag, which is right by omission. `bit_perfect_note()`
    sits beside it. And the report was **unreachable on a television**: it is
    printed when a device opens, and the startup report only runs when a track
    was named on the command line, which an Activity launch never does. On the
    Shield, mid-cast:*

<!-- measured: trim_ms.shield -->
    ```
    holocron:   audio sdl3, 882 frames per period, not bit-perfect
    holocron:   every Android mixer output is 48 kHz 16-bit and the NDK exposes no direct path
    ```
  - [x] *Playback position correct. **Fixed 2026-08-11, issue 240.** `played_us`
    divided device frames by the SOURCE rate while `SinkClock` documents its own
    units as device frames. Live on WASAPI shared mode — 8.8% fast, about 21
    seconds over four minutes, on the progress bar reported to Plexamp, the
    trim's target and the seek position. **This criterion was written on 2026-08-11
    asserting issue 240 would fire here, "certain rather than conditional", and
    that was wrong.** Measured on the device the same day: **39.98 s reported
    against 40.02 s of wall clock.** `dumpsys media.audio_flinger` says why —
    Holocron's own AudioTrack runs at `SRate 44100`, format `PCM_FLOAT`, and
    AudioFlinger resamples to 48 kHz and requantises to 16-bit **below** the
    frame counter SDL reports. The device rate SDL sees IS the source rate, so
    the division is right. "The OS resamples" and "the frame counter is at the OS
    rate" are different claims, and only the second makes 240 fire. It remains a
    real bug on any sink that opens at a rate different from the source's —
    WASAPI shared mode still does.*
  - [x] *`trim_ms` measured on the Shield's own chain. **Measured 2026-08-12 on
    the projector: clearly early at +220, clearly late at +295, midpoint +257.5,
    taken as **+260** on the 5 ms grid, resolution about ±37.5 ms.** Issue 278.*

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.shield -->
    **It does not port, and it changes sign.** +260 against the rack's −30 — a
    difference of 290 ms. This criterion was written expecting a departure from
    −30 to be "evidence about Android's output latency", and it is: `played_us`
    comes from SDL's frame counter, which sits ABOVE AudioFlinger's own
    buffering, so there is output latency below it the player cannot see. The
    sound arrives later than the clock claims and the picture reads as early.
    The display half of the subtraction was shared, as predicted; the audio half
    was not, by 290 ms.

    **It cost a false start worth keeping.** The first attempt swept −60 to +80
    in 25 ms steps, saw nothing move, and was reported as the trim having no
    effect. Measured afterwards, the trim was correct to the millisecond —
    `target = played − trim`, with the selected analysis frame tracking it
    exactly — and 140 ms of sweep was nowhere near far enough. The tool gained
    ±100 steps (issue 304), and the page stopped being one press behind
    (issue 307).

### The third criterion cannot be met on this device, and that is a measurement

**2026-08-11, D-053.** "Audio out at native rate without resampling by the OS" was
written before anyone had read the Shield's audio policy. Read now with
`dumpsys media.audio_policy`, from the device's own
`/vendor/etc/audio_policy_configuration_nv.xml`: **every mixer output on the
Shield is 48 kHz, 16-bit.** Every output that carries 44.1 kHz is
`AUDIO_OUTPUT_FLAG_DIRECT`, and the NDK exposes no DIRECT flag at all — AAudio has
no such concept, and its `EXCLUSIVE` mode means exclusive access to an MMAP
endpoint, not a bypassed mixer.

So a 44.1 kHz FLAC — most music — is resampled to 48 kHz and requantised to 16-bit
whichever of SDL, AAudio or OpenSL ES is underneath. The criterion as written is
not a thing this project can deliver on this hardware by writing code.

### The owner made the call on 2026-08-11: rewrite it to what the hardware allows

His instruction was to *"rewrite the D-053 criteria to match the ideal
capabilities achievable on the target hardware"*, so the criterion above is
amended rather than left to block the milestone on a property of the box.

**What "ideal achievable" means here, and why it is not just a softer wording.**
The mixer will resample; that is settled. What is still Holocron's to decide is
**who does it and how many times**. Open the device at 44.1 kHz and AudioFlinger
converts with its own resampler. Open it at the mixer's native 48 kHz and convert
with `Resampler` — the FFmpeg `swresample` path the project already owns and
already uses for the analysis tap — and AudioFlinger passes the buffer through
untouched. **One conversion by the better resampler is strictly available**, and
is the difference between meeting this criterion and merely surviving it.

The rest is honesty. `is_bit_perfect()` already exists and is computed from what
was actually negotiated rather than claimed; it must answer false here, and
D-053's conclusion is now **observed** rather than derived — the mixer output is
48 kHz 16-bit and Holocron's track feeds it 44.1 kHz float.

*(This paragraph also claimed issue 240 was certain on this device. It is not;
see the criterion above. The claim was made from the audio policy without
checking what rate the AudioTrack actually opened at, which was one `dumpsys`
away.)*

**Explicitly not required:** bit-perfect output. The only road to it found is a
JNI `AudioTrack` forced onto a DIRECT output, which is unproven, may not be
reachable for stereo 44.1 at all, and would mean owning a second audio backend for
one device. **Rejected**; revisit only if the NDK ever exposes the DIRECT flag.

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

### The render, platform and packaging work — all finished

**Rendering.** The DSA port (**D-051**, 43 call sites, one bind-based path — ES
has no DSA at any version) and the header it compiles against (**D-055**):
Android takes the NDK's `<GLES3/gl32.h>` rather than glad, because glad pinned to
`gl-api-45` generated the *desktop* loader for the Android triplet — which
compiled perfectly and would have resolved every entry point to null (issue 237).
61 GL commands and 57 enums were then checked against Khronos' own `gl.xml` for
the ES ≤ 3.2 feature set; one enum was missing, `GL_BGR` in the screenshot path,
and it is fixed.

**Platform layer.** `render_text` and `https_client` have Android implementations
through JNI; the audio sink needed no code at all (**D-053**), because the
question it was framed as — is `SdlSink` a shorter road than a WASAPI equivalent
— assumed AAudio has a DIRECT-output concept the NDK actually does not expose.
Every translation unit in `src/` cross-compiles for `aarch64-linux-android30` in
CI (**D-054**), and the whole dependency set builds for `arm64-android` in 17
minutes — so the toolchain was never the risk.

### HOLOCRON RUNS ON THE SHIELD, 2026-08-11

**A crystal is on screen and the licence panel is legible.** D-056. The player is
a shared library on Android, launched by an Activity that calls `SDL_main` out of
it; `scripts/android-apk.sh` packages it with `aapt2`, `javac`, `d8` and
`apksigner` and no Gradle. What the device said for itself:

```
holocron: GL 3.2 core on NVIDIA Tegra
holocron: OpenGL ES 3.2 NVIDIA 495.00
holocron: opened "drift" ... 6 uniforms bound
holocron: vault of 2 (2 crystals, 0 archives)
holocron: compositing 1 layer of 1920x1080 RGBA16F
```

So the ES 3.2 context, **the `RGBA16F` float layers D-047 predicted and had only
measured on ANGLE**, a GLSL ES 3.00 crystal compiled by NVIDIA's own compiler,
the vault, the final pass, and the hot reload — a `touch` over adb produced
`reloaded "drift"` three seconds later.

**And the JNI text rasterizer works, first time, on hardware.** The colophon
renders legibly at the device's actual 1920×1080 framebuffer. Two of the three
routes to the third-party notices need a rasterizer and the third needs a command
line an Android TV does not have, so that is a **licence obligation discharged**,
not a nicety.

Three things had to be built before any of it could be seen, and none was
foreseen: Android throws stdout away and `setprop log.redirect-stdio` is refused
on a retail build, so the player's 128 diagnostics are piped into logcat
in-process; an Activity launches with cwd `/`, so every relative path needed a
platform data directory; and that directory is the **external** app-specific one,
because the vault is meant to be edited and the internal one cannot be written
from outside the app.

### The analysis spine, confirmed earlier the same day

The whole project configures, builds and links for `arm64-android` — 56 targets,
both executables, no source changes beyond the platform layer and the ES header.
`holocron-analyze` needs no window, no GL context and no audio device, so it went
over ADB and ran.

Against the same generated tone through Windows/MSVC and Tegra/clang, 468 frames
of 47 fields: **21,802 of 21,996 CSV cells bit-identical (99.12%)**, 182 inside
the golden file's own 5e-4 tolerance, and **all 12 exceedances differ by exactly
1.0e-6** — one unit in the last decimal the CSV prints, on values between 1.6e-5
and 1.8e-3. No real disagreements; the summary lines match to the digit.

So FFmpeg decode, the resampler, the FFT, the band split, the envelopes, the onset
detector, the tempo estimator and BS.1770 loudness all agree across two compilers
and two architectures. **That is M1's whole spine confirmed on the target.** The
player links too and has not been run — it exports `main`, and an Android
application needs a shared object exporting `SDL_main`.

**Packaging and provisioning are both now done.** An adversarial audit on
2026-08-11 found seven hard blockers — no APK/Activity/manifest, the player
exporting `main` where `SDLActivity` needs `SDL_main`, FFmpeg built with no TLS
for `arm64-android` (issue 239), the account path's private WinHTTP client (issue
241), nothing calling `set_java_vm`, config and vault being cwd-relative when an
Activity's cwd is `/`, and an Activity launch passing no argv for thirteen
load-bearing flags. All seven closed under issue 242: packaging at `v0.8.5`
(**D-056**) and provisioning at `v0.9.0` (**D-062**) — backgrounding keeps the
app playing and controllable, config and vault move off cwd, and the flags that
mattered got config keys.

**`v0.9.1` was the first hand-off actually initiated from Plexamp**, rather than
a `playMedia` posted from the rack, and it broke on the first attempt: a queue
Plexamp already owns arrives as `playMedia` with a `containerKey` and no
`createPlayQueue`, and the handler ignored it — wrong track, no advance, four
empty timeline identifiers. Fixed and confirmed by a cast the same day (issue
280).

<!-- measured: frame.pulse.shield -->
**Separately, and not one of the three exit criteria above: the Shield does not
hold its render budget on two of the four shipped crystals**, measured
2026-08-11 (**D-065**, issue 288). At 1080p with vsync off, `pulse` (5.56 ms) and
`drift` (14.59 ms, 87% of a 16.7 ms budget) are watchable; `duel` (120.97 ms,
8.3 fps) and `storm` (135.61 ms, 7.4 fps) are not, and `duel` alone takes 23.9 s
to compile on the render thread — the freeze the owner had reported as sluggish
crystal switching. The instrument that found this (`[render]
frame_report_seconds`) had to be built first, because every prior render figure
in this project came from the argv-only `--frames N`, which an Activity launch
cannot pass. 4K is closed by this measurement: there is no headroom for four
times the pixels.

**The trim mostly ports, which was not obvious.** Noted by the owner
2026-08-09: both the PC and the Shield reach the same projector through the same
receiver over HDMI, and only the input differs. The trim is a *difference* —
`audio latency after the device clock − display latency` — and the display half is
entirely downstream of the input selector, so changing the source box does not
touch it, and that half is the dominant one.

<!-- measured: trim_ms.rack -->
So **`-30`** is the right starting point at M8 rather than a PC-specific number,
and a re-measurement is needed because the *audio* half moved — WASAPI exclusive
at a 160-frame period becoming whatever Android's output path does. A large
departure from −30 is then evidence about the Shield's audio latency, which is a
checkable claim, rather than an unexplained fresh calibration.

<!-- measured: trim_ms.rack@2026-08-04 -->
**This paragraph said −90 until 2026-08-12**, which was the figure at 4K 29 Hz
RGB 10-bit and stopped being current on 2026-08-10. It is corrected here rather
than annotated because it is *guidance for a measurement that has not been made
yet* (issue 278) — leaving it would have sent the owner looking in the wrong part
of the range. The wiki is a separate repository with no PR mechanism and
`scripts/check-measurements.sh` cannot reach it, so these pages stay a manual
audit; see D-064.

Two things to verify in the receiver's menus **before** re-measuring, because
either would otherwise surface as an inexplicable trim: that both inputs are in
Direct with no per-input lip-sync offset, and that both boxes negotiate the same
resolution and colour depth — the projector's processing is format-dependent, so
the display half is only shared if the format is. Detail in
[Theater-and-Signal-Chain](Theater-and-Signal-Chain).

**The ES question was the real unknown, and it is answered.** This paragraph used
to read "crystals are `#version 450 core` GLSL with no precision qualifiers …
whether that is a shim at load time or a vault-wide edit is undecided". It was a
vault-wide edit, at issue 215: all 14 shaders are now `#version 300 es` with
`precision highp float;`, and desktop GL has accepted ES shaders since 4.3, so one
source compiles on both. The crystal format did not have to change.

What it did reach into was the **authoring guide**, and that was missed for
months: `docs/cutting-crystals.md` went on handing authors `#version 450 core`, so
any crystal cut by following the project's own normative instructions compiled on
the RX 6800 and failed on the Shield. Fixed 2026-08-11, issue 243. The template
now also carries `precision highp sampler2D;`, which is the one that fails
silently — a `sampler2D` defaults to `lowp`, the float line does not cover it, and
a `lowp` sampler clamps around ±2 with no error, no warning and nothing in a log.

**Assumes:** M5 is done, and M2's visual language is settled enough that a
vault-wide GLSL change would not be rewriting crystals nobody had committed to.

---

## `v1.0.0` — taken 2026-08-12

Not a milestone. It was the first build that **plays music and draws the visuals,
on the real hardware, in the theater**, without anything that needs explaining
away — and it turned out to mean **both** destinations, the rack and the Shield,
each cast to from Plexamp on the phone.

**The count and the criterion pointed at different releases and the criterion
won**, which is what it was written to do. By rule 4's count M8 was the eighth
finished milestone and `v0.10.0` was due; the criterion had been satisfied and the
number was overdue. The owner's call.

**What it does not claim:** not an empty issue list, and not that nothing is left
to refine. The phase after it is refinement, and the open issues are the work.

---

## Deliberately out of scope

Not being built — but the facet abstraction and `AudioFrame` must be able to absorb
them without redesign, which is the actual constraint:

- Video facet (FFmpeg is already a dependency, so decoding to a GL texture should be nearly free)
- Image/slideshow facet with Ken Burns motion and beat-synced transitions
- Multichannel LPCM with per-channel analysis
- Home Assistant integration for archive triggering and lighting
- MIDI or DMX output driven from `AudioFrame`, for room lighting
