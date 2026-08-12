How this project is run. Four standing rules, set 2026-08-01, and a fifth added
2026-08-12 when the Shield stopped being a future target and became a second
destination that ships.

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
| `v0.2.0` | **M5 DONE — the milestone the project exists for.** Cast an album from Plexamp and it plays: bit-perfect, auto-advancing through the queue, pause, skip both ways, `skipTo`, seeking, a live progress bar, and visuals coloured from the album art (D-032). `--trim-ms` was re-measured at **−90** here, superseding the zero at `v0.1.14`; it moved again to **−30** on 2026-08-10 when the projector link changed to 4K 60 Hz 8-bit (this row records what was true at `v0.2.0`). |
| `v0.2.1` | Shuffle, "play next" through `refreshPlayQueue`, and skips while paused. |
| `v0.2.2` | The beat grid landed **on** the beat — 0.0 ms median, from a per-track error of up to 100 ms (#94). A control surface on the phone (D-034), text with no font dependency (D-035), and the `duel` crystal. |
| `v0.2.3` | **M3 begins.** The picture is drawn into a `GL_RGBA16F` layer and composited (D-036), crystals crossfade when switched, the A/V trim and beat instrument moved to the phone, and lyrics arrived for tracks with timing (D-038). Two settings that had never worked were fixed: `vsync`/`gl_debug` (#141) and a reachable debug facet (#144). |
| **`v0.3.0`** | **M3 DONE — the second milestone finished.** All seven exit criteria met. Archives (saved facet stacks), all seven blend modes, auto-advance, `[render] scale`, and a final pass with grain, vignette, safe-area mask and bloom. The facet C ABI is checked by a compiler: `AudioFrame` crosses, `TrackContext` does not. |
| **`v0.4.0`** | **M4 DONE — the third milestone finished.** MilkDrop presets via libprojectM 4.1.7, opened at runtime through its C API and never linked or shipped (D-039). projectM is a vault entry and an archive layer source (D-042); it renders into the back buffer and is blitted into its layer, since no shipped version takes an FBO (D-040). Audio comes from `AudioFrame::waveform`, not a second PCM tap, so it shares the clock with every crystal (D-041). Also fixes a `v0.3.0` bug where an archive's bottom layer was the only one composited (#166). |
| **`v0.4.1`** | **The owner drove the visuals.** `duel` reworked on his feedback (#127) across two passes: no necks, thicker limbs, rear knees that bend correctly, and **thirty moves as a parameter table** across six martial arts, including four throws that pose both fighters. **Reactive combat** — every beat has a landed/blocked/evaded outcome tied to what actually happened. Also: a delayed retry when Plex refuses a lyric body (#153); genre and year restored (they cost nothing and were being thrown away); and the naming layer for the on-disk art cache. 383 → **409 tests**. |
| **`v0.4.2`** | **Overlay text you can actually read** (#179, D-043). Lyrics and now-playing text were tinted from `palette_accent`, chosen for contrast against the *primary* rather than against a crystal — text and background were often the same hue, and a bigger scrim could not fix it. `readable_ink` now brightens and then lifts to a luminance floor (brightness is not luminance), and `OverlayFacet::draw_text` outlines type by drawing the mask eight times in near-black. Also fixed: the card's gradient falls off as `pow(y, 1.6)`, so the title and artist lines had their protection and risk reversed. 409 → **415 tests**. |
| **`v0.5.0`** | **M1 finished — the fourth milestone, and the oldest one still open.** Its last two criteria had sat untouched for ten sessions. A **golden file** compares 750 frames of a generated fixture against `holocron-analyze`'s own CSV writer, so the golden guards the harness's real output rather than a copy of it. The audio callback's allocations are **counted, not assumed**, by replacing the global `operator new` — zero across every ring state, under a concurrent writer, and on a real device thread. Also **M5 closed at six of six**: D-044 amends the art cache to in-memory, since the NAS answers a repeat sleeve in **1 ms**. 415 → **423 tests**. |
| **`v0.5.1`** | **Per-uniform envelope overrides — M2's last unbuilt criterion.** A manifest binding may be a table (`u_wash = { bind = "spectral_centroid", attack = 0.05, decay = 1.5 }`); `mode = "accumulate"` integrates into a phase in `[0,1)`, the only music-driven clock the format has. **The key is `bind`, not `source`** — earlier docs had published the wrong name. `crystals/pulse.toml` is the first user, justified by measurement: raw fields reverse direction far more often than the analysis's own enveloped ones. 423 → **448 tests**. **All eight M2 criteria are now met, but the milestone stays deliberately open** — the visual language is the owner's call, which is why this shipped as a patch and not `v0.6.0`. |
| **`v0.5.2`** | **The colophon — M6's about panel, and its first criterion.** Holocron's GPL-3 notice plus `THIRD-PARTY-NOTICES.md`, reachable from the phone, from **F1**, and from **`holocron --notices`** — three routes, since a licence notice with one point of failure is not reliably available. Building it found the displayed file itself had no copyright notice; now added, and the notices are compiled into the binary. 448 → **463 tests**. M6 is **2 of 4**. |
| **`v0.6.0`** | **M2 finished — the fifth completed milestone**, authorised by the owner. Its code was done as of `v0.5.1`, which shipped as a patch on purpose: every criterion was ticked but the visual language — his judgement — was not yet settled. Also **D-045**, amending M6's criterion 1 to say the phone IS the control surface. M6 is **3 of 4**. 463 → **465 tests**. |
| **`v0.6.1`** | **The herald — M7, 3 of 3 built and deliberately not ticked.** Errands for the receiver on playback start/stop, over eISCP on TCP 60128. **An errand is a URI**, so replacing eISCP with a webhook is an edit to a value rather than a change of shape. Verified against a loopback listener across three separate connections, since a receiver waking from standby re-initialises its network stack. Also **D-046**: shaders compile unchanged at `#version 300 es` on both platforms. **Nothing yet confirmed against the real receiver.** 478 → **492 tests**. |
| **`v0.7.0`** | **M7 finished — the sixth completed milestone.** The receiver went on the network and the herald drove it, confirmed end to end including a power-on that survives the receiver's post-wake re-initialisation. **The unit was found in `LMD80`, Dolby PLII Movie** — M7's own premise, observed. Two bugs fixed: one unplayable track could permanently stall an album, and the render loop could draw a frame `FrameHistory` had already reported as lapped. Also **D-047**: `GL_RGBA16F` is required-renderable in ES 3.2 core, confirmed on two real ES drivers. 492 → **504 tests**. |
| **`v0.8.0`** | **M6 finished — the seventh completed milestone, and only M8 remains.** Its last criterion was a judgement, closed by the owner **on the projector** — the first time anything from `v0.3.0` through `v0.7.0` had been seen in the room it was built for. Three things had been silently wrong: no fullscreen mode at all, the desktop upscaled 1920×1080 to a 4K signal, and the link at 29 Hz to carry 10-bit the renderer never produces. Also every shader converted to GLSL ES 3.00 (#215), correcting D-046. 504 tests, zero GL errors on the freshly converted shaders. |

*This table has not been extended past `v0.8.0`. Tags through `v0.9.1` exist —
M8's Android platform, packaging and provisioning work — and are not yet
summarised here; see `CLAUDE.md`'s M8 status and the [[Decision-Log]] for what
shipped in them.*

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

## 5. There are two destinations and both are first-class

**The theater PC and the theater Shield.** Added 2026-08-12 on the owner's
instruction, alongside [[Decision-Log|D-066]], which is the measurement that
makes it necessary.

The Shield is **not** the PC's successor and will never catch it: 20× the memory
bandwidth, a ROM that caps the framebuffer at 1080p, and an audio policy that
resamples everything to 48 kHz 16-bit. It is a **second tier with its own
envelope**, permanently.

| | the PC | the Shield |
|---|---|---|
| what it is | the reference | the convenience tier |
| resolution | 4K | 1080p, upscaled by Tegra |
| crystals | all of them, with headroom | the cheap ones only |
| audio | bit-perfect, verified | 48 kHz 16-bit, by device policy |
| costs | a PC powered on | ~10 W, silent, instant |

- **Every change is considered against both.** A change that only makes sense on
  one destination is fine — say which, and say why, in the commit. A change that
  was only *thought about* on one is the failure this rule exists to stop.
- **"It works" means it works on the box it is for.** A crystal at 60 fps on the
  rack is not verified for the Shield until it has a frame time from the Shield.
- **Every version and milestone release publishes for both and deploys to both** —
  a Windows build and an APK on the GitHub release for the tag, and actually
  installed on both boxes before the release is called done.

**This rule is currently ahead of the machinery, deliberately.** CI cross-compiles
every translation unit for Android and nothing more, and no release has ever
carried an artifact for *either* destination. Closing that is
[#293](https://github.com/roguen/holocron/issues/293).

---

## Where things live

| | |
|---|---|
| **README** | Front door. What the project is, current status. |
| **`docs/`** | Normative specs that must version *with* the code — the contract, and later `cutting-crystals.md`. |
| **Wiki** | Living project material that should not version with the code: this page, the time log, decisions, context. |
| **Issues** | Anything that needs doing or deciding. |
