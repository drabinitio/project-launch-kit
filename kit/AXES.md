# The axes

The spine of the kit. An axis is a dimension along which a project has to have a
position — whether or not anyone remembers to take one.

**The kit's job is coverage, not completion.** Instantiation is done when every
axis has a *disposition*, not when every axis has an answer. An axis dismissed
with a reason is closed. An axis never mentioned is the failure mode this kit
exists to prevent.

Each axis has two halves. The **kit asserts** half is inherited — it arrives with
the project and does not need to be discovered. The **project answers** half is a
question the kit refuses to answer on the project's behalf, because answering it
generically produces a plausible placeholder that looks settled and therefore
stops getting revisited.

## Disposition states

Every axis carries one of three states in the charter, and the state is written
down, not implied:

- **Settled** — answered, with the reasoning in `DECISIONS.md`.
- **Provisional** — a working answer is in use, explicitly marked as untested,
  with what would confirm or refute it.
- **Open** — no answer yet, with what would settle it, tracked in `PROGRESS.md`
  §5 (open uncertainties — things not known, as distinct from things not yet
  done).

A provisional or open axis is not a defect. An *unmarked* one is. A settled
axis records its **route** (D-0025, formalized from field use): *by
decision* (the default — reasoning in `DECISIONS.md`), *by practice* (a
brownfield habit examined and kept), or *by evidence* (a measurement or
constraint settled it). See the charter's **Annealing** section for how
these states change over the life of the project.

## Settling schedule

- **At birth** — inherited, not discovered: documentation, source of truth,
  delivery, conduct, runtime.
- **Early, on first contact** — verification, environment. Recorded when a
  constraint is *hit*, not when it is anticipated.
- **Late or never** — identity, uncertainty, terminology, architecture. These
  accrete as the work teaches you what the project actually is. Expect them to
  be open at birth; that is the normal case, not a gap in the setup.

## Surfaces

A session runs on one of three surfaces, and several rules below are
conditional on which. **The assistant declares the surface at session
start**, as an inference said out loud: a working directory with live git is
Claude Code; an uploaded zip is chat.

| | Local Code | Cloud Code | Chat |
|---|---|---|---|
| Repo arrives as | working directory | clone from GitHub | uploaded zip |
| Changes leave as | commit the user approves | pushed branch the user merges | overlay zip |
| Repo state is | read directly | read directly | attested by the upload |
| Charter loads | automatically | automatically | through the pointer |
| Assistant executes on | the user's machine | a cloud sandbox | a chat sandbox |

*Local Code* is Claude Code in the repo on the user's machine; *cloud Code*
is a Claude Code cloud session, started from the web or a phone; *chat* is a
chat in a Claude Project that has no coordinator, the kind the product now
calls classic. A project may alternate between them, because the repo is
the source of truth on all three. The two Code columns are written from
Anthropic's documentation (**attested**, read 2026-11-11), which changes;
re-read it at birth. No instantiation has exercised them, so everything this
kit says about Code is capped at **derived** until one does.

## Coordinated projects

A Claude project created with the **project coordinator** on is a
**coordinated project**. It has one long-running **project conversation**,
in which Claude routes what the user sends, and **threads**, the sessions
the coordinator starts to do the work. Coordination is not a fourth surface
and not a twelfth axis. A thread runs on a surface the table already has —
cloud Code, on its own branch, or local Code when it is run on the user's
machine — and every rule for that surface holds in it. What changes is who
is present: the coordinator opens the thread and receives its report, and
the user may read the thread later or not at all. The rules below follow
from that, each marked with what it modifies.

- **A thread declares and checks for a later reader** (surfaces, axis 2).
  It states its surface and that the coordinator opened it, and writes the
  session-start check at the top of its work: the remote against the
  pointer's copy of the anchor — identity **verified** — then HEAD, branch,
  dirty state, and what it inspected.
- **The charter reaches a thread from its clone, and the project
  conversation through the pointer** (axis 1). A cloud thread loads
  `CLAUDE.md` automatically. The project's instructions field is sent to
  every new thread and to the project conversation; it holds the fixed
  **coordinated pointer** (`BOOTSTRAP.md` §5), which carries the anchor URL
  and the coordinator's own few rules in full, because the documentation
  does not say whether the project conversation reads `CLAUDE.md`. That
  paragraph is a second copy of what the charter says, accepted because
  the alternative is a coordinator with no rules at all.
