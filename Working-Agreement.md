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

**Milestones:** M1 through M8, matching the roadmap. All eight are closed, so a
new issue normally carries none — the project is past construction and into
refinement, and hanging fresh work on a finished milestone would make the
milestone's own record untrue.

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

**What is enforced:** pull request required, the required checks green and up to
date, linear history, no force-push, no branch deletion, and `enforce_admins: true`
— so it binds the owner as well. That last setting is the point. Protection that
an admin can walk around is documentation, not protection.

The required set is four: **Contract headers compile**, **Repo hygiene (case +
line endings)**, **Build and test (Windows)** and **Build and test (Linux)**. A
fifth job, the Android cross-compile, runs on every PR and is deliberately not
required — it proves every translation unit still builds for `aarch64`, which is
worth knowing and is not worth blocking a documentation change on.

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
| **major** — `1.0.0` | Was reserved for the first build that plays music and renders end to end, and not tied to finishing any particular milestone. **Taken 2026-08-12.** |

**`1.0.0` was taken on the criterion, against the count, and that is the rule
working as written.** By the milestone count M8 was the eighth finished milestone
and `v0.10.0` was due; by the criterion the condition had been satisfied and the
number was overdue. The owner's call, and the criterion is the older and more
specific of the two.

What settled it was the same build doing the whole job on **both** destinations —
the rack and the Shield, each cast to from Plexamp on the phone, each playing and
drawing. Note what it does not claim: not that the issue list is empty, and not
that nothing is left to refine.

**The mapping below was written assuming the milestones would be completed in
order, and they were not.** M5 was taken first on purpose (D-029), so the
`v0.6.0 = M5` row would have published a version implying M2, M3 and M4 were done.
The rule the owner settled on 2026-08-08 is that the minor number is a *count*: the
first milestone finished is `v0.2.0` whichever one it is, the second `v0.3.0`, and
so on. The rows below are kept as the original intent and are no longer a
prediction.

Mapping to the roadmap:

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.rack@2026-08-04 -->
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

