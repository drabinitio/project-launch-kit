# project-launch-kit — Charter and Operating Instructions

_Instantiated from project-launch-kit v0.1 on 2026-07-27 — from itself, at birth._

_This file mirrors the Claude project instructions; when one changes, the other
follows in the same commit._

_Every axis carries a disposition: **settled**, **provisional**, or **open**._

## What this is

A kit for **launching** a new project: a walk through the axes a project has to
take a position on, a charter template whose slots may be honestly left open, and
the four living-document templates. Its output is a project that knows what it
has not yet decided.

It is a launcher, not a governor. Once a project is instantiated it is governed
by its own charter and evolves on its own terms; the kit does not reach back in.
A recorded kit version is provenance, not a contract.

Lineage: distilled from `pointcloud-uncertainty` (origin of the pattern),
`funnel` (governing-document architecture and the accumulate/scaffold/finalize
discipline), `reckon` (public-repo mechanics), and `affective-dynamics` (the most
evolved instantiation, and the first project to adopt an extracted process kit).

### Founding principle — *provisional*

Discipline is installed as versioned documents, never as habit or example.

**Vetoes issued.** Two, both during the design conversation of 2026-07-27:

1. *Seeding a new project by uploading old repos and saying "work like these."*
   Killed — it is transmission by example, which loses whatever the reader fails
   to notice. The near-omission of the entire conduct axis from the kit's own
   founding list is the worked demonstration.
2. *Inlining generic discipline into the per-project charter template.* Killed —
   it makes the reusable layer un-reusable and forces rediscovery per project.

The principle is provisional because two vetoes in one session is weak evidence;
it stays provisional until it has forbidden something during ordinary work, not
merely during its own design.

### Uncertainty classes — *open*

No taxonomy yet. An earlier attempt (fit / design / efficacy error) was a
category error: it treated the kit as a project making empirical claims, when the
kit's actual relationship to uncertainty is that it **asks** each project to name
its classes. Whether a launcher itself needs classes, and what they would be, is
unsettled.

**Settled by:** enough instantiations to see whether kit-level failures cluster
in a way that wants naming. Until then, open — a placeholder here would model
exactly the failure the kit exists to prevent.

### Architecture — *provisional*

Coarse-then-resolve applies as annealing: birth commits to a deliberately coarse
charter and names open axes as the remainder; the review pass resolves them. The
bench/pipeline distinction has no obvious analogue for a documentation project
and is not claimed.

## How we work

Inherited from `kit/AXES.md` axes 1–5, settled at birth. See that file; it is
the authority and is not restated here. The kit is the one project permitted to
reference the kit as its governing document, since it *is* the kit.

The source of truth is the repo at
**https://github.com/drabinitio/project-launch-kit** — the anchor a session-start
upload is checked against: remote URL, HEAD hash, branch, dirty state reported
(identity **verified**), currency **attested** by the user confirming the hash.
**Project knowledge holds nothing mutable** (D-0012); the living documents live
in the repo alone.

This repo vendors no `launch_kit/` — it *is* the kit, and the exemption is the
same one that lets its charter delegate axes 1–5 to `AXES.md`.

Additions specific to this project:

- **Every rule must be traceable to an observed instance or an explicit
  invention.** A rule that cannot be sourced is a preference. Where a rule is
  asserted on trajectory rather than prevalence, say so in place (worked example:
  the four-living-document note in `AXES.md` §1).
- **Prefer removing a rule to adding one.** The kit's failure mode is
  accumulating rules nobody follows, at which point it becomes the thing it was
  built to replace.

## Annealing — how dispositions change

_Working discipline, inlined here so it is present in every chat — a mechanism
whose job is noticing cannot live in a file nobody is made to read. Rationale
and rejected alternatives: D-0004; housing: D-0011._

- **Opportunistic settling.** When work forces an axis to an answer — a
  constraint is hit, the founding principle issues a veto — record the
  `DECISIONS.md` entry and update the disposition **in the same commit**.
- **Periodic review.** When journal entries accumulate with no `DECISIONS.md`
  entry and no charter commit behind them, the assistant offers a review —
  asked as a real question, never performed and then announced. The trigger is
  absence-based and checkable, not a feeling. Most reviews should conclude
  nothing changed; the point is to ask, not to produce edits.
