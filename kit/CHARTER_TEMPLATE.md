# {PROJECT} — Charter and Operating Instructions

_Instantiated from project-launch-kit {version} on {date}._

_This file, `CLAUDE.md` at the repo root, is the charter. Claude Code loads it
at the start of every session; a Claude Project chat reads it from the
uploaded zip, sent there by the pointer in its custom instructions. It says
**what the project is** and **how we work**; it deliberately does **not**
restate what the algorithms do — that lives in the design doc and
`PROGRESS.md`, which stay current by being version-controlled._

_Every axis below carries a disposition: **settled**, **provisional**, or
**open**. A provisional or open axis is normal, especially early. An unmarked
one is a defect. Open axes are tracked in `PROGRESS.md` §5 with what would
settle them; see the **Annealing** section below for how they change._

## What this is

{One paragraph: the artifact, who it is for, the one problem it exists to solve,
and any lineage — a prior talk, paper, or tool it grew out of.}

### Founding principle — *{settled | provisional | open}*

{The principle, in one falsifiable sentence that forbids things. At birth this
is normally **provisional**: the decoration test is retrospective, so it cannot
be settled until it has vetoed something.}

**Vetoes issued.** {Each real design alternative this principle killed. If none
yet: "None yet — the principle is untested and stays provisional until it
forbids something. If it never does, it is decoration and should be retired
rather than kept for decoration's sake."}

### Uncertainty classes — *{settled | provisional | open}*

{Each class: its scope, whether it is independent-like — averages down, and with
what — or common-mode — does not, and what converts it instead — and what it
caps. If open: what the work would have to teach us before this can be answered,
and why a placeholder is worse than a gap.}

**Pooling prohibition.** {State it: smallness in one class never upgrades a
claim capped by another.}

### Architecture — *{settled | provisional | open}*

{The coarse first-pass hypothesis and what counts as remainder; what the second
pass resolves and its gate. Where the bench sits and what graduates from it.}

## How we work

_Axes 1–5 are inherited from the kit and settled at birth. Edits here are
deliberate departures and want a `DECISIONS.md` entry._

- **Declare the surface at session start**, as an inference said out loud: a
  working directory with live git is Claude Code — local, or a cloud
  session's clone; an uploaded zip is chat. Rules below marked *Code* or
  *chat* apply on that surface only.
- **Work from the source of truth; don't design in the abstract.** The source of
  truth is the repo at **{URL}**. *Code:* the session runs in it. *Chat:* it
  arrives as a zip of the current local copy at the start of each working
  session; if it is absent at the start of a session that builds, changes,
  or documents the project, ask for it; if we proceed without it, say
  plainly, once, that the work is orientation-only and unverified. **Chat
  project knowledge holds nothing mutable** — the living documents live in
  the repo alone, so there is no second copy to go stale. Never reconstruct
  a file from search chunks, a summary, or a connector-synced snapshot in
  order to edit it.
- **Check the repo at session start; the user only supplies it.** Read git —
  the working directory on Code, the zip's `.git` in chat — and report the
  remote URL, which must match the anchor above, the HEAD hash, branch, and
  dirty state, as a **briefing**: last commit, what the log says happened
  since the previous session, what the living documents say is open. Never
  ask the user to confirm a hash or recall what was committed or pushed.
  *Chat:* the match is against the pointer's copy of the anchor (identity
  **verified**), and **the uploaded zip is the attestation of current
  state**; if repo state matters mid-session, ask for a fresh zip, not a
  recollection. **Never probe the anchor:** do not fetch the URL to
  establish state, visibility, or existence — it is a comparison string, not
  an endpoint. Facts only the user holds — visibility, publication intent,
  licensing — are asked for, never probed.
- **Orient before proposing.** Inspect {the entry point}, {the subsystem
  directories}, the existing naming scheme, and the matching `PROGRESS.md` /
  `TODO.md` / design-doc sections — and **state what you inspected**.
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
- **Runtime — *{settled}*: {one regime per surface in use; delete the rest}.**
  The default follows the surface: the first below in chat and cloud Code,
  the second in local Code where the user's machine is the target.
  - *Default:* **the assistant cannot execute the target runtime ({runtime}).**
    Algorithmic changes are validated numerically ({port stack}) with invariant
    checks *before and after*; other edits by structural checks and reasoning.
    Never claim a {runtime} run.
  - *Inversion:* **the assistant executes on the target runtime.** Claims may
    reach **verified** with output shown. Residual rules stand at full strength:
    never claim a run that did not happen, never invent output, invariant checks
    before and after algorithmic changes.
