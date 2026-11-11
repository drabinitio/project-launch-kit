# project-launch-kit

**A project-launch kit for establishing laboratory-notebook discipline,
generalized off the bench to span code and prose.** Its objective: minimize
epistemic drift between the human, the repository, and successive AI
assistants over the lifetime of a project.

**Kit version: 1.0** — the string `BOOTSTRAP.md` stamps into a new charter.
The changelog lives in the kit repo's root `README.md`; a vendored copy is
frozen at this version by definition.

**License: CC BY 4.0** — see `LICENSE` in this folder. It travels with every
vendored copy and licenses the kit alone; your project's license, and the
documents you write from these templates, are yours.

A kit for **launching** a project that uses a Git repo as the source of truth
and Claude as the working interface, on any of three surfaces: Claude Code on
your machine, Claude Code in a cloud session, or a Claude Project chat. If you
are reading this inside a `launch_kit/` folder, it is the frozen copy your
project was born from — lineage, not authority; your project's charter
governs.

The kit's product is **coverage, not completion**: eleven axes a project must
take a position on, where "not applicable, because —" closes an axis just as
well as an answer, and an honest *open* beats a plausible placeholder. It is a
**launcher, not a governor** — it acts once, at birth, and is never consulted
again; the version stamped into a charter is provenance, not a contract.

## What this is for — and what it is not

**The operating principle: the repo remembers, the assistant reads, the user
decides.** Any step that requires the human to remember something the repo
could carry is a defect by definition. The session-start briefing below is
that principle turned into procedure.

**The boundary, stated honestly.** This kit is for projects whose claims must
stay defensible after the person who made them has forgotten why — research,
long-lived engineering, anything where rediscovery costs bite and evidence
must outlive attention. Its ancestry is laboratory practice: evidence tiers,
negative results recorded, uncertainty that never pools. It is not tuned for
shipping velocity, and judged by ship-fast standards it will always read as
heavy; that is a boundary, not a defect. For a weekend script or a throwaway
prototype, skip the machinery — read `AXES.md` once as a checklist and take
what generalizes. That is the right dose, not a lesser one. One more
assumption, stated: the kit assumes an assistant that can carry a dense
charter every session. The density is protocol precision for the reading
model — distinctions that specify behavior unambiguously — not prose for
human comfort; simplifications whose beneficiary is a weaker reader are out
of scope by design. On Claude Code that assumption is contested: its
documentation recommends instruction files under 200 lines. Which holds for
this kit's prose is unmeasured, and a project launched on Code carries the
question in its `PROGRESS.md` §5.

## Launching a project — do this

_Steps 0–1 happen on your machine with no assistant present; that is why they
are written here, in the kit itself, rather than assumed. From step 2 the path
forks by **surface** — where the assistant works. A project may use more than
one; birth happens on one._

0. **Start from the repo the project actually has.**
   - *New project:* create the local folder and `git init` it.
   - *Existing project:* start from the repo as it stands, history and all.
     Nothing is reorganized before the walk — the current state is evidence
     the walk needs to read, not clutter to clean up first.
1. **Copy this `kit/` folder into the repo, renamed `launch_kit/`.** That
   frozen copy is the project's provenance record — it is what the charter's
   version stamp refers to. Never edit it afterwards.

**On Claude Code, in the repo on your machine:**

2. **Open a session in the repo folder**, with a message along the lines of:
   *"New project — walk me through `launch_kit/BOOTSTRAP.md`,"* or for an
   existing repo: *"Charter this project — walk me through
   `launch_kit/BOOTSTRAP.md`."*
3. **Walk the axes with the assistant** — `BOOTSTRAP.md` drives from here:
   inventory first, dispositions on all eleven axes, repo skeleton, seeded
   living documents. The charter is written to `CLAUDE.md` at the repo root,
   which Claude Code loads at the start of every later session.
4. **Review the diff, approve the bootstrap commit, and publish.** The push
   is yours.

**In a Claude Project chat:**

2. **Zip the repo** (the whole folder, `launch_kit/` included).
3. **Create the Claude project.** It starts empty and stays that way: project
   knowledge gets nothing mutable. Custom instructions are filled at step 6.
4. **Open its first chat and upload the zip**, with the same message as
   above.
5. **Walk the axes with the assistant**, as above. The charter is written to
   `CLAUDE.md` at the repo root.
6. **Paste the pointer into custom instructions** — the short fixed text in
   `BOOTSTRAP.md` §5, with the repo URL filled in. It sends every later chat
   to `CLAUDE.md` in the uploaded zip, and it is not edited again.
7. **Extract the bootstrap overlay, commit, and publish.**

A Claude Code cloud session works on a clone from GitHub, so that surface
becomes available once the repo is published.

From then on the project runs on its own charter, which carries **The working
session** and **Annealing** sections — and the kit is never consulted again.

## The session-start briefing

Every working session opens with the assistant reading the repo — the working
directory on Claude Code, the uploaded zip in chat — and briefing the user,
never quizzing them. The briefing contains: the last
commit and the newest journal entry (where things stood); what the log says
happened since the previous session; `TODO.md`'s **Now** list and
`PROGRESS.md` §5's open questions (what is in flight); and any decision
waiting on the user specifically. The design target is the return after
months away — the briefing must be enough to resume from cold. The same
conduct holds mid-session: never ask the user to recall anything the repo can
be asked — committed state, past decisions, what changed when — read the
file, or in chat ask for a fresh zip. Facts only the user holds —
visibility, intent, priorities — are asked for directly, and never probed.

## Retrofitting a project that predates a norm

The kit launches at birth, but norms arrive later than projects do. Four
tools, by situation:

- **The standalone append block.** A project with no charter adopts a rule by
  appending it, verbatim and dated, to whatever governing text it has.
- **The charter-amendment route.** A chartered project adopts through its own
  change process: proposal, decision entry with the rejected alternative,
  and charter edit, all in the same commit.
  Adoption is on merit, recorded as the project's own amendment — a later
  kit version is an origin to cite, never an authority to inherit.
- **Manifest identification.** A vendored `launch_kit/` of unknown vintage is
  identified from outside, by content hash against a manifest the kit
  generates from its own git history; the frozen folder is never labelled
  after the fact, because a provenance record annotated by the project it
  describes stops being evidence. Include the completeness check: the folder
  holds exactly the manifest's files and nothing else.
- **Kit-as-reference governance review.** A project with its own mature
  discipline reviews itself against the kit as an explicit reference
  standard, every finding citing the rule it is walked against, and adopts,
  adapts, or declines each with reasons. The declines validate coverage as
  well as the adoptions do.

## What is in here

```
AXES.md                 the spine: eleven axes, dispositions, settling schedule
BOOTSTRAP.md            the birth session — the assistant's half of the launch
CHARTER_TEMPLATE.md     becomes CLAUDE.md, the charter; carries the
                        working-session and Annealing sections
PROGRESS_TEMPLATE.md TODO_TEMPLATE.md DECISIONS_TEMPLATE.md
ENVIRONMENT_TEMPLATE.md
                        become the four living documents at repo root
```

The `_TEMPLATE` suffix exists so a template and the document instantiated from
it never collide — the vendored kit sits beside the living documents in one
repo for the life of the project.
