# TODO

Work that is understood but not done.
Open questions belong in `PROGRESS.md` §5.

## Now

- [x] **Paste the official CC BY 4.0 legalcode into the root `LICENSE`** —
      done 2026-08-02, from the canonical `legalcode.txt` provided by the user
      in-session (transcribed verbatim; **structurally checked**, not
      byte-verified against the source file, which arrived as pasted text
      rather than on disk). **Deliberate departure from this item as written:**
      the Scope section moved out of `LICENSE` rather than being kept —
      GitHub's detector matches near-verbatim text, and custom prose risks
      failing the very validation this item names. The copyright line stays
      (detectors ignore it); the scope statement lives on in `README.md`'s
      License section and `kit/LICENSE`, so nothing is lost. Validation
      unchanged: the sidebar reads "CC BY 4.0" after the push.

- [x] **Decide and execute repo visibility** — decided **public**, both
      pre-flight checks closed, 2026-08-02/03. (1) Author identity: stays
      `drabinitio <rye.waldman@gmail.com>`, **confirmed explicitly by the
      user** — implied earlier when the copyright line took the real name,
      which deanonymizes the handle more thoroughly than commit metadata
      could, but held open per ask-don't-infer until stated. No history
      rewrite. (2) Log skimmed across the licence sessions; nothing
      unpublishable found. Execution — flipping the setting and sending the
      link — is the user's, immediately following this commit; the sidebar's
      licence label was already confirmed on the private repo, so no
      validation remains that publication would add.

- [x] **Design the overlay base-stamp rule** — **shipped in v0.6**: axis 3
      states the rule in imperative grammar and the charter template carries
      it in working-session steps 4 and 6; every delivery in this repo since
      2026-08-02 has stated its base hash, so the rule ships pre-exercised
  - **What:** an overlay names the HEAD it was built against; extraction is
    valid only onto that HEAD, and the pre-ship "no deletions" claim is scoped
    to it explicitly. Candidate homes: `AXES.md` axis 3, the charter's working
    session steps 4 and 6.
  - **Why (observed instance, 2026-08-02):** the first license overlay was
    built against `db80253` and extracted onto a tree at `d6b9159`, silently
    reverting the v0.5 queue (46 lines), the manuscript decision entry, and
    the manuscript journal entry — every check passed, the delivery said "no
    deletions," and both statements were true only against the stale base. The
    defect was caught by the user noticing file size, not by any written
    check. Recovered in full from git history; the reverting commit was
    undone before push.
  - **Validation:** the rule exists in imperative grammar (per the
    placement-is-not-sufficient finding) and the next overlay delivery states
    its base hash.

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

- [x] **Instantiate `inkextract` from the kit** — done 2026-07-27/28; the
      walk completed and four defects came back, fixed in v0.4 (D-0017).
      Box ticked 2026-11-11: the item sat unchecked through v0.4–v0.7.
  - **Where:** the existing `inkextract` repo — `kit/README.md` steps 0–7,
    then `kit/BOOTSTRAP.md` walked start to finish; chartered, not born
    (D-0015)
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

- [x] **Commit the outside hand-off of 2026-11-11** — in the tree since
      `2536f8d`, the commit that wrote this item (verified 2026-12-28:
      tracked, and added in that commit). That it is the user's original,
      unedited, is attested by the commit and was not checked. The decision
      entries cite it by item letter, D-A to D-I, which resolve to its
      headings; none names its path. Box ticked 2026-12-28; it was stale
      from the commit that created it.
  - **Where:** `docs/reviews/2026-11-11-claude-code-surfaces.md`, from the
    user's original file, unedited
  - **Why:** D-0026 to D-0033 cite it as their origin and it is not in the
    repo; a citation that cannot be followed fails the traceability rule.
    Not transcribed by the assistant: it arrived as pasted text, and a
    retyped copy is not the original.
  - **Validation:** the file is in the tree and the decision entries'
    references resolve.

- [ ] **First launch on Claude Code — the 1.0 field test**
  - **Where:** the greenfield data project the hand-off names as its
    motivating case; `kit/README.md` Code path, then `kit/BOOTSTRAP.md`
  - **Why:** nothing 1.0 says about Code has been exercised. This is also
    the first greenfield launch, so friction has two possible causes;
    record which.
  - **Validation:** the walk follows the written path without improvising
    one; the birth journal names each 1.0 rule as followed, adapted, or
    not followable; friction returns here as defects for 1.1; the three
    new §5 questions each gain a first observation.
  - **Depends on:** nothing.
  - **Status 2026-12-28:** not run, and superseded as written. The user
    states there has been no Code launch outside the new project
    coordinator, and none from the kit inside it (attested). The first
    Code launch will be a coordinated one: the item below.

