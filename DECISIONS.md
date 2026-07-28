# DECISIONS

One entry per decision that would be expensive to revisit or surprising to a
newcomer.
An entry that omits the rejected alternative is not a record, it is an
announcement.
Newest first. Append-only: superseded decisions are marked, not deleted.

## D-0011 — ANNEALING.md dissolves into a charter section

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** Annealing is working discipline of the same kind as delivery
mechanics: rules about how every session behaves, not reference material. A
knowledge file is passive — nothing puts it in front of the assistant at the
moment the trigger condition is met, and a mechanism whose whole job is
*noticing* cannot live in a file nobody is made to read. The charter is the one
text guaranteed present in every chat, because it mirrors into the project
instructions.

**Decision.** The operative rules — both triggers, the absence-based condition,
who initiates and how, the three verdicts, record-even-when-no-change, and the
provisional-parking failure mode — become an **Annealing** section of the
charter template and of this repo's own charter. `kit/ANNEALING.md` is deleted.
The rationale is not lost: D-0004 holds it, with its rejected alternatives.

**Alternatives rejected.** *Keep the file and inline a summary* — lost because
two statements of one discipline is a divergence machine, and the required
pattern here is prefer removing. *Keep the file as travelling reference* —
under the flat kit (D-0010) it would have travelled to every project's
knowledge; lost because presence in knowledge is not presence in context, which
is the defect being fixed.

**Consequences.** Easier: no dangling reference is possible, and the mechanism
travels wherever the charter travels, by construction. Harder: the full
two-triggers rationale no longer ships in the deployment zip — it lives only in
this repo's D-0004. Forecloses: nothing.

**Evidence.** The passivity claim is structurally checked (three sessions under
these instructions; the file was in knowledge throughout and its trigger was
never evaluated until a human raised it). That the charter section will fire
better is derived until a periodic review actually triggers from instructions
alone.

## D-0010 — The kit is flat and deploys into project knowledge

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** The user defined the deployment: a human takes the `kit/` folder
into a freshly created project's very first chat, and it goes into that
project's knowledge. Project knowledge is a flat namespace (D-0009, verified).
A kit with a `templates/` subdirectory therefore cannot deploy whole — and the
four files guaranteed to be lost or to collide were the templates a birth
session most needs. This supersedes the earlier working answer recorded in
`TODO.md`, which confined the kit zip to a throwaway chat and kept it out of
knowledge entirely — a virtue made of the collision constraint, obsolete once
the constraint is designed away.

**Decision.** `kit/` is a flat directory mirroring its deployment target
one-to-one. The four living-document templates move to kit root as
`{PROGRESS,TODO,DECISIONS,ENVIRONMENT}_TEMPLATE.md`, matching
`CHARTER_TEMPLATE.md`; instantiation renames them, dropping the suffix, so a
template and the document instantiated from it never share a basename in any
knowledge set. Deployment is: upload the folder, whole, no curation.

**Alternatives rejected.** *Keep the subdirectory and deploy via a throwaway
chat only* — lost because a file the target's knowledge cannot hold is a file
the new project cannot know, and the templates are the point of the delivery.
*Path-encoded names* — already lost in D-0009, same reasons.

**Consequences.** Easier: deployment is one upload; the no-shared-basename rule
is enforced structurally by naming instead of procedurally by curation; this
repo's own knowledge set can now include the templates (eleven files — see
`ENVIRONMENT.md`). Harder: every future kit file must keep a unique,
self-labelling basename forever. Forecloses: kit subdirectories.

**Evidence.** The collision is verified (D-0009). That flat deployment survives
a real birth session is derived until `inkextract`.

## D-0009 — Project knowledge holds a curated subset, not the repo

- **Date:** 2026-07-27
- **Status:** accepted; knowledge set amended by D-0010

**Context.** Project knowledge is a flat namespace, discovered while executing
`BOOTSTRAP.md` §4 for this repo.
§4 says to upload "the charter, the living documents, and reference material"
without saying which files, or that a repo with subdirectories cannot go up
whole: `kit/templates/{PROGRESS,TODO,DECISIONS,ENVIRONMENT}.md` collide on
basename with the root living documents.

**Decision.** Upload eight files — the four root living documents and
`kit/{AXES,BOOTSTRAP,ANNEALING,CHARTER_TEMPLATE}.md`.
Exclude the four templates.
Exclude `PROJECT_CHARTER.md`, which is in the project instructions verbatim.
Never upload two files sharing a basename.

**Alternatives rejected.** *Path-encoded names* (`kit__templates__PROGRESS.md`)
— lost because it puts filenames into knowledge that do not exist in the repo, a
staleness trap for a document set whose whole value is matching reality.
*Upload the templates and drop the root living documents* — lost because the
living documents are what orientation actually needs; the templates are empty
scaffolding, and they arrive in every session zip anyway.

**Consequences.** Easier: knowledge basenames map one-to-one onto repo paths, so
a reference in chat is unambiguous. Harder: this is a deliberate deviation from
`BOOTSTRAP.md` §4 as written, which stays defective until fixed (`TODO.md`).
Forecloses: nothing — project knowledge cannot back a byte-exact edit under any
arrangement (axis 2), so excluding files from it costs no capability.

**Evidence.** Verified — the constraint was hit, not anticipated.

---

