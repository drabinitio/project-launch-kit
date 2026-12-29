# PROGRESS

Living state.
Updated in the same commit as the change it describes.

## 1. Current state

| Component | Status | Validated | Notes |
|---|---|---|---|
| Axis enumeration (`kit/AXES.md`) | built; 1.0 adds the Surfaces section and per-surface rules, 1.1 the Coordinated projects section | derived from four source repos (structurally checked); the Code and coordination rules attested from documentation, unexercised | 11 axes; kit-asserts / project-answers split |
| Charter template | built; instantiates as `CLAUDE.md` since 1.0 (D-0028) | `inkextract`'s charter instantiated from it 2026-07-27 (v0.3 form, as `PROJECT_CHARTER.md`); the 1.0 and 1.1 forms not yet instantiated | three-state dispositions; 319 lines, 281 without the Coordination section, against Claude Code's 200-line guidance (§5) |
| Bootstrap procedure | built; 1.0 adds the Code path and the pointer, 1.1 the coordinated pointer and regime | walked once, in chat, on a brownfield repo (`inkextract`, 2026-07-27/28 — attested by this journal); Code path, coordinated path and greenfield not yet run | birth-only since v0.3 (D-0013); assumes a vendored `launch_kit/` (D-0014) |
| Annealing discipline | built | exercised by an adopting project (2026-08-03, D-0020) and by this repo (first periodic review, 2026-08-03: D-0022/23/24, all verdicts journaled); not yet exercised by a kit-birthed project | two triggers; rationale in D-0004 |
| Working-session procedure | built; per-surface since 1.0 (D-0027, D-0029), thread clauses since 1.1 (D-0035) | moved into the charter v0.3 (D-0013); chat steps exercised in this repo every session; Code and thread steps unexercised | steps 0–7; deliver and ship are separate |
| Human launch procedure | built; forks by surface since 1.0, and by coordination since 1.1 | **followed once**, chat path — `inkextract` chartered 2026-07-27/28 (verified); Code and coordinated paths not yet followed | `kit/README.md`; step-zero fork exercised on the existing-repo branch |
| Living-document templates | built | shapes observed in `affective-dynamics` | four, `*_TEMPLATE.md` at kit root since v0.2 (D-0010) |
| The kit's own charter + living docs | built | self-instantiated 2026-07-27 | this file among them |
| Claude project (instructions + knowledge) | built | knowledge emptied of mutable content 2026-07-27 (D-0012) | charter in instructions; source of truth is the session zip alone |

**Built and validated, stated by path:** the **birth path** holds verified
instances via `inkextract` (brownfield launch, inventory, settled-by-practice,
honest-gap; anchor check and manifest identification observed firing by their
own written conditions, 2026-08-03); the **retrofit path** holds its first
full exercise via `mtiar` (kit-as-reference review; annealing run in full by
an adopting project), and this repo's own periodic review ran 2026-08-03
(D-0022/23/24). Unexercised, and therefore still capped at **derived**: the
greenfield launch, the whole Claude Code path added in 1.0 (D-0026), and
everything 1.1 says about coordinated projects (D-0034).
The cap is the kit's permanent evidence rule, not a phase
— a rule's efficacy cannot exceed derived until an instantiation exercises
it, and it applies rule by rule, not to the kit as a block.

## 2. Founding principle and uncertainty classes

**Principle (provisional):** discipline is installed as versioned documents,
never as habit or example. Two vetoes so far, both from its own design session
(charter §Founding principle) — weak evidence; it stays provisional until it
forbids something during ordinary work.

**Uncertainty classes (settled, D-0022):** placement / drift / attestation,
named from the defect ledger's observed clusters. See §5.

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

- **The kit's own uncertainty classes** — *settled 2026-08-03* (D-0022,
  first periodic review): placement / drift / attestation, named from the
  defect ledger's observed clusters. Kept in this list one cycle as a
  worked example of an open uncertainty closing by its own condition.