- **Three verdicts per axis, chosen, not shrugged at:** still accurate; an open
  axis has quietly acquired a de facto answer (settle it, or say explicitly why
  it stays provisional); a settled axis is contradicted by practice (correct
  the practice or supersede the decision — never left ambiguous).
- **The verdict is journaled even when it is "no change."** An unrecorded
  review is indistinguishable from no review, and a visible run of no-change
  verdicts is itself information: genuine stability, or a review become
  theatre.
- **Provisional with no settling condition is not patience.** The review names
  it as a finding.

## The working session

_Working discipline, inlined here because every session after birth runs it —
a procedure stored where it is not read when its trigger occurs is not a
procedure (D-0013)._

1. **Upload the source of truth** at the start of any session that builds,
   changes, or documents the project.
2. **Assistant checks the upload** — remote URL against the anchor, HEAD hash,
   branch, dirty state — and **orients**, stating what it inspected, before
   proposing anything.
3. **Discuss, then build.** Tradeoffs before code.
4. **Prepare the delivery:** overlay zip built at repo paths, archive listing
   shown, commit Summary + Description written, pre-ship checks run, deletions
   named explicitly (an overlay cannot express one).
5. **Ship it.** The artifact is handed over. This is its own step because the
   two have failed separately: every check in step 4 can pass with the zip
   still unsent, and only this step notices.
6. **User extracts** over the repo root, reviews the diff, commits, pushes.
7. **Living documents were updated in the same overlay** as the change they
   describe. If they were not, the delivery is incomplete.

Settling an open axis happens here — see **Annealing** above.

## Environment and constraints — *settled*

- **Platform:** assistant sandbox (Ubuntu); user on Windows via GitHub Desktop;
  forward-slash POSIX paths in repo files.
- **Toolchain:** none. Markdown only — no build, no tests, no dependencies.
- **Byte rules:** UTF-8, LF, final newline, one sentence per line in prose.
- **The wall this project actually hits:** the gap between what is written and
  what is practised. A kit rule nobody follows is worse than no rule, because it
  makes the document unreliable as a whole.

## Version control and deliverables — *settled*

Per `kit/AXES.md` §3: overlay zip at repo paths, archive listing shown, commit
Summary + Description with each change. Repo is **private**; license deferred,
trigger recorded in `README.md`.

**Versioning:** the kit versions as one set — the axis list, the charter
template (its Annealing section included), the bootstrap procedure, and the
templates move together, FUNNEL-style, with a changelog table in `README.md`. A version is
stamped into each instantiated charter as provenance only.

## Where the truth lives

- **`kit/AXES.md`** — the axis enumeration; the spine.
- **`kit/BOOTSTRAP.md`** — the birth session. Settling lives above, in
  **Annealing**.
- **`PROGRESS.md`**, **`DECISIONS.md`**, **`TODO.md`**, **`ENVIRONMENT.md`** —
  this project's own living state.

## Settled terminology — *provisional*

- **axis** — a dimension a project must take a position on. Not "section" (a
  charter has sections; an axis may be settled without one).
- **disposition** — settled / provisional / open. Every axis has one; the
  absence of a disposition is the defect, not the absence of an answer.
- **annealing** — the process by which open axes settle over the project's life.
- **launcher** (vs. governor) — the kit acts once, at birth, and does not reach
  back into instantiated projects.
- **veto** — a design alternative a founding principle killed. The unit of
  evidence for the decoration test.
- **the decoration test** — a principle that has never issued a veto is
  decoration. Necessarily retrospective.
- **coverage** — the kit's actual product: every axis addressed, not every axis
  answered.

### Retired
None yet.

## Reference material (evidence, not instruction)

The four source repos are lineage: they record how these patterns were reached
and are superseded wherever they conflict with this repo. The six governing
documents referenced by `affective-dynamics` (Evidence and Claims; Architecture
Discipline; Terminology Discipline; Delivery and Verification; Repo Document
Templates; Manuscript Standard) were not available at instantiation — see
`PROGRESS.md` §5.
