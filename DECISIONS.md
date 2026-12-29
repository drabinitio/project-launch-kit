# DECISIONS

One entry per decision that would be expensive to revisit or surprising to a
newcomer.
An entry that omits the rejected alternative is not a record, it is an
announcement.
Newest first. Append-only: superseded decisions are marked, not deleted.

## D-0040 — A project moves onto the coordinator in the new project, first

- **Date:** 2026-12-28
- **Status:** accepted; the order is the user's, over the assistant's first
  proposal

**Context.** The user has existing projects to convert, kit-stamped and
not, and proposed handing each the current kit to evaluate itself against.
An upgrade makes a new project holding copies of the original's
instructions, files and memory; the original is archived and can be
restored (attested).

**Decision.** `kit/README.md`'s retrofit section gains the sequence. The
original is left exactly as it was, and is not deleted. The conversion is
the new project's first task and its only one, made through the
charter-amendment route or the kit-as-reference review and landing as one
thread, one branch, one pull request. A charter that is not `CLAUDE.md`
does not load in a thread, so adopting it is the first amendment to
consider. The merge is the point of no return; after it the instructions
become the coordinated pointer (D-0036) and other threads may start. The
kit adds no tool: the four retrofit tools are the route, and the project
adopts on merit (D-0007 stands).

**Alternatives rejected.** *Re-charter the classic project first, then
upgrade it* — the assistant's proposal; lost to the user's point that a
restore would then bring back a project that no longer works as a chat.
*A walk of the changelog from the project's stamped version* — the
alternative D-0007 rejected. *Say nothing until a conversion has run* — the
assistant's later lean; the conversions are the user's next work, and
without a written order each would be improvised.

**Consequences.** Easier: both kinds of target have a written order.
Harder: the sequence is unexercised, and the platform it describes is in
beta. Forecloses: nothing.

**Evidence.** Platform behaviour attested (documentation read 2026-12-28;
the help article, source of the do-not-delete point, read only through a
summarising fetch). The sequence is derived. The user's figure of 30 days'
retention for the original was not found in either page and is not in the
kit.

## D-0039 — Each branch carries its own records; the later branch reconciles

- **Date:** 2026-12-28
- **Status:** accepted

**Context.** Living documents are updated in the same commit as the change.
In a coordinated project several threads work at once, each on its own
branch (attested), and each adds a journal entry at the head of
`PROGRESS.md` §6 and may add a decision at the head of `DECISIONS.md` under
the next number. Two such branches conflict at merge, or take one number
for two decisions. The kit had no rule.

**Decision.** A thread writes its records in its own branch, as any session
does. The branch that merges later merges the default branch into itself,
keeps both sets of entries, and renumbers its own decisions after those
already merged. Its diff against the default branch then deletes nothing
another thread wrote; that is checked and shown before the user is asked to
merge. A decision's number is final when its branch merges.

**Alternatives rejected.** *Threads leave the living documents alone and a
later step writes them* — breaks the same-commit rule and puts the record
behind the work, the drift this kit exists against. *One file per thread,
assembled later* — the usual tool for this collision, and probably the
right one if collisions prove frequent; it changes the four-document
structure on no evidence yet. *One writing thread at a time, as a kit
rule* — a project may choose it in its regime (D-0037); as a rule it
removes the reason to coordinate. *The user resolves the conflict at
merge* — the user only supplies the repo.

**Consequences.** Easier: the same-commit rule holds in every branch.
Harder: a reconciliation made by the assistant can drop the other side's
entry, the overlay-on-a-moved-base failure in a new form, and the deletion
check is the only guard; commit messages on a branch may cite a number
that later changed. Forecloses: nothing.

**Evidence.** An explicit invention with no instance. The failure it guards
against was observed once, 2026-08-02, in its overlay form.

## D-0038 — Project memory holds no rules

- **Date:** 2026-12-28
- **Status:** accepted

**Context.** Project memory is a set of files the assistant writes, on
request or unprompted, shared across a coordinated project; every cloud
thread reads its index at start (attested). The documentation offers it as
the place for corrections and decisions. It is not auto memory, which
stays on one machine, and the 1.0 template's auto-memory line does not
describe it.

**Decision.** A rule that must bind later threads is committed to the
charter; a decision, a constraint hit or a settled term goes to its living
document in the thread's branch. Project memory may hold the assistant's
notes. The periodic review reads it and reports anything load-bearing as a
finding. Whether it stays on at all is open, with auto memory. Files added
to a coordinated project are copies, and hold nothing mutable either.

**Alternatives rejected.** *Use it as documented* — it is read by every
thread and changes without a commit, which makes it a second charter
nobody reviews: D-0012's object in a stronger form. *Switch memory off* —
the only switch the documentation names is the account's (attested), so
the kit cannot ask it of one project. *Leave it to the review alone, as 1.0 does
for auto memory* — auto memory reaches one machine; this reaches every
thread.

**Consequences.** Easier: one governing text. Harder: a correction goes
into a commit where the platform offers a quicker place; the coordinator
saves preferences to memory regardless, so the review has more to read.
Forecloses: nothing.

**Evidence.** Derived.

## D-0037 — Coordination is an environment fact; a thread's autonomy is prose

- **Date:** 2026-12-28
- **Status:** accepted

**Context.** The user tells the coordinator how many threads to run,
whether to propose them first, and when to open pull requests; these are
instructions it keeps to, not enforced settings, and it saves them to
project memory unprompted (attested). D-0031 writes the autonomy regime
into `.claude/settings.json`; a project's cloud threads do not apply that
file's permission rules or run its hooks, and run in auto mode where it is
available (attested).

**Decision.** The coordination regime — go-ahead or not, how many threads
that change the repo run at once, when pull requests open — is recorded at
birth under axis 7, in the charter's **Coordination** section and
`ENVIRONMENT.md`, with a disposition, and is tightened or loosened by the
two annealing triggers. The periodic review reads the project memory files
and promotes each saved preference into the charter by decision, or
removes it. In a cloud thread the autonomy regime binds as prose only, and
the kit says so. Kit default for a thread: commit and push on its own
branch; merging, the default branch, published history, branch deletion
and CI are the user's. D-0033's relaxation narrows to match: a rule may
lose its prose only in a project that uses neither chat nor coordinated
threads.

**Alternatives rejected.** *Leave the tuning in project memory, where the
platform puts it* — a regime that changes without a commit is the drift
D-0031 found in the local settings file. *Ship a default thread limit* — a
number with no instance behind it; the project states its own. *Treat
`.claude/settings.json` as the regime in threads too* — it is not applied
there, and a written rule nothing enforces reads as a guarantee unless the
kit says otherwise.

**Consequences.** Easier: the regime in force is the one written. Harder:
nothing mechanical holds a cloud thread to it; a thread run on the user's
machine is local Code and does apply the settings file, so one project can
have both. Forecloses: nothing.

**Evidence.** Mechanism attested. The design is derived.

## D-0036 — A coordinated project's instructions hold a coordinated pointer

- **Date:** 2026-12-28
- **Status:** accepted

**Context.** D-0028 put a fixed pointer in a chat project's custom
instructions. A coordinated project sends its instructions field to every
new thread and to the project conversation (attested). The chat pointer
says the repo arrives as a zip and stops the session without one; a thread
has a clone. A cloud thread loads `CLAUDE.md` from its clone; the
documentation does not say that the project conversation does.

