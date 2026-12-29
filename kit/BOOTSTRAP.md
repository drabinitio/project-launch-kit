# Bootstrap — the birth session

The assistant's half of launching a project. The human steps that come
*before* this — start from the repo the project has, vendor the kit, open a
session on it — are in the kit's own `README.md`, beside this file, because
they happen with no assistant present to ask. This file picks up at the first
session: opened in the repo on Claude Code, or with the repo's zip uploaded
in chat. In a coordinated project that session is a thread, and the user
stays in it: the walk is a dialogue, and a thread left alone with it would
have to guess.

The output is **not** a finished charter. It is a charter with honest
dispositions, a populated `PROGRESS.md` §5, and a first commit that makes the
project resumable by someone arriving cold.

**The rule that makes this work:** an axis you cannot answer yet gets marked
open, with what would settle it. It does **not** get a plausible placeholder. A
fabricated answer looks settled and therefore stops getting revisited, which is
strictly worse than a visible gap.

**Birth is an ordinary working session** whose task happens to be
instantiation. Same source of truth, same delivery, same conduct as every
session after it — there is no special birth pathway to get wrong.

**A project with existing files is chartered, not born.** Its practice is
evidence: conventions in the filenames, terminology in the identifiers,
architecture implicit in the layout, constraints already hit and worked
around. The walk reads that evidence before asking anything — re-litigating
working practice from zero wastes the project's history, but rubber-stamping
every habit as settled skips the examination that makes a disposition worth
writing down. Both failure modes are real; the inventory below exists to hold
the line between them.

## 1. Orient — inventory what exists

- [ ] **Declare the surface** (`launch_kit/AXES.md`, Surfaces), then confirm
      the repo — working directory or zip — contains `launch_kit/` and an
      initialized Git repo. Report what was inspected, as any session would.
- [ ] Read `launch_kit/AXES.md` before proposing anything.
- [ ] **Inventory the repo as found**, before the walk: file tree and naming
      scheme; git history depth and what the messages reveal about working
      habits; any existing documentation (`README`, notes, design docs) and
      what it already answers; terminology in use in identifiers and prose;
      constraints visibly worked around. For a greenfield repo this step is
      one line — "empty but for `launch_kit/`" — and costs nothing.
- [ ] State the inventory's findings **as candidate axis answers**, tagged
      honestly: practice observed is evidence, not yet a disposition.

## 2. Walk the axes

Go through `AXES.md` in order. For each, record a disposition — settled,
provisional, or open — in the charter. Expect identity, uncertainty,
terminology, and architecture to be open or provisional; that is the normal
birth state, not an incomplete setup.

Where the inventory found practice, the walk examines it rather than asking
from zero. A convention the project already follows may settle an axis — the
disposition is then *settled by practice*, with the `DECISIONS.md` entry
recording what was observed. A habit that has never been examined enters as
*provisional*, with the examination as its settling condition. Existing
practice is a strong prior, never an automatic answer.

Decisions the project made before it had a `DECISIONS.md` are recorded
retroactively where they are load-bearing. The rejected alternative is
reconstructed only if it is honestly reconstructable; otherwise the entry says
**"alternative not recorded at the time"** — a visible gap, which beats a
plausible fabrication (see `DECISIONS_TEMPLATE.md`).

Two questions worth asking out loud during the walk, because they are the ones
that produce placeholders:

- *Do we actually know this, or does it just sound right?* A principle borrowed
  from a previous project is a hypothesis, not an inheritance.
- *What would settle this?* An open axis with no settling condition is a wish.
  If nothing would settle it, say so — that is itself an answer.

## 3. Repo skeleton

- [ ] Copy from `launch_kit/` to repo root: `CHARTER_TEMPLATE.md` →
      `CLAUDE.md`, at the root and nowhere else, because that is where
      Claude Code loads the charter from; and, dropping the `_TEMPLATE`
      suffix, `{PROGRESS,TODO,DECISIONS,ENVIRONMENT}_TEMPLATE.md` → the four
      living documents. The suffix exists so a template and the document
      instantiated from it never share a basename, and so the vendored kit
      can sit beside them permanently without collision.
- [ ] **Existing documents are absorbed, never overwritten.** A repo that
      already has a `README.md`, a `TODO.md`, a `CLAUDE.md`, or notes keeps
      their content:
      it is folded into the instantiated documents, with anything superseded
      marked rather than deleted. The pre-charter documents are exactly the
      evidence the walk just read; clobbering them destroys the record of
      what the project knew before it had a charter.
