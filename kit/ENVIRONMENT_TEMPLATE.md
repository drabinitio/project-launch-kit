# ENVIRONMENT

Hard constraints on how work in this project may be done.
Binding on the assistant, and mirrored into the project instructions whenever it
changes.
**Add the first time a constraint is hit, not the first time it is anticipated.**

## Platform
- **OS:** {assistant sandbox; user machine}.
- **Shell:** {…}
- **Path conventions:** {…}

## Toolchain
- **Language and version:** {…}
- **Available:** {…}
- **NOT available:** {tool} ({reason / decision ref}) → {the consequence}.
- **Constraint hit {date}:** {what failed} → {workaround, written as a runnable
  instruction for the next session}.
- **Forbidden constructs:** {…}
- **Required idioms:** {…}

## Concurrency
- **Model:** {none / workers / …}
- **Data passing:** pre-slice per-iteration data in the caller; never reference
  a whole outer structure from inside a parallel body.

## Resource envelope
- **The wall this project actually hits:** {…}
- **Anti-pattern:** {the concrete habit that hits it}
- **Required patterns:** collect-then-concatenate or preallocate; never grow a
  contiguous structure inside a loop.

## File and byte conventions
- **Line endings:** {uniform LF | per-file load-bearing, re-verified each edit}
- **Encoding:** UTF-8; final newline present.
- **Prose convention:** {one sentence per line in .md/.tex, or none}
- **Escaping traps:** {none hit yet | listed as hit}

## Data
- **Canonical internal units:** {…}
- **Formats in and out:** {…; where outputs land; what is never committed}

## Assistant sandbox
- **Can execute:** {what, toward which evidence tier}
- **Cannot execute:** {target runtime, if the default regime} → validation by
  {port stack} with invariant checks before and after.
- **Read/edit access:** byte-exact read/edit requires the session source of
  truth; a chunked index cannot back a byte-exact edit.
- **Known tooling conflicts:** {none hit yet}