**Decision.** The field holds a second fixed text, the coordinated pointer
(`kit/BOOTSTRAP.md` §5): the anchor URL; for a thread, read `CLAUDE.md` and
check the clone's remote against the URL; for the project conversation,
its own rules in full — no building in the conversation, propose and wait,
relay as the thread's statement, no rules in memory. It is pasted after
the bootstrap merges and before a second thread starts, because a change
to the instructions reaches new threads only (attested).

**Alternatives rejected.** *Reuse the chat pointer* — false in a thread,
and it stalls one. *Leave the field empty* — a thread would still load its
charter, but its identity check would lose the one copy of the anchor
outside the clone, and the coordinator might have no rules at all. *Mirror
the charter into the field* — D-0028 removed the mirror, and the field is
capped at 16,000 characters (attested), which the unfilled template now
exceeds.

**Consequences.** Easier: the coordinator has its rules wherever it reads
from. Harder: those rules exist twice, in the pointer and in the charter's
**Coordination** section — the duplication D-0028 removed, accepted here
for one paragraph of fixed text. Forecloses: nothing.

**Evidence.** Derived. Whether the project conversation follows the pointer
is an open uncertainty a coordinated project seeds.

## D-0035 — Discussion moves to the project conversation; relays are attested

- **Date:** 2026-12-28
- **Status:** accepted

**Context.** Axis 4's "discuss, then build" and the session-start briefing
address a user who is present. A thread is opened by the coordinator and
reports to it, and the coordinator is given what a thread reports, not
what it did (attested). The user may open a thread and write in it, or
never look.

**Decision.** The coordinator proposes each thread with its approach and
starts it on the user's go-ahead: the kit default, born provisional. A
thread builds what was agreed, and stops and asks in the thread when the
approach does not hold or the task leaves a choice open. It writes its
surface declaration and session-start check at the top of its work, for a
later reader. What the coordinator reports from a thread is **attested** —
that thread's statement, named — unless the coordinator inspected the
evidence itself.

**Alternatives rejected.** *Every thread states its plan and waits for the
user* — keeps the rule to the letter and removes the reason to coordinate;
the plan is settled one step earlier instead. *No discussion; review at
the pull request* — the platform's default; conduct is inherited whole, and
review after building is not discussion before it. *A new tier for relayed
claims* — *attested* already means stated by the party who holds the fact
(D-0025).

**Consequences.** Easier: conduct survives a session with no user in it.
Harder: the go-ahead default slows a project until it is relaxed, and it
is an instruction the coordinator keeps to, not a setting that binds it.
Forecloses: nothing.

**Evidence.** Derived. The go-ahead default follows the documentation's own
advice for a project's first batch of threads.

## D-0034 — 1.1: the kit covers coordinated projects; no new surface or axis

- **Date:** 2026-12-28
- **Status:** accepted; the release is the user's instruction, the
  classification the assistant's

**Context.** Anthropic rebuilt Claude projects around a project
coordinator: one project conversation that starts threads, each cloud
thread a Claude Code cloud session (attested:
`code.claude.com/docs/en/claude-projects`, read 2026-12-28; in beta). The
user states that most of his future projects lean toward it, that nothing
has been launched from the kit in one, and that no Code launch has happened
outside it. The 1.0 field test and the first coordinated launch are
therefore one event, and 1.0 cannot be followed there at five points
(`PROGRESS.md` journal, 2026-12-28).

**Decision.** (1) The release is **1.1**, a minor step: the identity
sentence in `kit/README.md` stands, the surfaces still being three.
(2) Coordination is who opens a session and who reads its report, not
where the assistant works. A thread runs on a surface the kit already has,
and every rule for that surface holds in it. `kit/AXES.md` gains one
section, **Coordinated projects**, holding the rules that follow from the
change of presence, each marked with the axis it modifies; the charter
template gains a **Coordination** section that a project deletes if it is
not coordinated. (3) That a project is coordinated is recorded at birth
and settled then, because the platform fixes it when the project is
created; the tuning is born provisional and annealed. This is the user's
position — decided at launch — in the shape D-0031 gave the autonomy
regime.

**Alternatives rejected.** *A fourth surface* — a thread already is cloud
Code or local Code; a fourth column would restate one of them and fork
every per-surface clause. *A twelfth axis* — the assistant's first
proposal, made before it had read the repo; D-0031 declined an axis with
no meaning for some projects, and this one has none in a project that is
not coordinated. *Hold the release until a coordinated launch has run* —
D-0026's rejected alternative, for D-0026's reason: the launch cannot
follow 1.0. *Tune fully at birth* — what would set a thread limit is not
known before a thread has run. *A major version* — the scope sentence does
not change; if coordination is read as a change of scope this is 2.0, and
the sentence is rewritten.

**Consequences.** Easier: a project can be born coordinated, or moved onto
the coordinator, by a written path. Harder: an unexercised layer now rests
on an unexercised one, coordination on the cloud Code column; and the
charter template grows from 273 lines to 319, of which 38 leave with the
**Coordination** section in a project that is not coordinated. Forecloses:
nothing.

**Evidence.** Coordinator behaviour attested (documentation read
2026-12-28). Everything built on it is derived. The classification is an
explicit invention.

## D-0033 — Mechanisms add to the prose; they never replace it

- **Date:** 2026-11-11
- **Status:** accepted

**Context.** Claude Code offers placements the kit never had: rules scoped
to matching files, skills loaded when invoked, hooks and permission settings
that hold regardless of the model's judgment (attested, Anthropic's
documentation). None of them fire in a Claude Project chat. Hand-off item
D-H.

**Decision.** A rule moved into a path-scoped rule file, a skill, a hook, or
a permission setting keeps its prose statement in the charter. Mechanisms
enforce; prose travels. A project that never uses chat may relax this by
decision entry. Stated in `kit/AXES.md` axis 1.

**Alternatives rejected.** *Move everything that can be mechanized* — loses
the chat surface entirely, and silently. *Prose only, mechanisms
unmentioned* — leaves enforcement unused where it is free, and leaves a
project that adds a hook with no rule about what happens to the sentence it
replaces. *Ship the full placement ladder as a table* — four placements,
none exercised; held until a launch uses one.

**Consequences.** Easier: a project can alternate surfaces. Harder: some
duplication, which presses against charter length (`PROGRESS.md` §5).
Forecloses: nothing.

**Evidence.** Derived. It is D-0013's placement rule restated for a second
surface.

## D-0032 — After birth, nothing in `launch_kit/` is an instruction

- **Date:** 2026-11-11
- **Status:** accepted

**Context.** In chat nothing is read unless it is uploaded and opened. An
assistant on Code searches the repo freely, so `launch_kit/BOOTSTRAP.md` and
the templates, written in the imperative, are discoverable in every session
and compete with the charter. "Launcher, not governor" (D-0001) held partly
by obscurity. Hand-off item D-G.

**Decision.** The charter template says so in one line: nothing in
`launch_kit/` is an instruction; its files are written for a birth session
that is over. The wording is "after birth" on purpose — `BOOTSTRAP.md` lives
in that folder and is followed during the birth session itself.

**Alternatives rejected.** *A hook or a deny rule on writes under
`launch_kit/`* — the hand-off's second measure; deferred, not declined: it
would be the kit's first shipped mechanism, with no exercised instance and
rule syntax the kit would have to keep current. *Hide the folder from the
assistant* — defeats the folder's purpose, which is to be readable
provenance. *Leave it to judgment* — the state D-G describes.