- [ ] **First coordinated launch — the 1.1 field test**
  - **Where:** a project of the user's choosing; `kit/README.md`
    coordinated path, then `kit/BOOTSTRAP.md` in the birth thread
  - **Why:** nothing 1.1 says has been exercised, and it rests on the
    cloud Code column, which has not been either. This launch is the 1.0
    field test as well, so friction has up to three causes — coordination,
    Code, or a greenfield start; record which.
  - **Validation:** the walk follows the written path without improvising
    one; the birth journal names each 1.0 and 1.1 rule as followed,
    adapted, or not followable; friction returns here as defects for 1.2;
    the coordinated §5 questions each gain a first observation.
  - **Depends on:** nothing.

## Next

- [ ] **Put an overlay's base where extraction happens** — candidate for
      1.2, not ruled
  - **Where:** `kit/AXES.md` axis 3; the charter template's working
    session, steps 4 and 6
  - **Why:** two observed instances, 2026-08-02 and 2026-12-28, of an
    overlay extracted onto a commit other than its stated base. The stamp
    is in the delivery message and the commit description, and neither is
    in front of the user when the zip is extracted. Candidate rule: the
    overlay's file name carries its base hash, and an overlay shipped
    while another is outstanding is built on the commit the first
    produced, read from a fresh zip.
  - **Validation:** the next overlay offered to a moved base is caught
    before extraction, by its name.
  - **Depends on:** the user's ruling. The chat surface, and so the
    overlay, may matter less once projects are coordinated.

- [ ] **First conversion of a classic project — the coordination field
      test**
  - **Where:** one of the user's existing projects, following "Moving an
    existing project onto the coordinator" in `kit/README.md`. Proposed,
    not ruled: a kit-stamped project first, so that friction has one
    likely cause, then a pre-kit one.
  - **Why:** the user has both kinds of target, and no retrofit tool has
    yet been used to move a project onto a new surface or platform.
  - **Validation:** the conversion's journal names each step of the
    written order as followed, adapted, or not followable, and the result
    comes back here.
  - **Depends on:** nothing.

- [x] **Draft 1.1 — the kit covers coordinated projects** — shipped
      2026-12-28, D-0034 to D-0040, from documentation alone.
  - **Where:** `kit/` as one set, root `README.md` changelog,
    `DECISIONS.md`
  - **Why:** a coordinated project's threads are cloud Code sessions, but
    1.0 is silent or wrong at five points: who a session reports to, the
    instructions field, project memory, the autonomy regime inside a
    thread, and parallel edits to the living documents (journal,
    2026-12-28).
  - **Validation:** the first coordinated launch or conversion follows the
    written path without improvising one; friction comes back as kit
    defects.

- [x] **Draft 1.0 — the kit covers Claude Code surfaces** — shipped
      2026-11-11, D-0026 to D-0033. The hand-off's WSL claims were not
      re-checked and stayed out of the kit.
  - **Where:** `kit/` as one set, root `README.md` changelog, this charter's
    Versioning paragraph, `DECISIONS.md`
  - **Why:** v0.7 cannot be followed on Claude Code — launch steps 2–4 are
    the zip and the Claude Project. Rulings so far are in the 2026-11-11
    journal entry.
  - **Validation:** the first Code launch follows the written path without
    improvising one; friction comes back as kit defects.
  - **Depends on:** `kit/BOOTSTRAP.md` and the templates read in full; the
    hand-off's web-surface and WSL claims re-checked.