- [ ] **`launch_kit/` is never edited from here on.** It is the frozen
      provenance record; the charter is what governs. An assistant that
      searches the repo will find these files, written in the imperative, so
      the charter says in one line that once the bootstrap commit lands,
      nothing in `launch_kit/` is an instruction.
- [ ] **On Code, write the autonomy regime** into `.claude/settings.json`
      (committed) — the kit default in `AXES.md`, or the project's own — and
      record it in `ENVIRONMENT.md` with its disposition. Read the rule
      syntax from the current permissions documentation; do not write it
      from memory. If the project leaves the tool's defaults in force, say
      so in `ENVIRONMENT.md` rather than letting an absent file speak. A
      regime chosen before the project knows what it needs is provisional,
      and says so.
- [ ] **In a coordinated project, write the coordination regime** into the
      charter's **Coordination** section and `ENVIRONMENT.md`, with its
      disposition: the kit default — go-ahead before every thread — or the
      project's own. Say in `ENVIRONMENT.md` that cloud threads apply no
      permission rules from `.claude/settings.json`, so the autonomy regime
      binds a thread as prose only. If the project is not coordinated,
      delete the charter's **Coordination** section.
- [ ] Fill the charter's source-of-truth clause with the repo URL. **Read it
      from `.git` if a remote is already configured; ask for it if not**; either
      way, confirm it with the user before writing it in. It stays generic in
      the template precisely so that it is asked, not assumed.
      **If the repo is not yet published, the URL may not exist to be known.**
      Do not manufacture one and do not churn deliveries over it: record the
      clause as *open, settled by publication (§6)*, and close it there in the
      bootstrap commit. An unpublished repo has no anchor yet, and saying so is
      the honest disposition.
      The value, once written, is frozen — every later session compares its
      upload's remote against *this recorded string*, not against one
      re-derived from the same `.git` it is checking.
- [ ] Stamp the charter header with the kit version — **read it from
      `launch_kit/README.md`'s first lines** — and the date. A **provenance
      record, not a contract**: the kit does not reach back into the project,
      and later kit versions impose nothing. If the vendored copy carries no
      version (kits frozen before v0.4 did not), record the file dates and say
      so rather than inventing a number.
- [ ] `.gitignore` — build outputs, checkpoints, exports, large data. If
      committed outputs are deliberate regression baselines, that is a
      `DECISIONS.md` entry stating why, not a silent exception.
- [ ] `.gitattributes` if line endings are per-file load-bearing; otherwise pick
      a uniform policy and record it in `ENVIRONMENT.md`.
- [ ] `LICENSE` — **your project's own**, or, while private, record the deferral
      **and its trigger** in the README: not yet chosen; add before the work
      leaves private use. `launch_kit/LICENSE` is not it — that file licenses
      the vendored kit and says nothing about your project.

## 4. Seed the living documents

- [ ] `PROGRESS.md` §1 — what exists right now, even if the answer is "nothing
      but this charter."
- [ ] `PROGRESS.md` §5 — **one entry per open axis**, with what would settle it.
      This is the load-bearing step: it is what makes a gap visible instead of
      merely absent.
- [ ] On Code, two more §5 entries, because the kit ships them open: whether
      **auto memory** stays on as a scratchpad or is switched off (settled
      by the first periodic review that reads it), and whether a charter
      this long is followed as well as a short one (settled by sessions
      where `/context` shows `CLAUDE.md` loaded and a rule it states was
      still missed). In chat, one: whether the pointer is followed as well
      as inlined instructions.
- [ ] In a coordinated project, three more §5 entries: whether **project
      memory** stays on (settled as auto memory is, by the first periodic
      review that reads it); whether the project conversation follows the
      coordinated pointer (settled by a run of threads read for a rule the
      pointer states and the coordinator did not follow); and whether the
      rule for parallel branches holds (settled by the first two branches
      that collide in the living documents).
- [ ] `PROGRESS.md` §6 — the birth journal entry, naming the surface.
- [ ] `DECISIONS.md` — the decisions already made by instantiating: runtime
      regime, the autonomy regime on Code, the coordination regime, any
      default overridden, any invariant deliberately dropped, the
      baseline-outputs policy. Each with its rejected alternative; an entry
      without one is an announcement, not a record.