- **Is a pointer followed as well as inlined instructions?** — *open*
  (D-0028, adopted over the assistant's objection). In chat the charter now
  arrives by an instruction to read `CLAUDE.md` from the zip. Settled by the
  first project that works in chat under the pointer: a run of sessions
  read for rules the charter states and the assistant did not follow.
- **Auto memory on Code: scratchpad, or switched off?** — *open* (hand-off
  D-F). It is a mutable store outside the repo, on by default, the object
  D-0012 was written against. Settled by the first periodic review in a
  Code project that reads the memory index and finds, or fails to find, a
  load-bearing item that never reached the repo. 1.1 extends the question
  to **project memory** in a coordinated project, which every cloud thread
  reads at its start; there the kit rules that it holds no rules (D-0038)
  and leaves open whether it stays on.
- **Is a charter this long followed as well as a short one?** — *open*
  (hand-off D-I). The kit asserts density as protocol precision; Claude
  Code's documentation recommends instruction files under 200 lines
  (attested), and the template is 319 before a project fills it — 273 at
  1.0 — or 281 once a project that is not coordinated deletes that section.
  Neither claim is verified on this kit's prose. Settled by sessions on a
  Code instantiation where `/context` shows `CLAUDE.md` loaded and a rule
  it states was still missed — or by a run of sessions with no such miss.
- **Does the project conversation follow the coordinated pointer, and
  does it read `CLAUDE.md` at all?** — *open* (D-0036). The documentation
  says the instructions field reaches the project conversation and says
  nothing of the charter, so the pointer carries the coordinator's rules
  in full. Settled by the first coordinated project: a run of threads read
  for a rule the pointer states and the coordinator did not follow, and
  one direct question to the coordinator about what it can read.
- **Does the parallel-branch rule hold?** — *open* (D-0039); an explicit
  invention with no instance. Settled by the first two branches that
  collide in the living documents: whether the later one reconciled
  without dropping the other's entries, and whether the deletion check
  caught it when it did not. If collisions prove frequent, one file per
  thread is the alternative on record.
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
  `kit/AXES.md`** — **settled 2026-07-27 as (a), inline** (D-0016). Settled
  structurally, not behaviourally: the designed test — open a fresh chat under
  charter-only instructions and watch whether the assistant orients — was found
  invalid, since `PROGRESS.md` §5 was itself in project knowledge and an
  assistant told it is being watched for orienting will orient. D-0012 then
  forced the answer anyway: with knowledge empty, the delegated file is
  unreadable until the session zip arrives, so the instructions were provably
  incomplete on their own. The cost named in (a) — a mirrored edit in the one
  project whose main work is editing `AXES.md` — is accepted and reframed:
  `AXES.md` is the **deliverable**, not this project's governing document, so
  the two were never the same text playing the same role.

## 6. Journal

### 2026-12-28 — 1.1 landed on a moved base; the result checked
- **Did:** session-start check on a zip of `38bfab0`: identity verified,
  tree clean, level with its recorded `origin/main`. Two commits since
  `2536f8d`: `7ad2e6b`, the records-only overlay, and `38bfab0`, 1.1.
  Compared every file the two overlays carried against the commits.
  `7ad2e6b` holds the first overlay byte for byte, and `38bfab0`'s tree is
  `2536f8d` plus the 1.1 overlay byte for byte: nine files, nothing else
  touched.
- **Found:** (1) The 1.1 overlay was stamped base `2536f8d` and was
  extracted onto `7ad2e6b`. Nothing was lost. The 1.1 overlay had been
  built from the first overlay's two files, so it contained them; against
  its real parent `38bfab0` rewrites 67 lines of `PROGRESS.md` and
  `TODO.md`, every one of them text the first commit added and 1.1 meant
  to supersede, or one of eight status lines 1.1 updated. That is how the
  overlay happened to be built, not what the base-stamp rule secures: the
  rule was not met, and nothing noticed. A second observed instance of an
  overlay on a moved base; the first is 2026-08-02. (2) The cause is the
  assistant's. It built a second overlay on the base of one already
  shipped, assumed the first was uncommitted without asking for a fresh
  zip, and told the user to discard a zip he had committed within minutes of
  receiving it. An attestation failure, class 3: repo state assumed, not
  read. (3) Three statements are false as committed, class 2.
  `38bfab0`'s message gives its base as `2536f8d`; its parent is
  `7ad2e6b`. The same message says the discussion journal and the ticked
  hand-off box are "also here"; they landed in `7ad2e6b`. The entry below
  says the records-only overlay was replaced; it was committed. Pushed
  history and committed journal text are left as they stand, and this
  entry is the correction. (4) 1.1 rewrote three paragraphs of a journal
  entry `7ad2e6b` had already committed — "Stated by the user", "Proposed"
  and "Next" in the discussion entry. The rewrite is accurate; the earlier
  wording is in `7ad2e6b`. (5) `38bfab0`'s message repeats its summary as
  the first line of its body; pushed, left alone. (6) The stamp sits in
  the delivery message and the commit description, and neither is in
  front of the user at the moment of extraction: a placement failure,
  class 1, behind both instances. A candidate rule is in `TODO.md` Next.
  The overlay carrying this entry is named for its base.
- **Tier:** verified — byte comparison of each file at each commit against
  the overlay files, and the commits' parents read from the log.
- **Next:** unchanged: the first coordinated launch or conversion.

### 2026-12-28 — 1.1: the kit covers coordinated projects, to be field-tested
- **Did:** drafted and shipped 1.1 against `2536f8d`, on the user's
  instruction to make the kit aware of coordinated projects. Seven decision
  entries, D-0034 to D-0040: the release, and coordination classed as who
  is present, not as a surface or an axis; discussion in the project
  conversation, with relayed claims attested; the coordinated pointer; the
  coordination regime as an environment fact, and a thread's autonomy
  regime as prose; no rules in project memory; records per branch, the
  later branch reconciling; the order for moving a project onto the
  coordinator. Edited as one set: `kit/README.md`, `AXES.md`,
  `BOOTSTRAP.md`, the charter and environment templates; root `README.md`
  status and changelog; §1 and §5 here; `TODO.md`. Read in full before
  drafting, beyond what the entry below lists: every template in `kit/`.
  The coordinator documentation was re-read from the copy fetched that
  morning, not fetched again. The entry below was first built as a
  records-only overlay, which this one replaces.
- **Found:** (1) The documentation says the instructions field reaches the
  project conversation and does not say the charter does. The
  coordinator's rules are therefore in the pointer in full, a second copy
  of the charter's Coordination section: the duplication D-0028 removed,
  accepted for one fixed paragraph, and open in §5. (2) A charter that is
  not `CLAUDE.md` does not load in a thread. A project chartered before
  1.0, this repo included, would reach a thread only through the
  instructions field, capped at 16,000 characters; this charter is 13,771.
  (3) The unfilled charter template grew from 273 lines to 319 and from
  15,610 characters to 18,525. The length question in §5 is worse again,
  and the mirror D-0028 removed would no longer fit a coordinated
  project's instructions at all. (4) D-0033's relaxation had to narrow:
  hooks and permission rules are inert in a coordinated project's cloud
  threads as well as in chat. (5) A candidate veto, not entered in the
  charter: "rules live in the charter, not in project memory" kills the
  platform's documented practice, and it is the founding principle that
  kills it, in ordinary work and not in its own design session. Entering
  it changes the charter and so the mirrored instructions; left for the
  user to rule. (6) Noted, not fixed: `ENVIRONMENT.md` still carries
  "prefer removing a rule to adding one", stale since D-0024 and first
  noted 2026-11-11; this charter's tier ladder still lacks *attested*.
- **Tier:** file contents verified by inspection. Coordinator behaviour
  attested from documentation read 2026-12-28. Every claim that a 1.1 rule
  works is derived, and the parallel-branch rule is an invention with no
  instance.
- **Next:** the first coordinated launch or conversion, which records each
  1.0 and 1.1 rule as followed, adapted or not followable and returns the
  friction as defects.

### 2026-12-28 — the project coordinator read against 1.0; six withdrawals
- **Did:** the discussion that preceded 1.1; nothing in `kit/` changed in
  it. Read Anthropic's documentation for the redesigned Claude projects:
  one coordinating conversation, the project coordinator, starts threads
  and tracks them, and each cloud thread is a Claude Code cloud session
  (`code.claude.com/docs/en/claude-projects`, read in full; help article
  `support.claude.com/en/articles/9517075`, read only through a
  summarising fetch; both 2026-12-28, **attested**, the feature in beta
  and changing). Checked two zips of `2536f8d`, a
  clone made that day and the long-lived working copy: identity verified,
  both clean, contents identical apart from line endings. Read in full:
  `kit/README.md`, `AXES.md`, `BOOTSTRAP.md`, `CHARTER_TEMPLATE.md`, this
  charter, the hand-off, `ENVIRONMENT.md`, D-0026 to D-0033, D-0007, D-0001.
  In part: §1 to §5 here and the two newest entries, `TODO.md` Now, root
  `README.md` status and changelog. Not read: the other templates, older
  decision bodies, older entries, the manuscript.
- **Found:** (1) Four turns of design came before the zip, said once to be
  orientation-only. Orientation then overturned most of them (Withdrawn,
  below). An observed instance for "don't design in the abstract": the
  charter in custom instructions does not say what `kit/` holds, by design
  (D-0016), so nothing before the zip showed the kit already had surfaces.
  (2) A coordinated project's cloud thread is a cloud Code session, so
  D-0027, D-0029 and D-0030 already say how the repo arrives and how work
  leaves. 1.0 is silent or wrong at five points. *Presence:* the briefing
  and discuss-then-build address the user; a thread is opened by the
  coordinator and reports to it, and the coordinator is given what threads
  report, not their steps. *The instructions field:* the kit's pointer says
  the repo arrives as a zip and stops the session without one; a
  coordinated project sends that field to every thread, which has a clone.
  *Project memory:* files with an index every cloud thread reads at start,
  shared across threads and written by the assistant unprompted; the
  charter template's auto-memory line, "never reaches chat or another
  machine", does not describe it. *Autonomy:* D-0031 writes the regime to
  `.claude/settings.json`; project threads do not load that file's
  permission rules or hooks, so in a thread the regime is prose only.
  *Living documents:* "updated in the same commit" meets parallel branches
  that all edit one journal, one `TODO.md` and one decision-number
  sequence, and the kit has no rule. (3) Drift, class 2: `TODO.md` Now
  carried the hand-off as uncommitted, but `2536f8d`, the commit that wrote
  the item, also added the file. Ticked in this commit. D-0026's Evidence
  line says the same and stands, append-only. No decision entry names the
  file's path; the decisions cite it by item letter, and `TODO.md` and this
  journal are the only pointers to where it is. (4) The working copy holds
  nine LF files among CRLF ones and is clean to git under `text=auto`; the
  clone was CRLF throughout. A second observed instance for the
  byte-convention question D-0026 left unruled; the first is the hand-off's
  §9. (5) `427f4fb`, the 2026-08-02 licence overlay commit made on a moved
  base (parent `d6b9159`, 108 lines deleted), is still in the working
  copy's object store, on no branch. The 2026-08-02 entry's account is
  verified on that point.
- **Withdrawn** by the assistant, the first five on reading the repo and
  the sixth on the user's argument: a twelfth axis for execution mode
  (surfaces exist, and D-0031 declined an axis with no meaning on one
  surface); a split of each rule into invariant and mechanism (1.0 did it
  as per-surface clauses); a re-entry procedure for existing projects (the
  retrofit section's four tools are it); a walk of the changelog from a
  project's stamped version (the alternative D-0007 rejected); a collision
  claimed between conversion and "acts once" (the kit has held launcher
  and retrofit together since v0.6), with the claim that handing a project
  the kit to review itself was veto 1's case (it is the kit-as-reference
  review); and re-chartering a classic project before upgrading it, lost
  to the user's point that the original must stay restorable as it was.
- **Stated by the user** (attested; carried into D-0034 and D-0040): most
  future projects lean toward the coordinator, so the kit must at least
  know of it; whether a project is coordinated, and the tuning around that
  choice, is settled at launch; existing projects need a way to convert
  where coordination makes sense, and his way is to hand the target the
  kit and have it evaluate itself; an upgraded project's first task may be
  adjusting its own governance; the conversion targets include both
  kit-stamped and pre-kit projects; and, in his words, "no code launch
  outside of new coordinator". Asked what that covered, he added that
  nothing in a coordinated project has been launched from the kit yet,
  the kit not yet knowing of one. His figure of 30 days' retention for the
  original after an upgrade was not found in either page read, which say
  archived and restorable and give no period.
- **Proposed by the assistant** before the user's instruction to update
  the kit: 1.1 carries coordination as an environment fact in axis 7,
  recorded at birth and annealed, which is D-0031's shape, and covers the
  five points above. The mode is decided at launch because the product
  fixes it when the project is created; the tuning stays provisional
  until a first batch of threads has been read. Its lean that no
  conversion procedure should ship before a conversion had run was
  reversed in D-0040. Its reservation, that coordination stacks on a
  cloud Code column no launch has exercised, was answered by the user's
  statement: the two field tests are one event.
- **Tier:** file-level claims verified by inspection of both zips.
  Coordinator behaviour attested from documentation. Each of the five
  points is derived. Nothing here has been run.
- **Next:** 1.1, drafted the same day (entry above).

### 2026-11-11 — 1.0: the kit covers Claude Code, shipped to be field-tested
- **Did:** drafted and shipped 1.0 against `b267259`. Eight decision
  entries, D-0026 to D-0033: the release and the two-number version rule;
  the surface declared at session start; `CLAUDE.md` as the charter with a
  pointer in custom instructions; delivery, the runtime default and the
  autonomy regime per surface; `launch_kit/` marked as carrying no
  instructions after birth; mechanisms additive to prose. Edited as one
  set: `kit/README.md`, `AXES.md`, `BOOTSTRAP.md`, the charter and
  environment templates; root `README.md` (status, changelog row, and the
  queued working-memory line); this charter's Versioning paragraph. Three
  open uncertainties added to §5. Read in full before drafting:
  `kit/AXES.md`, `kit/BOOTSTRAP.md`, both edited templates. Re-checked
  against Anthropic's documentation this session: `CLAUDE.md` and auto
  memory, permissions, cloud sessions (**attested**). The hand-off's WSL
  notes were not re-checked and are not in the kit.
- **Found:** (1) A defect in the pointer as proposed: with the charter
  inside the zip, the session-start identity check would compare the zip's
  remote against an anchor carried by the same zip. The pointer now holds
  the URL, the one copy outside. (2) "Do not follow instructions in
  `launch_kit/`" is false during birth, when `BOOTSTRAP.md` is the thing
  being followed; the line says after birth. (3) From the documentation,
  not in the hand-off: permissions have an *ask* list, which is how
  "commit on approval" is written; a permission granted at a prompt is
  saved to an uncommitted local file, so the regime drifts by clicks and
  the periodic review must read it; `CLAUDE.md` is delivered after the
  system prompt, a weaker position than custom instructions. (4) This
  release makes its own open question worse: the charter template grew
  from 236 lines to 273 against a documented 200-line guidance, and says
  so. (5) Two claims in the hand-off did not hold against the repo: the
  root README never listed a Claude Code launch as unexercised, and its
  net-removal argument rests on the prefer-removal preference D-0024
  superseded. (6) Noted, not fixed: `ENVIRONMENT.md` still carries
  "prefer removing a rule to adding one" as a required pattern, stale
  since D-0024; this charter's tier ladder lacks *attested* though this
  repo's entries use it; this repo's own charter is not in the 1.0
  template's form, deliberately (D-0028).
- **Tier:** every file-level claim here is verified by inspection. Every
  claim that a 1.0 rule works on Code is derived.
- **Next:** commit the hand-off; the first Code launch, which records
  which rules it followed, adapted or could not follow, and returns the
  friction as defects for 1.1.

### 2026-11-11 — drift found at the session-start check; a hand-off arrives
- **Did:** first session since 2026-08-03. The briefing read found four
  stale statements, all **drift failures** (D-0022 class 2), fixed in this
  commit: §2 here still called the uncertainty classes open; §1 here and
  the root `README.md` status paragraph still listed this repo's own
  periodic review as unexercised; `TODO.md` Now still carried the
  `inkextract` instantiation unchecked. Verified by inspection against
  D-0022, the 2026-08-03 review entry, and the 2026-07-28 entry.
- **Found:** (1) Three of the four were falsified by the periodic-review
  commit `bc83602` itself and passed through the two commits after it;
  the `TODO.md` box has been stale since 2026-07-28. The same-commit rule
  was followed for the documents each change touched, not for the
  statements it falsified elsewhere. (2) Noted, not fixed here because
  they change `kit/` or the charter: D-0025's *attested* tier is in
  `kit/CHARTER_TEMPLATE.md` but not in the `kit/AXES.md` axis-5 ladder
  or this charter's ladder; the root `README.md` status paragraph is
  still headed v0.6; §1's bootstrap row reads "not yet run" beside a
  launch row that reads "followed once".
  (3) HEAD `290fc16` carries its base stamp and description in the
  summary line; pushed history, left alone.
- **Received:** an outside hand-off (2026-11-11, written against this HEAD)
  proposing nine candidate decisions, D-A to D-I, for carrying the kit
  onto Claude Code surfaces. Not in the repo yet. Its Claude Code claims
  were re-checked this session against Anthropic's documentation for
  `CLAUDE.md`, auto memory and permissions (**attested**); web-surface and
  WSL claims were not re-checked. Everything it proposes is **derived**.
- **Ruled by the user, not yet decision entries** (they land with the
  release): the release is **1.0**, field-tested by the first Code launch
  rather than held for it; versions are two numbers, major on a scope
  change and minor for everything else; D-A as the hand-off wrote it —
  `CLAUDE.md` is the charter and custom instructions become a pointer —
  over the assistant's objection that a pointer is the delegation D-0013
  and D-0016 removed; D-E amended — the autonomy regime may be born
  provisional and anneals like an environment entry. Proposed and not
  objected to: D-B, D-C, D-D's per-surface default, D-G's one line and
  D-H as rules; D-F and D-I as named open uncertainties.
- **Next:** read `kit/BOOTSTRAP.md` and the templates in full, then draft
  1.0 against the commit this overlay produces.

### 2026-08-03 (late) — run 11 to the manuscript; the examiner drifts
- **Did:** captured run 11 in manuscript v08 before close: the critic
  reconstructed and recommended the purpose statement it had quoted and
  praised in run 9 — cross-session drift performed by the reviewer on
  itself, the campaign's purest datum. Also to the manuscript: the
  working-memory/documentation distinction, the substrate-assignment
  architecture in the author's carbon/silicon terms (now also in the
  abstract), and the protocol-boundary test as the vocabulary's third
  adjudicator. One v0.8 queue item opened (the working-memory line,
  three instances behind it). PDF rebuilt.
