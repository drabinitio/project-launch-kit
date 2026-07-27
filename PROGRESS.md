# PROGRESS

Living state.
Updated in the same commit as the change it describes.

## 1. Current state

| Component | Status | Validated | Notes |
|---|---|---|---|
| Axis enumeration (`kit/AXES.md`) | built | derived from four source repos (structurally checked) | 11 axes; kit-asserts / project-answers split |
| Charter template | built | not yet instantiated against a real project | three-state dispositions |
| Bootstrap procedure | built | not yet run | birth session |
| Annealing procedure | built | not yet exercised | two triggers |
| Living-document templates | built | shapes observed in `affective-dynamics` | four |
| The kit's own charter + living docs | built | self-instantiated 2026-07-27 | this file among them |
| Claude project (instructions + knowledge) | built | `BOOTSTRAP.md` §4–§5 executed 2026-07-27 (verified) | charter in instructions; eight files in knowledge (D-0009) |

**Built and validated:** nothing has survived contact with a real instantiation.
Everything above is at **derived** tier — reasoned from four observed projects,
not tested by launching one.

## 2. Founding principle and uncertainty classes

**Principle (provisional):** discipline is installed as versioned documents,
never as habit or example. Two vetoes so far, both from its own design session
(charter §Founding principle) — weak evidence; it stays provisional until it
forbids something during ordinary work.

**Uncertainty classes: open.** See §5.

## 3. Invariants

| Invariant | Statement | Where checked |
|---|---|---|
| Traceability | every rule traces to an observed instance or an explicit invention | review of `kit/AXES.md` |
| No fabricated answers | the kit never supplies a plausible placeholder for a project-specific slot | charter template review |
| Coverage over completion | instantiation completes with dispositions, not answers | `BOOTSTRAP.md` step 1 |

## 4. Glossary

Mirrored in the charter: axis, disposition, annealing, launcher (vs. governor),
veto, the decoration test, coverage.

### Retired
None yet.

## 5. Open uncertainties

- **The kit's own uncertainty classes** — *open*; matters because every
  instantiated project is asked to name its classes and the kit cannot; settled
  by enough instantiations to see whether kit-level failures cluster in a way
  that wants naming. A placeholder here would model the exact failure the kit
  exists to prevent.
- **Is Architecture (coarse-then-resolve, bench vs. pipeline) universal?** —
  *provisional*; deeply operative in two of four source projects, not obviously
  in the other two; may be a domain pattern over-generalized. Settled by
  instantiating a project unlike the sources — a writing or design project would
  test it hardest.
- **Is Identity (a founding principle) universal?** — *provisional*; `reckon`'s
  "know your odds" reads as a tagline that never vetoed anything, which may mean
  the axis is research-specific, or may mean `reckon` had one and never tested
  it. Settled by the same experiment.
- **The six governing documents** — *open*; `affective-dynamics` references
  Evidence and Claims, Architecture Discipline, Terminology Discipline, Delivery
  and Verification, Repo Document Templates, and Manuscript Standard as
  operative authority (eight corroborating references across its charter,
  `ENVIRONMENT.md`, `DECISIONS.md` D-0011/D-0012, `PROGRESS.md` journal, and a
  `.tex` comment), but the files live in that project's knowledge and were not
  available. Settled by uploading them and diffing against `kit/AXES.md`: which
  rules were recovered, which were invented here, and — the useful category —
  which real rules were invisible in downstream artifacts. A rule that leaves no
  trace in the work is a rule that is not doing enough.
- **Whether the generic layer should split into separate documents** —
  *provisional* (consolidated, D-0006); settled by the above.
- **Whether this repo's charter should be self-contained or keep delegating to
  `kit/AXES.md`** — *open*; matters because the charter is pasted verbatim into
  the project instructions, so if delegation does not carry the conduct
  discipline in practice, the instructions are missing axes 1–5 entirely.
  *(a)* Inline axes 1–5 into the charter, consistent with every other
  instantiation, at the cost of a mirrored edit in the one project whose main
  work is editing `AXES.md`. *(b)* Treat the project instructions as a derived
  artifact — charter plus axes 1–5 — keeping the repo DRY and amending the
  mirroring rule to say so. Settled by a fresh chat opened under charter-only
  instructions: if the assistant orients and states what it inspected before
  proposing, delegation carries and (a) is unnecessary; if it does not, the
  reference is a dead link in practice and (b) is required.

## 6. Journal

### 2026-07-27 — project launched; four defects found in the doing
- **Did:** executed `BOOTSTRAP.md` §4 and §5 — charter into project
  instructions, eight files into project knowledge, repo published. Recorded the
  knowledge-curation decision (D-0009) and the flat-namespace constraint
  (`ENVIRONMENT.md`). Record-only commit; no fixes in it.
- **Found:** four defects, three of which every future instantiation would
  inherit. (1) `ANNEALING.md` never travels — `CHARTER_TEMPLATE.md` refers the
  reader to it, `BOOTSTRAP.md` §2's copy list omits it, so an instantiated
  project gets a dangling reference and no settling mechanism (structurally
  checked). (2) This repo's charter delegates axes 1–5 while the template
  inlines them, making the only existing instantiation unrepresentative as a
  worked example — a deliberate exemption, undocumented, not a defect.
  (3) `BOOTSTRAP.md` never says where the birth session happens; step 1 precedes
  the existence of the project it is for (structurally checked). (4) Project
  knowledge is flat and §4 does not say so (verified — hit).
  Worth noting: reading the kit produced three findings at structurally-checked
  tier; *executing* it produced the only verified one, and the only one that
  stopped work. Assistant errors this session: framed (1) and (3) as blocking
  without tagging their tier, corrected on review; and miscounted the overlay as
  five files when the edits touch four.
- **Next:** fix 1, 3, and 4 as separate commits before instantiating
  `inkextract`, which now depends on them; open the next chat under charter-only
  instructions to settle the (a)/(b) question in §5 by observation.

### 2026-07-27 — kit designed and self-instantiated
- **Did:** read four source repos; distilled the axis enumeration; designed the
  three-state disposition system and the annealing process (two triggers);
  instantiated the kit from itself — charter, `PROGRESS`, `TODO`, `DECISIONS`,
  `ENVIRONMENT`, and eight bootstrap decisions.
- **Found:** the conduct axis was absent from the initial list of universals and
  was recovered only by asking which bucket it belonged in — the near-miss that
  established coverage, not shape-filling, as the kit's product (D-0008). Two
  assistant errors worth recording: an early claim that the generic shell
  "already exists" as the six documents (it does not — files are not a kit: no
  version, no instantiation procedure, no distribution), and an attempt to give
  the kit a fit/design/efficacy taxonomy (a category error — the taxonomy is a
  question the kit asks, not a position it holds).
- **Next:** instantiate `inkextract` and let a real launch stress the procedure.