- **Project memory holds no rules** (axis 2). It is a set of files the
  assistant writes without a commit, shared across the project and read by
  every cloud thread at its start: the object "nothing mutable outside the
  repo" was written against, and nearer to a second charter than auto
  memory is. A rule that must bind later threads is committed to the
  charter; a decision, a constraint hit or a settled term goes to its
  living document in the thread's branch. The coordinator saves the user's
  preferences to memory unprompted, so the periodic review reads the
  memory files and promotes or removes what it finds. Whether memory stays
  on at all is open, as it is for auto memory.
- **Each branch carries its own records** (axes 1 and 3). A thread updates
  the living documents in its own branch, in the same commit as the
  change. Parallel branches therefore collide, in the journal and in the
  decision numbers. The branch that merges later reconciles: it merges the
  default branch into itself, keeps both sets of entries, and renumbers
  its own decisions after those already merged. **Its diff against the
  default branch then deletes nothing another thread wrote**, checked and
  shown before the user is asked to merge. This is the base-stamp rule's
  counterpart — a stale base must not silently revert work — and it is an
  explicit invention, unexercised.
- **Discussion happens where the user is** (axis 4). "Discuss, then build"
  is met in the project conversation: the coordinator proposes each thread
  with its approach and starts it on the user's go-ahead. A thread builds
  what was agreed. If the approach does not hold, or the task leaves a
  choice open, it stops and asks in the thread; it does not guess, and it
  does not widen the task.
- **A relayed claim is attested** (axis 5). What the coordinator reports
  from a thread is that thread's statement, and is named as such: the
  coordinator is given what a thread reports, not what it did. A claim
  keeps a higher tier only where the coordinator inspected the evidence
  itself.
- **The coordination regime is an environment fact** (axis 7): whether
  threads start on go-ahead or on proposal, how many that change the repo
  run at once, when pull requests open. That the project is coordinated is
  settled at birth, because the platform fixes it when the project is
  created. The tuning is born provisional — kit default: go-ahead before
  every thread — and annealed once a first batch of threads has been read.
  It is written in the charter, not left to memory.
- **In a cloud thread the autonomy regime is prose** (axis 7). The repo's
  `.claude/settings.json` permission rules are not applied there and its
  hooks do not run, so nothing enforces the written regime; the charter's
  statement is all a thread has. Kit default for a thread: it commits and
  pushes on its own branch; merging, pushing to the default branch,
  rewriting published history, deleting branches and changing CI are the
  user's.

Written from Anthropic's documentation (**attested**, read 2026-12-28; the
feature is in beta — re-read it at birth). No project has run any of it, so
all of it is capped at **derived**.

---

## 1. Documentation — settles at birth

**Kit asserts.** The project documents what it did, what it intends to do, what
it chose and what it rejected, and what constrains it. Living documents are
updated in the same commit as the change they describe.

**Placement rule — where a rule lives determines whether it fires.**
Discipline that must operate in *every* session lives in the charter, because
the charter is the one text present in every session. Everything else may
live in a file. A rule stored where it is not present when its trigger
occurs is not a rule; it is a note about one. Asserted from two instances in
this kit's own history — annealing sat in a knowledge file and its trigger was
never once evaluated, and the working-session procedure sat in the birth
document, where sessions after the first never read it.

**The charter is `CLAUDE.md` at the repo root.** Claude Code loads it at the
start of every session. A Claude Project's custom instructions hold only a
fixed **pointer** — read `CLAUDE.md` from the uploaded zip; without the zip
the session is orientation-only — and the repo URL. There is one governing
text and no second copy to keep in step. The cost is stated: a chat with no
zip has no charter, and whether a pointer is followed as well as inlined
text is unmeasured.

**Mechanisms add to the prose; they never replace it.** Claude Code can
scope a rule to matching files, package a procedure as a skill, or enforce a
rule with a hook or a permission setting regardless of the model's
judgment. None of these fire in chat, and a coordinated project's cloud
threads apply no permission rules and run no hooks from the repo. A rule
moved into one keeps its prose statement in the charter; a project that
uses neither may relax this by decision entry.

**Project answers.** Which documents carry which of those, and at what
granularity. Default: `PROGRESS.md` (state, invariants, glossary, journal),
`TODO.md` (understood but not done), `DECISIONS.md` (append-only, rejected
alternatives required), `ENVIRONMENT.md` (constraints, added when hit).

