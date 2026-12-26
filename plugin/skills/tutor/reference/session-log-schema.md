# Session Log Schema

One log per session, written **silently** while the learner works and closed with a summary when the session ends. Logs measure achievement only: **they never contain vocabulary words**, sentences or lesson text. The dictionary is the only place words live.

The log is kept by the English Tutor web app through three tools: `session_start` (at the first answer), `session_item` (after every answer) and `session_finish` (on stop). Activities: `vocabulary`, `translation`, `role-play`, `lesson-review`, `reading`.

## What the tutor sends

**`session_start`**: `activity`, `material_level` (CEFR level of the material, or `mixed`; it can also be given at the finish). The web app stores the date and the profile level.

**`session_item`**, one per answer:

- `level`: CEFR level of the item's material.
- `topic`: number of the grammar topic from `grammar-topics.md` the item exercises (`-` if none applies, e.g. a flashcard).
- `category`: from `error-taxonomy.md`, or `none` when correct.
- `outcome`: `correct`, `partial` or `wrong`.

**`session_finish`**:

- `status`: `complete` or `interrupted`.
- `watch_list`: comma-separated grammar topic codes to see again, or `none`.
- `notes`: 0-3 short lines, no words: cold start, repeated pattern, new words added count; or `none`.
- `extra`: activity counts (see below).

The web app computes the rest from the items: duration, items done, accuracy (a partial answer counts as half, shown as `78% (25/32)`), and errors by category with count and share of the wrong and partial answers. `session_finish` returns this summary.

## Activity-specific notes

- `vocabulary`: `extra` holds `words_before` and `words_after` (the dictionary totals from `vocab_stats`) and `new_words_added`. These are counts, not words. The `watch_list` is `none` (words are tracked by the dictionary).
- `role-play`: one item per learner line in English; `material_level` is the level of the conversation. The topic, characters and scenario are not logged.
- `reading`: `material_level` is the level of the text actually used, as shown in its header.
- When comparing with a previous session, use `session_list`: it gives the header, summary and watch list.
- A session cut off abruptly stays `interrupted`. A later session may close it with `session_finish` using its `id` from `session_list`.
