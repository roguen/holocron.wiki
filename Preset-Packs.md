> **Scope.** MilkDrop preset rendering is **M4**, via libprojectM 4.x. Nothing here is
> implemented — the repository is pre-M1 and has no build system. This page exists
> because the licensing reasoning behind "presets are not vendored" is already encoded in
> `.gitignore` and the README, and because the same reasoning runs in the *opposite*
> direction for first-party crystals, which is easy to miss until a vault has fifty of
> them in it.

---

## Presets are not crystals

Two visualization formats will coexist in Holocron, and keeping them straight is the
whole basis of this page.

| | **Crystal** | **MilkDrop preset** |
|---|---|---|
| What it is | a `.frag` GLSL shader plus a `.toml` manifest | a `.milk` file of equations and shader code |
| Who wrote it | us | hundreds of other people, over twenty-odd years |
| Rendered by | Holocron's own compositor (M2/M3) | libprojectM 4.x, driven as a facet source (M4) |
| Lives where | `vault/`, **committed** to this repository | wherever the user keeps it, **never committed** |
| Found how | the vault path | a path in `gatekeeper.toml` |
| Licence | GPL-3.0-or-later, same as the project | someone else's, usually unstated |

The vault is first-party source and is as much the product of this project as the engine
is. The preset packs are somebody else's work that Holocron can *play*. Those are
different legal situations and they get different treatment on disk.

---

## Why the packs are not vendored

### "No licence" does not mean "free to redistribute". It means all rights reserved.

This is the part that is easy to get backwards. Copyright attaches automatically when a
work is created; nothing has to be claimed, registered, or marked. A file with no licence
statement is therefore not public domain and not permissively licensed — it is **all
rights reserved by its author**, and redistributing it requires that author's permission.

Now apply that to a MilkDrop pack:

- A large pack runs to **tens of thousands of `.milk` files**.
- They are the work of **hundreds of authors**, most identified only by a handle.
- The great majority carry **no licence statement of any kind**.
- Provenance is frequently a *chain*, not a single author — the community's culture was
  remixing, so a preset's name often encodes several people's contributions, and getting
  permission would mean getting it from all of them.
- Many of those authors were last active fifteen or twenty years ago and are not
  practically reachable.

There is no procedure that turns that into a redistributable bundle. It is not that
permission has been refused; it is that permission was never given and cannot now be
obtained at that scale. So the packs stay out of the repository.

### It is not about size

Worth being explicit, because "40,000 files" sounds like the objection. It is not.
`.milk` files are small text files, git handles text well, and the total is unremarkable
by the standards of things people commit. If the licensing were clean, the size would be
a non-issue.

**The reason is licensing, and only licensing.**

### It would also muddy Holocron's own licence

The repository's `LICENSE` says GPL-3.0-or-later, and that statement is about the work in
the repository. Dropping thousands of third-party files with unknown terms into a
GPL-3.0-or-later tree implicitly presents them as being under those terms, which they are
not and cannot be made to be by us. That misrepresents other people's work and it makes
the project's own licence statement untrue. Keeping the tree first-party is what keeps
`LICENSE` an accurate description of what is in it.

---

## What you may do with a pack you obtained yourself

None of the above restricts the person running Holocron. The constraint is on
**redistribution by this project**, not on use.

If you have a preset pack on your own machine — downloaded, installed by your distro,
copied out of an old Winamp install — pointing Holocron at it and enjoying it is entirely
normal use of files you already have. That is the intended workflow and the only one M4
will support.

Two things not to do: do not commit a pack into a fork of this repository and push it,
and do not ship a Holocron build with a pack bundled inside it. Both are redistribution
and both land you exactly where this page starts.

---

## Where to get packs

Deliberately no download links here. Preset-pack hosting has moved repeatedly over two
decades, links rot, and a stale URL in a wiki is worse than no URL. Places to look, in
rough order of how likely they are to still be maintained:

- **Your distribution's package repository.** Several distributions package projectM and
  ship a base preset set with it — check what a `projectm` or `projectm-presets` package
  installs, and where it puts it. This is the lowest-effort starting point on Linux, and
  the set is small but immediately usable.
- **The libprojectM project's own releases and documentation.** The upstream project
  distributes a preset set and documents where it expects presets to live; that
  documentation is the authoritative answer to both "what format does this version read"
  and "where does it look by default".