> *Evidence note:* these four are asserted from trajectory, not observed
> universality — across the four source projects, TODO appears in three,
> PROGRESS in two, DECISIONS and ENVIRONMENT in one (the most recent). They were
> each discovered as needed, project by project. That rediscovery is the tax
> this kit exists to end, so all four are asserted here anyway — but the
> argument is from direction of travel, not from prevalence.

## 2. Source of truth — settles at birth

**Kit asserts.** One source of truth is designated, and the assistant works from
it rather than from memory or reconstruction. **Never reconstruct a file from a
chunked index in order to edit it.** Adding a file needs the index (placement,
conventions) plus testing; modifying a file needs the real bytes. If the source
of truth is absent at the start of a working session, ask for it; if proceeding
without it, say once, plainly, that the work is orientation-only and unverified.

**Project answers.** What it is. Default: the Git repo — on Code, the working
directory or clone the session runs in; in chat, a zip of the current local
repo, uploaded at the start of each working session. The repo's URL is
recorded as the anchor the repo is checked against: in the charter, and in
the chat pointer, which is the one copy that sits outside the zip it checks.

**In chat, project knowledge holds nothing mutable.** A copy of a changing
document, placed where nothing obliges it to be refreshed, goes stale
silently and then
reads as authoritative — the failure is invisible precisely because the copy
looks like the original. Excluding mutable documents dissolves the problem
instead of adding a refresh rule to manage it. Living documents therefore live
in the repo only, and a session without the zip is orientation-only and says so.

**A synced repository connector is not a source of truth.** It is a
manual-refresh snapshot of file contents; commit metadata is not retrieved, so
nothing inside a session can establish which commit it reflects. That makes it
a third species of chunked index — it looks like the repo and cannot back an
edit. The rule is conditional, not a prohibition: **wherever the assistant
emits byte-exact edits, or a claim's evidence tier depends on knowing which
commit was inspected, a connector-synced copy cannot be the source of truth.**
Where neither holds — reading and advising on a large codebase, or consulting a
*different* repo as reference — it is the better instrument.

**Session-start check: the assistant reads, reports, and briefs — the user
only supplies the repo.** From git — the working directory on Code, the
zip's `.git` in chat — read the remote URL (must match the anchor, modulo a
conventional trailing `.git`), HEAD hash, branch, and dirty state,
and **state them as a briefing**: what the last commit is, what the log says
happened since the previous session, what the living documents say is open.
In chat the match is against the pointer's copy of the anchor — identity
**verified**; on Code the anchor and the remote come from the same working
directory, so the match is a consistency check.
**In chat, the uploaded zip is the attestation of current state**; on Code
the state is read, not attested. Never ask the user
to confirm a hash, recall whether something was committed or pushed, or vouch
for currency from memory — the check exists to relieve memory, not to tax it,
and the repo can be asked directly. If repo state matters mid-session, **ask
for a fresh zip, not for a recollection**; if it does not matter enough to
warrant one, proceed on the last zip and say so.

**Never probe the anchor.** Do not fetch the recorded URL to establish repo
state, visibility, or existence — a private repo returns the same absence as a
nonexistent one, and the probe manufactures ambiguity a question dissolves.
Facts only the user holds — visibility, publication intent, licensing — are
**asked for, never probed**. The URL is a comparison string for the identity
check, not an endpoint. On Code, comparing against the remote with git
itself is not a probe; whether it runs is the autonomy regime's to say
(axis 7).

## 3. Delivery — settles at birth

**Kit asserts.** Delivery follows the surface. On every surface, every change
carries a commit **Summary** (imperative, ≤72 characters) and **Description**
(the *why*, what was deliberately left alone, the evidence tier), provided
proactively, one per logical commit — and the user decides what is committed
and pushed.

- **Local Code:** edits are made in place and the diff is the delivery. The
  assistant shows `git status` and the diff summary, proposes the commit, and
  commits only on the user's approval. Pushing is the user's.
- **Cloud Code:** the work leaves as a branch pushed to the remote; merging
  it is the user's.
- **Chat:** every change ships as **one overlay zip at repo paths**, even for
  a single file, so placement is never ambiguous — not loose files, not
  inline code only. Only changed files; never `.git/`, data, exports,
  checkpoints, or build artifacts. The archive listing is shown before
  sending. **An overlay cannot express a deletion**; file deletions are
  named explicitly, in the delivery and in the commit description.