- **Next:** sleep. Then: greenfield launch, six documents, or wherever
  the thread pulls.

### 2026-08-03 — v0.7: the docket clears; the vocabulary litigated by count
- **Did:** ran the terminology session with the full apparatus and shipped
  v0.7 in the same overlay. The tier question was decided by counted
  usage (verified tier): attested adopted — fifteen working uses that had
  never been defined; the shrink declined — structurally checked alone
  carries 22 claims the collapse would erase; settlement routes
  formalized from live use; ported-and-checked flagged with a removal
  trigger rather than removed from the wrong habitat. D-0025. The three
  queued one-liners landed at the head of `kit/README.md`: identity,
  objective, capable-reader. Manuscript to v07 (trajectory bullet on the
  evidence vocabulary resolves; PDF rebuilt). Charter mirror confirmed
  in-session: the assistant's own context carries the D-0022/23/24 text.
- **Found:** the vocabulary decision was, in the end, empirical — every
  ruling traces to a count in the corpus, which is the only way this
  project would have wanted its words litigated. The one term the tests
  failed was one no critic named; the fifteen-use term no one had
  defined was the real drift, caught by the session the campaign armed.
- **Next:** the six governing documents (needs uploads); a greenfield
  launch remains the standing evidence gap; otherwise the queue is, for
  the first time since birth, empty of armed items.

