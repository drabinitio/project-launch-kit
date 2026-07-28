# project-launch-kit

*A development of how to develop.*

A kit for **launching** a new project that uses a Claude Project as the working
interface and a Git repo as the source of truth.

## What problem this solves

Starting a project by uploading the last three repos and saying "work like
these" transmits discipline by example, which loses whatever the reader fails to
notice. The failure is not a badly-filled template — it is a whole dimension
nobody remembered to have a position on. During this kit's own design, the
entire **conduct** axis was omitted from the founding list of universals and
recovered only by accident.

So the kit's product is **coverage, not completion**: every axis gets addressed,
and "not applicable, because —" closes one just as well as an answer. Silence
does not.

## What it is not

It is a **launcher, not a governor**. It acts once, at project birth. After
that, the project's own constraints determine its charter, and the kit is never
consulted again — including by itself. The kit version stamped into a charter is
provenance, not a contract; later versions impose nothing.

## How it works

1. **Walk the axes** (`kit/AXES.md`). Eleven dimensions a project must take a
   position on. Each splits into what the kit asserts — inherited, arrives with
   the project — and what only the project can answer.
2. **Take a disposition on each**: *settled*, *provisional*, or *open*. Forcing
   an answer at birth is the mirror image of forgetting the axis: both substitute
   a placeholder for a real answer, and a fabricated answer is worse, because it
   looks settled and therefore stops getting revisited.
3. **Bootstrap** (`kit/BOOTSTRAP.md`). Repo skeleton, seeded living documents
   with every open axis tracked, the Claude project, and the bootstrap commit.
4. **Anneal.** Open axes settle as the work teaches the project what it is —
   opportunistically when the work forces the question, and periodically when
   it does not, to catch a charter that has quietly become false. The
   discipline travels inside the charter itself (its **Annealing** section), so
   it is present in every chat of the instantiated project.

## Layout

```
PROJECT_CHARTER.md      this repo's own charter — the kit, born from itself
PROGRESS.md TODO.md DECISIONS.md ENVIRONMENT.md
                        its living documents
kit/                    flat — mirrors project knowledge, its deployment target
  AXES.md               the spine: eleven axes, dispositions, settling schedule
  CHARTER_TEMPLATE.md   copied to a new project, slots may be left open;
                        carries the Annealing section
  BOOTSTRAP.md          the birth session
  PROGRESS_TEMPLATE.md TODO_TEMPLATE.md DECISIONS_TEMPLATE.md
  ENVIRONMENT_TEMPLATE.md
                        renamed at instantiation to the four living documents
```

## Lineage

Distilled from four working projects: `pointcloud-uncertainty` (origin of the
charter/living-document pattern), `funnel` (governing-document architecture; the
scaffold-with-marked-gaps discipline this kit's dispositions are adapted from),
`reckon` (public-repo mechanics), and `affective-dynamics` (the most evolved
instantiation). Those repos are lineage, superseded wherever they conflict with
this one.

## Status

**v0.2 — nothing here has survived contact with a real launch.** Everything is
at *derived* tier: reasoned from four observed projects, not tested by launching
one. First instantiation (`inkextract`) is the next item in `TODO.md`, and
friction it encounters is a kit defect to record, not to work around.

| Version | Date | Change |
|---|---|---|
| 0.2 | 2026-07-27 | Flat kit mirroring project knowledge; templates renamed `*_TEMPLATE.md` at kit root; `ANNEALING.md` dissolved into the charter's Annealing section; `BOOTSTRAP.md` rewritten around kit-into-knowledge deployment; delivery handover split into its own working-session step; overlay-cannot-delete rule added to axis 3. |
| 0.1 | 2026-07-27 | Initial baseline: eleven axes with kit-asserts/project-answers split; three-state dispositions; bootstrap and annealing procedures; four living-document templates; self-instantiation with eight bootstrap decisions. |

## License

Not yet chosen — the repo is private. **Trigger:** add one before any of this
leaves private use.
