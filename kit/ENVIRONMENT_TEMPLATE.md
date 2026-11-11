# ENVIRONMENT

Hard constraints on how work in this project may be done.
Binding on the assistant. The charter carries the summary.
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

## Surfaces
_One block per surface the project uses: local Code, cloud Code, chat._

### {surface}
- **Can execute:** {what, toward which evidence tier}
- **Cannot execute:** {target runtime, if the default regime} → validation by
  {port stack} with invariant checks before and after.
- **Data present:** {what project data this surface can see}
- **Read/edit access:** {Code: the working tree, directly | chat: byte-exact
  read/edit requires the session zip; a chunked index cannot back a
  byte-exact edit}
- **Known tooling conflicts:** {none hit yet}

## Autonomy regime (Code)
- **Disposition:** {settled | provisional | open — tool defaults in force}
- **Free:** {…}
- **Asks:** {…}
- **Denied:** {…}
- **Where written:** `.claude/settings.json`, committed. Permissions granted
  at a prompt land in `.claude/settings.local.json`, not committed; the
  periodic review promotes or removes them.
- **Auto memory:** {on | off}; {location}. Outside the repo; not shared
  between machines or with cloud sessions.