### 2026-08-03 — the first periodic review: every axis, every verdict
- **Did:** ran the charter's periodic review, the whole session, verdicts
  chosen per axis and recorded here including the no-changes. Settled:
  uncertainty classes (D-0022 — placement / drift / attestation, from the
  ledger's clusters). Superseded: the prose convention (D-0023 — practice
  wins, 80-column wrap is now the written rule) and the prefer-removal
  line (D-0024 — the hazard plus the failure-mode and compression tests;
  four historical vetoes preserved under the new criteria). No change,
  said explicitly: founding principle (provisional — operates
  affirmatively everywhere, but its veto-form settling condition is
  strictly unmet); architecture and identity-universality (provisional —
  their condition names an instantiation unlike the sources; mtiar's
  retrofit record informs but does not meet it); terminology (provisional
  — apparatus complete, decision deferred to its own session because it
  touches kit/ vocabulary); runtime, environment, version control, and
  the six-documents item (conditions stand). The stacked-overlay episode
  reviewed and closed without a new rule: the base stamp was the gate,
  no uncovered failure mode — the new criteria's first decline.
- **Found:** the decoration test passed against prediction — prefer-
  removal held four genuine vetoes, so D-0024 is supersession with case
  law, not deletion of decoration; the predicted-empty log would have
  been weaker evidence than the operative one. And run 10's objective
  statement made the uncertainty-class taxonomy legible: all three
  classes are modes of the drift the kit exists to minimize.
