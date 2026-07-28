# TODO

Work that is understood but not done.
Open questions belong in `PROGRESS.md` §5.

## Now

- [x] **Make `ANNEALING.md` travel to instantiated projects** — resolved
      differently than designed: the file is dissolved into an **Annealing**
      section of the charter itself (D-0011), so the mechanism travels wherever
      the charter travels and no reference exists to dangle. The
      inline-a-summary design this item proposed was compensating at the wrong
      layer.
- [x] **State where the birth session happens** — `BOOTSTRAP.md` §1: create the
      project, upload the flat kit to its knowledge, walk the axes in the first
      chat. The throwaway-chat-only working answer recorded here is superseded
      (D-0010). Validation still lands at `inkextract`: the walk must follow
      the written location without improvising one.
- [x] **Record that project knowledge is a flat namespace** — `BOOTSTRAP.md` §5
      names the constraint, states the no-shared-basename rule, and gives the
      curation principle rather than a file list; the kit's own flat layout and
      `_TEMPLATE` suffixes now enforce the rule structurally (D-0010).

- [ ] **Instantiate `inkextract` from the kit**
  - **Where:** new repo, `kit/BOOTSTRAP.md` walked start to finish
  - **Why:** nothing in the kit has survived contact with a real launch; this is
    the first evidence above derived tier. `inkextract` is a good first subject —
    it already has a founding principle with vetoes (structure decides *where*,
    tone decides *how much*; it vetoed thresholding and intensity-only
    discrimination), a latent uncertainty split (structural support vs. tonal
    density), a deliberate committed-outputs exception needing a `DECISIONS`
    entry, and the inversion runtime regime (pure Python, sandbox-executable).
  - **Validation:** the walk completes with every axis dispositioned; friction
    encountered is recorded as kit `TODO` items rather than worked around
    silently.
  - **Depends on:** nothing — the three fixes above landed with the v0.2
    restructure.

## Next

- [ ] **Note that this repo's charter is not what the template produces** — the
      charter delegates axes 1–5 to `kit/AXES.md`; `CHARTER_TEMPLATE.md` inlines
      them. A deliberate exemption, not a defect, but it makes the only existing
      instantiation unrepresentative as a worked example. One sentence in
      `kit/CHARTER_TEMPLATE.md`, not a fix.
- [ ] **Reconcile against the six governing documents** — upload them, diff
      against `kit/AXES.md`, record recovered / invented / invisible-but-real.
- [ ] **Decide the generic-layer split** (D-0006) — depends on the above.
- [ ] **First periodic review of this repo** — exercise the charter's
      Annealing section on its author. Trigger: sessions accumulating with no
      `DECISIONS` entry behind them.
- [ ] **State when project-knowledge copies are refreshed** — found stale by
      one commit this session (verified): all four living documents in
      knowledge matched the bootstrap commit, not HEAD. No rule obliges a
      re-upload after a commit changes a file knowledge holds; the mirroring
      rule binds only charter ↔ instructions. Every instantiation inherits
      this, and it worsens with project age.
- [ ] **Resolve the prose-convention discrepancy** — `ENVIRONMENT.md` declares
      one sentence per line; every file in the repo wraps at 80 columns with
      sentences sharing lines. A settled Environment axis contradicted by
      practice — annealing verdict 3: correct the practice or supersede the
      rule, never left ambiguous. Not fixed in the v0.2 commit; noticed there
      (structurally checked).

## Someday

- [ ] Instantiate a project unlike the four sources (writing, design) to test
      whether Architecture and Identity are universal axes or domain patterns.
- [ ] A conformance check for *birth* only — does an instantiated repo have all
      four living documents, dispositions on every axis, and `DECISIONS` entries
      that name rejected alternatives. Explicitly not an ongoing audit (D-0007).

## Blocked

- [ ] **Anything depending on the six governing documents** — blocked on their
      being uploaded; unblocks immediately when they are.