Entries D-0001 through D-0008 date from the design conversation of 2026-07-27
and share its context: the kit was designed in chat against four existing repos,
then instantiated from itself. "Commit" refers to the bootstrap commit for all
of them.

## D-0008 — Conduct is an invariant axis

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** The user's initial list of universals covered documentation and
delivery mechanics only. The conduct axis — orient and state what was inspected,
discuss then build, no silent scope, push back and record objections, never
reconstruct a file from chunks — was absent, and its absence was not noticed
until the assistant asked which bucket it belonged in.

**Decision.** Conduct is inherited whole, settled at birth, no project-specific
half.

**Alternatives rejected.** *Treat conduct as project-specific* — lost because it
appears in near-identical language in all three technical source charters, and
one source project (FUNNEL) is that axis and nothing else. *Treat it as
downstream of delivery mechanics* — lost because FUNNEL has the conduct without
the mechanics, so it is separable and primary.

**Consequences.** This near-omission is the kit's founding demonstration: the
value is coverage, not shape-filling, because no template catches an axis you
did not know to include.

**Evidence.** Observed in all four source repos (structurally checked).

## D-0007 — No propagation; kit version is provenance

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** If a kit governs live projects, improving a rule raises the
question of what happens to projects already instantiated from an older version.

**Decision.** The kit never reaches back. A version stamp in an instantiated
charter is a historical fact. Later kit versions impose nothing.

**Alternatives rejected.** *Kit as ongoing governor with an upgrade path* — lost
because the user's intent is a launcher, and a governor would mean the kit
constantly rewriting the charters of projects whose specific constraints have
since diverged. *Advisory changelog with opt-in upgrades* — lost as a weaker
version of the same thing; without an obligation it is indistinguishable from
no propagation, so name it honestly.

**Consequences.** Easier: versioning, maintenance, the whole conformance
question. Forecloses: fixing a bad rule across live projects, which now happens
per project or not at all.

## D-0006 — Generic discipline stays consolidated in AXES.md for now

- **Date:** 2026-07-27
- **Status:** accepted (revisit — see `PROGRESS.md` §5)

**Context.** `affective-dynamics` splits generic discipline into six governing
documents in project knowledge, with the charter deferring to them. Those files
were not available.

**Decision.** Consolidate the generic layer into `kit/AXES.md`. Do not
reconstruct the six documents speculatively.

**Alternatives rejected.** *Recreate the six from their one-line glosses* — lost
because inventing six documents and presenting them as the kit is exactly the
fabrication the kit forbids. *Inline the generic layer into the charter
template* — lost because it makes the reusable layer un-reusable (veto 2 of the
founding principle).

**Consequences.** If the six surface, this splits — the axis content is already
organized to separate cleanly.

## D-0005 — The kit is its own private repo

- **Date:** 2026-07-27
- **Status:** accepted

**Decision.** Own repo, own charter, own living documents, private for now.
License deferred with the trigger recorded.

**Alternatives rejected.** *A folder copied between projects* — lost because it
has no version, no changelog, and no history, which makes it a snapshot rather
than a kit and reproduces the seed-from-the-last-project problem one level up.

## D-0004 — Two settling triggers, doing different jobs

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** Whether axes settle opportunistically or on a schedule.

**Decision.** Both. Opportunistic when the work forces the question; periodic
review when sessions accumulate with no decisions behind them — trigger
condition absence-based, verdict recorded even when "no change."

**Alternatives rejected.** *Opportunistic only* — lost because it cannot catch a
charter that has quietly become false through accumulated small steps; nothing
would ever force that question. *Mandatory scheduled rewrite* — lost because
revision for its own sake produces churn and trains everyone to ignore it; the
review asks a question, it does not require an edit.

## D-0003 — Three-state dispositions and annealing

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** Forcing every axis to an answer at birth is the mirror image of
forgetting one: both substitute a placeholder for a real answer.

**Decision.** Every axis carries settled / provisional / open. Open axes are
tracked in `PROGRESS.md` §5 with what would settle them, and anneal over the
project's life.

**Alternatives rejected.** *Complete charter at birth* — lost because a
fabricated answer looks settled and stops getting revisited, which is worse than
a visible gap. *Minimal charter, fill in later* — lost because it does not
distinguish "not yet decided" from "not thought about," which is the entire
distinction the kit sells.

**Evidence.** Adapted from FUNNEL's scaffold rule: mark the gap inline, never
smooth it over; a marked gap sends you back for that piece only.

## D-0002 — Coverage, not completion

- **Date:** 2026-07-27
- **Status:** accepted

**Decision.** The kit's product is that every axis gets *addressed*. "Not
applicable, because —" closes an axis. Silence does not.

**Alternatives rejected.** *A charter template alone* — lost because a template
gives a shape to fill and cannot catch an axis absent from the shape (D-0008 is
the demonstration).

## D-0001 — Launcher, not governor

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** The kit could act once at project birth, or continuously across all
projects.

**Decision.** It acts once, at birth. Afterward the project's own constraints
determine its charter, and the kit is not consulted — including by itself.

**Alternatives rejected.** *Universal permanent kit* — lost because projects
diverge by design; a governor would rewrite charters against constraints it does
not know. *Full Ouroboros — the kit permanently auditing itself* — lost as
over-reach; the kit is born under its own discipline once, then is a project like
any other.

**Consequences.** Propagation (D-0007) and conformance-checking dissolve rather
than needing solutions.