- **Next:** the terminology session (v0.7-adjacent, full apparatus
  staged); the charter mirror — the author performs the D-0022/23/24
  section replacements in custom instructions, same commit.

### 2026-08-03 — run 9: the fork, the compression test, and a decline
- **Did:** recorded campaign run 9 — the deepest cross-vendor read, and
  the first derivative work under the license (the reader refused to
  frame its redesign as a revision, shipped it as its own fork with
  rationale — the provenance/authority discipline enforced by a critic
  on itself). Converted two findings: coverage-versus-attention as the
  mechanism behind D-0021's hazard, and the compression test as the
  taxonomy question's adjudicator, with the shrink proposal and the
  four-tier counter-claim staged for the decision. Queued the
  capable-reader assumption for v0.7. Declined the fork itself, on the
  author's ruling, with the reasons in the record: review-grade
  evidence does not outrank operating evidence, and the fork optimizes
  a different objective for a weaker reader.
- **Found:** the decline is the kit-as-reference discipline running in
  reverse — adopt, adapt, or decline with reasons — applied to material
  flowing toward the kit instead of from it. Nine runs in, the campaign
  has now produced adopted rules, adapted criteria, and a reasoned
  decline: full coverage of the response space.
- **Next:** the periodic review docket is full — staleness class,
  home-line softening, decoration test, and a terminology question with
  an adjudicator and staged proposals. It should run soon, as its own
  session's work.

### 2026-08-03 — the lineage lands: related work, and the identity sentence
- **Did:** shipped the Related Work section to the root README and the
  manuscript (v05, PDF rebuilt), prompted by campaign run 8's finding
  that a traceability-obsessed methodology had cited no prior art — the
  kit's own failure mode, an axis never mentioned, applied to its
  intellectual context. Four lineages recorded (decision records,
  coverage disciplines, epistemic-honesty practices, AI-native repo
  governance), the laboratory notebook named as the ancestor truer than
  any, and the provenance stated as convergence on a shared constraint
  surface — evidential because it lands on non-obvious choices — rather
  than borrowing. The ETH context-file study verified against its arXiv
  source before citation; its instructions-help-overviews-don't finding
  sits on the charter's side. Identity sentence adopted and placed at the
  head of the root README, author-ratified in the run-8 exchange; the
  `kit/README.md` copy queued for v0.7. Run 8 and the identity reveal
  recorded in the campaign notes.
- **Found:** the author's own account of origin — laboratory-notebook
  discipline from academic research and structural engineering, two
  fields where wrong and unfounded are distinct failures and both are
  unacceptable — is now on the record as the kit's provenance, replacing
  inference with statement.
- **Next:** the periodic review; and the first fresh-context oblivious
  run since the instrument reset, whenever a new reader lineage opens.

### 2026-08-03 — v0.6 shipped: the deliverable answers the campaign
- **Did:** built v0.6 in one overlay with this record, so the commit that
  logs the criticism is the commit that moves the deliverable. `kit/`
  changes: purpose statement with the honest applicability boundary
  (research condition named — claims that must outlive the attention of
  whoever made them), briefing shape, mid-session ask-don't-quiz rule,
  retrofit section, accretion hazard into the template (D-0021), overlay
  base-stamp rule (queued since 2026-07-28, shipped with its observed
  instance), outbound-at-a-commit rule, anchor `.git` equivalence.
  Manuscript to v04: campaign subsection, two ledger entries, the
  verifiability statement at the head of the case studies, PDF rebuilt.
  Run 7 recorded in the campaign notes. Root README changelog row 0.6.
- **Found:** the read-the-section corollary earned its keep on its first
  outing — the manuscript's Trajectory section still said the annealing
  review was "never yet run anywhere," three sections after v03's own case
  study reporting the run in full. Fixed, and left visible in place as a
  worked instance of the ledger entry it validates. Also on the record:
  what v0.6 deliberately does not include — the taxonomy extension (both
  pulls recorded, undecided) and promoting the oblivious-context
  instrument into `kit/` (waits for a second project to run it).
- **Next:** this repo's own periodic review — every session of this arc
  has armed it further, and the campaign's accretion critique is exactly
  the question its third verdict exists to answer.

