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
- **Prose convention:** prose wraps at 80 columns (D-0023; supersedes the
  earlier one-sentence-per-line declaration, which practice never followed).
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
  basename collide. Largely moot since D-0012 — **project knowledge holds
  nothing mutable**, so there is no set to curate; the living documents live in
  the repo and arrive as the session zip. The `_TEMPLATE` suffixes still earn
  their keep, now for a different reason: a vendored `launch_kit/` coexists
  permanently with the instantiated documents in one repo (D-0014).
- **Repository connectors are not sources of truth** (verified against
  Anthropic's documentation, 2026-07-27). The GitHub integration adds file
  *contents* to knowledge, not a link; refresh is manual; commit history and
  metadata are not retrieved. So a session cannot establish which commit a
  connector copy reflects, and it cannot back a byte-exact edit. Not attached
  to this project (D-0012).
- **Session-start check:** the zip carries `.git`, so remote URL, HEAD hash,
  branch, and dirty state are readable — identity **verified**. Currency is
  **attested** by the user; a private repo cannot be fetched for comparison.