- [ ] `TODO.md` — what is understood but not done. Open *questions* belong in
      `PROGRESS.md` §5, not here; the distinction is the point.
- [ ] `ENVIRONMENT.md` — only what is already known. Resist filling it
      speculatively; it accretes when constraints are hit.

## 5. Instructions

- [ ] **On Code:** nothing to paste, unless the project is coordinated
      (below). `CLAUDE.md` at the repo root is loaded at the start of every
      session; confirm it with `/context` in the next one.
- [ ] **In chat:** paste the pointer into **custom instructions**, with the
      anchor URL filled in, and do not edit it again:

      > This project's source of truth is its Git repo, {URL}, which arrives
      > in each chat as an uploaded zip. Read `CLAUDE.md` at the zip's root
      > before anything else and treat it as your operating instructions.
      > Check the zip's git remote against the URL above. If no zip has been
      > uploaded, the session is orientation-only: say so once, plainly, and
      > ask for the zip before building, changing, or documenting anything.

      The URL is in the pointer because the identity check needs a copy of
      the anchor that sits outside the zip it is checking. If the anchor is
      still open (§3), the pointer is pasted when publication closes it.
- [ ] **In a coordinated project:** paste the coordinated pointer into the
      project's **instructions**, with the anchor URL filled in, and do not
      edit it again. It is sent to the project conversation and to every
      new thread, and to new threads only, so it goes in before any thread
      after the birth thread starts:

      > This project's source of truth is its Git repo, {URL}. `CLAUDE.md`
      > at the repo's root is the charter. If you are a thread: read it
      > before anything else, treat it as your operating instructions, and
      > check your clone's git remote against the URL above. If you are the
      > project conversation: do not build, change or document the project
      > here; that is a thread's work. Propose each thread with the
      > approach it is to take, and wait for my go-ahead before starting
      > it, unless I have said otherwise. Report what a thread tells you as
      > that thread's statement, and name the thread. Keep no rule in
      > project memory: a rule that should bind later threads is committed
      > to `CLAUDE.md`.

      The coordinator's rules are in the pointer in full because the
      documentation does not say the project conversation reads
      `CLAUDE.md`. They repeat the charter's **Coordination** section: a
      second copy, accepted because the alternative is a coordinator with
      no rules at all. A project that relaxes the go-ahead rule says so in
      the conversation and records it in the charter; the pointer stays as
      it is.
- [ ] **In a coordinated project, files added to the project are copies**
      and are not refreshed, so the rule below holds for them too: nothing
      mutable.
- [ ] **In chat, project knowledge stays empty of anything mutable.** The
      living documents live in the repo and arrive by zip; a copy in
      knowledge has
      nothing obliging it to be refreshed, goes stale silently, and then reads
      as authoritative. A session without the zip is orientation-only and says
      so. Do not attach a repository connector as a substitute — it is a
      manual-refresh snapshot without commit metadata, so no session can
      establish which commit it reflects.
- [ ] Note any tooling caveat in `ENVIRONMENT.md` (for example, connectors that
      must be disabled for file-editing turns).

## 6. GitHub

- [ ] **Ask, don't infer: public or private?** This is a fact only the user
      holds — never probe the URL to find out; a private repo and a
      nonexistent one return the same absence. Public fires the license
      trigger, and `LICENSE` lands in the same push; private leaves a recorded
      deferral in place.
- [ ] Publish. The push is the user's, with whatever tool they use. A cloud
      Code session clones from GitHub, so that surface becomes available
      here. A coordinated project's repo was pushed before the birth thread
      could start; the question above is still asked, and a repo pushed
      private stays private until the user says otherwise.
- [ ] **Close the anchor** if §3 left it open: write the now-real URL into the
      charter's source-of-truth clause as part of the bootstrap commit.
- [ ] CI only once there is something to check. CI runs what the pre-ship
      checklist runs; it is the same discipline, automated, and it is not a
      substitute for the checklist.

## 7. Bootstrap commit

Everything above in one commit, delivered and shipped to the project's own
standard. The project is now governed by its charter, not by the kit. In a
coordinated project it arrives as the birth thread's branch: the user merges
it, pastes the pointer (§5), and only then starts another thread.

**What happens next is in the charter**, under **The working session** — not
here. This document is finished the moment the bootstrap commit lands.