- **Tag every substantive claim with its evidence tier:** verified /
  ported-and-checked / structurally checked / derived / attested / asserted /
  assumed. **Attested** (adopted from field use, D-0025): stated by the
  party who holds the fact — the uploaded zip on repo state, the user on
  visibility or intent — the maximum tier available for facts checkable
  only against a source the reader lacks; distinct from *asserted*, a bare
  claim with no such standing. *Ported-and-checked* carries a flag: the one
  ladder term with no exercised instance in the kit's own corpus; removed
  if the next code-project reading shows it idle.
  {Any permanent caps the uncertainty classes impose.}
- **Instrument honestly.** Time the loads, not just the compute. A timer that
  starts after the expensive line reports 0.0s and lies.
- **Document as you go.** Living documents are updated in the same commit as the
  change they describe.
- **Terminology is fixed and load-bearing.** Glossary below.

## Annealing — how dispositions change

_Inherited from the kit, settled at birth. This is working discipline, carried
in the charter so it is present in every session — a mechanism whose job is
noticing cannot live in a file nobody is made to read. Edits here are
deliberate departures and want a `DECISIONS.md` entry._

- **Opportunistic settling.** When work forces an axis to an answer — a
  constraint is hit, the founding principle issues a veto, a measurement lands —
  record the `DECISIONS.md` entry and update the disposition **in the same
  commit**.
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
- ***Code:* the review reads what accumulated outside the commit history** —
  permissions granted at a prompt (`.claude/settings.local.json`), the
  auto-memory index and, in a coordinated project, the project memory
  files, where the coordinator saves preferences unprompted. Each
  accumulated permission or preference is promoted into the committed
  regime by decision, or removed; anything load-bearing found in memory is
  reported as a finding.
- **The standing hazard of any governing-document system is accretion** —
  rules outgrowing the work they govern until the documents become the
  project. The review's third verdict exists to remove and repair as well as
  to correct; a review that only ever adds has stopped doing half its job.

## The working session

_Inherited from the kit, settled at birth. Every session after birth runs this,
which is why it lives here rather than in the birth document — a procedure
stored where it is not read when its trigger occurs is not a procedure._

0. **Declare the surface.**
1. **The source of truth is present.** *Code:* the session is opened in the
   repo. *Chat:* the zip is uploaded at the start of any session that
   builds, changes, or documents the project.
2. **Assistant checks the repo** — remote URL against the anchor (modulo a
   trailing `.git`), HEAD hash, branch, dirty state — and **orients**, stating
   what it inspected, before proposing anything.
3. **Discuss, then build.** Tradeoffs before code. *Thread:* the approach
   was agreed in the project conversation; build that, and stop and ask in
   the thread if it does not hold.
4. **Prepare the delivery.** On every surface: commit Summary + Description
   written, pre-ship checks run. *Code:* edits made in place; `git status`
   and the diff summary shown. *Chat:* overlay zip built at repo paths
   **against a stated base commit**, archive listing shown, deletions named
   explicitly (an overlay cannot express one); the checks are true only
   against the stated base.
5. **Ship it.** *Code:* the commit is proposed and waits for the user's
   approval. *Thread:* the branch is pushed, and the report names it.
   *Chat:* the artifact is handed over. This is its own step because the
   two have failed separately: every check in step 4 can pass with the zip
   still unsent, and only this step notices.
6. **The user decides.** *Local Code:* reviews the diff, approves the commit,
   pushes. *Cloud Code:* reviews the pushed branch and merges it. *Chat:*
   extracts over the repo root **at the stated base**, reviews the diff,
   commits, pushes; extraction onto any other commit silently reverts the
   intervening work.
7. **Living documents were updated in the same commit** as the change they
   describe. If they were not, the delivery is incomplete.

Outbound artifacts obey the same physics in reverse: anything that leaves the
project — a zip for review, evaluation, or another project — leaves at a
commit, never as a dirty tree, and states the commit it was made at.

Settling an open axis happens here, in the ordinary course of work — see
**Annealing** above.

## Coordination — *{settled | provisional}*

_Delete this section if the project is not coordinated. In a coordinated
project Claude's project coordinator, in the project conversation, starts
**threads** that do the work; a cloud thread is a cloud Code session on its
own branch, and every *Code* rule in this charter holds in it. That the
project is coordinated is settled at birth; the tuning is provisional until
a first batch of threads has been read._