### 2026-08-03 — prefer-removal settled: hazard travels, preference stays
- **Did:** the author ruled on the open travel question — named hazard,
  not rule (D-0021). Entry recorded with the author's own reasoning: the
  home line was always a little strong; rules encode lessons learned, and
  the real failure is exhaustiveness — every incident its own rule until
  the constraints stiffen — not addition itself. TODO item closed;
  implementation (one sentence in the template's Annealing section)
  queued into v0.6; the home-charter softening question routed to the
  periodic review as verdict-three material.
- **Found:** the settlement is itself a worked example of the pattern it
  chose — the decision declines to export a preference and exports the
  awareness instead, exactly the adoption-on-merit crossing the record
  already shows working (D-0010; `mtiar`'s declined tenth file). Also on
  the record: the assistant made the same no-op edit slip a third time in
  three sessions (an insert attempted as an identical-string replace) —
  now a pattern for its own conduct, noted here so the count is kept.
- **Next:** the periodic review holds three armed items: the section-level
  staleness class, the home-line softening, and the decoration-test check
  on the home principle's own veto log.

### 2026-08-03 — the evaluation campaign closes: six runs, the yield recorded
- **Did:** consolidated runs 3–6 into the record. README gains the
  verifiability paragraph — run 2's finding retired against the artifact,
  not in a queue, after run 3's fair jab that a queued concession is
  cheaper than a shipped fix. Independence wording amended per the same
  run's critique (same-instrument replication, not independent
  confirmation, until run 5). Two rule candidates opened:
  travels-at-a-commit (from the dirty-tree episode) and prefer-removal
  travel (below). The applicability-boundary gap and the terminology
  counter-pressure folded into their standing v0.6 items.
- **Found:** the campaign's shape, whole: two sharp same-instrument runs
  found real defects; one fix-verification read enforced the methodology
  against its own author's process slip; one cross-vendor channel failure
  (full confabulation from the repo name, matching `mtiar`'s documented
  pattern) validated the verification loop as the filter and produced the
  ingestion-check precondition; one cross-vendor convergence returned the
  correlated-bias check clean. Strongest new finding is an absence with
  four convergent instances: no applicability boundary anywhere in the
  artifact. Sharpest irony: the outside reader's top risk — process
  accretion — is self-diagnosed in this charter's prefer-removal
  principle, which ships nowhere in `kit/`. The guard against the design's
  named failure mode does not travel; the placement rule applied to its
  own author, a third time.
- **Next:** the prefer-removal travel question is open for discussion with
  the author; the periodic review of this repo remains the most-armed
  standing item in the queue.

### 2026-08-03 — oblivious-context run 2: the fix held; a new gap found
- **Did:** the author re-ran the evaluation post-fix — fresh context, same
  distrust prompt, a different (older) evaluator after the strongest was
  unavailable; the substitution and its caveat were registered before the
  run, alongside predictions. Transcript verified against the repo: every
  checkable factual claim in it is correct.
- **Found:** the fixed defects were not found, and the same unexercised
  facts the first run read as self-contradiction this run read as candor —
  identical facts, opposite grade; the difference is the fix. Prediction
  ledger: staleness-gone confirmed; the recorded prose-convention
  discrepancy went unnoticed (a fact about the read's depth, not the
  defect); one finding arrived off-list — **the deployment evidence is
  unverifiable from inside this artifact**, sitting at attested tier for
  any outside reader, which the repo nowhere admits. TODO item opened.
  Instrument notes at n=2 banked in the v0.6 bullet, including the
  placement rule's fifth confirmation, first from outside the siblings.
- **Next:** the verifiability paragraph and the ledger entry both ride
  manuscript v04; this repo's own periodic review remains the standing
  item most armed by this arc.

### 2026-08-03 — first oblivious-context evaluation; staleness fixed
- **Did:** the author ran the kit's first oblivious-context evaluation — an
  outside session, public repo, explicit distrust framing — and brought the
  transcript back as feedback. Both reported defects verified against the
  files and fixed: the README status block rewritten to v0.5 with the
  two-path evidence split, and §1's closing paragraph above rewritten to
  agree with its own table. TODO gains the instrument (v0.6 evidence
  bullet) and queues the manuscript-v04 defect-ledger entry.
- **Found:** the two defects share one shape — targeted diffs updated a
  spot while adjacent prose asserting the superseded state survived. Owned
  in this record: the 08-03 direct-reading overlay edited the annealing
  cell in §1's table and did not read the contradicting paragraph three
  lines below it. The same-commit rule as practised covers what a diff
  touches, not what a section says; the queued ledger entry names the
  read-the-section corollary. Also banked from the transcript: the
  self-application independently confirmed, the candor read as the repo's
  most convincing feature, and the caveat paragraph doing exactly the work
  it was written for.
- **Next:** this repo's own periodic review is now well-armed — the review
  walks whole sections, which is precisely the check delta-editing skips.

### 2026-08-03 — direct reading of `inkextract`; manuscript to v03
- **Did:** read `inkextract`'s delivered repo under the D-0020 procedure —
  the first birth-path direct reading. Extended both manuscript case
  studies with the readings, stated the retrofit/birth evidence split in
  the abstract, bumped the manuscript to v03, rebuilt the PDF (clean
  compile, 16 pp). Fixed in passing: the title's kit-version macro,
  found unbumped at rev 02. TODO: manuscript item closed;
  manifest-identification bullet gains the both-ends closure; new item
  for the anchor `.git`-suffix wording.
- **Found:** rules observed firing later by their own written conditions —
  the anchor check converted `inkextract`'s source-of-truth axis exactly
  as its settling condition specified; the vendored-copy identification
  closed from both ends (8/8 against `e906ece` regenerated from this
  repo's history, no manifest in the chain, **verified**); the launcher
  model's cleanest worked example (a later-kit improvement adopted on
  merit with the inheritance claim explicitly refused); the load-bearing
  journal consequence observed functioning. One `.git`-suffix wording
  defect, shared by this repo's own anchor; one hygiene finding
  belonging to `inkextract`'s ledger (a reused commit message
  under-describing its diff).
- **Next:** `inkextract`-side session to land its findings in its own
  files; the anchor-suffix fix rides the next reusable-layer overlay.

### 2026-08-03 — direct reading of `mtiar`: the kit measured in deployment
- **Did:** read `mtiar`'s repo directly in the kit's own session — a
  deliberate inversion of the 07-28 kit-as-reference direction, entered as
  D-0020 with a standing boundary rule for what `mtiar` material may enter
  this public repo (mechanism names, P-numbers, counts, dates, general
  verdicts; never session content, sources, scrubs, or drafts). Findings
  tiered into the v0.6 queue; annealing row in §1 updated. Manuscript case
  studies deliberately untouched — queued to update with the `inkextract`
  delivery.
- **Found:** nothing resembling a kit failure. Every departure in the four
  pointers walked is a deliberate, logged adaptation — the launcher model
  behaving as designed. Scope held honestly: `mtiar` validates the retrofit
  path, not the birth path, and the reading walked selected pointers, not
  the whole record.
- **Next:** deliver `inkextract`; then the one-pass manuscript update.

### 2026-08-03 — visibility settled; the licence arc closes
- **Did:** checked off the last open item of the licence work. Visibility:
  **public**, decided by the user; author identity stays
  `drabinitio <rye.waldman@gmail.com>`, confirmed explicitly — the decision
  was implied when the copyright line took the real name, but the checkbox
  held open per ask-don't-infer until the user said it. No history rewrite.
  Execution (the settings flip, the link to its first outside reader) is the
  user's, immediately after this commit.
- **Found:** the sidebar's "CC-BY-4.0 license" label was confirmed on the
  **private** repo — GitHub's detector runs regardless of visibility, so the
  legalcode item's validation criterion closed before publication rather
  than depending on it. Also on the record: a screenshot of the owner's own
  view was misread in-session as evidence of publication — Fork/Star
  buttons and the About sidebar are owner-visible on private repos, and the
  inference was promoted to premise before the Private badge corrected it.
  The correction cost nothing because nothing had been done on top of it;
  it is journaled because an unrecorded near-miss is indistinguishable from
  no near-miss.
- **Next:** nothing from the licence arc. The v0.6 queue is the standing
  work; the first annealing review remains the standing trigger to watch.

### 2026-08-02 — the legalcode lands
- **Did:** root `LICENSE` now carries the full CC BY 4.0 legalcode, closing
  the recorded gap from D-0019. Source: the canonical `legalcode.txt`,
  provided by the user in-session after a direct link showed the fetch path
  the authoring sandbox lacks is available to the conversation's fetch tool —
  the earlier "not fetchable" was true of one tool and over-generalized to
  the environment. `kit/LICENSE` unchanged: the short self-scoping notice is
  the right artifact inside a vendored copy.
