# TODO

Work that is understood but not done.
Open questions belong in `PROGRESS.md` §5.

## Now

- [ ] **Make `ANNEALING.md` travel to instantiated projects**
  - **Where:** `kit/CHARTER_TEMPLATE.md` (new Annealing section);
    `kit/BOOTSTRAP.md` §2 copy list
  - **Why:** the template refers the reader to `ANNEALING.md`, but §2's copy list
    omits it, so every instantiated project ships a dangling reference — and,
    worse, without the mechanism that makes three-state dispositions settle. The
    disposition system is inert without it. Inline a short section rather than
    copy a second file, consistent with how axes 2–5 are already handled.
  - **Validation:** an instantiated charter contains no reference to a file
    absent from its own repo; checked by reading the produced charter against
    its tree.
  - **Evidence:** structurally checked — found by reading the kit, not by
    launching from it.
  - **Depends on:** nothing.

- [ ] **State where the birth session happens**
  - **Where:** `kit/BOOTSTRAP.md` §1
  - **Why:** step 1 walks the axes, step 4 creates the Claude project — so the
    walk precedes the existence of the project it is for, and its location is
    undefined. Walking it inside the kit's own project would file another
    project's birth reasoning in the kit's journal.
  - **Working answer:** a throwaway chat inside the freshly-created target
    project, kit zip uploaded to that chat only, never to its project knowledge.
  - **Validation:** the `inkextract` walk follows the written location without
    improvising one.
  - **Evidence:** structurally checked.
  - **Depends on:** nothing.

- [ ] **Record that project knowledge is a flat namespace**
  - **Where:** `kit/BOOTSTRAP.md` §4
  - **Why:** §4 says to upload "the charter, the living documents, and reference
    material" without saying that a repo with subdirectories cannot go up whole.
    Hit in this repo's own §4: `kit/templates/*.md` collide on basename with the
    root living documents. Every instantiation meets this; deeper trees meet it
    harder.
  - **Validation:** §4 names the constraint, states the no-duplicate-basename
    rule, and gives the curation principle rather than a file list.
  - **Evidence:** verified — the constraint was hit, not anticipated (D-0009).
  - **Depends on:** nothing.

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
  - **Depends on:** the three fixes above — launching before them would bake
    each defect into the first instantiation.

## Next

- [ ] **Note that this repo's charter is not what the template produces** — the
      charter delegates axes 1–5 to `kit/AXES.md`; `CHARTER_TEMPLATE.md` inlines
      them. A deliberate exemption, not a defect, but it makes the only existing
      instantiation unrepresentative as a worked example. One sentence in
      `kit/CHARTER_TEMPLATE.md`, not a fix.
- [ ] **Reconcile against the six governing documents** — upload them, diff
      against `kit/AXES.md`, record recovered / invented / invisible-but-real.
- [ ] **Decide the generic-layer split** (D-0006) — depends on the above.
- [ ] **First periodic review of this repo** — exercise `ANNEALING.md` on its
      author. Trigger: sessions accumulating with no `DECISIONS` entry behind
      them.

## Someday

- [ ] Instantiate a project unlike the four sources (writing, design) to test
      whether Architecture and Identity are universal axes or domain patterns.
- [ ] A conformance check for *birth* only — does an instantiated repo have all
      four living documents, dispositions on every axis, and `DECISIONS` entries
      that name rejected alternatives. Explicitly not an ongoing audit (D-0007).

## Blocked

- [ ] **Anything depending on the six governing documents** — blocked on their
      being uploaded; unblocks immediately when they are.