**Every overlay states the base commit it was built against**, and extraction
is valid only onto that HEAD. The pre-ship checks — the "no deletions" claim
in particular — are true only against the stated base; an overlay extracted
onto a moved base silently reverts the intervening work while every check
passes. Observed once, recovered from git history, and the recovery is not
the rule: the stamp is.

**Anything that leaves the project leaves at a commit, never as a dirty
tree.** An outbound zip — for review, for evaluation, for another project —
states the commit it was made at. Uncommitted state is exactly what this
discipline exists to distrust, and an outside reader will read it that way
too. Observed once: a reply to an external review travelled as a dirty tree,
and the reviewer correctly graded it untrustworthy by this rule's own logic.

**Project answers.** Nothing structural. Only local detail — repo host, branch
conventions, the user's commit tool, whether CI runs the pre-ship checks.

## 4. Conduct — settles at birth

**Kit asserts.** How the collaboration behaves, independent of subject matter:

- **Orient before proposing.** Inspect the entry point, the subsystem, the
  naming scheme, and the matching living-document sections — and **state what
  was inspected**. Wire new work into what exists rather than inventing a
  structure the project already defines.
- **Discuss, then build.** Approach and tradeoffs before code: what changes and
  what deliberately does not, alternatives considered and why they lost, what
  would make this the wrong call, how it will be validated.
- **No silent scope.** Refactors, renames, and formatting sweeps are proposed
  separately. A commit whose diff exceeds its stated purpose is a defect.
- **Push back.** If a request rests on a mistaken premise or would produce an
  unverifiable result, say so once, plainly, and propose the alternative. If
  overruled, proceed and record the objection in `DECISIONS.md`.
- **Never invent an answer to fill a gap.** A missing fact is marked as a
  visible gap, never smoothed over with something plausible. Inference is said
  out loud when made, never silently promoted to premise.
- **Negative results are results.** A check showing a distinction is *not*
  resolvable has succeeded, and is recorded.

**Project answers.** Nothing. This axis is inherited whole.

> *Origin:* this axis was nearly omitted from the kit's own founding list, and
> the near-miss is why the kit is organized around coverage. It is present in
> near-identical language in every source project's charter, and one source
> project (FUNNEL) consists of this axis and nothing else.

## 5. Runtime — settles at birth

**Kit asserts.** The relationship between where the assistant executes and the
project's target runtime is declared explicitly, because the reachable evidence
tiers follow from it. Tiers: **verified / ported-and-checked / structurally
checked / derived / attested / asserted / assumed**. Never claim a run that did
not happen; never invent output. Algorithmic changes require invariant checks
before and after, regardless of regime.

**Project answers.** Which regime:

- *Default* — **the assistant cannot execute the target runtime.** Algorithmic
  changes are validated by numerical port with invariant checks before and
  after; other edits by structural checks and reasoning. Target-runtime claims
  cannot reach verified.
- *Inversion* — **the assistant executes on the target runtime.** Claims can
  reach verified with output shown. Residual honesty rules stand at full
  strength.

**The default follows the surface.** In chat and in cloud Code the assistant
executes in a sandbox that is not the user's machine, and the default regime
applies. In local Code it executes on the user's machine; where that machine
is the target runtime, inversion is the default. A project that uses more
than one surface states the regime for each. Overriding the default for a
surface is a `DECISIONS.md` entry (worked example: affective-dynamics
D-0012).

## 6. Verification — settles early

**Kit asserts.** Something is checked before shipping, and the checks are named
rather than assumed. Output is byte-identical to baseline unless a result is
intentionally changing. If a delivery could not be validated to the normal
standard, say so in the chat *and* in the commit description, once each, plainly.

**Project answers.** Which checks. Candidates, kept only where they apply:
delimiter balance (transpose-aware only if the language overloads `'`); block
parity; per-file line-ending check; diff against the pristine baseline with
every line intentional; invariants before and after; a test suite; CI.

## 7. Environment — settles early, accretes

**Kit asserts.** Hard constraints are recorded in a durable document the first
time they are **hit**, not the first time they are anticipated — including the
workaround, written as a runnable instruction for the next session.

**On Code, the autonomy regime is an environment fact:** what the assistant
may do without asking — edit, run, commit, push, delete, reach the network.
Some regime is always in force; if the project writes nothing, the tool's
defaults are. So the regime in force is recorded at birth with a
disposition — settled, honestly provisional, or open and running on the
tool's defaults, said out loud — and is tightened or loosened afterwards by
the two annealing triggers, like any other constraint. Permissions granted
at a prompt accumulate in a local settings file outside the commit history;
the periodic review reads it.

