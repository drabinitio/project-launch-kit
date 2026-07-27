# Bootstrap — the birth session

Instantiating a project from the kit. The output is **not** a finished charter.
It is a charter with honest dispositions, a populated `PROGRESS.md` §5, and a
first commit that makes the project resumable by someone arriving cold.

**The rule that makes this work:** an axis you cannot answer yet gets marked
open, with what would settle it. It does **not** get a plausible placeholder. A
fabricated answer looks settled and therefore stops getting revisited, which is
strictly worse than a visible gap.

## 1. Walk the axes

Go through `AXES.md` in order. For each, record a disposition — settled,
provisional, or open — in the charter. Expect identity, uncertainty,
terminology, and architecture to be open or provisional; that is the normal
birth state, not an incomplete setup.

Two questions worth asking out loud during the walk, because they are the ones
that produce placeholders:

- *Do we actually know this, or does it just sound right?* A principle borrowed
  from a previous project is a hypothesis, not an inheritance.
- *What would settle this?* An open axis with no settling condition is a wish.
  If nothing would settle it, say so — that is itself an answer.

## 2. Repo skeleton

- [ ] Create the local folder; initialize Git.
- [ ] Copy in and rename:
      `CHARTER_TEMPLATE.md` → `PROJECT_CHARTER.md` (or `docs/charter.md`);
      `templates/{PROGRESS,TODO,DECISIONS,ENVIRONMENT}.md` → repo root.
- [ ] Stamp the charter header with the kit version and date. This is a
      **provenance record, not a contract** — the kit does not reach back into
      the project afterward, and later kit versions impose nothing.
- [ ] `.gitignore` — build outputs, checkpoints, exports, large data. If
      committed outputs are deliberate regression baselines, that is a
      `DECISIONS.md` entry stating why, not a silent exception.
- [ ] `.gitattributes` if line endings are per-file load-bearing; otherwise pick
      a uniform policy and record it in `ENVIRONMENT.md`.
- [ ] `LICENSE` — or, while private, record the deferral **and its trigger** in
      the README: not yet chosen; add before the work leaves private use.

## 3. Seed the living documents

- [ ] `PROGRESS.md` §1 — what exists right now, even if the answer is "nothing
      but this charter."
- [ ] `PROGRESS.md` §5 — **one entry per open axis**, with what would settle it.
      This is the load-bearing step: it is what makes a gap visible instead of
      merely absent.
- [ ] `PROGRESS.md` §6 — the birth journal entry.
- [ ] `DECISIONS.md` — the decisions already made by instantiating: runtime
      regime, any default overridden, any invariant deliberately dropped, the
      baseline-outputs policy. Each with its rejected alternative; an entry
      without one is an announcement, not a record.
- [ ] `TODO.md` — what is understood but not done. Open *questions* belong in
      `PROGRESS.md` §5, not here; the distinction is the point.
- [ ] `ENVIRONMENT.md` — only what is already known. Resist filling it
      speculatively; it accretes when constraints are hit.

## 4. Claude project

- [ ] Create the project; paste the charter into **custom instructions**.
- [ ] Upload to **project knowledge**: the charter, the living documents, and
      reference material — each labeled in the charter as evidence/lineage, not
      instruction.
- [ ] Record the mirroring rule where it will be seen: charter and custom
      instructions change together, in the same commit.
- [ ] Note any tooling caveat in `ENVIRONMENT.md` (for example, connectors that
      must be disabled for file-editing turns).

## 5. GitHub

- [ ] Create the repo; publish from GitHub Desktop. Public or private — the
      choice forces the license decision.
- [ ] CI only once there is something to check. CI runs what the pre-ship
      checklist runs; it is the same discipline, automated, and it is not a
      substitute for the checklist.

## 6. Bootstrap commit

Everything above in one commit, with a Summary and Description written to the
project's own delivery standard. The project is now governed by its charter, not
by the kit.

## The working session, thereafter

1. Upload the source of truth at the start of any session that builds, changes,
   or documents the project.
2. Assistant orients and **states what it inspected** before proposing.
3. Discuss, then build.
4. Deliver: overlay zip at repo paths, archive listing shown, commit Summary +
   Description, pre-ship checks run.
5. User extracts over the repo root, reviews the diff, commits, pushes.
6. Living documents were updated in the same overlay as the change. If they were
   not, the delivery is incomplete.

Settling an open axis happens here, in the ordinary course of work — see
`ANNEALING.md`.