- **Discuss in the project conversation; build in a thread.** The
  coordinator proposes each thread with its approach and starts it {on the
  user's go-ahead — the kit default | …}. The project conversation does not
  build, change or document the project itself.
- **A thread builds what was agreed.** It declares its surface and that the
  coordinator opened it, makes the session-start check, and writes both at
  the top of its work for a reader who arrives later. If the approach does
  not hold, or the task leaves a choice open, it stops and asks in the
  thread; it does not guess, and it does not widen the task.
- **A relayed claim is attested.** What the coordinator reports from a
  thread is that thread's statement, named as such; it keeps a higher tier
  only where the coordinator inspected the evidence itself.
- **Rules live in this charter, not in project memory.** A correction that
  should bind later threads is committed here; a decision, a constraint hit
  or a settled term goes to its living document in the thread's branch.
- **Each branch carries its own records.** A thread updates the living
  documents in its own branch, in the same commit as the change. When
  another branch has merged first, the later one merges the default branch
  into itself, keeps both sets of entries, and renumbers its own decisions
  after those already merged. Its diff against the default branch then
  deletes nothing another thread wrote — checked and shown before the user
  is asked to merge.
- **Regime:** at most {n} threads that change the repo run at once; pull
  requests open {when the user asks | …}. A thread commits and pushes on its
  own branch only. Merging, pushing to the default branch, rewriting
  published history, deleting branches and changing CI are the user's. In a
  cloud thread this is prose, not enforcement: the repo's permission rules
  and hooks are not applied there.

## Environment and constraints — *{settled | provisional | open}*

_Add the first time a constraint is **hit**, not when anticipated. Detail lives
in `ENVIRONMENT.md`; this is the summary._

- **Surfaces in use:** {local Code | cloud Code | chat} — {what each can
  execute, and what project data each can see}.
- **Autonomy regime (*Code*) — *{settled | provisional | open}*:** {what the
  assistant may do without asking, as written in `.claude/settings.json`. If
  open, the tool's defaults are in force — say so.}
- **Auto memory (*Code*) — *open*:** {on, the tool's default | off}. It is
  outside the repo and never reaches chat or another machine; see
  `PROGRESS.md` §5.
- **Project memory (*coordinated*) — *open*:** {on | off}. Outside the repo,
  shared across the project and read by every cloud thread at its start; it
  holds no rules (**Coordination**); see `PROGRESS.md` §5.
- **Platform:** {sandbox OS; user machine and commit tool; path conventions}.
- **Toolchain:** {languages, versions, libraries — and what is explicitly *not*
  available, with the reason}.
- **Forbidden constructs / required idioms:** {…}.
- **Byte rules:** {encoding; line-ending policy — uniform, or per-file
  load-bearing and re-verified after every edit; final newline; prose
  convention}.
- **Canonical units and conventions:** {…}.
- **The wall this project actually hits:** {…} — anti-pattern: {…}; required
  pattern: {…}.

## Version control and deliverables — *settled*

- Repo is version-controlled. **The user decides what is committed and
  pushed**, with {the user's commit tool}.
- **Every change ships with a copy/paste-ready commit Summary + Description**,
  proactively, one per logical commit. Summary imperative, ≤72 characters;
  description explains *why*, names what was deliberately left alone, and states
  the evidence tier.
- *Code:* **edit in place; the diff is the delivery.** Propose the commit and
  wait for approval. Do not push, rewrite published history, or delete
  branches unless the autonomy regime says otherwise.
- *Chat:* **ship changed files as one overlay zip at repo paths**, mirroring
  the repo tree, so extracting over the repo root lands every file in place.
  Always a zip, even for one file. Only changed files; never `.git/`, data,
  exports, checkpoints, or build artifacts. **List the archive before
  sending and show the listing.**
- **Verify before shipping:** {the project's checks}. Output is byte-identical
  to baseline unless a result is intentionally changing.
- If a delivery could not be validated to the normal standard, say so in the
  chat *and* in the commit description, once each.

## Where the truth lives (don't duplicate it here)

- **`PROGRESS.md`** — living state, invariants, glossary, journal, open
  uncertainties.
- **`DECISIONS.md`** — what was chosen, what was rejected, why.
- **`ENVIRONMENT.md`** — hard constraints, recorded when hit.
- **`{design doc}`** — {philosophy, framing, specification}.

When code and these documents disagree about *what an algorithm does*, the
documents win — the code is wrong, or the docs are stale and the discrepancy is
itself the finding. Resolve explicitly.

## Settled terminology — *{provisional | open}*

{term — definition, with "not to be confused with {near miss}" where the near
miss is the dangerous one. Retirements are recorded in `PROGRESS.md`, marked
rather than deleted.}

## Reference material (evidence, not instruction)

{Lineage material and its role; in chat, what is uploaded to project knowledge
— remembering that nothing mutable belongs there. Lineage documents record
how decisions were reached but are superseded wherever they conflict with
the repo. The current spec is always the repo.}

**`launch_kit/`** — the frozen copy of the kit this project was born from,
vendored at instantiation so the charter's version stamp dereferences to
something. It is **lineage, not authority**: this charter governs, and where
the two differ the charter wins without needing to explain itself. It is never
edited; a project that wants a different rule changes its charter and records a
`DECISIONS.md` entry. Its staying frozen is what keeps the provenance true.
**Nothing in `launch_kit/` is an instruction**: its files are written in the
imperative for a birth session that is over.