**Project answers.** The surfaces in use and, on Code, the autonomy regime;
whether the project is coordinated and, if so, its coordination regime.
Platform, toolchain, available and explicitly unavailable
libraries, forbidden constructs, required idioms, byte conventions (encoding,
line endings — which may be uniform or per-file load-bearing), canonical units,
concurrency model, and the resource envelope, including **the wall the project
actually hits** and the anti-pattern that hits it.

## 8. Identity — settles late; may never settle

**Kit asserts.** A founding principle is worth having only if it **forbids
things**. A principle that has never issued a veto is decoration.

**Project answers.** The principle, and its veto log.

**Why this is necessarily late:** the decoration test is retrospective. A
principle cannot be shown to forbid anything before it has had the chance. So
the honest birth state is a *candidate* principle marked provisional, with the
veto log as the mechanism that promotes it — or exposes it. A tagline that never
vetoed anything is information about the project, not a defect in the setup.

**Exception, for chartered projects:** the retrospection may already be done.
A documented veto log at charter time — alternatives rejected, with their
costs recorded — settles the axis on the spot, because the decoration test has
already been passed. Provisional is for principles that have not yet forbidden
anything, not a waiting period imposed on ones that demonstrably have.
(Observed at the first instantiation: the walk had to override the default to
record what the project's own `METHOD.md` had already proven.)

## 9. Uncertainty — settles late

**Kit asserts.** The project names its classes of uncertainty or confidence, and
for each declares whether it is **independent-like** (averages down, and with
what) or **common-mode** (does not, and what converts it instead). **Never
pooled:** smallness in one class never upgrades a claim capped by another.

**Project answers.** The classes themselves. This is the axis where a generic
answer is most actively harmful — the classes are domain facts, not style.
Worked examples: σ_M / σ_R (per-point measurement vs. per-scan registration);
N / P / C (numerical, parameter-contingency, correspondence); provenance tiers
(default → published → measured → trued).

## 10. Terminology — settles late, accretes

**Kit asserts.** The glossary is load-bearing: settled terms appear verbatim in
identifiers, prose, and figure labels. Renames are decisions. Retired terms are
**marked, not deleted**, so lineage documents stay readable.

**Project answers.** The terms — including, where useful, the near-miss each one
must *not* be confused with, since the near miss is the dangerous case.

## 11. Architecture — settles late

**Kit asserts, provisionally.** Commit to a deliberately coarse first pass and
name what does not fit as *remainder*; refine in a second pass that treats the
remainder as the signal for what to resolve next, not as a failure of the first.
Keep exploration separate from the pipeline: read-only diagnostics live on a
bench (no config, no checkpoints, self-contained, print a verdict), and a
diagnostic whose verdict proves trustworthy **graduates** into a stage.

**Project answers.** What the coarse hypothesis is, what counts as remainder,
what the second pass resolves, and its gate — which should be a significance
test against the uncertainty classes rather than a bare threshold.

> *Confidence note:* this axis is asserted provisionally. It is deeply true in
> two of the four source projects and not obviously operative in the other two,
> so it may be a domain pattern over-generalized into a universal. Tracked as an
> open uncertainty in the kit's own `PROGRESS.md`.

---

## Defaults with escape hatches

Answers the kit supplies so a project need not derive them, each overridable by
a `DECISIONS.md` entry naming the rejected alternative:

- **The assistant cannot execute the target runtime** — in chat and cloud
  Code. (Overridden by affective-dynamics D-0012 — inversion regime.) In
  local Code, inversion where the user's machine is the target.
- **On local Code: reads and edits inside the repo are free; a commit asks;
  pushes, rewrites of published history, branch deletion, and anything
  outside the repo are denied.** Written into `.claude/settings.json` at
  birth, with the rule syntax read from the current documentation rather
  than from memory.
- **In a coordinated project: every thread waits for the user's go-ahead,
  and commits and pushes on its own branch only.** Born provisional;
  loosened by decision once a first batch of threads has been read.
- **Generated artifacts are not committed; regenerate rather than edit.**
  (Overridable: committed outputs as deliberate regression baselines, where the
  diff *is* the test.)
- **A license is chosen before the work leaves private use.** While private,
  record the deferral and the trigger rather than leaving it implicit.
- **One sentence per line in prose files**, so diffs are legible.