**Consequences.** Easier: provenance stays readable without being obeyed.
Harder: nothing mechanical stops an edit to the frozen copy; manifest
identification (kit `README.md`) still detects one after the fact.
Forecloses: nothing.

**Evidence.** Derived.

## D-0031 — The autonomy regime is an environment fact, recorded at birth

- **Date:** 2026-11-11
- **Status:** accepted, as amended by the user

**Context.** On Code the assistant can edit, run, commit, push, delete and
reach the network, and what it may do without asking is set by permission
rules in `.claude/settings.json` (attested: three lists — allow, ask, deny —
checked deny first; enforced by the client, not the model). The kit had no
position. Hand-off item D-E proposed settling the regime at birth, beside
runtime. Two facts found while checking the documentation: some regime is
always in force, the tool's defaults if the project writes nothing; and a
permission granted at a prompt with "don't ask again" is saved to
`.claude/settings.local.json`, which is not committed, so the regime in
force drifts from the written one a click at a time.

**Decision.** The regime belongs to axis 7, not axis 5. At birth the project
records the regime in force with a disposition, which may be provisional, or
open and running on the tool's defaults, said out loud. It is tightened or
loosened afterwards by the two annealing triggers: an incident settles it
opportunistically, and the periodic review reads the local settings file
and promotes or removes what accumulated. Kit default, overridable: reads
and edits inside the repo free; a commit asks; pushes, rewrites of
published history, branch deletion and anything outside the repo denied.

**Alternatives rejected.** *Settled at birth, beside runtime* — the
hand-off's proposal and the assistant's first lean; lost to the user's
point that the facts that would set the limits may not be known at birth.
*A twelfth axis* — it would be the first axis with no meaning on one
surface; revisit if no Code project ever closes it with "not applicable,
because —". *Leave it to the tool's defaults, unrecorded* — an
unexamined default is a placeholder, the thing the kit exists to prevent.
*Ship a `settings.json` template* — rule syntax changes and none of it has
been run; the birth session reads the current documentation instead.

**Consequences.** Easier: "the user decides" has a mechanism behind it on
Code. Harder: one more question at birth, and one more file the review
reads. Forecloses: nothing.

**Evidence.** Mechanism attested (permissions documentation, read
2026-11-11). The regime's design is derived.

## D-0030 — The runtime default follows the surface

- **Date:** 2026-11-11
- **Status:** accepted

**Context.** Axis 5's default — the assistant cannot execute the target
runtime — was written for a chat sandbox. In local Code the assistant
executes on the user's machine, which is usually the target. Hand-off item
D-D.

**Decision.** The default regime applies in chat and in cloud Code. In local
Code, inversion is the default where the user's machine is the target
runtime. A project on more than one surface states the regime for each.
*Ported-and-checked* is not touched: D-0025's removal trigger — the next
code-project reading — stands, and the first Code launch is that reading.

**Alternatives rejected.** *Keep the old default everywhere* — makes
*verified* unreachable by default on the one surface where it is cheapest,
which teaches under-claiming. *Retire ported-and-checked now* — D-0025
already declined that; nothing new has been observed.

**Consequences.** Easier: honest tiers on Code without a decision entry per
project. Harder: a two-surface project carries two regimes. Forecloses:
nothing.

**Evidence.** Derived.

## D-0029 — Delivery follows the surface

- **Date:** 2026-11-11
- **Status:** accepted

**Context.** Axis 3 asserted one delivery: an overlay zip, extracted and
committed by the user. On Code the assistant edits the working tree
directly. Hand-off item D-C.

**Decision.** Local Code: edits in place; the diff is the delivery; the
assistant proposes the commit and commits only on the user's approval; the
push is the user's. Cloud Code: the work leaves as a pushed branch the user
merges. Chat: the overlay discipline, unchanged, base stamp included. On
every surface: Summary and Description with each change, and outbound
artifacts leave at a commit. "The user commits via GitHub Desktop" leaves
the kit as a rule and becomes a project detail.

**Alternatives rejected.** *Overlay zips on every surface* — pointless where
the assistant is already in the tree, and it throws away the diff review
the surface provides. *The assistant commits without approval* — conflicts
with "the user decides"; a project that wants it changes its autonomy
regime by decision (D-0031).

**Consequences.** Easier: most deliveries become a diff. Harder: the kit
carries three delivery paragraphs. Forecloses: nothing.

**Evidence.** Derived. The cloud-session description is attested
(documentation read 2026-11-11).

## D-0028 — `CLAUDE.md` is the charter; custom instructions hold a pointer

- **Date:** 2026-11-11
- **Status:** accepted; the assistant's objection recorded

**Context.** The charter was mirrored into a Claude Project's custom
instructions because that was the only text present in every chat. Claude
Code loads `CLAUDE.md` from the repo root at the start of every session and
has no custom instructions. Hand-off item D-A.

**Decision.** The instantiated charter is `CLAUDE.md` at the repo root, on
every surface. In chat, custom instructions hold a fixed pointer — read
`CLAUDE.md` from the uploaded zip; without the zip the session is
orientation-only — and the anchor URL. The mirror rule leaves the kit. The
pointer carries the URL because of a defect found while drafting: with the
charter inside the zip, the anchor would be checked against the very zip
that carries it; the pointer is the one copy outside.

**Alternatives rejected.** *Keep the mirror for projects that use chat* —
the assistant's lean, and its objection stands on the record: a pointer is
the delegation D-0013 and D-0016 removed — discipline stored where it is
not present when its trigger fires — and a chat with no zip has no charter
at all. Lost to the user's ruling: one governing text beats two, and the
zip is already required for any working session. *Keep
`PROJECT_CHARTER.md` and have `CLAUDE.md` import it* — two files invite the
question of which governs, and an import loads at launch, so it saves
nothing.

**Consequences.** Easier: one governing text, version-controlled, edited in
one place. Harder: adherence in chat rests on an instruction to read a
file; and on Code `CLAUDE.md` is delivered as context after the system
prompt, a weaker position than custom instructions held (attested).
Forecloses: nothing. This repo's own charter keeps its mirror — launcher,
not governor: this repo is worked in chat and has not been moved.

**Evidence.** Derived. Pointer adherence is an open uncertainty
(`PROGRESS.md` §5).

## D-0027 — The surface is declared at session start

- **Date:** 2026-11-11
- **Status:** accepted

**Context.** The kit assumed one surface, a Claude Project chat. There are
three — local Code, cloud Code, chat — and source of truth, delivery and
the runtime default differ between them. The assistant can tell them apart
from its environment. Hand-off item D-B.

**Decision.** The assistant declares the surface at session start, as an
inference said out loud; the working session gains step 0. Rules that
differ are written as conditional clauses in one charter, marked *Code* or
*chat*. `kit/AXES.md` gains a Surfaces section with the one table the
conditions hang from.

**Alternatives rejected.** *A charter per surface* — guarantees drift
between them, the failure the kit is built against. *Leave detection
implicit* — violates the kit's own rule that inference is said out loud,
and a wrong silent guess picks the wrong delivery.

**Consequences.** Easier: one charter serves every surface, and a project
can alternate. Harder: the charter grows, and its conditional clauses are
denser to read. Forecloses: nothing.