- **An existing MilkDrop or Winamp installation.** MilkDrop shipped with its own bundled
  presets. If you have an old install, its preset directory is a legitimate source for
  your own use.
- **The community's large curated compilations.** These circulate under names that have
  been stable for years and are easy to find with a search; they are the packs everyone
  actually means when they say "the preset pack". They are also the ones with the worst
  provenance, which is the whole subject of this page — fine to run, not fine to
  redistribute.
- **Web archives**, for anything whose original host has disappeared.

Whichever you use, note two practical things: check whether the pack ships a licence or
readme (a minority do, and it is worth knowing when it happens), and check which preset
format versions your libprojectM build actually supports before concluding a pack is
broken.

---

## Pointing `gatekeeper.toml` at a pack

**Not implemented, and the key names are not settled.** There is no config loader until
M1 and no preset consumer until M4; `gatekeeper.toml` does not yet exist in any form, and
neither does the redacted `gatekeeper.example.toml` template that will document it. The
sketch below is an illustration of the intended shape, not a spec — treat the exact
spelling as open until M4 fixes it.

```toml
# gatekeeper.toml — sketch, M4. Key names not final.
[projectm]
enabled     = true
preset_path = "/home/you/presets/milkdrop"   # your copy, outside the repo
```

The one thing that is settled is the *shape* of the arrangement: **the path points
outside the repository.** Somewhere in your home directory, or `/srv`, or a NAS mount —
anywhere that is not a working copy of Holocron. Everything on this page gets easier if
the packs are simply never inside the tree in the first place.

Behaviour worth deciding deliberately when M4 lands, all of it currently unwritten:

- **Recursive scan or single directory.** Real packs are nested several levels deep.
- **A preset that fails to load must be skipped, not fatal.** In a pack of thousands,
  some will not compile on any given libprojectM build and GPU. One bad file must not
  take down the app or empty the playlist.
- **Bind the C API.** The README already commits to this for licence reasons —
  libprojectM is LGPL-2.1 and is linked dynamically, with `projectM.h` and `playlist.h`
  as the binding surface, so that the LGPL boundary stays at the shared library. Preset
  enumeration and ordering come from the playlist API rather than being hand-rolled over
  the filesystem.
- **Confirm the exact SPDX identifier on the shipped `COPYING`** — LGPL-2.1-**only**
  versus LGPL-2.1-**or-later** matters when combined with a GPL-3.0 work, because only
  the "or later" form upgrades cleanly into the GPL-3 family. Record it when the
  dependency actually lands.

---

## The repository actively defends against a stray `git add -A`

The policy is not just documentation. `.gitignore` blocks preset files and the obvious
preset directory names, specifically so that a careless `git add -A` during development
cannot pull tens of thousands of files of other people's work into a public repository:

```gitignore
*.milk
*.prjm
/presets/
/milkdrop/
/projectm-presets/
```

Notes on that block, which follow the conventions documented at the top of `.gitignore`:

- **The extension rules are unanchored on purpose.** A `.milk` file is never
  first-party, at any depth.
- **The directory rules are anchored with a leading slash**, per the file's stated
  convention: an unanchored `presets/` would also ignore a plausible future
  `src/presets/` or `docs/presets/`, and that loss would be silent. Anchoring bounds the
  blast radius.
- **A negation cannot rescue a file whose parent directory is ignored.** That is a hard
  git rule with no workaround, and it is why the answer to "I want to track one preset"
  is not "add an exception" but "do not put it there".
- **The check is `git status --ignored`.** If you are ever unsure whether something got
  swept up, that is the command.
- **If a pack ships an extension not in the list**, add it here rather than relying on
  everyone remembering. The list describes a policy; it should keep describing it.

The ignore rules are a seatbelt, not the seat. The actual safety measure is keeping packs
outside the working copy entirely.

---

## The mirror-image risk: Shadertoy ports into the vault

Everything above is about *not redistributing other people's work under our licence*.
There is an equal and opposite risk pointing inward, and it is the more likely one to
actually happen, because it arrives disguised as productivity.

**Shadertoy's default licence is CC BY-NC-SA 3.0** — unless the author states otherwise
in the shader source itself, which some do and most do not. Two of those letters are
fatal here:

