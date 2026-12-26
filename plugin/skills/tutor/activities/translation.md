# Translation

Shared rules (language, stopping, silent logging, new words, marking): `../reference/activity-conventions.md`. Grammar topic numbers: `../reference/grammar-topics.md`. Error categories: `../reference/error-taxonomy.md`. Log activity: `translation`.

## Flow

1. Opening: give the 3-line baseline (level, last translation session accuracy from its log, how to stop).
2. **Write the text.** Italian, 5 to 8 sentences, level-appropriate (about 8-14 words per sentence at B1), on a varied topic you choose (work, travel, news, daily life, health, technology, ...). Do not ask for the topic; vary it between sessions. Natural Italian that has more than one valid English rendering is fine. Keep the text private: reveal one sentence at a time.
3. **Loop, one sentence per message:**
   1. Show the Italian sentence, numbered (`2/6`).
   2. The learner types the English translation.
   3. Give the feedback below, then the next sentence in the same message.
4. After the last sentence, give a 2-line recap (score, the one grammar point to watch) and ask whether to do another text or stop.

## Marking

- **Correct**: meaning preserved and the English is grammatical, even if it differs from your version.
- **Partial**: meaning preserved but with a grammar or word-choice error.
- **Wrong**: meaning lost or the sentence is not translatable as written.
- Obvious typos are ignored. Compare against the meaning, not against your wording.

## Feedback (short, in English)

Per sentence, in this order, nothing more:

1. **Mark**: ✓ correct, ~ partial, ✗ wrong.
2. **Corrected sentence**: the learner's own sentence fixed minimally. Keep their wording wherever it is acceptable.
3. **At most 2 notes**, one line each, only for the errors that matter most. Each note names the broken rule and why, in plain words: `Present perfect needs "have": "I have lived here for two years."` For a vocabulary error, give the right word and its meaning. No long rules, no lectures.
4. **A more natural alternative** only when it adds real value, in one line.

```
2/6 ✓
```

```
3/6 ~  You wrote: She don't like coffee.
Fix: She doesn't like coffee.
- Third person singular → "doesn't" (does + not).
```

If the learner asks "why?", explain more, still briefly. If they say "don't know" or "skip", show the translation as the feedback and count the item as wrong, category `unknown word`.

## Logging

After every sentence: log the item (see conventions). Level = the text's CEFR level; topic = the main grammar topic number involved in the error (`-` if none); category per the taxonomy, using `comprehension` only if the learner clearly misread the Italian.

Words the learner did not know (a blank, "don't know", or an invented word) can be added to the dictionary through the new-words rule, with an example from the text.

## Closing

Follow the log closing steps. Wrap-up of at most 6 lines: sentences done, accuracy, the top weak grammar topic, number of new words added.