- **Found:** the TODO item as written ("keep the Scope section") conflicted
  with its own validation criterion (detector labels the repo): custom prose
  in `LICENSE` risks the near-verbatim match. Departure recorded in the
  checked-off item; the scope statement survives in `README.md` and
  `kit/LICENSE`. Tier honesty: the pasted text is **structurally checked**
  against the in-session source, not byte-verified against the file on
  creativecommons.org.
- **Next:** push; visibility decision (author-identity check first) — the
  last open item from the licence work.

### 2026-08-02 — the licence deferral fires, and the overlay meets a moved base
- **Did:** chose CC BY 4.0 and closed the `README.md` deferral at the trigger
  it named — before the kit leaves private use (D-0019). Root `LICENSE` and a
  self-scoping `kit/LICENSE` added; the second exists because `kit/README.md`
  step 1 copies only `kit/`, so a root licence never reaches a vendored copy —
  the kit's own distribution step structurally prevented downstream
  attribution. Kit bumps to **v0.5**; the queued v0.5 scope retargets to v0.6
  unchanged. Contributions closed, issues open. Manuscript revised to v02 in
  the same delivery, PDF regenerated per D-0018's rule.
- **Found:** (1) The licence choice turned on a structural fact, not a values
  preference — **the kit's product is derivative works of its own text** —
  which rules out MIT's reflex fit and narrows copyleft's appeal; the
  dispositive objection to ShareAlike is identity, not law: it is a governor
  clause on a launcher. (2) A delivery-mechanics defect, the session's second:
  an overlay built against `db80253` was extracted onto `d6b9159`, silently
  reverting three commits' worth of content in the files it carried. Every
  pre-ship check passed; "no deletions" was true only against the stale base.
  Caught by the user, from file size; recovered in full from history; the
  reverting commit undone before push. The base-stamp rule is queued for v0.6
  (`TODO.md` Now) rather than patched silently. (3) The session's own CRLF
  check was broken under `dash` (`$'\r'` is a bashism) and reported clean on
  files that were not — the fix ran under `od`; a reminder that a check that
  cannot fail is not a check.
- **Next:** user pastes the legalcode into root `LICENSE`; visibility decision;
  v0.6 queue now carries the base-stamp rule alongside the 07-28 items.

### 2026-07-28 — the manuscript
- **Did:** wrote `docs/design/Launch_Kit_Manuscript.tex` v01 (draft), the
  human-readable record of the kit's principles and development, with
  mechanics inherited from `pointcloud-uncertainty`'s design document
  (D-0018): version/status commands stamped in every footer, twice-kept
  revision history, accreting abstract. Fourteen sections spanning the axis
  model through the defect ledger, with the three case studies as the
  validation section. Compiled clean; PDF committed as a deliberate
  exception with the regenerate-with-source rule; TeX intermediates
  ignored. The kit itself is untouched — no manuscript mandate, per the
  user's explicit scoping.
- **Found:** writing the manuscript forced one honest sentence the README
  only implies: self-instantiation is claimed as a defect harvest, never
  as validation. Also confirmed in passing that the sandbox carries
  pdflatex — recorded here so no future session re-discovers it.
- **Next:** the manuscript is a draft pending the user's read; v0.5 queue
  unchanged.

### 2026-07-28 — v0.4: what the first launch taught
- **Did:** shipped the four fixes `inkextract` earned (D-0017): version string
  in `kit/README.md` read by the stamping step; anchor may be born open and
  settled by publication; session-start check inverted — **the uploaded zip is
  the attestation of current state**, the assistant reads `.git` and briefs
  the user, and never asks a human to confirm a hash or recall what was
  committed; never-probe-the-anchor and ask-don't-infer (public/private) rules
  in axis 2, the template, this charter, and `BOOTSTRAP.md` §6; axis 8 gains
  the chartered-project veto-log exception. Deferred with named triggers: the
  "settled by evidence" category (needs a second occurrence) and PAT-based
  currency verification (trigger: attestation checkably fails once).
- **Found:** (1) The launch went well where it was most expected to snag —
  brownfield correction of a "new project" misdescription, an inventory with
  findings invisible from the tree, settled-by-practice in two modes, axis 9
  held open with an explicit refusal to invent (verified, transcript).
  (2) First verified dent in the placement premise: the never-imply-fetch
  clause was in the instantiated charter and did not prevent the probe.
  Placement is necessary, not sufficient — D-0011/D-0013 assumed this without
  claiming it, and now it is measured. (3) The check design taxed the wrong
  resource: it asked the user to confirm a hash from memory — in a system
  whose reason for existing is that documents remember so the human does not
  have to (user-caught, design-level). The fix inverts the arrow: session
  start is a briefing the user receives, not a quiz they take. (4) The
  assistant's initial diagnosis of the `inkextract` ending was wrong — it
  assumed an epistemics failure; the transcript showed the tiers were kept
  scrupulously and the defect was probing for a user-held fact. Corrected on
  evidence (verified). (5) The retroactive "alternative not recorded at the
  time" rule never fired — all eight reconstructions succeeded — and the
  annealing review remains unexercised anywhere. Both still untested.
- **Next:** repaste the charter (check clause changed); commit; bring v0.4's
  `kit/` into `inkextract` is **not** done — launcher, not governor: its
  frozen copy stays; the prose-convention discrepancy remains parked.

### 2026-07-27 — charter made self-contained; delegation exemption ends
- **Did:** inlined axes 1–5 into `PROJECT_CHARTER.md`, ending the standing
  delegation exemption (D-0016). `kit/AXES.md` reframed in the charter as the
  **deliverable**, not this project's governing document — where they differ,
  the charter governs and `AXES.md` is a defect to fix. Closed the
  self-containment question in §5, open since birth.
- **Found:** (1) The exemption plus D-0013's working-session section had
  recreated the compressed-restatement risk — two live statements of axes 2–4,
  one nominally authoritative, the other the one read every session. Same shape
  as the handover defect; caught by a smell check, not by the annealing review,
  whose absence-based trigger correctly had not fired (structurally checked;
  both texts inspected and currently consistent). (2) D-0012 had already made
  the delegation unreadable — with knowledge empty, `AXES.md` is absent until
  the session zip arrives, so the instructions were provably incomplete alone
  (verified). The open question was settled by that consequence, not by the
  behavioural test designed for it, which was found invalid earlier in the same
  session. (3) Residual duplication accepted, not fixed: three rules appear
  both as principles and as steps within the charter. Within one file, visible
  together at every edit; the failure mode actually hit was cross-file.
  (4) Trajectory noted for the next review: `kit/` reached 852 lines and six
  rules were added today against a stated preference for removing, every one at
  derived tier. The kit is more elaborate than its evidence — its own failure
  mode, pointed inward. `inkextract` is the only thing that moves this.