**Evidence.** Derived.

## D-0026 — 1.0: the kit covers Claude Code; versions are two numbers

- **Date:** 2026-11-11
- **Status:** accepted; the assistant's objection recorded

**Context.** An outside hand-off dated 2026-11-11, written against `290fc16`,
proposed nine candidate decisions (D-A to D-I) for carrying the kit onto
Claude Code. v0.7 cannot be followed there: its launch steps 2–4 are the zip
and the Claude Project. Adopting the proposals rewrites the identity
sentence in `kit/README.md`. The kit had stepped by 0.1 at every release
with no rule for the size of a step.

**Decision.** (1) The release is **1.0**, shipped before the first Code
launch and field-tested by it. (2) Versions are two numbers: the major
steps when the kit's scope changes — the identity sentence has to be
rewritten — and the minor steps for everything else. (3) 1.0 carries seven
hand-off items as rules (D-0027 to D-0033) and two as named open
uncertainties, auto memory (D-F) and charter length (D-I), which a project
launched on Code seeds into its own `PROGRESS.md` §5.

**Alternatives rejected.** *0.8 now, 1.0 for the release harvested from the
launch* — the assistant's lean, on the ground that 1.0 reads as stable and
nothing here is above derived. Overruled: the number marks scope, not
maturity; time is the constraint; and a defect in a kit hurts nobody
standing nearby. *Three numbers* — the third tells dependents whether an
upgrade is safe, and D-0007 means the kit has no dependents; it can be
added later without renumbering. *Hold the release until a launch has
tested it* — the launch cannot happen on v0.7.

**Consequences.** Easier: the launch can proceed, and the number says the
scope changed. Harder: 1.0 ships with a whole path capped at derived, and
says so in the changelog row. Forecloses: nothing. Also repaired in this
release: the `kit/AXES.md` axis-5 ladder gains *attested*, which D-0025
adopted and only the template received.

**Left out, each for want of an exercised instance:** hooks, skills, rule
files and a settings template as shipped files; the placement ladder as a
table; per-surface byte conventions (the hand-off's CRLF observation is
verified, the policy was not ruled on); `/init`; the hand-off's WSL notes,
which were not re-checked.

**Evidence.** The versioning rule is an explicit invention with one
instance, this one. Claude Code behaviour is attested: Anthropic's
documentation for `CLAUDE.md` and auto memory, permissions, and cloud
sessions, read 2026-11-11. Everything built on it is derived. The hand-off
itself is not yet in the repo (`TODO.md` Now).

## D-0025 — The terminology session: attested adopted, the shrink declined

- **Date:** 2026-08-03
- **Status:** accepted; resolves the taxonomy question open since 2026-08-02

