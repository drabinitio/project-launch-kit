# Bootstrap — the birth session

The in-chat half of launching a project. The human steps that come *before* this
— create the folder, vendor the kit, zip it, create the project — are in the
kit repo's `README.md`, because they happen with no assistant present to ask.
This file picks up at the first chat, with the new repo's zip uploaded.

The output is **not** a finished charter. It is a charter with honest
dispositions, a populated `PROGRESS.md` §5, and a first commit that makes the
project resumable by someone arriving cold.

**The rule that makes this work:** an axis you cannot answer yet gets marked
open, with what would settle it. It does **not** get a plausible placeholder. A
fabricated answer looks settled and therefore stops getting revisited, which is
strictly worse than a visible gap.

**Birth is an ordinary working session** whose task happens to be instantiation.
Same source of truth, same delivery, same conduct as every session after it —
there is no special birth pathway to get wrong.

## 1. Orient

- [ ] Confirm the zip contains `launch_kit/` and an initialized Git repo.
      Report what was inspected, as any session would.
- [ ] Read `launch_kit/AXES.md` before proposing anything.

## 2. Walk the axes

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

## 3. Repo skeleton

- [ ] Copy from `launch_kit/` to repo root, dropping the `_TEMPLATE` suffix:
      `CHARTER_TEMPLATE.md` → `PROJECT_CHARTER.md` (or `docs/charter.md`);
      `{PROGRESS,TODO,DECISIONS,ENVIRONMENT}_TEMPLATE.md` → the four living
      documents. The suffix exists so a template and the document instantiated
      from it never share a basename, and so the vendored kit can sit beside
      them permanently without collision.
- [ ] **`launch_kit/` is never edited from here on.** It is the frozen
      provenance record; the charter is what governs.
- [ ] Fill the charter's source-of-truth clause with the repo URL. **Read it
      from `.git` if a remote is already configured; ask for it if not**; either
      way, confirm it with the user before writing it in. It stays generic in
      the template precisely so that it is asked, not assumed.
      The value is frozen here, which is what makes it an anchor: every later
      session compares its upload's remote against *this recorded string*, not
      against one re-derived from the same `.git` it is checking.
- [ ] Stamp the charter header with the kit version and date — a **provenance
      record, not a contract**. The kit does not reach back into the project,
      and later kit versions impose nothing.
- [ ] `.gitignore` — build outputs, checkpoints, exports, large data. If
      committed outputs are deliberate regression baselines, that is a
      `DECISIONS.md` entry stating why, not a silent exception.
- [ ] `.gitattributes` if line endings are per-file load-bearing; otherwise pick
      a uniform policy and record it in `ENVIRONMENT.md`.
- [ ] `LICENSE` — or, while private, record the deferral **and its trigger** in
      the README: not yet chosen; add before the work leaves private use.

## 4. Seed the living documents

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

## 5. Project instructions

- [ ] Paste the charter into **custom instructions**. It carries the working
      session and Annealing sections, so every discipline that must fire in
      every chat is present with nothing further needing to travel.
- [ ] Record the mirroring rule where it will be seen: charter and custom
      instructions change together, in the same commit.
- [ ] **Project knowledge stays empty of anything mutable.** The living
      documents live in the repo and arrive by zip; a copy in knowledge has
      nothing obliging it to be refreshed, goes stale silently, and then reads
      as authoritative. A session without the zip is orientation-only and says
      so. Do not attach a repository connector as a substitute — it is a
      manual-refresh snapshot without commit metadata, so no session can
      establish which commit it reflects.
- [ ] Note any tooling caveat in `ENVIRONMENT.md` (for example, connectors that
      must be disabled for file-editing turns).

## 6. GitHub

- [ ] Publish from GitHub Desktop. Public or private — the choice forces the
      license decision.
- [ ] CI only once there is something to check. CI runs what the pre-ship
      checklist runs; it is the same discipline, automated, and it is not a
      substitute for the checklist.

## 7. Bootstrap commit

Everything above in one commit, delivered and shipped to the project's own
standard. The project is now governed by its charter, not by the kit.

**What happens next is in the charter**, under **The working session** — not
here. This document is finished the moment the bootstrap commit lands.