<!-- measured: trim_ms.rack -->
<!-- measured: trim_ms.shield -->
<!-- measured: artwork_png.count -->
<!-- measured: artwork_png.rate -->
| `v0.8.1` | **The vault is read while the player runs** (#214). `scan_vault` had run once at startup, so a crystal that did not exist then could not be reached without a restart — which on a machine you cast to from another room is the whole cost. Copy in a `.frag` and a `.toml` and they appear in about three seconds. Deletions count too, including of the crystal on screen, which keeps drawing and says so. |
| `v0.8.2` | **The DSA port** (D-051) — direct state access does not exist in OpenGL ES at any version. 43 call sites, and **one** bind-based path rather than two behind an `#ifdef`: bind-based GL is legal on 4.5, so the same code runs on the rack, in CI and on the Shield. A second path would be exercised only by a build that did not exist yet, and this project already has the rule from `--no-compositor`. Also an archive layer that can smooth its own binding. |
| `v0.8.3` | **The phone's volume slider drives the receiver** (#126), raised when the owner reached for it mid-cast and nothing happened. Volume is never applied in software — that would end bit-perfect output — so it goes to the amplifier, which attenuates downstream of everything Holocron touches. `on_volume` is the **only template in the config**, and `volume_max` is required with no default, because a pass-through sends `MVL64` — full output — at the top of the slider. |
| `v0.8.4` | **M8's platform layer, and the analysis spine runs on the Shield.** The whole tree configures, builds and links for `arm64-android` — 56 targets, both executables — and `holocron-analyze` ran there over ADB: against the same generated tone as the Windows build, 21,802 of 21,996 CSV cells bit-identical, 182 inside the golden file's own tolerance, and all 12 exceedances differing by exactly one printed ULP. **The audio sink needed no code** and the framing question had a wrong premise (D-053). `scripts/android-check.sh` cross-compiles every TU under the project's own `-Werror` set (D-054). |
| `v0.8.5` | **Holocron runs on the Shield.** A crystal on screen and the licence panel legible — the first time this project drew anything on the machine M8 exists for. An ES 3.2 context on Tegra, the `RGBA16F` float layers D-047 had only ever measured on ANGLE, a GLSL ES 3.00 crystal compiled by NVIDIA's own compiler, the vault, the final pass and hot reload. Packaging is D-056. |
| `v0.8.6` | **FFmpeg TLS on Android** (#239) — `CONFIG_HTTPS_PROTOCOL` was 0 for `arm64-android` against 1 for Windows, because vcpkg gates schannel on Windows and disables OpenSSL everywhere else. FFmpeg is what opens the Plex stream, so a cast would have played silence. Fixed with a platform expression on the feature, so Windows resolves to exactly the set it already had. Also the account path made portable (#241). |
| `v0.8.7` | **The machine identifier is remembered** (#248, D-057). `device_from(cfg)` was called twice per launch and generated a **different** UUID each time with no identifier in the config — so the identifier announced over GDM was not the one reported to the server, which presents as the device appearing in the cast list and vanishing a second later. |
| `v0.8.8` | **The Companion port binds honestly, says why when it cannot, and moves** (#247). The filed diagnosis named Plex Media Server and was wrong: it is `com.plexapp.android`, the Plex **player** app, confirmed by uid out of `/proc/net/tcp6`. On a Shield with that app installed Holocron cannot reliably have 32500 at all, so the port moves and is announced — safe because clients use what is announced, and necessary because on Android the control page is the only control surface there is. |
| `v0.9.0` | **The Android app can be provisioned** (#242). Backgrounding no longer stops the music being controllable, GDM takes a `MulticastLock`, the vault ships in the APK and unpacks itself on first run, and four argv-only switches got config keys. **A minor with no milestone finished, and the one deliberate exception to the rule above** — taken because this was the last body of enabling work in M8, with the correction noted as cheap if the reading was wrong. |
| `v0.9.1` | **The first cast from Plexamp, and the three things it broke.** Every cast before this was a synthetic `playMedia` posted from the rack. Handing over a queue Plexamp **already owns** sends `containerKey=/playQueues/N` and no `createPlayQueue` after it; the handler ignored the containerKey, so the player had a song and no queue — wrong track, an empty timeline the phone polled 339 times, and `0 of 0 in the queue`. One missing call, three symptoms (#280). Where playback starts now lives in one tested function, because it has been wrong twice in opposite directions. |
| `v0.9.2` | **The trim becomes measurable on the Shield** (#294, #295), both found by the owner on the projector trying to do the one thing M8 was still waiting for. `instruments/sync` was not on the device the measurement is about, and the tuning page then discarded every value swept on it — an evening of calibration lost at the next restart. Also the two destinations stop sharing a name. |
| **`v1.0.8`** | **A cast to a backgrounded player brings the picture back** (#382). Found by the owner on the Shield while looking at `crystals/geiss`: the music played and the **Android TV launcher stayed on screen**. The Activity was PAUSED -- `mCurrentFocus` named the launcher while `mLastPausedActivity` named `HolocronActivity` -- and GL lives below the render loop's visibility split, so nothing drew. **#333 does not cover this and that is why it survived two releases of cold-cast work**: that path handles NO Activity at all, and here one already exists, so the Service never sees the cast because the player took the sockets when it started. One keypress reproduces it -- launch, HOME, cast. **#242 deliberately stays**: backgrounding still keeps the music playing and the player controllable, which is right for HOME and wrong for a CAST, because a cast is a request to SHOW something. The rule is **one ask per background episode**, re-armed only when the picture is really back -- `launch_player()` returning `kStarted` means Android ACCEPTED the intent, which with the `SYSTEM_ALERT_WINDOW` appop off is exactly what a refusal looks like (D-077). **The test then found a defect in the obvious implementation**, which is the part worth keeping: the rule began as two atomics and looked correct, and the contention test failed about HALF THE TIME because `observe_picture(true)` stored the flag and THEN cleared the latch, so a handler could read still-down and exchange after the clear. One atomic moved only by compare-exchange fixed it -- 25 of 25 green against roughly half before. Verified on the device against the PUBLISHED APK, not only a local build. |
| **`v1.0.7`** | **A crystal can sample the frame it drew last.** `docs/cutting-crystals.md` opened its *what a crystal cannot do yet* list with "No feedback, and no history ... the single biggest limit versus the MilkDrop lineage", and named it correctly as a **compositor** concern rather than a crystal-format one. `feedback = true` in a manifest now gives the shader `u_feedback` and `u_has_feedback` (#373, **D-079**). Ping-pong rather than a blit, because a history target would cost a full-screen copy per feedback layer per frame and this costs a pointer swap; allocated only when asked, because a second 4K RGBA16F surface is 66 MB. **It started as "add geiss to the vault", and the interesting part is what answering that exposed**: there is nothing of Geiss's to leverage — one repository, thirteen forks, none of them a port — and the shipped engine is a **runtime x86 code generator** that pastes hand-written MMX fragments together and patches the jump targets, 32-bit only, so it can neither load into x64 Holocron nor execute on aarch64. But he documented the algorithm, and every hard thing in that repository exists to make one bilinear sample fast on a Pentium. **The request was never for a port — it was for the previous frame.** `crystals/geiss` is clean-room from his description. Also **#374**: `Contract headers compile`, a 20-second job, ran six hours inside a stalled `apt-get` and was killed by GitHub's own default because nothing in the workflow had a timeout — every job now has one, and the apt retry's worst case and the job cap were made to agree rather than picked independently. And **#288's first half**: the Shield's vault no longer carries `storm`, excluded in the thing that builds the Android artifact because the vault is one directory and the two destinations are not. **Said plainly: `geiss` has no Shield frame time**, and it does not draw a waveform — a manifest binds scalar fields, so the figure is driven by the bands and the thing being warped is a stand-in. |
| **`v1.0.6`** | **The lyrics come off the screen once they have been sung.** The owner's own request from the projector (#296, first half). A line was drawn until the next one replaced it, so the last line of a verse sat there through the instrumental after it; it now clears after **2.5x that track's median line gap**, clamped to 3-12 s -- per track, because the medians run 3.0 s to 7.3 s and one constant is late on the fast songs and cuts a phrase on the slow ones. Measured: the rule fires on 15 gaps across the corpus, **none of which the LRC had already marked as instrumental**, removing a median of 10.1 s of stale line each -- about **47 seconds per track**. **There is no server-side answer to this** and the obvious place to look has something that looks exactly like one: Plex picks the lyric document off the `Accept` header, and the XML form's `endOffset` is not a line's end but the next line's start restated, on every line measured (**D-078**). **#296's second half is answered and deliberately NOT built** -- not one line in the measured corpus carries per-word timing, and every lrc stream in the library sample comes from a single provider, so there is nothing to render and interpolating is what the issue itself judged might be worse than nothing. Also **`--lyrics PATH`**, because `song` was assigned in exactly one place and the lyric overlay could not be looked at without casting from a phone -- the same blind spot `--art PATH` closed for album art. And **#366**: `close_run_log` left `run_log_path()` naming a closed file, which made the whole-binary test run fail 1-2 of 637 at random while `ctest` never saw it. |
| **`v1.0.5`** | **Cast to a dark, closed theater and it comes to life.** The last step of the cold case: a cast arriving with nothing on screen is parked, the box woken, the player started, and the command collected and played. **Confirmed on a real Plexamp cast from a rebooted, sleeping Shield — music, picture, a moving progress bar and the phone's volume driving the receiver, on the FIRST cast.** #333 and #338 both closed. It costs one thing per device: **"Display over other apps" must be on**, because Android refuses background activity starts and a foreground service is not an exemption — measured both ways, and with it off the failure takes the worst shape available, the theater lighting up with nothing playing (**D-077**). **The first real cast immediately found #361**: the service served the Companion port for the whole ~27 s startup while never reporting a timeline, so the controller was told nothing was playing and dropped the session — the music played and the phone never followed it. Now `buffering`, which is true where `playing` would leave the position at zero for half a minute. The same cast found a second defect: a queue arriving 25 ms after a `playMedia` ate the offset and the paused flag, which exist only on the play command (third time that shape has bitten — #115, #280). Also **PNG album art decodes** including indexed PNG (#116), and **CI attached both artifacts by itself for the first time in three tags** — the release step had broken at `v1.0.3` and `v1.0.4` for different reasons each time. |
| **`v1.0.4`** | **The theater is there when Holocron is not.** Plex discovery and the Companion port moved into an Android service with a lifecycle independent of the Activity, so closing the app no longer takes the box off the network and a reboot brings it back on its own. Confirmed both ways on the real Shield: the run log carries the BACK handoff with no gap and no port change (`the Service gave the sockets up` → player binds → `service: took the sockets back on companion tcp 32550`), and a reboot with nothing touched afterwards left the launcher in focus, **zero** `SDLThread`, and the port answering. **Ownership is the load-bearing part** — two components in one process can both bind, and the loser does not fail, it *moves* (#247), which would announce a port about to stop answering. One owner at a time, and the player always wins. **Force-stop is permanently out of scope** (**D-076**, measured: no pid, no `ServiceRecord`, dead port after 25 s). The cast handoff — a cast arriving with nothing on screen starting playback by itself — is **not** built, and #333 stays open for it. |
<!-- measured: palette_black.before -->
<!-- measured: palette_black.after -->
| **`v1.0.3`** | **Album colours that are not black, and a theater that turns itself on.** `extract_palette`'s lightness weighting had a floor that acted as a share of the vote rather than a guard, so a black surround needed to be only about **2.2×** more populous than the subject to be called the record's colour. Measured over eighteen real covers: the primary came back below 0.05 relative luminance on **12 of 18** — including *Abbey Road* — and now on **4 of 18**, which are records that really are almost entirely dark (**D-074**). A cast to a sleeping Shield now wakes the display; the part worth knowing is that the wake **cannot** be called from the render thread, which SDL parks while the Activity is paused (**D-075**). The run log can also finally say what *played* — the playback lines were `printf`, so on the one box with no terminal they reached a ring buffer and the durable file was silent on the only question that mattered. |
| **`v1.0.2`** | **Album art that survives a PNG, and the first release CI built.** Plex's photo transcoder does **not** transcode — it resizes and hands back the source format, labelled `image/jpeg` either way — so a PNG cover arrived undecodable and took the album's palette with it, on **157 of 2,450** covers measured across a real library — **6.4%**, and 28.2% of its AudioBooks section. Fixed by one URL parameter, `&format=jpeg`, **not zlib**; the filed cause was wrong twice over. CI now builds and signs both artifacts and **fails the job** on a debug-CRT import, which is what `v1.0.0`'s Windows zip shipped. Issue 281 split into 333 and 334 once one of its two faults was diagnosed: launching with the Shield's display off never starts the native side, and recovers when the display comes on. **D-073** — a packaging job must be rehearsed **twice**, because the second run is the first with a warm cache and a release is always a warm-cache run. |
| **`v1.0.1`** | **The volume slider tells the truth, on both destinations.** Issue 312 was a **units mismatch, not a range bug** — `volume_max` is in the receiver's protocol units, which on this unit are **double** the front-panel number, so a ceiling of 40 topped out at a displayed 20. The phone always sent the full 0..100 (**D-068**). The validator carried the same error and refused any legal ceiling above 100, which removed the slider from the phone rather than clamping it. And casting used to drive the receiver to the ceiling before anyone touched anything, because the timeline asserted `volume="100"`; the herald now **asks** — the first time it has ever read a reply (#319). Volume forwarding reached the **Shield**, which had none, which needed the first APK built from this machine's own NDK. **D-069**: presets are the owner's to supply, never ours to ship. Also the first release artifacts checked *before* publication — the Windows zip had always been a **Debug** build importing the non-redistributable debug CRT, and the APK carried no licence text at all. |
| **`v1.0.0`** | **M8 finished — the eighth and last milestone — and the major taken on the criterion rather than the count.** `trim_ms` measured on the Shield's own chain at **+260 ms** against the rack's −30: it does not port and it changes sign, because `played_us` comes from SDL's frame counter, which sits above AudioFlinger's own buffering (#278). The same build then played and drew on both destinations, each cast to from Plexamp on the phone. |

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

**This rule is still ahead of the machinery, deliberately — but less so than it
was.** The `v1.0.0` release carries both artifacts, `holocron-1.0.0-windows-x64.zip`
and `holocron-1.0.0-arm64-android.apk`, and both are installed on their boxes.
**They were built by hand.** CI cross-compiles every translation unit for Android
and nothing more — it does not link, package or run — and `scripts/android-apk.sh`
is what makes the APK. Closing that is
[#293](https://github.com/roguen/holocron/issues/293).

It was also missed once, which is why this is worth a paragraph rather than a
clause: the first pass at `v1.0.0` produced the tag with **no GitHub release at
all**. Check the release, not the tag.

---

## Where things live

| | |
|---|---|
| **README** | Front door. What the project is, current status. |
| **`docs/`** | Normative specs that must version *with* the code — the contract, and later `cutting-crystals.md`. |
| **Wiki** | Living project material that should not version with the code: this page, the time log, decisions, context. |
| **Issues** | Anything that needs doing or deciding. |
