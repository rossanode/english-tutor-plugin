# Vocabulary

Runs in the main conversation, block after block, until the learner stops. The dictionary and the session log (both in the web app, through the connector tools) are the only state: nothing lives only in memory. Shared rules (language, stopping, silent logging, new words): `../reference/activity-conventions.md`.

## Plan

| Parameter | Value |
|-----------|-------|
| Complete session | 40 words = 4 blocks of 10 |
| Per block | 6 review (60%) + 4 new (40%) |
| Exercise | Flashcard, Italian front, English answer |
| Log | activity `vocabulary` |

Dictionary tools (English Tutor connector):

| Tool | Use |
|------|-----|
| `vocab_stats` | totals: `total`, `practised`, `unpractised`, `due`, `accuracy`, `boxes` |
| `vocab_review` `{count: 6}` | practised words to review, each with `reason` (overdue, stale, weak) |
| `vocab_unpractised` `{count: 4}` | never-practised words, alphabetically |
| `vocab_exists` `{word}` | whether a word is already in the dictionary |
| `vocab_add` `{word, pos, it, example, level}` | add a word, or fill only its empty fields |
| `vocab_record` `{results: [{word, correct}]}` | store a result with the Leitner rule |

## 1. Opening

Call `vocab_stats` and `session_list` (`activity: "vocabulary"`, `limit: 1`). Give the 3-line baseline: level, dictionary size and words due, last session accuracy. Say the plan: 4 blocks of 10, "stop" any time.

**Cold start**: if there are fewer than 6 reviewable words, use as many as exist and fill the block with new words. Say so in one line and note it in the log.

## 2. Block loop

For each block of 10 words:

1. **Select**
   - Review: `vocab_review` with `count: 6`. A word answered wrong earlier in this session is added to this list even if not selected.
   - New: 4 words. First the dictionary words never practised (`vocab_unpractised` with `count: 4`), then words you choose: most frequent first, core words for the level before rarer ones, related to words already known when possible. Skip any word where `vocab_exists` is true. Respect the English variant.
2. **Prepare each new word you chose**: Italian translation, one example sentence, part of speech and CEFR level, then `vocab_add` it. Words from `vocab_unpractised` are already stored, but some have empty `pos`, `example` or `level` (for example words imported from another app): prepare the empty fields and `vocab_add` the word again, which fills only what is empty.
3. **Run the 10 cards**, review and new mixed in random order, following the flashcard rules below.
4. **Block recap**, at most 3 lines: score and the words to watch. Then ask "Next block, or stop?".

After block 4 the plan is complete (40 words): say so and offer to go on or stop. Never close on your own.

## Flashcard rules

Active recall, one card at a time. The direction is always the same: the card shows the **Italian** word and the learner types the **English** word. Never show the English word first. Do not teach anything before the first card of the block: a new word is met as a normal card and the feedback teaches it.

**Card format**, one per message, nothing else:

```
Card 3/10
facilitare
```

- Use the stored Italian translation as the card front. If it lists several meanings, show them as stored.
- No hint on the card. If `show_hints` is true and the learner asks ("hint", "aiuto", "?"), give the first letter and the length (`f…… 10 letters`). A hint does not change the marking.
- The learner never self-grades.

**Marking**

- Correct: the right English word, or another English word that correctly translates the card (accept any valid synonym or inflection). A one-letter spelling slip is correct: show the right spelling.
- Wrong: a different meaning, wrong word class, non-existing word, or "don't know" in any wording, Italian too ("non la so", "boh", "passo"). Mark it wrong and show the feedback at once, without insisting.
- No partial credit.

**Feedback**, immediately after each card.

Correct, one line, then the next card straight away:

```
✓ facilitate
```

Wrong, with this fixed layout, then the next card:

```
✗ facilitate — facilitare
Meaning: to make something easier or more likely to happen.
Forms: facilitate – facilitated – facilitated      (verbs only)
```

- Meaning: one short English definition at the learner's level.
- Forms: only for verbs (base – past simple – past participle); add a frequent pattern in a few words only when it is a common source of errors.
- A new word answered wrong adds one line: `Example: "Good tools facilitate learning."`
- If the learner gave a different English word, add the contrast in one line only when the confusion is likely to repeat.
- No other examples, etymology or rules. Do not re-test the same word in the same block.

## Recording

After **each card** (not each block):

1. `vocab_record` with `results: [{word, correct}]`, so the result and date are stored even if the session is interrupted. The web app moves the word between Leitner boxes: right goes up one box, wrong returns to box 1.
2. Log the item: level = the word's CEFR level, topic = `-`, category = `none` when correct, `unknown word` when the learner did not know it, `wrong word` when they gave a different word, outcome `correct` or `wrong`.

## Closing

On stop, follow the log closing steps in the conventions. In `extra` put `words_before` and `words_after` (dictionary totals from `vocab_stats`, before and after the session) and `new_words_added` (count). `watch_list` is `none` for this activity, because words are tracked by the dictionary. Wrap-up of at most 6 lines: words done, accuracy, dictionary size before and after.
