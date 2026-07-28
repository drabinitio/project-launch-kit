# project-launch-kit

*A development of how to develop.*

A kit for **launching** a new project that uses a Claude Project as the working
interface and a Git repo as the source of truth.

## Launching a project — do this

_You are reading this because you want to start a new project and have
forgotten how. Steps 1–5 happen on your machine with no assistant present;
that is why they are here rather than inside the kit._

1. **Create the local folder** for the new project and `git init` it.
2. **Copy the `kit/` folder into it, renamed `launch_kit/`.** That frozen copy
   is the project's provenance record — it is what the charter's version stamp
   refers to. Never edit it afterwards.
3. **Zip the new repo** (the whole folder, `launch_kit/` included).
4. **Create the Claude project.** It starts empty and stays that way: project
   knowledge gets nothing. Custom instructions are filled in at step 7.
5. **Open its first chat and upload the zip**, with a message along the lines
   of: *"New project. Walk me through `launch_kit/BOOTSTRAP.md`."*
6. **Walk the axes with the assistant** — `BOOTSTRAP.md` drives from here:
   dispositions on all eleven, repo skeleton, seeded living documents.
7. **Paste the finished charter into custom instructions**, and put the repo's
   URL into its source-of-truth clause.
8. **Publish from GitHub Desktop** and make the bootstrap commit.

From then on the project runs on its own charter, which carries **The working
session** and **Annealing** sections — and the kit is never consulted again.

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
   with every open axis tracked, and the bootstrap commit. Birth is an ordinary
   working session whose task is instantiation — there is no special pathway.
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
kit/                    flat — vendored into each new project as launch_kit/
  AXES.md               the spine: eleven axes, dispositions, settling schedule
  CHARTER_TEMPLATE.md   copied to a new project, slots may be left open;
                        carries the Annealing section
  BOOTSTRAP.md          the birth session, in-chat half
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

**v0.3 — nothing here has survived contact with a real launch.** Everything is
at *derived* tier: reasoned from four observed projects, not tested by launching
one. First instantiation (`inkextract`) is the next item in `TODO.md`, and
friction it encounters is a kit defect to record, not to work around.

| Version | Date | Change |
|---|---|---|
| 0.3 | 2026-07-27 | Kit vendored into each project as `launch_kit/`; birth is an ordinary working session (D-0014). Working-session procedure moved from `BOOTSTRAP.md` into the charter, with the placement rule generalized into axis 1 (D-0013). Project knowledge holds nothing mutable; repo URL anchors the charter; session-start identity check; connectors ruled out as sources of truth (D-0012). Human launch steps added to this README. |
| 0.2 | 2026-07-27 | Flat kit mirroring project knowledge; templates renamed `*_TEMPLATE.md` at kit root; `ANNEALING.md` dissolved into the charter's Annealing section; `BOOTSTRAP.md` rewritten around kit-into-knowledge deployment; delivery handover split into its own working-session step; overlay-cannot-delete rule added to axis 3. |
| 0.1 | 2026-07-27 | Initial baseline: eleven axes with kit-asserts/project-answers split; three-state dispositions; bootstrap and annealing procedures; four living-document templates; self-instantiation with eight bootstrap decisions. |

## License

Not yet chosen — the repo is private. **Trigger:** add one before any of this
leaves private use.