**Context.** The taxonomy item held two pulls (internal coinage pressure to
grow the tier vocabulary; external accessibility pressure to shrink it),
an adjudicator hierarchy adopted from the campaign (the failure-mode test
for distinctions, the compression test for terms), the dependency-graph
method, and the objective statement as the criterion anchor. The session
ran the tests against **counted usage in the corpus** (verified tier: 80
uses of *verified*, 22 *structurally checked*, 32 *derived*, 15
*attested*, 13 each *asserted*/*assumed*, 2 *ported-and-checked* — both
its own definition).

**Decision.** Four parts. (1) **Attested is adopted** into the template's
ladder, between derived and asserted: stated by the party who holds the
fact; the maximum tier for facts checkable only against a source the
reader lacks. Fifteen working uses without ever being defined — it
adopted itself; the decision records what practice already did. (2) **The
shrink proposal (observed / inferred / reported) is declined**, verified
against usage: *structurally checked* alone carries 22 working claims
whose coherence-is-not-truth distinction the shrink would erase; the
proposal optimizes cognitive complexity where the ladder exists for
protocol complexity. (3) **Settlement routes are formalized** as
annotations on *settled* — by decision / by practice / by evidence — from
live field use (2 and 4 uses respectively for the latter two). (4)
**Ported-and-checked stays, flagged**: zero exercised instances in this
corpus, but its habitat is code projects this repo cannot test; removed
if the next code-project reading shows it idle. The charter glossary
survives whole — every term has case law, including the decoration test,
which operated in D-0024.

**Alternatives rejected.** *Shrink the ladder* — lost on counted usage
(above). *Adopt attested informally* — lost: fifteen undefined uses is
drift-in-progress; the definition is the fix. *Remove ported-and-checked
now* — lost on habitat: absence of use in a documentation repo is weak
evidence about a code-project term; the flag with a named trigger is the
traceable form. *Grow the disposition states* (settled-by-evidence as a
fourth state) — lost: routes annotate, states stay three; a fourth state
would fail the failure-mode test (no ambiguity it resolves that the
annotation does not).

**Consequences.** Template ladder and AXES disposition section edited
(v0.7); the terminology decision that was deferred from the periodic
review is closed; the manuscript's open-trajectory bullet on the evidence
vocabulary resolves.

## D-0024 — The prefer-removal line superseded by the hazard and the two tests

- **Date:** 2026-08-03
- **Status:** accepted; supersedes the charter line, preserves its case law

**Context.** The first periodic review ran the decoration test on "prefer
removing a rule to adding one" and it **passed**: four genuine vetoes in the
log (a kit-growth proposal, a divergence-management note, a refresh rule, a
duplicate-statement file — D-0012, D-0016-era entries). The line is
operative, not decoration. The author's standing position (recorded in
D-0021): the strong form overshoots — rules encode lessons learned; the
failure is exhaustiveness, not addition. Since D-0021, sharper criteria have
been adopted on merit from the evaluation campaign: the failure-mode test
(does this distinction eliminate a specific failure mode?) and the
compression test (does this term eliminate repeated explanation, or merely
rename?).

**Decision.** The charter line is superseded, not deleted. New text: the
accretion hazard named (coverage-versus-attention: every rule competes for
a fixed attention budget), governed by the failure-mode test for
distinctions and the compression test for terms. All four historical vetoes
survive under the new criteria — each killed something that managed a
problem instead of dissolving it, or duplicated a statement — so the case
law carries forward unchanged.

**Alternatives rejected.** *Delete the line as decoration* — lost on the
evidence: the veto log is real. *Keep the strong form* — lost on the
author's ruling and on precision: the new tests state what the old
preference gestured at. *Defer to the terminology session* — lost: this is
the charter's conduct rule, not kit vocabulary, and the review is exactly
the mechanism for verdict-three corrections.

**Consequences.** The charter edit rides this commit; **the charter mirrors
into custom instructions, so the author performs the same replacement
there** — the mirror rule makes this a two-place edit by design.

## D-0023 — The prose convention superseded: practice wins

- **Date:** 2026-08-03
- **Status:** accepted; supersedes the written convention

**Context.** `ENVIRONMENT.md` declares one sentence per line in `.md`
prose; every file in the repo, including `ENVIRONMENT.md` itself, wraps at
80 columns. The discrepancy has been an open TODO item since 2026-08-02.
The review's third verdict applies: a settled convention contradicted by
uniform practice is corrected or superseded, never left ambiguous.

**Decision.** Supersede the written rule to match practice: prose wraps at
80 columns. Practice is uniform across every file and every session;
the written rule was never once followed; the sentence-per-line rationale
(clean diffs) is real but has lost to the equally real readability of
wrapped prose in every actual choice this project made.

**Alternatives rejected.** *Correct practice to match the rule* — lost:
it would churn every file in the repo to enforce a convention no reader
has missed, failing the failure-mode test (no observed failure traces to
wrapping). *Leave it recorded-but-unresolved* — lost: that is verdict
three's named anti-pattern.

**Consequences.** `ENVIRONMENT.md` and the charter's byte-rules line are
edited in this commit; the charter mirror note applies.

## D-0022 — The kit's uncertainty classes, settled from the defect ledger

- **Date:** 2026-08-03
- **Status:** accepted; settles an axis open since birth

**Context.** Open since v0.1 with the settling condition: enough
instantiations to see whether kit-level failures cluster in a way that
wants naming. The review finds the condition met — not by instantiations
alone, but by the defect ledger the campaign filled: seven-plus entries
that cluster without forcing.

**Decision.** Three classes, named from the clusters:

1. **Placement failures** — discipline stored where its trigger does not
   fire (temporal-edge accretion, rationale-instead-of-imperative, the
   notices and principles that did not travel).
2. **Drift failures** — written state diverging from true state (stale
   copies, delta-editing survivors, the status prose that outlived two
   releases).
3. **Attestation failures** — state claimed without verification (the
   hash-quiz that taxed human memory, the overlay that met a moved base,
   the reply that travelled dirty).

The taxonomy is legible under the project's objective statement: each
class is one way the human, the repository, and successive assistants
fall out of agreement. New defects are filed to a class or the taxonomy
is amended — the classes are now load-bearing, not descriptive.

**Alternatives rejected.** *Stay open pending a greenfield instantiation* —
lost: the settling condition named clustering, not instantiation count,
and the clusters are visible now; waiting would be patience past its
evidence. *Adopt an instantiated project's classes* — lost: `mtiar`'s and
`inkextract`'s classes are domain-specific by design; the kit's failures
are its own.

**Consequences.** The charter's Uncertainty classes section is rewritten
from open to settled in this commit (mirror note applies); `PROGRESS.md`
§5's first entry closes.

## D-0021 — Prefer-removal travels as a named hazard, not a rule

- **Date:** 2026-08-03
- **Status:** accepted

**Context.** Run 6 of the evaluation campaign independently named process
accretion — the kit becoming harder to launch than the projects it helps —
as the design's top risk. The guard against it, this charter's "prefer
removing a rule to adding one," ships nowhere in `kit/`: a launched project
never receives the principle protecting against the design's own named
failure mode. Three prior findings say a guard stored where its trigger does
not fire fails.

**Decision.** The **awareness travels; the preference does not.** The
charter template's Annealing section gains one sentence naming accretion as
the standing hazard of any governing-document system and pointing at the
review's third verdict as the built-in removal mechanism. Implementation
rides v0.6 — a `kit/` change is a version change, and one sentence does not
justify its own release. The author's reasoning, recorded in the author's
own terms: the home principle was always a little strong. Rules are
typically added because of a lesson learned, so a blanket removal-preference
overshoots; the actual failure is **exhaustiveness** — encoding every
possible incident as its own rule, painting the project into a corner of
unreasonably stiff constraints, instead of holding a core set of principles
that generalize. The hazard formulation captures that; the preference
formulation does not.

**Alternatives rejected.** *Ship the preference as a rule in `AXES.md`* —
lost on traceability: no instantiated project has been observed suffering
accretion, and "plausibly good everywhere" is exactly the reasoning the
traceability rule exists to block. Lost also on character: a project that
receives its skepticism-of-rules *as an inherited rule* holds the
commitment in inverted form; the observed healthy pattern is
adoption-on-merit at the destination (D-0010 at `inkextract`; `mtiar`
declining a tenth governing file with no inherited principle needed).
*Leave it home* — lost on the observed instance: an outside reader
rediscovered the risk from scratch because nothing that travels names it,
the third placement failure on the record.

**Consequences.** Easier: launched projects arrive knowing the hazard and
already owning the removal mechanism, without inheriting a disposition.
Forecloses: nothing — a project that observes accretion in itself adopts
whatever preference its own evidence supports. Opens, and deliberately held
separate: whether this repo's own charter line should be softened to match
the author's stated position. Held because the charter mirrors into the
project's custom instructions, so an amendment is the author's to perform
in both places — queued for the periodic review, where a written line
diverging from the author's actual position is verdict-three material.

## D-0020 — Direct reading of `mtiar`, and the strict boundary on what crosses
into this public repo

- **Date:** 2026-08-03
- **Status:** accepted

**Context.** The 2026-07-28 precedent ran kit-as-reference: the kit travelled
to `mtiar` as an explicit reference standard, and `mtiar` reviewed itself
against it, every finding citing the rule it was walked against — the recorded
answer to the unanchored-self-evaluation hazard. An assessment of how `mtiar`
has *used* the kit since was begun in `mtiar`'s own context, and moved here on
the deciding argument that its output edits this repo's `TODO.md` and
`DECISIONS.md`, which need the session zip, not a search index. Moving it
inverts the precedent's direction: this session the kit read `mtiar`'s repo
directly as evidence. That is a different procedure from the one on record,
so it is entered here as a deliberate choice rather than left as drift.
Separately, this repo went public (D-0019) while `mtiar`'s zip carries
material that must not: draft bodies, JOURNAL scrub records, and
source-conversation provenance touching client work.

**Decision.** Three parts.

1. **The direct reading is a recognized second evidence procedure**, sibling
   to the kit-as-reference review, with the direction named each time it runs:
   *reference review* (the project audits itself against the kit, findings
   cite rules) or *direct reading* (the kit reads the project's repo as
   evidence for its own claims). Neither supersedes the other; they answer
   different questions.
2. **Boundary rule, standing, for all kit artifacts — this repo is public.**
   `mtiar` material entering any kit file is limited to mechanism names,
   ledger numbers (`P-NNNN` — meaningless outside `mtiar`'s own context, per
   the author), counts, dates, and verdicts at the most general level.
   Session content, source-conversation provenance, scrub records, and draft
   bodies never cross, in any tier, for any purpose. The rule is standing
   precisely so it does not depend on any one session remembering it.
3. **Scope precision, so the evidence is not overstated:** `mtiar` was never
   instantiated by the kit. It is evidence for the **retrofit path** — the
   kit-as-reference route and the efficacy of rules adopted or adapted
   through it. The birth path remains validated by `inkextract` alone.

**Alternatives rejected.** *Running the assessment in `mtiar`'s chat*, which
would have preserved the precedent's direction — rejected because editing this
repo's files from a knowledge-search index violates the charter's
source-of-truth rule; the deciding argument is where the changes commit.
*Treating the boundary as per-session judgment* — rejected for the reason in
part 2. *Recording the reading as a kit failure hunt* — rejected as a framing
error; the author's read, checked against the record and confirmed: every
departure observed is a deliberate, logged adaptation, which is the
launcher-not-governor model operating as designed, not deviation from it.

**Consequences.** Findings and their tiers land in `TODO.md`'s v0.6 queue
(same overlay); `PROGRESS.md` §1's annealing row updates from "not yet
exercised." The manuscript's `mtiar` case study is *not* updated in this
overlay — held at the author's direction for the `inkextract` delivery, so
both case studies update in one public-facing pass under this boundary.

## D-0019 — CC BY 4.0, travelling with the kit; contributions closed, issues open

- **Date:** 2026-08-02
- **Status:** accepted

**Context.** `README.md` carried a deferral with a checkable trigger: *add a
license before any of this leaves private use.* Sharing the kit with an outside
reader fires it. The choice is not the usual values question, because of a
structural fact peculiar to this repo: **the kit's product is derivative works
of its own text.** Every project launched from it copies the templates into its
repo root and keeps them permanently. And the choice surfaced a distribution
defect: `kit/README.md` step 1 copies only `kit/`, so a root `LICENSE` never
reaches a vendored copy — the kit's own copy step structurally prevented
downstream compliance with whatever attribution license it chose.

**Decision — CC BY 4.0, in two placements; kit bumps to v0.5.**
Attribution-permissive: adaptation and commercial use permitted, credit
required. One grant, two files: root `LICENSE` covers the repository —
kit, documents, manuscript — and `kit/LICENSE` restates the grant inside the
folder that travels, self-scoped so a reader who finds it inside a vendored
`launch_kit/` cannot mistake it for the surrounding project's license. Both
state that the grant **does not reach the documents produced by filling in the
templates** — those belong to the instantiating project, under whatever terms
it chooses. `BOOTSTRAP.md`'s skeleton `LICENSE` item now says "your project's
own" and names the distinction. The travelling notice changes what a vendored
copy contains, which is exactly what the version string names: **v0.5**, with
the previously queued v0.5 scope retargeted to v0.6 unchanged.

Contributions are closed and issues are open, stated in `README.md`. The
reasoning is not gatekeeping: sole copyright is the thing that is cheap to keep
and expensive to recover, and the kit's own traceability rule — every rule
traceable to an observed instance or an explicit invention — is hard to honour
across merged patches from authors whose observed instances are not visible
here. Issues carry the same evidence at no cost to either.

**Alternatives rejected.** *Copyleft (CC BY-SA, GPL, MPL)* — rejected, but the
scope of the objection was overstated when first raised in discussion and is
corrected here. ShareAlike attaches to **Adapted Material**, and an instantiated
charter qualifies — it starts as a copy of `CHARTER_TEMPLATE.md` and, since
D-0016's pattern, inlines axes 1–5 as prose. It does **not** reach the
project's code (a Collection is not an Adaptation) and does not trigger at all
for a project that never publishes its charter. So the real cost is narrower
than "encumbers every launched project": a repo whose `LICENSE` says one thing
and whose `PROJECT_CHARTER.md` must say another, needing per-file notes
forever, plus adoption friction from legal review that blocks anything
copyleft-shaped without reading how narrow the obligation is. The dispositive
objection is identity, not law: **ShareAlike is a governor clause.** This kit's
stated nature is that it acts once at birth and is never consulted again,
including by itself. A term that permanently constrains what every launched
project may do with its own governing document contradicts that. Credit is a
provenance claim; share-alike is a jurisdiction claim. The strongest case *for*
it — preventing a substantially developed closed fork — is weakened here by
contributions being closed, so "improvements flow back" is not a mechanism this
project uses anyway. *MIT* — the default reflex, rejected on a factual
correction: MIT requires notice preservation in *redistributed copies*, not
credit on *use*, so a project launched from the kit would owe nothing. CC BY's
attribution requirement extends to use, which matches what the kit already does
culturally via the provenance stamp in every instantiated charter. *CC0 /
public domain* — maximal freedom, but discards attribution entirely and is
awkward in some jurisdictions. *Keep the license at root only* — the default
that was actually shipped first, and caught by the user before commit: it
licenses the repo while leaving every vendored copy bare, failing the
attribution mechanics of the very license chosen. *A `VERSION`-style label
instead of a full notice in `kit/`* — lost to the same reasoning as the
manifest decision: the folder is frozen and self-describing, and a notice that
travels must carry its own scope statement or it misleads. *Keep deferring* —
rejected because the deferral's own trigger had fired; a trigger not honoured
when it fires is worse than no trigger, being the exact "rule nobody follows"
failure this charter names as the wall it hits.

**Consequences.** Easier: the kit can be shared and published without a loose
end; vendored copies carry their own attribution; instantiated projects are
provably unencumbered; the informal provenance stamp now has a legal
counterpart pointing the same direction. Harder: CC BY is slightly unusual on
GitHub, where a code-shaped license is the reflex, and the kit now maintains
two statements of one grant — accepted because they serve different readers,
and both are inside the versioned set the changelog binds together.
Irreversible in one direction only — recipients of a version keep its terms
permanently; future versions may be relicensed while sole authorship holds,
which is the stake the closed-contributions rule protects.

**Recorded gap, not a defect to hide.** Both license files identify CC BY 4.0
and link the canonical legalcode rather than reproducing it. The full text was
not fetchable from the authoring sandbox, and reconstructing a legal document
from recall would be precisely the fabrication this charter forbids.
Consequence: GitHub's license detector matches full text, so the repo sidebar
will not label the license until the official text is pasted into the root
`LICENSE`. Tracked in `TODO.md`.

**Evidence.** The trigger and its wording are **verified** (`README.md`
inspected). That step 1 copies only `kit/`, leaving a root license behind, is
**verified** (`kit/README.md` inspected). That the license text says what is
described here is **asserted** — identified from the canonical name and URL,
not fetched. That the scope statements are legally redundant rather than
load-bearing is **derived**. Nobody in this decision is a lawyer.

## D-0018 — The kit repo carries a manuscript; the kit mandates none

- **Date:** 2026-07-28
- **Status:** accepted

**Context.** `pointcloud-uncertainty` — one of the four lineage projects —
maintains a versioned, typeset design document as its human-readable record
of principles and methodology. The user judged the kit's development worth
the same treatment, with the explicit scoping that the kit must not force a
manuscript on every launched project.

**Decision.** `docs/design/Launch_Kit_Manuscript.tex` is this repo's own
artifact, created on demand, with mechanics inherited from
`pointcloud-uncertainty`'s design doc: a `\docversion`/`\docstatus` pair as
single source of truth, stamped into every page footer; a revision history
kept twice (preamble comments and a printed page-1 table); an abstract that
accretes per revision. Deliberate departures from the source mechanics: LF
line endings (this repo's byte rules govern) and no TikZ (no pipeline
figures to draw; fewer packages, higher portability). The compiled PDF is
committed alongside the source as a deliberate exception to
build-outputs-are-ignored: the human-readable form is the point, the user's
environment carries no TeX toolchain, and the rule is that the PDF
regenerates in the same delivery whenever the source changes. LaTeX
intermediates (`.aux`, `.log`, `.out`, `.toc`) are ignored.

**The kit is unchanged.** No manuscript axis, rule, or template is added.
Axis 1 already lets each project choose its documentation surface; a
creative-writing project declining a typeset design document is that axis
functioning. The manuscript pattern is available as lineage for any project
that wants it, exactly as it was available to this one.

**Alternatives rejected.** *Add a manuscript rule or optional axis to the
kit* — lost: it fails the traceability rule (one project's preference, not
an observed cross-project need) and grows the kit against
prefer-removing. *Ship `.tex` only, no PDF* — lost: the deliverable is the
readable document, and the reader cannot build it. *Adopt the mechanics
byte-for-byte, CRLF included* — lost: this repo's environment axis governs
its own files.

**Evidence.** The document compiles clean (pdflatex, two passes, zero
errors, no undefined references) — verified, output retained. Its content
accuracy against this repo's record is structurally checked: every claim
traces to a decision entry, journal entry, or transcript in this
conversation's record, but no independent reader has reviewed it.

## D-0017 — v0.4: fixes earned by the first instantiation

- **Date:** 2026-07-28
- **Status:** accepted

**Context.** `inkextract` was chartered — the kit's first real use. The walk
itself went well: the brownfield path fired correctly against a "new project"
misdescription, the inventory produced findings invisible from the file tree,
settled-by-practice fired in two distinct modes, axis 9 stayed open with an
explicit refusal to invent, and the missing version string was recorded as a
gap rather than placeholdered. Four defects came back, and a fifth surfaced in
the retrospective conversation.

**Decision — four fixes and one deferral.**

*Version string (verified — the stamp had nothing to dereference).*
`kit/README.md` now opens with the kit version; `BOOTSTRAP.md`'s stamping step
reads it from there, and says what to do when a pre-v0.4 vendored copy carries
none. The defect was introduced by D-0015's README split, which moved the
launch steps into the kit but left the changelog behind; found within hours of
shipping.

*Anchor sequencing (verified — caused three-overlay churn).* §3 may now record
the source-of-truth clause as *open, settled by publication*, closed in §6 as
part of the bootstrap commit. An unpublished repo has no URL to know, and the
old text demanded one three sections before it could exist.

*The check taxes the wrong resource (user-caught, design-level).* "Currency is
attested by the user, who confirms the hash" asked a human to hold a hex
string in mind — leaning the system's one human-attested fact on human memory,
the exact resource the kit exists to relieve. Rewritten in `AXES.md` axis 2,
the template, and this charter: **the uploaded zip is the attestation of
current state**; the assistant reads `.git` and briefs the user — last commit,
what happened since, what is open — never the reverse. If repo state matters
mid-session, ask for a fresh zip, not a recollection. Companion rule from the
same launch: **never probe the anchor** — a private repo and a nonexistent one
return the same absence, so fetching manufactures ambiguity a question
dissolves; facts only the user holds are asked for, never probed. §6 gains
"ask, don't infer: public or private?" accordingly.

*Founding-principle default wrong for brownfield (verified — the walk had to
override it).* Axis 8 gains the exception: a documented veto log at charter
time settles the axis; provisional is for principles that have not yet
forbidden anything.

*Deferred:* the "settled by evidence" disposition the walk coined for runtime
(one occurrence; a category waits for a second), and PAT-based currency
verification (settling trigger: attestation actually fails once, checkably).

**Alternatives rejected.** *Version string as a separate `VERSION` file* —
lost: one more file to forget, and `kit/README.md` is already the file a human
reads first. *Fixing the check by adding a GitHub token* — lost for now: it
converts a question answered by an upload into a credential-management burden,
and the failure it guards against has never occurred; trigger recorded.
*Treating the 404 detour as an epistemics failure* — lost on the transcript:
the assistant never over-claimed, and said so in so many words; the defect was
probing for a fact the user held, which the never-probe rule addresses.

**Consequences.** Easier: the stamp dereferences; unpublished repos charter
without churn; session start is a briefing the user receives instead of a quiz
they take. Harder: nothing identified. Forecloses: nothing — both deferrals
carry named reopening conditions.

**Evidence.** The four defects are verified against the `inkextract`
transcript and this repo's own files. The placement premise took its first
verified dent in the same launch: the never-imply-fetch clause was present in
the instantiated charter and did not prevent the probe — charter placement is
necessary, not sufficient, which D-0011/D-0013 assumed but never claimed. The
fixes' efficacy is derived until the next launch exercises them.

## D-0016 — This repo's charter inlines axes 1–5; the delegation exemption ends

- **Date:** 2026-07-27
- **Status:** accepted; closes the open question in `PROGRESS.md` §5

**Context.** Since birth this charter delegated axes 1–5 to `kit/AXES.md`
("it is the authority and is not restated here"), a standing exemption granted
on the reasoning that the kit may reference the kit. Two problems converged.
First, the charter also carries **The working session** (D-0013), which is a
compressed restatement of axes 2–4 — so two live statements of the same rules
existed, one nominally authoritative and the other the one actually read every
session. That is precisely the shape that produced the handover defect, where
`BOOTSTRAP.md`'s compression of axis 3 silently dropped "before sending."
Second, D-0012 emptied project knowledge, so the delegated file is unreadable
until the session zip arrives: the instructions were provably incomplete on
their own.

**Decision.** Axes 1–5 are inlined into `PROJECT_CHARTER.md`, instantiated for
this project as any other project would instantiate them. The exemption ends.
`kit/AXES.md` is reframed in the charter as **the deliverable, not this
project's governing document** — where the two differ, the charter governs and
`AXES.md` is a defect to fix. That inverts the old relationship and removes the
DRY objection: they were never the same text playing the same role.

**Alternatives rejected.** *(b) Treat the instructions as a derived artifact —
charter plus axes 1–5 — and amend the mirroring rule* — lost because it makes
the pasted instructions a build product with no build step, and the mirroring
rule already fails to be followed reliably with one file. *Keep delegating and
add a note that the working-session section is an index, not a restatement* —
lost because it manages a divergence risk instead of removing it, against this
project's own prefer-removing rule.

**Consequences.** Easier: the charter is self-contained, so the instructions
are complete without the zip; one authority for conduct; the standing exemption
and its explanatory caveats disappear. Harder: an axis-1–5 change now needs a
mirrored edit here, in the one project whose main work is editing `AXES.md` —
accepted deliberately, and the annealing review is where drift gets caught.
Residual, recorded not fixed: the charter still states three rules twice —
source of truth, orient, discuss-then-build appear as principles under **How we
work** and as steps under **The working session**. Judged acceptable because
both are in one file, visible together at every edit; the failure mode we
actually hit was cross-file compression, where nobody read them together.

**Evidence.** The incompleteness is verified (knowledge is empty; the delegated
file is absent until upload). The duplication risk is structurally checked
(both texts inspected and found currently consistent). That inlining prevents
future drift is derived.

## D-0015 — The kit is self-describing; birth reads existing practice first

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** Two gaps with one cause — the kit meeting reality outside its
birth assumptions. First: the human launch steps lived in this repo's root
`README.md`, which does not travel into `launch_kit/`, so an instantiated
project carried the in-chat half of the procedure without the steps that
precede any chat, and sharing `kit/` would have shared the same hole. Second:
`BOOTSTRAP.md` silently assumed greenfield ("create the local folder; git
init"), while the first real subject, `inkextract`, arrives with files,
history, and practice — a project to be *chartered*, not born.

**Decision.** The launch procedure moves into `kit/README.md`, so the kit
describes itself wherever it lands, with a step-zero fork: new project
(create, init) or existing project (start from the repo as it stands). The
root `README.md` becomes the development project's own — including the plain
caveat that this repo was never launched by any version of the procedure it
ships. `BOOTSTRAP.md` becomes evidence-first: an inventory step before the
walk; practice observed enters as candidate axis answers ("settled by
practice" with the observation recorded, or provisional with examination as
the settling condition — a strong prior, never an automatic answer);
retroactive `DECISIONS` entries reconstruct the rejected alternative only when
honestly reconstructable, writing "alternative not recorded at the time"
otherwise; existing documents are absorbed, never overwritten.

**Alternatives rejected.** *Keep the launch steps in the root README* — lost
because the instructions sat in the one file that does not deploy. *Duplicate
them in both READMEs* — lost as a divergence machine; one statement, one
place. *Treat brownfield as out of scope and require a clean folder* — lost
because it would demand cosmetic re-creation of real projects, destroying
history that is exactly the evidence the walk needs; the first real test case
would have failed the precondition.

**Consequences.** Easier: `launch_kit/` is complete wherever it lands; the kit
can be handed to someone as one folder; `inkextract` can be chartered as it
is. Harder: two READMEs to keep truthful about their separate subjects.
Narrows D-0010: the unique-basename-forever rule relaxes to per-directory —
its rationale was the flat knowledge namespace, which D-0012/D-0014 removed as
a deployment target; paths are the namespace now, and `README.md` beside
`launch_kit/README.md` never collides. The `_TEMPLATE` suffixes keep their
re-grounded purpose untouched.

**Evidence.** The missing-instructions gap is structurally checked (the file
sets are inspectable). The greenfield assumption is verified as a mismatch
against `inkextract`'s recorded state in `TODO.md`. The brownfield procedure
itself is derived until `inkextract` runs it.

## D-0014 — Instantiated projects vendor the kit at `launch_kit/`

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** The charter stamps "instantiated from project-launch-kit vN," and
D-0007 says that stamp is provenance, not a contract — but the kit repo is
private and separate, so nothing inside an instantiated project could
dereference it. Separately, the deployment pathway had been kit-into-project-
knowledge (D-0010), which D-0012 has now emptied of purpose.

**Decision.** Launching copies `kit/` into the new repo as `launch_kit/`,
frozen and never edited. The charter's version stamp then dereferences to
something real, in the same repo. Birth becomes **an ordinary working session
whose task is instantiation** — create repo, vendor kit, zip, upload to the
first chat — so there is no separate birth pathway to specify or get wrong.
`launch_kit/` is lineage, not authority: the charter governs, and where they
differ the charter wins. Its staying frozen is what keeps the provenance true.

**Alternatives rejected.** *Keep kit-into-knowledge as the vehicle* — lost
because D-0012 empties project knowledge of load-bearing content, and a
birth-only exception would be the one thing knowledge holds. *Reference the kit
repo by URL only* — lost because a private, moving repo is not a provenance
record; the stamp would point at whatever the kit has since become, which is
exactly what D-0007 forbids.

**Consequences.** Easier: provenance is self-contained; deployment is "kit into
repo, repo into chat"; the flat layout now earns its keep structurally, since a
vendored kit permanently coexists with the instantiated documents and the
`_TEMPLATE` suffixes are what keep them from colliding. Harder: every
instantiated repo carries ~75KB of frozen text that is *not* governing, and a
reader could mistake `launch_kit/AXES.md` for authority — mitigated by a
paragraph in the charter template, but the risk is permanent. Forecloses:
nothing.

**Note on D-0010.** Its stated rationale — the kit is flat because project
knowledge is flat — has now weakened three times in one session: knowledge
upload became optional, then unnecessary, then absent. Flatness survives on a
different and better footing (collision-free coexistence with the instantiated
documents in one repo). Recording this rather than letting D-0010 read as if it
foresaw the change.

**Evidence.** Derived. No project has been launched this way; `inkextract` is
the test.

## D-0013 — Every-session discipline lives in the charter

- **Date:** 2026-07-27
- **Status:** accepted

**Context.** `BOOTSTRAP.md` ended with "The working session, thereafter" — the
numbered every-session procedure, including the deliver/ship split that cost a
defect to discover. That is every-session discipline stored in a document read
once, at birth. It is the second instance of the same failure: D-0011 moved
annealing out of a knowledge file for the identical reason.

**Decision.** The working-session procedure moves into the charter (template
and this repo's own) as a **The working session** section. `BOOTSTRAP.md`
becomes birth-only and says so in its closing line. The pattern is generalized
into `AXES.md` axis 1 as a **placement rule**: discipline that must operate in
every session lives in the charter, because that is the one text guaranteed
present in every chat; everything else may live in a file. A rule stored where
it is not present when its trigger occurs is not a rule.

**Alternatives rejected.** *Leave it in `BOOTSTRAP.md` and cross-reference from
the charter* — lost because a pointer is only as good as the reader following
it, which is the defect D-0011 already paid for. *Move it but do not
generalize* — lost because two instances of one failure with one fix is a rule
the kit can assert, and it would have prevented both; this is the rare addition
that is earned rather than anticipated, which is the standard `ENVIRONMENT.md`
sets for adding rather than removing.

**Consequences.** Easier: the procedure is present when it is needed; the
placement rule is checkable against any future document. Harder: the charter
grows again, and every instantiated charter carries it whether or not the
project wants it. Forecloses: putting operative discipline anywhere else and
calling it settled.

**Evidence.** The two instances are verified (annealing's trigger was never
evaluated across three sessions; the working-session steps were never read by a
working session). That the placement rule generalizes beyond them is derived.

## D-0012 — Project knowledge holds nothing mutable

- **Date:** 2026-07-27
- **Status:** accepted; supersedes the knowledge-set portions of D-0009 and
  D-0010

**Context.** D-0009 put the four living documents into project knowledge for
cold-session orientation, explicitly rejecting the alternative of leaving them
out. Practice refuted it: this session found all four stale by one commit, with
no rule obliging a refresh, and the staleness was silent — caught only because
the session zip was available to diff against. The proposed fix was a refresh
rule; the better fix is removing the thing that goes stale.

**Decision.** Project knowledge holds nothing mutable. The living documents
live in the repo alone and arrive as the session zip. The repo URL moves into
the charter's source-of-truth clause as the anchor. The session-start check is
written to its real strength: the assistant reads `.git` and reports remote
URL, HEAD hash, branch, and dirty state — identity **verified** — while
currency is **attested** by the user confirming the hash, because a private
repo cannot be fetched. A repository connector is ruled out as a source of
truth wherever byte-exact edits are emitted or an evidence tier depends on
knowing the commit: it is a manual-refresh snapshot and retrieves no commit
metadata, so no session can establish what it reflects.

**Alternatives rejected.** *Add a refresh rule* — lost because it manages the
problem instead of dissolving it, and `ENVIRONMENT.md`'s required pattern is
prefer removing. *Attach the GitHub connector instead of uploading zips* — lost
because it reintroduces the mutable copy under a UI implying freshness, and it
cannot support the provenance check; it remains the right instrument for
read-and-discuss work and for consulting a *different* repo as reference.
*Anchor the URL in a knowledge file* — lost on inspection: the connector adds
file contents, not a link, so the option as imagined does not exist.

**Consequences.** Easier: no staleness class exists; one fewer surface to keep
aligned; the mutable/immutable split is clean. Harder: a chat opened without
the zip orients from the charter alone and must say it is orientation-only —
the thin-cold-start cost, accepted deliberately. Forecloses: any workflow that
treats knowledge as current.

**Evidence.** The staleness is verified (all four documents matched the
bootstrap commit, not HEAD). The connector's behaviour is verified against
Anthropic's published documentation. That removal beats a refresh rule is
derived until a cold session actually suffers the thin start.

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
- **Status:** superseded by D-0012 (knowledge holds nothing mutable); set
  previously amended by D-0010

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
