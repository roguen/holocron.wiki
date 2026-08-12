> ## Read this first: the whole rule is one sentence
>
> **A licence matters when a file goes into the repository. Presets never go into the
> repository.**
>
> If you are running Holocron and want to watch MilkDrop presets: **download a pack,
> point `gatekeeper.toml` at it, done.** There is nothing on this page you need to think
> about. Copyright controls *copying and distributing*, not *using* — pointing a
> visualizer at preset files on your own disk is ordinary use, and it is what MilkDrop and
> Winamp users have done for twenty years.
>
> **This page is about one specific mistake**: committing a pack into this public
> repository, which would make the project redistribute tens of thousands of files it has
> no right to. That risk is already closed by `.gitignore` and by the config pointing
> outside the tree. Nothing you do on your own machine can trip it.
>
> **Rewritten 2026-08-10** because it did not read that way. It read as a warning to the
> user, and the owner said so: *"I feel we are getting caught up on a non-existent
> licensing issue again. I am not intending to distribute or otherwise make money off of
> this project."* He was right. The caution was aimed at the wrong person.
>
> **Scope.** MilkDrop preset rendering **landed at M4**, via libprojectM 4.1.7. The same
> reasoning runs in the *opposite* direction for first-party crystals, which is the part
> that actually needs care — see the table below.
>
> **On the second destination, projectM is simply absent.** The runtime-loading
> design (D-039) means that is not a failure mode: no libprojectM on the box, one
> fewer entry in the vault, everything else unchanged. Nothing has been built or
> tested to bring MilkDrop presets to the Shield, and given D-066's measured frame
> budget there — where two of the four shipped crystals already miss it — that is
> not an obvious thing to want.

---

## Presets are not crystals

Two visualization formats coexist in Holocron, and keeping them straight is the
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
is. The preset packs are somebody else's work that Holocron can *play*.

**That difference is the only thing on this page that matters, and it cuts sharply:**

