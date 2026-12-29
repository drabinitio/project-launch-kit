# project-launch-kit

**A project-launch kit for establishing laboratory-notebook discipline,
generalized off the bench to span code and prose.**

*A development of how to develop.*

This repo is the **development project for the kit** — the place where the kit
is designed, versioned, and repaired as instantiations find its defects. The
kit itself, with the launch instructions, is the `kit/` folder; **start at
[`kit/README.md`](kit/README.md)** to launch a project from it.

This repo is not documentation. It is externalized working memory,
structured for the reader that reconstructs, not the reader that skims.

## What problem the kit solves

Starting a project by uploading the last three repos and saying "work like
these" transmits discipline by example, which loses whatever the reader fails to
notice. The failure is not a badly-filled template — it is a whole dimension
nobody remembered to have a position on. During this kit's own design, the
entire **conduct** axis was omitted from the founding list of universals and
recovered only by accident.

So the kit's product is **coverage, not completion**: every axis gets addressed,
and "not applicable, because —" closes one just as well as an answer. Silence
does not. And it is a **launcher, not a governor**: it acts once, at project
birth, and is never consulted again — including by itself.

## This repo's own status

**1.1 — public, CC BY 4.0. The chat path has two deployments read as
evidence; the Claude Code path, new in 1.0, and coordinated projects, new
in 1.1, have none.** The evidence splits
by path. **Birth path** (`inkextract`, chartered
2026-07-27/28): the walk worked, four defects came back and are fixed below,
and the brownfield path, the inventory step, settled-by-practice, and the
honest-gap discipline hold **verified** instances — extended 2026-08-03 by a
direct reading of the delivered repo, where the session-start anchor check
and the vendored-copy identification were observed firing by their own
written conditions. **Retrofit path** (`mtiar`, kit-as-reference review
2026-07-28, direct reading 2026-08-03): the annealing discipline exercised in
full by an adopting project, the placement rule confirmed a fourth time, and
no observed departure that was not deliberate and logged. **This repo's
own** periodic review ran 2026-08-03 (D-0022, D-0023, D-0024). Still
unexercised: the first **greenfield** launch, and **everything 1.0 says
about Claude Code**, which was written from Anthropic's documentation and an
outside review rather than from a launch (D-0026), and **everything 1.1
says about coordinated projects**, written from documentation alone
(D-0034). Rules without an
exercised instance remain capped at *derived*, per the
kit's own evidence rule. Friction any launch encounters is a kit defect to
record, not to work around.

**Where the evidence lives, stated honestly:** the deployment case studies
(`inkextract`, `mtiar`) cite repositories that are not in this one and are
not public. From inside this artifact, every deployment claim therefore sits
at **attested** tier — a reader here cannot distinguish a verified case study
from an invented one, and the kit's own evidence vocabulary applies to the
kit. What this repo does carry is the trail: dated session records, commit
history, and decision entries produced as that evidence accumulated,
checkable for internal consistency though not against the deployments
themselves. This gap was found by an outside review (2026-08-03) and is
recorded in the kit's own terms rather than smoothed over.

A caveat the record should carry plainly: **this repo was never launched by any
version of the procedure it ships.** It self-instantiated at v0.1, before the
vendored-`launch_kit/` deployment existed as an idea. The only existing
instantiation did not use the product — which is exactly why the first real
launch is the evidence that matters.

## Related work and lineage

Added 2026-08-03, after an outside prior-art review found its absence — a
coverage discipline that had taken no position on its own intellectual
context. Four lineages, none the whole kit, each verified against sources
where checkable:

- **Decision records.** `DECISIONS.md` is recognizably an ADR log (Nygard,
  2011: context, decision, consequences, statuses including superseded),
  tightened: the rejected alternative is mandatory here, the gap the MADR
  format was later built to close, and open axes carry an explicit settling
  condition — ADR's "reconsideration trigger" made structural.
- **Coverage disciplines.** Enumerate the dimensions; a blank cell is a
  known gap, silence is the failure. The checklist tradition, the
  architecture-viewpoint standards (ISO/IEC/IEEE 42010, Zachman), the
  assumption log and RAID register.
- **Epistemic-honesty practices.** Evidence tiers are graded-confidence
  ladders (levels of evidence in medicine; assurance levels in
  safety-critical standards). "What would settle this" is preregistration.
  Nothing-mutable-in-knowledge is the docs-as-code single-source-of-truth
  argument. Dispositions are epistemic-status tagging made mandatory.
