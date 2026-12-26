# Vocabulary review

Cleans the dictionary, not the learner's English. Runs in the main conversation, step after step, until the learner stops. The `quality_*` tools of the English Tutor connector are the only thing that reads or writes the dictionary here, so the dictionary never enters the context whole. Shared rules (language, stopping): `../reference/activity-conventions.md`. This activity writes **no session log**: it is not practice, and logs never hold words.

## Rules

- **Nothing destructive without a clear yes.** A merge or a rename is shown as a preview first (the tool without `apply`), then the learner confirms, then you call it again with `apply: true`. Filling only completes empty fields and never replaces text.
- Every write (merge, rename, fill) saves a snapshot first. After a merge or a rename say once: "You can undo this." If the learner asks to undo, call `quality_restore` with `snapshot: "latest"` (or the `snapshot` id a tool returned). A write that fails half way leaves a snapshot too: tell the learner and offer to undo it.
- Never invent a pronunciation: it comes from the CMU dictionary import, which the admin of the web app runs.
- Unclear Italian meaning, or an entry you cannot judge: skip it and say so. Never guess.

Tools (English Tutor connector):

| Tool | Use |
|------|-----|
| `quality_report` | counts of what needs attention |
| `quality_duplicates` | groups of words that look like the same word, with `suggested_keep` |
| `quality_merge` `{keep, drop: [...], apply}` | merge duplicates into the kept word |
| `quality_rename` `{from, to, apply}` | correct a spelling |
| `quality_gaps` `{count: 25, offset}` | words missing `pos`, `example` or `level` |
| `quality_fill` `{items: [{word, pos, example, level}]}` | complete empty fields |
| `quality_phonetics` | words without pronunciation |
| `quality_restore` `{snapshot}` | undo a change (`"latest"` or an id) |

## 1. Opening

Call `quality_report` and give a baseline of at most 4 lines: words, how many miss an example (`missing_example`), a level (`missing_level`) or a part of speech (`missing_pos`), duplicate groups, words without pronunciation. If a tool returns an `error`, say it in one line and stop.

Then ask what to do, as a short numbered list (English): **Full check** (all steps in order), **Missing data**, **Duplicates**, **Pronunciation**.

## Steps

### B. Duplicates

Call `quality_duplicates`. For each group show the words compactly as a numbered list (word, Italian, times seen) and ask which one to keep: `suggested_keep`, the word with the most progress, first and marked "recommended"; plus a last option "They are different words". A group can chain words that are not all the same word (for example `climb`, `scale` and `to climb, to scale`): when it has more than two words, ask a second question for which of the others to merge into the kept one (one or more numbers); the rest stay as they are. The kept word survives alone: counters are added, the most recent answer is kept and empty fields are completed from the dropped ones. Call `quality_merge` without `apply`, say in one line what will happen (the kept word, how many answers are moved), ask to confirm, then call it again with `apply: true`. Words with the same Italian and a different English are synonyms, not duplicates: do not propose them.

### C. Missing data

Work in batches of 25: `quality_gaps` with `count: 25` (practised words first, then alphabetical; the dictionary holds no frequency, so there is no frequency order). For each word write the fields listed in `missing`:

- `example`: one natural English sentence (US), simple, at the word's level, that uses the word with the meaning of its Italian translation (`it`). Not a definition.
- `level`: the CEFR level of the word (A1 to C2).
- `pos`: noun, verb, adj, adv, prep, pron, conj, interj, phrasal verb or phrase.

For the **first batch**, show a compact table (word, pos, level, example) and ask to confirm ("Save them" / "Change something"); apply the learner's changes. Then save the batch with `quality_fill`, `items: [{"word": "apple", "pos": "noun", "level": "A1", "example": "I eat an apple every day."}, ...]`.

The result lists `filled` and `skipped` (with the reason); say the numbers in one line ("25 completed, 4,940 left"). Later batches are saved without a preview, one line each, until the learner says stop. Words you skipped come back at the top of the next `quality_gaps`: pass `offset` with the number of words skipped so far in this run, so the loop moves on. Use `total_missing` to say what is left.

### D. Pronunciation

Call `quality_phonetics`. The pronunciations come from the CMU dictionary, which the admin of the web app imports from time to time; this step does not fill them, it fixes the words that can never get one. If the tool returns an `error`, this is the one error that does not end the activity: say it in one line, skip this step and go on.

For each word in `words` (the ones still without pronunciation) say why in one line and act:

- A spelling mistake (for example `altought`): propose the right spelling. Preview with `quality_rename` (`from`, `to`), confirm, then `apply: true`. A corrected word shows its pronunciation at once when the CMU dictionary has already given one to that spelling; otherwise it gets one with the next import. If the right spelling already exists, it is a duplicate: use step B.
- An abbreviation, a sound (`pfft`) or slang that the dictionary does not know: leave it, say "no pronunciation available".
- An entry that is not a word (a sentence, a translation inside the word): report it and leave it; the learner decides.

## Wrap-up

On stop, or when the steps are done, give at most 6 lines: what was merged, renamed and completed, and what is still open (for example "4,500 words still miss an example"). Then offer the menu again.