| | goes in the repo? | does its licence need thought? |
|---|---|---|
| **Crystal** | yes, always — it *is* the product | **Yes, genuinely.** A Shadertoy port is CC BY-NC-SA by default, and the NC term is incompatible with GPL-3.0. See [D-014](Decision-Log#d-014-vault-crystals-must-be-original-or-gpl-compatible) and "The mirror-image risk" below. |
| **Preset** | never | **No.** It is a file on somebody's disk that the program reads. See [D-013](Decision-Log#d-013-milkdrop-preset-packs-are-not-vendored). |

So a crystal needs real thought before it is committed, and a preset needs none before it
is played. Everything below is detail on the second half; the first half is where the
attention actually belongs.

---

## Why the packs are not vendored

Decided once, as [D-013](Decision-Log#d-013-milkdrop-preset-packs-are-not-vendored); this
section is the reasoning behind it.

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

## What you may do with a pack you obtained yourself — anything

**None of the above restricts the person running Holocron, at all.** The constraint is on
**redistribution by this project**, not on private use — see the TL;DR at the top. If you
have a preset pack on your own machine, however you got it, pointing Holocron at it is
ordinary use of files you already have, and it is the only workflow Holocron supports.

Two things not to do: do not commit a pack into a fork of this repository and push it, and
do not ship a Holocron build with a pack bundled inside it. Both are redistribution and
both land you exactly where this page starts.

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

**Implemented as of M4 (`v0.4.0`).** The sketch that used to be here guessed at
`[projectm] enabled` and `preset_path`; the real spelling keeps the section name and
the path, and there is **no `enabled` key** — what turns projectM on is having
somewhere to read presets from, and a key saying yes beside an empty path is a
setting that cannot work.

```toml
[projectm]
preset_path = "D:/presets/milkdrop"   # your copy, outside the repository
library_dir = "D:/libprojectm/bin"    # empty lets the OS loader search
shuffle     = true
```

`gatekeeper.example.toml` documents every key and
[`docs/projectm.md`](https://github.com/roguen/holocron/blob/main/docs/projectm.md)
is the full account. `--projectm DIR` does the same thing from the command line and
additionally opens the run on it.

The one thing that was already settled is still true: **the path points outside the
repository.** Everything on this page gets easier if the packs are simply never
inside the tree.

### The behaviour that was left open here, now decided

- **Recursive scan, not a single directory.** Real packs are nested several levels
  deep, and a non-recursive scan of the top of one returns zero — indistinguishable
  from a wrong path.
- **A preset that fails to load is skipped, not fatal.** In a pack of thousands some
  will not compile on any given libprojectM build and GPU. The first five failures
  are named and the rest are counted, so the log reads `41 preset(s) failed to load`
  rather than printing forty-one diagnostics. The playlist retries up to ten times
  before giving up on advancing, so one bad file cannot freeze the picture and a
  pack that is entirely broken does not get hammered through at frame rate.
- **The C API only, and not even linked.** See D-039: libprojectM is opened with
  `LoadLibrary`/`dlopen` at startup and every entry point is resolved by name, so
  there is no projectM header anywhere in the tree and no import entry in the
  executable. Preset enumeration and ordering come from the playlist API rather than
  being hand-rolled over the filesystem, exactly as this page asked.
- **Ordering is sorted before shuffling**, by full path, for the same reason the
  vault is sorted by name: directory order differs between filesystems, so an
  unshuffled playlist would otherwise be in a different order on two machines with
  the same pack.

---

## The M4 checklist, answered

This page asked for three things to be recorded when the dependency actually landed.
All three, as of 2026-08-09 against **libprojectM 4.1.7**:

### The SPDX identifier is `LGPL-2.1-or-later`, and the packager disagrees

**The two available sources do not agree**, which is worth recording precisely
because the difference is the whole reason this checklist item exists:

- **vcpkg's `ports/projectm/vcpkg.json` says `LGPL-2.1-only`.**
- **Every C API header in the 4.1.7 release says otherwise**, in identical words in
  each file: *"either version 2.1 of the License, or (at your option) any later
  version."* Checked across `core.h`, `audio.h`, `render_opengl.h` and `playlist.h`.

**The grant in the work itself governs**, so it is **LGPL-2.1-or-later**. vcpkg's
port metadata is a downstream packager's summary and is wrong here.

It happens not to matter for Holocron, since nothing is linked or shipped. It would
matter to anyone distributing the two together: "or later" upgrades cleanly into the
GPL-3 family, while LGPL-2.1-only would have to route through §3's conversion to
GPL-2-or-later first.

### Dynamic linking, C API only — confirmed, and stronger than asked

Not merely dynamically linked: **not linked at all.** See D-039. `projectM.h` and
`playlist.h` are the binding surface in the sense that their declarations were
mirrored into `include/holocron/projectm_api.hpp` as function-pointer types; neither
header is included, and neither library appears in `vcpkg.json` or on any link line.

### No preset entered the tree — confirmed

`git status --ignored` is clean of `.milk` files. The presets used to develop and
test M4 were first-party throwaways written into a scratch directory outside the
working copy, which is also the answer to "how do you test this without a pack you
cannot commit".

### One thing the checklist did not ask for and should have

**On Windows, the host has to initialise GLEW.** libprojectM's Windows build makes
every GL call through GLEW's function-pointer table and never calls `glewInit` — the
only one in the 4.1.7 source tree is in its own SDL test UI, because every projectM
host is assumed to have linked GLEW itself. A host using a different loader gets an
access violation inside `projectm_create` with nothing printed. Holocron resolves
`glewExperimental` and `glewInit` from `glew32.dll` by name and calls them once.

It also means **`glew32.dll` has to be in the same directory** as the two projectM
modules, and that the resulting Windows error when it is not is `126`, whose text is
actively misleading: "The specified module could not be found" is also what Windows
says when the module was found and one of *its* imports was not.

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
actually happen, because it arrives disguised as productivity. This is
[D-014](Decision-Log#d-014-vault-crystals-must-be-original-or-gpl-compatible)'s subject;
this section is the reasoning and the practical check.

**Shadertoy's default licence is CC BY-NC-SA 3.0** — unless the author states otherwise
in the shader source itself, which some do and most do not. The term that actually kills
it is **NC**: GPL-3.0-or-later explicitly permits commercial use and forbids adding
restrictions on top, and a non-commercial clause is exactly such a restriction. **ND**
(no-derivatives) is fatal for the same reason — the GPL grants modification. Attribution
does not fix either: a credit line satisfies BY and leaves NC and ND untouched.

**SA alone (share-alike) is not the same problem.** CC BY-SA 4.0 is one-way compatible
into GPL-3.0 — Creative Commons publishes that compatibility, and it is why the vault
could in principle accept a CC BY-SA 4.0 shader that carries no NC or ND term. What makes
Shadertoy's default hostile is the *NC* riding along with the SA, not the SA by itself.

**A crystal ported from a Shadertoy shader cannot go in the vault** under Shadertoy's
default terms, unless the original author has explicitly granted terms compatible with
GPL-3.0-or-later — which does happen, and which needs to be recorded when it does, not
remembered.

**This is checked by code, not just by eye.** `publishable()` in `src/crystal/crystal.cpp`
rejects any `license` whose SPDX identifier contains an `NC` or `ND` segment (segment-
matched, so it does not misfire on something like NCSA), and `tests/test_vault.cpp` runs
it against every manifest actually in `crystals/`. A crystal that fails the check fails
CI, not just review.

### The distinction that actually matters to a crystal author

Copyright covers the expression, not the idea. **Techniques are not owned.** Reading
about raymarched signed distance fields, domain repetition, a particular noise
construction, or a tone-mapping curve and then writing your own implementation is
ordinary shader authoring and is fine. Copying the GLSL and renaming the uniforms is not,
regardless of how much you change afterwards.

If you cannot honestly describe a crystal as your own implementation, it needs a
provenance record and a licence check before it goes in the vault.

---

## Provenance keys in the manifest: `author`, `license`, `source_url`

M2 reserved three keys in the crystal manifest schema for exactly this page's question,
and they now exist in `include/holocron/crystal.hpp` (`struct Provenance`) and are parsed
by `src/crystal/crystal.cpp`. All three are **optional and inert** — a crystal that
declares none of them loads exactly as one that does, and is treated as first-party. That
is why nearly every crystal in `crystals/` sets nothing: `pulse.toml` is the exception,
carrying `author` and `license` on purpose because it is the file people copy when
starting a crystal of their own.

```toml
author     = "Roguen Keller"
license    = "GPL-3.0-or-later"   # SPDX identifier
source_url = ""                   # only set if adapted from somewhere
```

**Loading is not publishing, and the loader never refuses anything over these keys** — a
crystal on your own disk, in a vault of your own, raises no licence question regardless of
what it declares. What the keys feed is `publishable(Provenance, out_why)`, which the test
suite runs against `crystals/` and nothing else: a first-party crystal (no `source_url`)
always passes, an adapted one must set `author` and `license`, and the licence must not
carry an `NC` or `ND` SPDX segment — see "The mirror-image risk" above.

`source_url` is the field worth taking seriously. `author` and `license` are the same
string for years at a time; `source_url` exists to be non-empty exactly once, on the crystal
that actually needs it, and the value of reserving it early is that the day it matters is
also the day it is recorded rather than reconstructed from memory afterward.

---

## Checklists

### Before adding a crystal to the vault

- [ ] Did you write this implementation, or port it from somewhere?
- [ ] If ported: what is the original's licence, verbatim? Is it GPL-3.0-or-later
      compatible? Shadertoy's default is not — see "The mirror-image risk" above.
- [ ] `license` set to an SPDX identifier; `source_url` filled in if it is not original.
- [ ] Run the tests. `tests/test_vault.cpp` calls `publishable()` against every manifest
      in `crystals/`, so a licence that does not clear D-014 fails CI rather than review.

### Before committing anything near a preset directory

- [ ] `git status --ignored` — is anything unexpected being tracked or swept up?
- [ ] Is the pack outside the working copy entirely? It should be.
- [ ] Did you use `git add -f` on anything? If so, why?

The M4 licensing checklist (SPDX identifier, linkage, no preset in the tree) was answered
in full above, under "The M4 checklist, answered" — 2026-08-09, against libprojectM 4.1.7.

---

**Related:** [Theater-and-Signal-Chain](Theater-and-Signal-Chain) ·
[`.gitignore`](https://github.com/roguen/holocron/blob/main/.gitignore) ·
[README — Licensing](https://github.com/roguen/holocron#licensing)

> MilkDrop and Winamp are trademarks of their respective owners. Holocron is an
> independent project and is not affiliated with, endorsed by, or sponsored by any of
> them. Nothing on this page is legal advice.
