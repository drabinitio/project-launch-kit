# ENVIRONMENT

Hard constraints on how work in this project may be done.
Add the first time a constraint is hit, not the first time it is anticipated.

## Platform
- **OS:** assistant sandbox (Ubuntu); user on Windows via GitHub Desktop.
- **Path conventions:** forward-slash POSIX paths in all repo files.

## Toolchain
- **Language:** none. Markdown only.
- **Available:** nothing required — no build, no dependencies, no tests.
- **NOT available:** n/a.
- **Forbidden constructs:** no rule without a traceable source (charter, How we
  work). No fabricated example projects presented as observed ones.
- **Required idioms:** where a rule is asserted on trajectory rather than
  observed prevalence, say so in place.

## Concurrency
- **Model:** none.

## Resource envelope
- **The wall this project actually hits:** the gap between what is written and
  what is practised. A kit rule nobody follows is worse than no rule, because it
  makes the whole document unreliable.
- **Anti-pattern:** adding rules faster than they are exercised.
- **Required pattern:** prefer removing a rule to adding one.

## File and byte conventions
- **Line endings:** LF, uniform, all files.
- **Encoding:** UTF-8; final newline present.
- **Prose convention:** one sentence per line in all `.md` prose.
- **Escaping traps:** none hit yet.

## Data
- **Formats in and out:** markdown only; no generated artifacts, so no
  ignore rules beyond OS cruft.

## Assistant sandbox
- **Can execute:** everything this project needs (writing markdown), so
  deliverables are verifiable by inspection — but "verified" here means the
  files say what they claim, **not** that the procedure works. Procedural claims
  are capped at **derived** until an instantiation tests them.
- **Read/edit access:** byte-exact read/edit requires the session repo zip;
  project knowledge is index-only.
- **Known tooling conflicts:** **project knowledge is a flat namespace** (hit
  2026-07-27). Repo subdirectories collapse on upload, so files sharing a
  basename collide — `kit/templates/{PROGRESS,TODO,DECISIONS,ENVIRONMENT}.md`
  against the root living documents of the same names. **Never upload two files
  sharing a basename.** The colliding paths named above are historical: the kit
  is flat since v0.2 and the templates carry a `_TEMPLATE` suffix, so the rule
  is now enforced by naming rather than by curation (D-0010). Current set is
  the four root living documents plus all seven `kit/` files;
  `PROJECT_CHARTER.md` stays excluded because it is in the project instructions
  verbatim (D-0009, set amended by D-0010).