- **AI-native repo governance (the active field).** Spec-driven development
  (constitution → specify → plan → implement; Spec Kit, OpenSpec, and kin)
  shares the spec-as-source-of-truth thesis and independently names context
  drift as the central failure mode — the placement rule and the stale-copy
  discipline, arrived at from the forward path. The `AGENTS.md` convention
  is the charter's lightweight cousin; the first rigorous evaluation of
  such files (ETH Zürich, 2026) found repository *overviews* don't help
  agents while *instructions* are well followed and should be evaluated
  before adoption — a distinction this kit's charter sits on the right
  side of, and a conclusion that is this kit's evidence rule in someone
  else's words.

The ancestor truer than any of these is the **laboratory notebook**: dated,
append-only, contemporaneous, recording what was done, what was expected,
and what happened, kept so the work can be trusted by someone who was not
there — usually yourself, later. That is the living documents, the decision
log, and the evidence tiers in one instrument, generalized here off the
bench. The provenance is convergent, not borrowed: the author's discipline
comes from academic research and structural engineering — fields where a
confident wrong answer and an admitted gap are not interchangeable — and
the assistant's vocabulary comes from training on the same standards of
practice. Where this kit converges with the lineages above on non-obvious
choices (mandatory rejected alternatives, state machines over settled
versus open, rules living where their triggers fire), that is the
constraint surface showing through, and it is claimed as validation, not
priority. What is claimed as distinctive: the cross-domain scope (code and
prose under one discipline), and treating the ways a governing document
can *lie* — stale copies, plausible placeholders, rules stored where they
never fire, claims unverifiable from inside — as named, first-class
failure modes.

## Where things live

```
kit/                    the deliverable — the kit, with its own README
PROJECT_CHARTER.md      this repo's charter — self-contained, inlining
                        axes 1-5 as any instantiated charter does
PROGRESS.md TODO.md DECISIONS.md ENVIRONMENT.md
                        this repo's living documents
```

Lineage: distilled from `pointcloud-uncertainty` (origin of the
charter/living-document pattern), `funnel` (governing-document architecture;
the scaffold-with-marked-gaps discipline the dispositions are adapted from),
`reckon` (public-repo mechanics), and `affective-dynamics` (the most evolved
instantiation). Those repos are superseded wherever they conflict with this
one.

## Changelog