- **NC — non-commercial.** GPL-3.0-or-later explicitly permits commercial use and
  forbids adding restrictions on top. A non-commercial clause is exactly such a
  restriction, so NC content cannot be distributed as part of a GPL work.
- **SA — share-alike.** CC BY-NC-SA is its own copyleft, and it is not GPL-compatible.
  You cannot satisfy both licences at once for the same file.

Attribution does not fix this. Adding a credit line satisfies the BY and leaves NC and SA
untouched. **A crystal ported from a Shadertoy shader cannot go in the vault**, unless
the original author has explicitly granted terms compatible with GPL-3.0-or-later — which
does happen, and which needs to be recorded when it does, not remembered.

### The distinction that actually matters to a crystal author

Copyright covers the expression, not the idea. **Techniques are not owned.** Reading
about raymarched signed distance fields, domain repetition, a particular noise
construction, or a tone-mapping curve and then writing your own implementation is
ordinary shader authoring and is fine. Copying the GLSL and renaming the uniforms is not,
regardless of how much you change afterwards.

If you cannot honestly describe a crystal as your own implementation, it needs a
provenance record and a licence check before it goes in the vault.

---

## Recommendation: reserve `author`, `license`, and `source_url` at M2

M2 defines the crystal manifest format. **Reserve three keys in that schema now**, even
though every crystal in the vault at M2 will be first-party and every value will be
identical and boring:

```toml
# crystal manifest — recommended provenance keys, M2
author     = "Roguen Keller"
license    = "GPL-3.0-or-later"   # SPDX identifier
source_url = ""                   # empty for original work
```

Why now, when it looks like pure ceremony:

- **The cost is one line per crystal today and an archaeology project later.** Retrofitting
  provenance onto a vault of fifty crystals means reconstructing, from memory, which ones
  started life somewhere else. That reconstruction gets less reliable every month.
- **The first crystal that genuinely needs it will not announce itself.** It arrives as
  "I adapted this from something I saw" — which is precisely the case where the answer
  has to be recorded at the moment it is still known.
- **SPDX identifiers make it machine-checkable.** A later CI job asserting that every
  manifest declares a `license` from an allowlist is trivial if the field exists from the
  start, and is a migration if it does not. The existing hygiene job already demonstrates
  the pattern: cheap invariants, enforced on Linux, before there is anything to break.
- **It makes accepting an outside contribution possible.** A contributor offering a
  crystal has somewhere to state where it came from, and a reviewer has something
  concrete to check instead of asking an awkward question.

Treat `source_url` as the important one. `author` and `license` will be the same string
for years; `source_url` is the field that exists to be non-empty exactly once, on the day
it matters.

---

## Checklists

### Before adding a crystal to the vault

- [ ] Did you write this implementation, or port it from somewhere?
- [ ] If ported: what is the original's licence, verbatim? Is it GPL-3.0-or-later
      compatible? Shadertoy's default is not.
- [ ] `license` set to an SPDX identifier; `source_url` filled in if it is not original.
- [ ] Nothing under `vault/` that is not first-party or explicitly compatibly licensed.

### Before committing anything near a preset directory

- [ ] `git status --ignored` — is anything unexpected being tracked or swept up?
- [ ] Is the pack outside the working copy entirely? It should be.
- [ ] Did you use `git add -f` on anything? If so, why?

### For M4, when libprojectM actually lands

- [ ] Record the exact SPDX identifier from the shipped `COPYING`: LGPL-2.1-only or
      LGPL-2.1-or-later.
- [ ] Confirm dynamic linking, and that only the C API (`projectM.h`, `playlist.h`) is
      bound.
- [ ] Confirm no preset files entered the tree — the ignore rules should mean this is
      already true, so this is a check, not a cleanup.

---

**Related:** [Theater-and-Signal-Chain](Theater-and-Signal-Chain) ·
[`.gitignore`](https://github.com/roguen/holocron/blob/main/.gitignore) ·
[README — Licensing](https://github.com/roguen/holocron#licensing)

> MilkDrop and Winamp are trademarks of their respective owners. Holocron is an
> independent project and is not affiliated with, endorsed by, or sponsored by any of
> them. Nothing on this page is legal advice.