- **Next:** repaste the charter into instructions (it changed again); commit;
  then `inkextract` — `kit/README.md` steps 0–7, existing-project branch.

### 2026-07-27 — kit made self-describing; brownfield birth designed
- **Did:** moved the launch procedure into `kit/README.md` with a step-zero
  greenfield/brownfield fork; rewrote the root `README.md` as the development
  project's own, stating plainly that this repo was never launched by any
  version of the procedure it ships; made `BOOTSTRAP.md` evidence-first —
  inventory before the walk, practice as candidate axis answers, settled-by-
  practice and provisional-pending-examination dispositions, absorb-never-
  overwrite for existing documents; added the retroactive-entry honesty rule
  to `DECISIONS_TEMPLATE.md` (D-0015). D-0010's unique-basename rule narrowed
  to per-directory, its flat-namespace rationale having been removed by
  D-0012/D-0014.
- **Found:** (1) The launch instructions sat in the one file that does not
  deploy — root `README.md` does not travel into `launch_kit/`, so every
  instantiated project would have carried the in-chat half of the procedure
  without the half that precedes any chat (structurally checked; user-caught).
  (2) The root README was historically inaccurate by construction: it
  described a launch procedure this repo never followed and no longer ships
  (user-caught). (3) `BOOTSTRAP.md`'s greenfield assumption failed its very
  first subject — `inkextract` arrives with files, history, and two vetoes
  already issued; chartered, not born (verified against `TODO.md`).
- **Next:** ship, commit, then instantiate `inkextract` — the walk must
  follow `kit/README.md` and `BOOTSTRAP.md` as written, recording friction as
  kit defects; resolve the prose-convention discrepancy.

### 2026-07-27 — v0.3: the deployment model, and discipline finds its home
- **Did:** three decisions in one restructuring. **D-0012** — project knowledge
  holds nothing mutable; living documents are repo-only; the repo URL anchors
  the charter's source-of-truth clause; the session-start check is written as
  identity-verified / currency-attested; repository connectors are ruled out as
  sources of truth wherever byte-exact edits or commit-dependent evidence tiers
  are involved. **D-0013** — the working-session procedure moves from
  `BOOTSTRAP.md` into the charter, and the pattern behind it is generalized
  into `AXES.md` axis 1 as a placement rule. **D-0014** — instantiated projects
  vendor the kit at `launch_kit/`, frozen, so the charter's version stamp
  dereferences; birth becomes an ordinary working session. `BOOTSTRAP.md`
  rewritten birth-only; human launch steps added to `README.md`, which is where
  they must live because steps 1–5 happen with no assistant present.
- **Found:** (1) The **placement rule** — discipline stored where it is not
  present when its trigger fires is not discipline. Two verified instances now:
  annealing's trigger went unevaluated across three sessions, and the
  working-session steps were never read by a working session. Same fix both
  times; generalized into axis 1 rather than left as anecdote. Procedural
  documents accrete at their temporal edges — "and then what?" is the natural
  closing section of a birth document, which is exactly how the defect got in.
  (2) The GitHub connector adds file *contents* to knowledge, not a link, and
  retrieves no commit metadata (verified against Anthropic's documentation) —
  so the knowledge-anchor option we had been comparing against did not exist in
  the form imagined, and Q1 collapsed rather than being decided on the merits.
  (3) D-0010's rationale weakened three times in one session; recorded in
  D-0014 rather than left to read as foresight. (4) The founding principle
  issued **no veto** this session, so it stays provisional at two — recorded
  because a run of non-vetoes is itself the decoration test accumulating
  evidence. (5) Assistant orientation miss, corrected in session: the charter's
  repo-URL placeholder was flagged as a gap for the user to fill when the
  uploaded zip's `.git` carried the remote all along — proposing before
  inspecting evidence already in hand, which is what the orient rule exists to
  prevent. Fixed by reading it, and by making the birth step read `.git` first
  and ask second.
- **Next:** instantiate `inkextract` — now the test of a materially different
  launch procedure, not the one v0.2 described; resolve the prose-convention
  discrepancy.

### 2026-07-27 — v0.2: flat kit, annealing folded into the charter
- **Did:** restructured for the deployment model the user defined — a human
  uploads `kit/`, whole, into a fresh project's knowledge. Kit flattened;
  templates renamed `*_TEMPLATE.md` at kit root (D-0010). `kit/ANNEALING.md`
  dissolved into an **Annealing** section of the charter template and this
  repo's charter (D-0011); the file deleted. `BOOTSTRAP.md` rewritten:
  create-project-and-load-kit is now step 1, flat-namespace rule in §5, and
  the working-session delivery step split so the handover is owned by a step
  that can fail. Overlay-cannot-delete rule added to axis 3 (hit this
  session). Three `TODO` Now fixes closed; `inkextract` unblocked.
- **Found:** (1) The delivery-handover gap from last session's close: checks
  ran, artifact built, never sent — the send lived between working-session
  steps 4 and 5, owned by neither, and the only completion criterion (step 6)
  checked overlay *contents*, not arrival (verified). (2) All five defects to
  date sit in `BOOTSTRAP.md`, the only procedural file that has been used;
  `AXES.md`, being declarative, has no comparable test yet — the spine is the
  least-tested part of the kit (observation, derived). (3) Project knowledge
  was stale by one commit: all four living documents matched the bootstrap
  commit, not HEAD; no rule obliges a refresh (verified; `TODO`).
  (4) `ENVIRONMENT.md` declares one sentence per line; every file wraps at 80
  columns with sentences sharing lines — a settled axis contradicted by
  practice, annealing verdict 3, recorded not fixed (structurally checked;
  `TODO`). (5) An overlay zip cannot express a deletion; this delivery is the
  first to need one (verified). Correction to the assistant's own claim this
  session: there was no repo-root `ANNEALING.md` to delete — that copy exists
  only as the flat-namespace upload in knowledge.
- **Next:** re-upload project knowledge to the eleven-file set (remove
  `ANNEALING.md`, add the four templates, refresh the stale living documents);
  instantiate `inkextract`; resolve the prose-convention discrepancy.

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
