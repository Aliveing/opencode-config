---
name: mempalace
description: 'Read/write MemPalace memories. Wing = workspace dir name lowercased, hyphens to underscores.'
---

# MemPalace

`wing` = the current workspace root directory name, lowercased, with `-` replaced by `_`. Example: `Youdo` → `youdo`, `skin-analysis` → `skin_analysis`. Never write to another wing.

## No opening dump

Do not call `mempalace_status`, `list_wings`, `list_rooms`, `get_taxonomy`, or `graph_stats`. If another `mempalace_*` call returns a connection error, call `status` once to diagnose. Never announce "initialized".

## Read (search)

Only when the answer needs history: "last time", "previously", "already", "existing", old decisions/bugs, confirmed preferences.

1. One `mempalace_search`: keywords/symbols under 250 chars, `limit: 3`, with `wing`.
2. No hit: stop. Do not rephrase and retry. Answer from code and note that memory had nothing.
3. Anything from this session: use the conversation, never search.
4. Brand-new fields or features with no established convention yet: do not search first.

## Write (add_drawer)

Write: implementation decisions, technical trade-offs, interface contracts, root cause/fix, acceptance criteria, confirmed conventions.
Never write: chit-chat, transient state, intermediate results, anything with no long-term value.

1. `add_drawer` already de-duplicates; no separate `check_duplicate` call needed.
2. Fields per tool schema: `wing`, `room`, `content`; optional `source_file`.
3. `room` naming: `hall_<area>-<kebab-topic>` where area is one of `events`, `advice`, `discoveries`, `facts`, `preferences`. Use flat rooms (`diary`, `app`, `backend`, `log`) only when the content is not a single event or finding.
4. If memory conflicts with the current request: show the memory first, then ask whether to overwrite.

## Token economy

`limit: 3`. Archive only when it will be needed next turn — not after every edit.