- [x] **v0.6 — shipped 2026-08-03.** Purpose statement with the honest
      applicability boundary, briefing shape, mid-session conduct rule,
      retrofit section (four tools, adoption-on-merit noted), accretion
      hazard into the template (D-0021), base-stamp and outbound rules into
      axis 3 and the working session, anchor `.git` equivalence. Not built,
      deliberately: the taxonomy extension (both pulls recorded, undecided)
      and the oblivious-context instrument write-up (campaign section of
      manuscript v04 is its record; whether it joins the retrofit tools in
      `kit/` waits for a second project to run it). Queued scope follows:
      Queued from the post-launch conversations of 2026-07-28; recorded here so
      the repo remembers it rather than a chat. *(Queued as v0.5 until
      2026-08-02; retargeted unchanged when the license release took that
      number — D-0019.)*
  - **The accretion hazard travels (D-0021):** one sentence in
    `CHARTER_TEMPLATE.md`'s Annealing section — accretion is the standing
    hazard of any governing-document system, and the review's third
    verdict is its removal mechanism. Awareness, not preference;
    validation: the sentence exists in imperative-free hazard grammar and
    the next instantiated charter carries it.
  - Purpose statement in `kit/README.md`: **the repo remembers, the assistant
    reads, the user decides** — any step requiring the human to remember what
    the repo could carry is a defect by definition. This is the test the old
    hash-confirmation check failed, stated as a principle instead of a patch.
    **Extended with an applicability boundary (four convergent instances,
    runs 1–6, both vendors):** every reader flagged cost-versus-project-size
    and the repo nowhere states when *not* to use the kit. The honest
    boundary — long-lived projects where rediscovery costs bite; skip it
    for a weekend script — currently exists only as evaluator phrasing.
    The purpose statement names what the kit is for and what it is not for.
  - Briefing shape: what a session-start briefing contains (last commit and
    journal entry; `TODO` Now and §5 open questions; decisions waiting on the
    user specifically), with the return-after-months case as the design
    target.
  - Conduct rule, generalized: never ask the user to recall what the repo can
    be asked — mid-session, not just at session start. Two instances stand
    behind it.
  - Retrofit section in `kit/README.md`, **four** tools for projects that
    predate a norm: the standalone append block (projects with no charter);
    the charter-amendment route (chartered projects, through their own
    change process); manifest identification (vendored kits of unknown
    vintage, identified by content hash without either repo seeing the
    other — **exercised once, 2026-07-28: `inkextract`'s copy identified as
    v0.3/`e906ece`, 8/8 files verified on the receiving end, plus a
    completeness check the receiving assistant added that belongs in the
    written procedure. Closed from both ends 2026-08-03: the kit's own
    session regenerated `kit/` at `e906ece` from its git history and
    matched all eight vendored files directly, no manifest in the chain —
    the identification's recorded residual (manifest provenance) is
    dissolved, verified**); and **kit-as-reference governance review**
    (projects with their own mature discipline — the kit handed over as an
    explicit reference standard, every finding citing the rule it is walked
    against, so the review is auditable rather than theatre. Exercised once,
    2026-07-28, on `mtiar`: caught a live mirror violation in its own recent
    delivery and recorded it rather than silently fixing it; adopted five
    rules, adapted three, declined three with reasons. Supersedes this
    repo's earlier blanket warning against self-evaluation prompts — the
    hazard is *unanchored* self-evaluation, not review as such).
  - Mechanisms observed flowing back from `mtiar`, entered at derived tier
    as sibling hypotheses, not inheritances: the **discretion line**
    (measure an instruction's actual tolerance instead of trusting its
    stated one — finer-grained than the annealing review, which walks whole
    axes on a cadence; this measures single rules continuously) and
    **CI-verifies-not-performs** (a worked instance of what `BOOTSTRAP.md`
    §6 only gestures at). Also a third independent confirmation of the
    placement rule: `mtiar` found standing triggers in its documents with
    no mechanism anywhere that would fire them.
  - Taxonomy pressure, second instance: instantiated assistants have now
    coined evidence language twice — "settled by evidence" at birth,
    "verified against an attested manifest" at identification. Two is this
    kit's own threshold; the tier/disposition vocabulary is incomplete and
    should be extended from these observed uses, not invented.
    **Counter-pressure now on record (run 6):** an outside reader found
    the existing vocabulary formalism-heavy and would shrink the term
    count. Both pulls are empirical — internal coinage pressure to grow,
    external accessibility pressure to shrink. **Adjudicator adopted from
    run 9 (a critic's criterion, taken on merit): the compression test** —
    a term earns its place if it eliminates repeated explanation
    elsewhere; it is removed if it merely renames an ordinary idea. This
    is the traceability standard pointed at vocabulary, and it supersedes
    the prefer-removal principle as the named adjudicator. Staged for the
    decision: run 9's shrink proposal (observed / inferred / reported)
    against the counter-claim that *structurally checked* survives the
    test — most campaign findings landed there — checkable against usage
    counts in this repo's own documents. **Resolved by D-0025 (v0.7):**
    counted usage decided it — attested adopted, the shrink declined,
    routes formalized, ported-and-checked flagged.
  - **Oblivious-context evaluation, first run 2026-08-03** — the fresh-agent
    field-test instrument observed in `mtiar`'s record, pointed at the kit:
    an outside session given the public repo under an explicit distrust
    framing ("verify everything against the contents"). Results banked: the
    self-application independently confirmed (the reader diffed template
    heading structures unprompted); the volunteered-evidence-against-itself
    candor named the repo's most convincing feature; the never-launched-by-
    its-own-procedure caveat read as strength; **two real staleness defects
    found** (README status block, `PROGRESS.md` §1 closing paragraph) that
    no internal check had caught — both the same failure shape, prose
    asserting a superseded state surviving adjacent targeted edits. The
    instrument is cheap, adversarial by construction, and found what the
    author, the assistant, and two overlays missed; it belongs in the kit's
    written toolset alongside the retrofit tools. Defect-ledger entry
    queued below for manuscript v04. **Run 2, 2026-08-03, post-fix, a
    different evaluator (older model — the strongest was unavailable, noted
    for the record):** every checkable factual claim in its transcript
    verified against the repo (commit count, sole author, decision count,
    date range); the two fixed defects not found, and the same unexercised
    facts regraded from self-contradiction to candor — the cleanest
    available evidence the fix held, within the changed-evaluator caveat
    registered before the run. One new finding banked (verifiability item
    below). Instrument notes at n=2: evaluator variance is real (the
    "inapplicable outside this workflow" estimate ranged from ~half to
    ~90% between readers), and both readers independently landed on the
    placement rule as the kit's most portable idea — a fifth confirmation,
    **amended on review (run 3's fair critique):** two sessions of the
    same model are same-instrument replication in oblivious context, not
    independent instruments; the first genuinely cross-instrument
    confirmation arrived at run 5. **Run 3 (same chat as run 2 — a
    fix-verification read, not an oblivious run):** triggered accidentally
    by a dirty-tree zip — the author extracted the run-2 overlay and
    rezipped before committing; the reader caught the uncommitted state
    and graded it as the one species of state this methodology distrusts.
    Correctly. The instrument enforced the methodology against its author;
    yields the travels-at-a-commit rule candidate below. Also re-verified
    the run-2 record's factual accuracy and conceded the verifiability
    concession as genuine. **Run 4, cross-vendor (Gemini, free tier,
    link-only): no measurement.** The channel could not ingest the
    artifact; the output confabulated an entire plausible repository from
    the name alone — a web application with a backend and database, none
    of which exists; zero claims survived verification. Matches the
    confabulation pattern `mtiar`'s field tests documented. Precondition
    derived for all cross-vendor runs: confirm ingestion (ask for a file
    path and a first line) before reading a word of the verdict. **Run 5,
    cross-vendor (ChatGPT, free tier, ingestion confirmed): the
    correlated-bias check, returned clean.** A non-Anthropic reader that
    demonstrably read the files converged with both same-instrument runs
    on verdict, portable core, and weaknesses, and independently judged
    the visible revision history authentic from in-artifact evidence.
    Zero new defects — the predicted low-yield outcome. Temperament
    variance banked: it declined the adversarial framing the
    same-instrument runs accepted. **Run 6 (same reader pressed
    adversarially):** judgment-critiques, three converting to record —
    the applicability-boundary gap (fourth convergent instance; folded
    into the purpose-statement item above), the process-accretion risk
    independently rediscovered (see the prefer-removal item below), and
    shrink-pressure on the vocabulary (folded into the taxonomy bullet).
    Plus a third post-fix coherence pass finding nothing. **Run 7 (the
    reframe read, same evaluator as runs 2–3, post-D-0021 zip):** verified
    the shipped verifiability paragraph and D-0021 as substantive; supplied
    the campaign's sharpest self-description — the launch kit is the
    byproduct, the artifact is the defect-driven self-revision loop, fully
    verifiable from committed history where the deployments are not; and
    landed the criticism that forced v0.6 — three zips of meta-layer growth
    against a byte-identical deliverable. v0.6, built and recorded in one
    commit with this entry, is the answer on the record. **Run 8 (the
    prior-art read, same evaluator; the author's identity revealed
    mid-run):** the arm's-length framing is spent for this reader lineage
    — future oblivious runs need fresh contexts, and the reveal cost
    nothing at n=8. Yield: the four-lineage prior-art map (verified where
    checkable, including the ETH context-file study, whose
    instructions-help-overviews-don't finding lands on the charter's
    side); the related-work gap named — a coverage discipline with no
    position on its own intellectual context, the kit's failure mode
    applied to itself; the convergence-has-a-base-rate argument (parallels
    on non-obvious choices are evidence; parallels on platitudes are
    noise); and the one-sentence identity, author-ratified: a
    project-launch kit for establishing laboratory-notebook discipline,
    generalized off the bench to span code and prose. Related-work
    section and identity shipped to the root README and manuscript v05
    in the same overlay as this entry. **Run 9 (deep cross-vendor read,
    ingestion confirmed by content — it quotes v0.6 text):** the richest
    cross-vendor yield. Findings converted: coverage-versus-attention
    (the accretion hazard given its mechanism — axes, reviews, and
    distinctions compete for a fixed attention budget; recorded here as
    the sharpened form of D-0021's hazard) and the compression test
    (folded into the taxonomy item below as its adjudicator). Also
    produced: the first derivative work under the CC BY 4.0 grant — the
    reader declined to present its redesign as a revision of the
    original, insisted on fork framing with documented rationale, and
    shipped its own edition; an outside model enforcing the
    provenance/authority separation on itself, unprompted, joins the
    dirty-tree episode in the file of reviewers enforcing the
    methodology. The fork itself was evaluated and **declined with
    reasons** (author's ruling): review-grade evidence is a lower tier
    than operating evidence, and a redesign with zero exercised
    instances does not replace structures with exercised instances
    behind them — the kit's own cap, applied symmetrically; and the
    fork optimizes a different objective (minimal reader load) than the
    kit (defensibility after attention loss), a mismatch surfaced as
    the capable-reader assumption queued for v0.7 below. Patterns-first
    adoption concern noted, in tension with run 6's worked-examples
    request; "Unknown is a valid answer" staged as accessible phrasing
    for the terminology review. **Run 10 (the fork challenged by the
    author — "i think you've shifted the objective"):** the critic
    conceded the decline's exact grounds without having heard them ("my
    fork optimized the wrong objective... a better human project
    template, but not a better human–AI collaboration protocol") and
    produced the campaign's best sentence — the objective statement:
    **minimize epistemic drift between the human, the repository, and
    successive AI assistants over the lifetime of a project.** Also
    yielded: the protocol-complexity versus cognitive-complexity
    distinction (retroactively regrading runs 6 and 9 as measurements of
    the wrong complexity); the failure-mode test, adopted above the
    compression test in the adjudicator hierarchy (distinctions survive
    by function, terms by economy); and the dependency-graph method for
    the terminology session. The critic independently reinvented the
    traceability rule as its "much stronger criterion" — the convergence
    argument firing on a non-obvious choice from a reader who has never
    seen the charter that states it. Objective statement shipped to the
    manuscript (v06) and staged for the v0.7 purpose statement. **Run 11
    (the thread pulled once more):** the critic's closing recommendation
    — state the architecture up front: repo carries memory, AI carries
    context, human carries authority — is the purpose statement shipped
    in v0.6, which this same reader quoted and called the strongest idea
    in run 9. It reconstructed and recommended what it had praised, with
    no memory of either: cross-session drift performed by the reviewer on
    itself — the thesis demonstrated by its examiner. Keepers to the
    manuscript (v08): the working-memory-not-documentation distinction
    (names the category error behind three "too heavy" critiques), the
    substrate-assignment architecture (author-ratified, carbon/silicon),
    and the protocol-boundary test joining the adjudicators.
  - **Direct reading of `mtiar`, 2026-08-03 (D-0020: procedure, boundary,
    and scope — retrofit-path evidence only).** Four pointers walked
    (P-0073, the JOURNAL discretion lines, P-0084, `waiting-room/`), not a
    systematic audit; findings tiered accordingly:
    - **Annealing exercised in full by an adopting project** (P-0073): a
      complete periodic review ran after two logged deferrals, producing
      per-axis verdicts *including journaled no-change verdicts* — the
      kit's "an unrecorded review is indistinguishable from no review"
      discipline observed in the wild. Cadence adapted (event-based on
      output milestones, doubling, vs. the kit's absence-based trigger),
      deliberately, logged. The event is **verified** in `mtiar`'s record;
      as efficacy evidence for the annealing rule this is its first
      exercise outside the kit, via the retrofit path.
    - **Discretion line confirmed operating as described** (P-0073 +
      JOURNAL): the measurement ran across every record in scope, its
      founding prediction was contradicted by the data (zero "none" where
      most were predicted), and the response was to read the measurement
      and amend the instruction rather than force the prediction. Moves
      this queued mechanism from described-secondhand to
      **structurally checked** against the primary record.
    - **Placement rule, fourth independent confirmation, new form**
      (`waiting-room/README.md`): rules restated at the point of use, in
      the directory they govern, explicitly for a reader arriving without
      the process ledger — placement done proactively, not discovered as
      a defect. **Structurally checked.**
    - **Enforce-loudly-and-completely, worked live instance** (P-0084):
      all guards run, violations accumulate, one failure reports the full
      picture; tested with a deliberate violation before being relied on.
      Strengthens the queued CI-verifies-not-performs hypothesis with a
      tested implementation pattern. **Structurally checked.**
    - **No contradictions of kit rules observed.** Every departure was
      deliberate, logged, traceable — the kit adapting to the project it
      reached, as designed. Honest cap: the finding is "no failures in
      what was examined," **structurally checked**, not "no failures
      exist."

- [x] **Update the manuscript case studies under the D-0020 boundary** —
      done 2026-08-03, manuscript v03: both case studies extended with the
      direct readings (`inkextract` from its delivered repo, `mtiar` within
      the D-0020 boundary), the retrofit/birth evidence split stated in the
      abstract, and the title's kit-version macro corrected to 0.5 (found
      unbumped at rev 02). PDF rebuilt in the same overlay, clean compile.

- [x] **Note that this repo's charter is not what the template produces** —
      dissolved rather than noted: D-0016 inlines axes 1–5, so the charter now
      *is* what the template produces. The remaining divergence is only the
      project-specific additions every charter is expected to carry.
- [x] **v0.7 queue — cleared 2026-08-03, all three items in the release:**
      identity sentence and objective statement at the head of
      `kit/README.md`; capable-reader assumption in the boundary
      paragraph. Original items follow. — objective statement:
      "minimize epistemic drift between the human, the repository, and
      successive AI assistants over the lifetime of a project" (run 10;
      coined by an outside reader, ratified by the author) — the
      complement of the identity sentence: what the kit *is* and what it
      *optimizes*, one line each, at the head of `kit/README.md`.

- [x] *(cleared with the above)* — one sentence
      in the purpose statement: the kit assumes an assistant that can
      carry a dense charter every session; density is a design parameter
      matched to the origin platform's capability class, not an
      oversight. Surfaced by run 9's fork (which optimizes for a weaker
      reader) and backed by the ETH finding already cited in Related
      Work: instructions are followed, overviews waste tokens. Closes a
      whole class of simplification suggestions by stating the scope
      they fall outside of.

- [x] *(cleared with the above)* — the
      one-liner now heading the root README belongs at the head of the
      travelling copy too, so a vendored-kit reader gets the
      self-selection test in one line. Held from this overlay because a
      `kit/` change is a version change and one sentence does not earn a
      release; rides the next deliverable rev.

- [x] **v0.8 queue: the working-memory line** — landed in 1.0, 2026-11-11.
      One sentence near the head
      of the root README: this repo is not documentation; it is
      externalized working memory, structured for the reader that
      reconstructs, not the reader that skims. Passes the failure-mode
      test on three observed instances (runs 6, 9, 11 all graded working
      memory by documentation's rubric).

- [ ] **Reconcile against the six governing documents** — upload them, diff
      against `kit/AXES.md`, record recovered / invented / invisible-but-real.
- [ ] **Decide the generic-layer split** (D-0006) — depends on the above.
- [x] **First periodic review of this repo — run 2026-08-03**, every axis
      walked, every verdict journaled including the no-changes
      (`PROGRESS.md` §6). Outcomes: uncertainty classes settled from the
      ledger's clusters (D-0022); the prose convention superseded by
      practice (D-0023); prefer-removal superseded by the hazard and the
      two tests, its four vetoes preserved (D-0024) — the decoration
      test passed against prediction; founding principle, architecture,
      identity-universality, and terminology stay provisional with their
      conditions restated; runtime, environment, and version control
      confirmed no-change. Original item follows: — exercise the charter's
      Annealing section on its author. Trigger: sessions accumulating with no
      `DECISIONS` entry behind them.
- [x] **State when project-knowledge copies are refreshed** — dissolved rather
      than answered: D-0012 removes mutable documents from knowledge entirely,
      so no refresh rule is needed. Removing the thing that goes stale beat
      regulating its staleness.
- [x] **State the verifiability status of the deployment evidence** — found
      by oblivious-context run 2: the case-study evidence (`inkextract`,
      `mtiar`) cites repos not present in this one, so from inside this
      artifact every deployment claim sits at **attested** tier — a reader
      cannot distinguish a verified case study from an invented one without
      access to those repos. The kit's own vocabulary applies to itself and
      the repo nowhere said so. **README half done 2026-08-03** — the
      status block now carries the honest paragraph (evidence location,
      attested tier, the session-record trail), retiring the finding
      against the artifact rather than in a queue; run 3's fair jab that a
      concession queued is cheaper than a fix shipped prompted the
      pull-forward. The private repos stay private, so the paragraph *is*
      the complete fix, not a substitute for one. Remainder rides
      manuscript v04: the same statement in the case-studies section.

- [x] **Artifacts leave the project at a commit, never as a dirty tree** —
      **shipped in v0.6**, axis 3 and a closing note on the template's
      working session. Was a rule candidate from run 3's observed
      instance: the author rezipped an
      extracted-but-uncommitted overlay for outside review, and the reader
      caught the dirty state and graded it untrustworthy — correctly, by
      this project's own physics. The charter's delivery steps govern
      overlays coming in; nothing governs zips going out. Candidate homes:
      an outbound step in the charter's working session, `AXES.md` axis 3.
      Validation: the next outbound artifact states the commit it was
      zipped at.

- [x] **Decide whether prefer-removal travels** — decided 2026-08-03, by the
      author: **as a named hazard, not a rule** (D-0021). The awareness
      travels — one sentence in the charter template's Annealing section
      naming accretion as the standing hazard and the review's third
      verdict as the removal mechanism — while the preference stays home,
      on traceability (no destination instance) and on character (the
      commitment inverts when inherited; adoption-on-merit is the observed
      healthy crossing pattern). The author's reasoning superseding the
      home line's strength is in the entry. Implementation queued in v0.6
      below; the home-charter softening question rides the periodic
      review.

- [x] **Manuscript v04 — done 2026-08-03**, with more than the queued entry:
      ledger gains the stale-status-prose entry (with the read-the-section
      corollary) and the dirty-tree entry; the campaign has its own case-study
      subsection; the verifiability statement lands at the head of the case
      studies; and the Trajectory section's annealing bullet was found
      carrying the exact staleness class the new ledger entry names ("never
      yet run anywhere," three sections after the case study reporting the
      run) — corrected, and left visible in place as a worked instance.
      Original queued scope follows for the record: —
      the README status block and `PROGRESS.md` §1's closing paragraph
      asserted a superseded state (v0.4 header; "nothing has survived
      contact with a real instantiation") through two subsequent releases
      and two overlays — one of which edited a table cell three lines above
      the contradicting sentence. Found by the first oblivious-context
      evaluation, not by any internal check. Signature for the ledger:
      delta-editing updates the spot and spares the adjacent prose; the
      same-commit rule needs a read-the-section corollary. Ride the next
      manuscript revision rather than rebuilding the PDF for one entry.

- [x] **State the anchor-match rule's `.git`-suffix equivalence** — done in
      v0.6, `AXES.md` §2 and the template's step 2. Originally observed
      2026-08-03 at `inkextract`'s first live anchor check: its criterion
      said "character for character," and the pass holds only modulo the
      conventional `.git` suffix a git remote carries and a recorded anchor
      URL typically doesn't. The kit's own charter anchor has the identical
      property and its checks have passed the same way. Fix in the reusable
      layer (`AXES.md` §2 / charter template): either state the equivalence
      ("matching modulo a trailing `.git`") or instruct that anchors be
      recorded in remote form. Traceable to an observed instance, twice.

- [x] **Resolve the prose-convention discrepancy — resolved by D-0023**
      (review verdict three: practice wins, the written rule is
      superseded to 80-column wrap). Original item: —
      `ENVIRONMENT.md` declares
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
