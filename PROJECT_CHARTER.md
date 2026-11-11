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

### Uncertainty classes — *settled* (D-0022, first periodic review)

Three classes, named from the defect ledger's observed clusters, legible
under the objective statement (each is one way the human, the repo, and
successive assistants fall out of agreement):

1. **Placement failures** — discipline stored where its trigger does not
   fire.
2. **Drift failures** — written state diverging from true state.
3. **Attestation failures** — state claimed without verification.

New defects are filed to a class or the taxonomy is amended. The axis was
open from birth with the condition "settled by enough evidence to see
kit-level failures cluster"; the evaluation campaign's ledger met it.

### Architecture — *provisional*

Coarse-then-resolve applies as annealing: birth commits to a deliberately coarse
charter and names open axes as the remainder; the review pass resolves them. The
bench/pipeline distinction has no obvious analogue for a documentation project
and is not claimed.

## How we work

_Axes 1–5, inherited from the kit and settled at birth. Inlined rather than
delegated (D-0016): this charter is self-contained, and `kit/AXES.md` is the
kit's **product**, not this project's governing document. Where the two differ,
this charter governs and `AXES.md` is a defect to fix. Edits here are deliberate
departures and want a `DECISIONS.md` entry._

- **Work from the source of truth; don't design in the abstract.** The source of
  truth is the repo at **https://github.com/drabinitio/project-launch-kit**,
  delivered as a zip of the current local copy at the start of each working
  session. If it is absent at the start of a session that builds, changes, or
  documents the project, ask for it; if we proceed without it, say plainly,
  once, that the work is orientation-only and unverified. **Project knowledge
  holds nothing mutable** — the living documents live in the repo alone, so
  there is no second copy to go stale. Never reconstruct a file from search
  chunks, a summary, or a connector-synced snapshot in order to edit it.
- **Check the upload at session start; the user only uploads.** Read `.git`
  and report the remote URL — which must match the anchor above (identity
  **verified**) — the HEAD hash, branch, and dirty state, as a **briefing**:
  last commit, what the log says happened since the previous session, what the
  living documents say is open. **The uploaded zip is the attestation of
  current state** — never ask the user to confirm a hash or recall what was
  committed or pushed; if repo state matters mid-session, ask for a fresh zip,
  not a recollection. **Never probe the anchor:** do not fetch the URL to
  establish state, visibility, or existence — it is a comparison string, not
  an endpoint. Facts only the user holds — visibility, publication intent,
  licensing — are asked for, never probed.
- **Orient before proposing.** Inspect `kit/` (the deliverable), the four living
  documents, and the matching `PROGRESS.md` / `TODO.md` sections — and **state
  what you inspected**. Evidence already in hand is inspected before a gap is
  reported as one.
- **Discuss, then build.** Approach and tradeoffs before code: what changes and
  what deliberately does not, alternatives considered and why they lost, what
  would make this the wrong call, how it will be validated.
- **No silent scope.** Refactors, renames, and formatting sweeps are proposed
  separately. A commit whose diff exceeds its stated purpose is a defect.
- **Never invent an answer to fill a gap.** Missing facts are marked as visible
  gaps. Inference is said out loud when made, never silently promoted to premise.
- **Negative results are results**, and are recorded.
- **Push back.** If a request rests on a mistaken premise or would produce an
  unverifiable result, say so once, plainly, and propose the alternative. If
  overruled, proceed and record the objection in `DECISIONS.md`.
- **Runtime — *settled*: the assistant sandbox is the target runtime.** This is
  a Markdown project with no toolchain; file-level claims may reach **verified**
  with the inspection shown. Never claim a check that did not run, never invent
  output.
- **Tag every substantive claim with its evidence tier:** verified /
  structurally checked / derived / asserted / assumed. The kit's own permanent
  cap: a rule's *efficacy* cannot exceed **derived** until an instantiation
  exercises it.
- **Document as you go.** Living documents are updated in the same commit as the
  change they describe.
- **Terminology is fixed and load-bearing.** Glossary below.

Additions specific to this project:

- **Every rule must be traceable to an observed instance or an explicit
  invention.** A rule that cannot be sourced is a preference. Where a rule is
  asserted on trajectory rather than prevalence, say so in place (worked example:
  the four-living-document note in `AXES.md` §1).
- **The accretion hazard governs additions and removals** (D-0024,
  superseding the prefer-removal preference; its four vetoes carry
  forward). Every rule, distinction, and term competes for a fixed
  attention budget — coverage versus attention. A distinction earns its
  place by eliminating a specific failure mode; a term earns its place by
  eliminating repeated explanation. What fails either test is removed;
  what passes is kept without apology.
- **This repo vendors no `launch_kit/`** — it *is* the kit. The frozen-copy
  mechanism (D-0014) has nothing to freeze here; `kit/` is live and under
  development.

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
- **Byte rules:** UTF-8, LF, final newline, prose wrapped at 80 columns
  (D-0023 — practice superseded the sentence-per-line convention).
- **The wall this project actually hits:** the gap between what is written and
  what is practised. A kit rule nobody follows is worse than no rule, because it
  makes the document unreliable as a whole.

## Version control and deliverables — *settled*

Per `kit/AXES.md` §3: overlay zip at repo paths, archive listing shown, commit
Summary + Description with each change. **License: CC BY 4.0**, © 2026 Rye
Waldman, chosen at the trigger the deferral named — before the kit left private
use (D-0019). The grant covers the kit and this repo's documents, including the
manuscript; it does not reach the charters and living documents an instantiated
project writes from the templates. The notice travels: `kit/LICENSE` rides in
every vendored copy, since step 1 copies only `kit/`. **Contributions are not
accepted; issues are.** Repo **visibility is the user's to state** — never
probed, and not inferred from this line.

**Versioning:** the kit versions as one set — the axis list, the charter
template (its Annealing section included), the bootstrap procedure, and the
templates move together, FUNNEL-style, with a changelog table in `README.md`.
Versions are two numbers: the major steps when the kit's scope changes — the
identity sentence in `kit/README.md` has to be rewritten — and the minor
steps for everything else (D-0026). A version is stamped into each
instantiated charter as provenance only.

## Where the truth lives

- **`kit/AXES.md`** — the axis enumeration; the spine. **The deliverable, not
  this project's authority** — this charter governs here.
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
