How this project is run. Four standing rules, set 2026-08-01.

---

## 1. Time is tracked, split by who spent it

Every session appends to [[Time-Log]]. The ledger separates **agent work** from
**Roguen's own time**, because the interesting number is not how long the project
took but how much of it required him.

Roguen's time is counted by a fixed convention rather than measured:

> **Every time something is raised that he has to actually react to — a question,
> a sign-off request, a turn that ends with a decision waiting — count 15 minutes
> of his attention from that point.**

Anything that runs without needing a response is agent time.

One consequence worth naming, because it changes behaviour: **batching questions
is cheaper than scattering them.** Three questions asked in one interruption cost
15 minutes; the same three asked at three different moments cost 45. Decisions
that can wait get held and asked together.

The three figures in the log — wall clock, his attention, agent work — **overlap
and must not be summed.** Background analysis routinely runs while he is reading,
which is the point of running it in the background.

---

## 2. Bugs and enhancements become issues

Every bug found and every enhancement proposed gets a
[GitHub issue](https://github.com/roguen/holocron/issues), opened **when it is
identified**, not retroactively when it is fixed. The issue is the record that the
problem existed.

Closing happens through the code: the fixing commit says `Fixes #12`, so the link
between problem and resolution survives the conversation that produced it.

Things resolved inside a single working session, before they were ever surfaced,
are not issues — those are just work.

**Labels:** `bug` · `enhancement` · `decision` (needs a call from Roguen) ·
`blocker` · `contract` (touches the frozen `AudioFrame` contract) · `legal` ·
`chore` · `portability` · `documentation`

**Milestones:** M1 through M7, matching the roadmap.

---

## 3. `main` is protected; work flows through `development`

Past the initial commit, nothing lands directly on `main` — and since
2026-08-01 that is **enforced by GitHub branch protection** rather than trusted
to discipline.

```
main (protected, stable, tagged)
  ↑  PR only — required checks must pass, and be up to date
development (integration)
  ↑  merge
feature branch  →  iterate until stable  →  PR
```

**What is enforced:** pull request required, both CI checks required and strict,
linear history, no force-push, no branch deletion, and `enforce_admins: true` —
so it binds the owner as well. That last setting is the point. Protection that
an admin can walk around is documentation, not protection.

**The bar for `main` is a full green test run on both platforms**, not merely a
successful compile. `ctest` passes on Windows and on Linux, or it does not go in.
A regression reaching `main` counts as a process failure.

Lifting it, if it is ever genuinely in the way, is a deliberate act rather than a
slip:

```bash
gh api --method DELETE repos/roguen/holocron/branches/main/protection
```

Branch names describe the work: `m1/audio-spine`, `fix/gitattributes-case`,
`docs/cutting-crystals`.

This matters more than usual on this project. The target is Windows (D-022), whose
filesystem is case-insensitive, and an entire class of bug here — filename case,
line endings, gitattribute matching — is **invisible on the machine where the work
happens**. Linux CI runs on the PR and is the only thing in the project that can
see them, which is why it is kept even though Linux is not a deployment target.
Merging straight to `main` would skip the only check that can see them.

---

## 4. Semantic versioning

| Bump | When |
|---|---|
| **patch** — `0.2.1` | Fixes within a milestone. |
| **minor** — `0.3.0` | One per completed milestone. **The number counts milestones FINISHED, not the milestone's own number.** |
| **major** — `1.0.0` | Reserved for the first build that plays music and renders end to end. Not tied to finishing any particular milestone. |

**The mapping below was written assuming the milestones would be completed in
order, and they were not.** M5 was taken first on purpose (D-029), so the
`v0.6.0 = M5` row would have published a version implying M2, M3 and M4 were done.
The rule the owner settled on 2026-08-08 is that the minor number is a *count*: the
first milestone finished is `v0.2.0` whichever one it is, the second `v0.3.0`, and
so on. The rows below are kept as the original intent and are no longer a
prediction.

Mapping to the roadmap:

| Tag | Meaning |
|---|---|
| `v0.1.0` | Contract and repo baseline — the AudioFrame contract, docs, scaffolding. |
| `v0.1.1` | Doc/README consistency fixes. |
| `v0.1.2` | `CLAUDE.md` and the git identity bootstrap. |
| `v0.1.3` | Contract sign-off, Windows target, all four M1 blockers cleared. |
| `v0.1.4` | First code — build system, test harness, `AudioSink`. |
| `v0.1.5` | The spectral analysis stage. |
| `v0.1.6` | Rhythm and loudness — every `AudioFrame` field populated. |
| `v0.1.7` | The FFmpeg decoder, `holocron-analyze` the offline harness, and the lock-free `TripleBuffer`. |
| `v0.1.8` | The spine — `SdlSink`, the GL 4.5 core window, and the debug facet. **It plays audio and it draws.** |
| `v0.1.9` | `WasapiSink` — the bit-perfect path, **verified on the hardware**. Tag deliberately held one release until exclusive mode had actually run. |
| `v0.1.10` | The analysis tap moved to the playback point (#53). **M1's spine is complete: what it draws is what you are hearing.** |
| `v0.1.11` | Tempo stops locking onto an octave (#46); CI gains BOM/mojibake and version-drift checks (#33, #38). |
| `v0.1.12` | Backlog cleared (#7, #5, #18, #30, #4, README) and **M2 begins: a crystal on screen, bound to the contract by name.** |
| `v0.1.13` | Hot reload (#74) and the vault (#77) — M2's authoring loop. A build script, provenance keys on the manifest (#10), `CONTRIBUTING.md` (#14), and a `.gitattributes` rule that named a directory which does not exist so matched nothing (#80). Plus a contention test that asserted the opposite of what another test already pinned (#81). |
| `v0.1.14` | **`--trim-ms` measured on the rack and found to be zero**, bracketed against ±40. `gatekeeper.toml` is read at last. `--calibrate` moves the trim with the arrow keys while the track plays. The licence rule moved off the render path onto the repository boundary. |
| `v0.1.15` | Backlog and chores. |
| `v0.1.16` | **Holocron is offered as a Plex cast target** — GDM discovery, the plex.tv PIN link flow, device registration and a published connection URI. Four things are needed to appear in a cast list and GDM is only the first (D-031). |
| `v0.2.0` | **M5 DONE — the milestone the project exists for.** Cast an album from Plexamp and it plays: bit-perfect, auto-advancing through the queue, with pause, skip both ways, `skipTo`, seeking by dragging the scrubber, a live progress bar, and the visuals coloured from the album art (D-032). The `--trim-ms` figure was re-measured at **−90**, superseding the zero at `v0.1.14`. (It moved again to **−30** on 2026-08-10 when the projector link changed from 4K 29 Hz 10-bit to 4K 60 Hz 8-bit; this row records what was true at `v0.2.0`.) |
| `v0.2.1` | Shuffle, "play next" through `refreshPlayQueue`, and skips while paused. |
| `v0.2.2` | The beat grid landed **on** the beat — 0.0 ms median, from a per-track error of up to 100 ms (#94). A control surface on the phone (D-034), text with no font dependency (D-035), and the `duel` crystal. |
| `v0.2.3` | **M3 begins.** The picture is drawn into a `GL_RGBA16F` layer and composited (D-036, 0.06 ms per frame at 4K), crystals crossfade when switched, the A/V trim and the beat instrument moved to the phone, and lyrics arrived for tracks that have timing (D-038). `duel` grew to six fighters in three planes. Two settings that had never worked were fixed — `vsync`/`gl_debug` (#141) and a reachable debug facet (#144). |
| **`v0.3.0`** | **M3 DONE — the second milestone finished.** All seven exit criteria, every figure measured on the rack. **Archives**, a saved facet stack, with opacity bindable to an `AudioFrame` field (`crystals/storm`). All seven blend modes; the last four read the destination. Auto-advance on the track or a timer. `[render] scale` decouples internal resolution. A final pass — grain (dithers a dark patch of `drift` from 208 to 288 distinct colours), vignette, safe-area mask, and **bloom**, which is what the `GL_RGBA16F` layers were chosen for and costs 70 µs at 4K. The facet interface is expressible across a C ABI, **checked by a compiler**: `AudioFrame` crosses, `TrackContext` does not. |
| **`v0.4.0`** | **M4 DONE — the third milestone finished.** MilkDrop presets through libprojectM 4.1.7, **neither linked nor shipped**: opened at runtime through its C API with 39 entry points resolved by name, so a machine without it runs one vault entry short and that path is compiled and exercised on every CI run (D-039). projectM is a vault entry and a layer source an archive can name beside a crystal (D-042). It renders into the back buffer and is blitted into its layer, because `projectm_opengl_render_frame` binds framebuffer 0 itself and no shipped version takes an FBO (D-040) — 0.19 ms at 4K. Audio comes from `AudioFrame::waveform`, not a second PCM tap, so it shares the clock with every crystal (D-041). Also fixes a `v0.3.0` bug: an archive opened at startup composited only its bottom layer, so `crystals/storm` had been drawing `drift` and not `duel` since it shipped (#166). |
| **`v0.4.1`** | **The owner drove the visuals.** `duel` reworked on his feedback across two passes: no necks (the head sits ON the shoulders, which broke every hand position near the face and needed fixing as a class), feet, thicker limbs, rear knees that bend forwards, **thirty moves as a parameter table** across boxing, karate, Muay Thai, taekwondo, capoeira and wrestling — including **four throws that pose BOTH fighters**, the only moves that do. **Reactive combat**: every beat has a landed/blocked/evaded outcome, so a block never appears against a fighter lying on the floor. A **spine joint**, overlapping action, and falls that bend rather than toppling. Strikes travel for two thirds of a beat and still land on it — they were not slow before, they were *discontinuous*, with the last 45 percent happening in one frame. 8.10 ms at 4K against 3.90, three-point slope. Plus: one delayed retry when Plex refuses a lyric body (#153); **genre and year, which cost nothing and were being thrown away** — `start()` already fills them from the container tags and `begin_track` cleared them, citing a comment that was wrong; and the pure naming layer for the on-disk art cache, with every Windows hazard measured on the rack rather than recalled. 383 → **409 tests**. |
| **`v0.4.2`** | **Overlay text you can actually read** (issue 179, D-043). The lyrics and the now-playing text were tinted with the raw `palette_accent` — chosen for contrast against the *primary*, which says nothing about a crystal, and the crystals tint from the same palette. **A bigger scrim cannot fix that**: behind 0.42 of black a blown-out crystal still leaves 0.58 luminance. So `readable_ink` brightens and then lifts to a luminance floor — `duel.frag` already had the brighten and it is not enough, because **brightness is not luminance** and a brightened pure blue is still 0.072 — and `OverlayFacet::draw_text` outlines the type by drawing the mask eight times in near-black. The lyric's hard-edged box is gone; it was the mechanism `scrim`'s own comment warns against. Also found: the card's gradient falls off as `pow(y, 1.6)`, so the **title** sat where it had faded to 0.07 while the **artist** line sat where it was strongest — the protection and the risk the wrong way round. 409 → **415 tests**. Reached `main` as a cherry-pick, because `development` had diverged past a clean merge. |
| **`v0.5.0`** | **M1 finished — the fourth milestone, and the oldest one still open.** Its last two criteria had sat untouched for ten sessions because neither blocked anything. A **golden file** for the headless analysis: 750 frames of a generated fixture, compared against `holocron-analyze`'s own CSV writer — which moved into `holocron/frame_csv.hpp` first, because a golden guarding a duplicate of the harness passes forever while the harness drifts. Array digests use a centroid rather than an argmax, since an argmax is an integer chosen by comparing floats and flips between MSVC and gcc; a third case moves `band_decay` 4% and **requires the comparison to reject it**, so a tolerance widened past usefulness goes red. And the audio callback's allocations **counted** rather than assumed, by replacing the global `operator new` — zero across every state of the ring, under a concurrent writer, and on a real device thread, confirmed to fail on a single `new int`. Also **M5 closed at six of six**: D-044 amends the art cache to in-memory, because the NAS answers a repeat sleeve in **1 ms** and already keeps on disk what the criterion was asking Holocron to copy. 415 → **423 tests**. |
| **`v0.5.1`** | **Per-uniform envelope overrides — M2's last unbuilt criterion.** A manifest binding may be a table: `u_wash = { bind = "spectral_centroid", attack = 0.05, decay = 1.5 }`, all four keys, with a bare string still meaning exactly `{ bind = "..." }` and keeping the zero-copy upload. **The step is one analysis hop, not one drawn frame** — the render thread skips and repeats analysis frames constantly, so a per-frame envelope would run at a rate set by the monitor and a nominal 0.4 s decay would really be 0.26 s at 144 Hz. `mode = "accumulate"` integrates into a phase in `[0,1)`, the only music-driven clock the format has. Three hazards closed that the design panel found and the designers did not: a **non-finite field value would have become permanent** where today it lasts one frame; **`nan` in a manifest passes a `< 0` test** and survives `std::max`; and **every track restarts at `frame_index` 0**, so the obvious gate never seeds and every enveloped uniform climbs out of zero at each track boundary. **The key is `bind`, not `source`** — README and `docs/audio-frame.md` had published `source` for a feature that did not exist, and were corrected. `crystals/pulse.toml` is the first real user, justified by measurement: raw fields reverse direction **37–61 times per 100 frames** against **8–11** for the analysis's own enveloped ones. 423 → **448 tests**. **All eight M2 criteria are now met and the milestone is still deliberately open** — the visual language is the owner's call, which is why this is a patch and not `v0.6.0`. |
| **`v0.5.2`** | **The colophon — M6’s about panel, and the milestone’s first criterion.** Holocron’s GPL-3 notice, then `THIRD-PARTY-NOTICES.md` flattened out of Markdown and paged, reachable from the phone, from **F1** and from **`holocron --notices`** — three routes because a licence notice with a single point of failure is not reliably available. **Building it found the file it displays had no copyright notice in it**: LGPL-2.1 §6 names *the copyright notice for the Library* as well as a reference to the licence, and `grep -ic copyright` returned zero. Six lines added verbatim from `licenses/`, and the notices are now **compiled into the binary**. One bug only a picture could find: `draw_text` sizes its outline `height/22`, right for one line of type and catastrophic for an 848-pixel page — the eight outline passes painted a second copy of the whole page 38 px away. Also `--overlay nowplaying,lyrics,colophon`, which closes a gap older than this work: **no screenshot in this project’s history had ever contained an overlay**. 448 → **463 tests**. M6 is **2 of 4**. |
| **`v0.6.0`** | **M2 finished — the fifth completed milestone**, authorised by the owner. Its code had been done since per-uniform envelope overrides landed hours earlier at `v0.5.1`, which shipped as a **patch on purpose**: every box was ticked and the milestone still was not finished, because what remained was the **visual language** and that was his judgement rather than a task. Also **D-045**, amending M6’s criterion 1 to say the phone IS the control surface — the sentence predated D-029 and D-034 and contradicted criterion 3, which was already ticked. M6 is **3 of 4**. Plus two defects: the control page **stopped claiming a crystal is running that is not** (`sync_showing` was read only by the tuning page, the exact lie D-034 is most careful about), and `kDuplicateUniform` removed as **unreachable** — toml++ rejects a repeated key at parse time, verified against a real duplicate manifest. 463 → **465 tests**. |
| **`v0.6.1`** | **The herald — M7, 3 of 3 built and deliberately not ticked.** Errands for the receiver when playback starts and stops, over eISCP on TCP 60128. **An errand is a URI**, so replacing eISCP with a Home Assistant webhook is an edit to a value rather than a change of shape — criterion 3 satisfied rather than claimed. Verified end to end against a loopback listener carrying byte-identical golden frames (`!1PWR01`, `!1SLI05`, `!1LMD01`) on three separate connections, because a receiver waking from standby re-initialises its network stack. **Two ways this could have killed the player, both closed**: `MSG_NOSIGNAL` on every send — this is the first stream socket the project owns and SIGPIPE terminates by default — and `catch(...)` round the worker. The edge is latched over 2.5 s because `start()` calls `stop()` first, so a bare edge fires once per *track*. **Nothing is confirmed against the receiver, which has no network cable in it.** Also **D-046**: shaders are authored at `#version 300 es` and compile unchanged on both platforms, settling M8’s stated unknown — and the finding that ~41 DSA call sites, not the shaders, are M8’s real render work. 478 → **492 tests**. |
| **`v0.7.0`** | **M7 finished — the sixth completed milestone.** The receiver went on the network and the herald drove it: ONKYO TX-RZ720, `SLI11 → SLI05` and `LMD80 → LMD01` read back from fresh connections, and the full sequence from cold — `PWR00` to standby, a query answered *while asleep*, `PWR01` waking it, and `wait://4000` then `SLI05` **surviving the wake**. That last step is the one that matters: "three connections, not one" was designed against a claim about a receiver re-initialising its network stack that had never been tested. **The unit was found in `LMD80`, Dolby PLII Movie** — M7's own premise observed rather than assumed. Input codes come from `NRIQSTN`'s `<selectorlist>`, never a published table, which is how the Shield was found to be on STRM BOX. Two bugs: **one unplayable track permanently stalled an album** (`session.stop()` makes `active()` false and `track_ended` requires it, so the recovery branch made its own retry unreachable — `QueueWalk` now holds the intent across the stop, and the same distinction fixed the herald's predicate, which would otherwise have powered the receiver down between two tracks of the same album); and **the render loop drew frames the history had reported as lapped** (`FrameHistory::select` copies before it verifies and `select_frame` returned `void`, so `LastGood<T>` makes the write target and the draw target different objects). Also **D-047**: `GL_RGBA16F` is colour-renderable *and required-renderable* in ES 3.2 core, read from the spec table after two heuristics over extracted text gave confident wrong answers, and measured on two real ES drivers through ANGLE. 492 → **504 tests**. |
| **`v0.8.0`** | **M6 finished — the seventh completed milestone, and only M8 remains.** Its last criterion was a judgement rather than a task, and the owner closed it **on the projector**: the card, the lyric line and the colophon's seven pages all read from the couch. **The first time anything from `v0.3.0` through `v0.7.0` had been seen in the room it was built for.** Three things had to be fixed before the question could honestly be asked, and all three were silent: **there was no fullscreen mode at all**; the desktop was **1920×1080 upscaled to a 4K signal**, which three sources described differently and only SDL described correctly; and the link was at **29 Hz** to carry RGB 10-bit that the 8-bit renderer never produces. The window now prints its logical size, pixel size and density on open, because those failures are indistinguishable from each other — and from a correct run — without the numbers. Also: **every shader converted to GLSL ES 3.00** (#215), which corrected D-046 twice over — "zero precision qualifiers anywhere" had been recorded as evidence the bodies were *already ES-clean* when the ES fragment language has no default precision for float at all, and separately `sampler2D` defaults to **lowp**, which would silently have clamped the float layers the compositor samples. **The Shield measured over ADB**: ES 3.2, `GL_EXT_color_buffer_float` present, no DSA under either name. Four live `[render]` keys documented for the first time, so following the example config could finally turn bloom on. 504 tests, and the release ran a full track at 4K 60 Hz with **zero GL errors** on the freshly converted shaders. **Current.** |

The original intent, kept for the record and no longer a prediction — see the note
above:

| Tag | Was to mean |
|---|---|
| `v0.2.0` | M1, spine and audio |
| `v0.3.0` | M2, crystals |
| `v0.4.0` | M3, compositor |
| `v0.5.0` | M4, projectM |
| `v0.6.0` | M5, Plex |
| `v0.7.0` | M6, on-screen UI |
| `v0.8.0` | M7, eISCP |
| `v1.0.0` | It plays music and draws the visuals, on the real hardware, in the theater |

While the major version is 0, the `AudioFrame` contract may still change — though
the intent from `v0.1.0` onward is that it does not, and that fields are only ever
added. See [[Decision-Log]].

---

## Where things live

| | |
|---|---|
| **README** | Front door. What the project is, current status. |
| **`docs/`** | Normative specs that must version *with* the code — the contract, and later `cutting-crystals.md`. |
| **Wiki** | Living project material that should not version with the code: this page, the time log, decisions, context. |
| **Issues** | Anything that needs doing or deciding. |