| Version | Date | Change |
|---|---|---|
| 1.1 | 2026-12-28 | The kit covers coordinated projects — Claude projects run by the project coordinator, which starts threads, each cloud thread a Claude Code cloud session. Coordination is not a fourth surface or a twelfth axis: a thread runs on a surface the kit already has, and what changes is who is present (D-0034). `AXES.md` gains a Coordinated projects section and the charter template a Coordination section, deleted where it does not apply. Discussion moves to the project conversation, a thread builds what was agreed, and a relayed claim is attested (D-0035). The instructions field holds a coordinated pointer carrying the anchor and the coordinator's own rules (D-0036). The coordination regime is an environment fact, decided at birth and tuned by annealing; in a cloud thread the autonomy regime is prose, because the repo's permission rules and hooks do not apply there (D-0037). Project memory holds no rules (D-0038). Each branch carries its own records and the later branch reconciles (D-0039). The retrofit section gains the order for moving an existing project onto the coordinator (D-0040). `kit/README.md` gains the coordinated launch path. **All of it is unexercised**: written from Anthropic's documentation (attested, read 2026-12-28, a beta feature) and capped at derived. Three questions ship open — project memory, whether the project conversation follows the pointer, and whether the parallel-branch rule holds. |
| 1.0 | 2026-11-11 | The kit covers Claude Code. The assistant declares its surface — local Code, cloud Code, or chat — and source of truth, delivery and the runtime default follow it (D-0027, D-0029, D-0030). The charter is instantiated as `CLAUDE.md` at the repo root; a Claude Project's custom instructions hold only a fixed pointer and the anchor URL, and the mirror rule is gone (D-0028). On Code the autonomy regime is an environment fact, recorded at birth and annealed (D-0031); nothing in `launch_kit/` is an instruction after birth (D-0032); mechanisms add to the prose and never replace it (D-0033). `AXES.md` axis 5 gains *attested*. Versions are now two numbers, major on a change of scope (D-0026). **The Code path is unexercised**: it is written from Anthropic's documentation (attested, read 2026-11-11) and capped at derived until a launch runs it. Two questions ship open — auto memory, and whether a charter this long is followed as well as a short one. |
| 0.7 | 2026-08-03 | The docket clears. `kit/README.md` opens with the identity sentence and the objective statement (minimize epistemic drift between the human, the repository, and successive AI assistants), and states the capable-reader assumption — density is protocol precision for the reading model, not prose for human comfort. The terminology session (D-0025): *attested* adopted into the tier ladder from fifteen counted field uses; the shrink proposal declined against counted usage; settlement routes (by decision / practice / evidence) formalized as annotations; *ported-and-checked* flagged as the one term with no exercised instance, removal trigger named. |
| 0.6 | 2026-08-03 | The deliverable answers the evaluation campaign. `kit/README.md` gains the purpose statement (the repo remembers, the assistant reads, the user decides) with an honest applicability boundary — laboratory practice, not shipping velocity; skip it for a weekend script — plus the session-start briefing shape, the ask-don't-quiz conduct rule generalized to mid-session, and the retrofit section (four tools, adoption on merit). The accretion hazard travels into the charter template's Annealing section (D-0021). The overlay base-stamp rule and the outbound-at-a-commit rule land in axis 3 and the working session, each traceable to an observed instance. Anchor matching stated modulo a trailing `.git`. Scope queued since 2026-07-28, grown by seven adversarial readings. |
| 0.5 | 2026-08-02 | The license travels with the kit: CC BY 4.0 chosen at the deferral's own trigger (D-0019); `kit/LICENSE` added because step 1 copies only `kit/`, so a root `LICENSE` never reaches a vendored copy — the kit's own distribution step structurally prevented downstream attribution compliance. The vendored notice is self-scoping: it licenses the kit alone, and states that template-derived documents belong to the instantiating project. `BOOTSTRAP.md`'s skeleton `LICENSE` item now distinguishes the project's own license from `launch_kit/LICENSE`. The queue previously labelled v0.5 retargets to v0.6, unchanged in content. |
| 0.4 | 2026-07-28 | Fixes earned by the first instantiation (`inkextract`): kit version string carried in `kit/README.md` and read by the stamping step; source-of-truth anchor may be born open and settled by publication; session-start check inverted — the uploaded zip is the attestation, the assistant briefs the user, never asks them to confirm a hash or recall repo state; never-probe-the-anchor and ask-don't-infer rules; axis 8 veto-log exception for chartered projects (D-0017). |
| 0.3 | 2026-07-27 | Kit vendored into each project as `launch_kit/`; birth is an ordinary working session (D-0014). Working-session procedure moved from `BOOTSTRAP.md` into the charter, with the placement rule generalized into axis 1 (D-0013). Project knowledge holds nothing mutable; repo URL anchors the charter; session-start identity check; connectors ruled out as sources of truth (D-0012). Launch instructions moved into `kit/README.md` with a greenfield/brownfield fork; brownfield birth made evidence-first (D-0015). |
| 0.2 | 2026-07-27 | Flat kit mirroring project knowledge; templates renamed `*_TEMPLATE.md` at kit root; `ANNEALING.md` dissolved into the charter's Annealing section; `BOOTSTRAP.md` rewritten around kit-into-knowledge deployment; delivery handover split into its own working-session step; overlay-cannot-delete rule added to axis 3. |
| 0.1 | 2026-07-27 | Initial baseline: eleven axes with kit-asserts/project-answers split; three-state dispositions; bootstrap and annealing procedures; four living-document templates; self-instantiation with eight bootstrap decisions. |

## Contributing

**External contributions are not accepted.** The kit is single-authored by
design: sole copyright is what keeps its terms changeable, and a methodology
document assembled from merged patches loses the traceability rule it asks of
everyone else — every rule traceable to an observed instance or an explicit
invention.

**Issues are welcome, and are the useful channel.** A missing axis, a rule that
misfires, friction from a real launch — that is the evidence the kit is built to
consume, and v0.4 exists because exactly that came back from `inkextract`. Fixes
are authored here and recorded in `DECISIONS.md`; where an issue caused one, the
entry says so.

Forking is the remedy for a disagreement the issue tracker does not resolve, and
the license permits it without asking.

## License

[CC BY 4.0](LICENSE) — Creative Commons Attribution 4.0 International.
© 2026 Rye Waldman. Chosen at the deferral's own trigger — before the kit left
private use (D-0019).

Use it, adapt it, launch projects from it, commercially or not; credit the
source and say whether you changed it. The notice travels: `kit/LICENSE` rides
inside every vendored `launch_kit/` copy, because the root file does not.

**The license does not reach the output.** Charters and living documents
produced by filling in these templates belong to the project that produced them,
under whatever license that project chooses. A kit that encumbered the projects
it launched would be unusable for the one thing it is for.
