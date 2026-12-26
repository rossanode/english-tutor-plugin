# Reading

Shared rules (language, stopping, silent logging, new words, marking): `../reference/activity-conventions.md`. Level data: `../reference/level-definitions.md`. Error categories: `../reference/error-taxonomy.md`. Log activity: `reading`.

## Flow

1. Opening: give the 3-line baseline (level, last reading session, how to stop). Do not ask which level to use.
2. **Pick the text level at random**: with equal probability the learner's level or the next CEFR level up. Do not announce the choice beforehand; it is visible in the header.
3. **Write the text.** About 250 words, original, coherent, a varied topic (science, culture, travel, society, history, work). Level-appropriate grammar and vocabulary. Never reuse a topic from the last session if you can see it in the log. Header:

   ```
   ## <Title>   (B2 text)
   ```
4. Ask: *"Read it at your own pace. Which words or sentences did you not understand? Write them here."* The learner answers in free text (Italian is fine for this).
5. **Guide the exploration**, one item at a time. For each word or sentence the learner names:
   1. **Clue first**: quote the surrounding words from the text and ask what they suggest, or give a context hint. Wait for the guess.
   2. **Simple English explanation** if the guess is wrong or missing: a short definition at the learner's level, plus one other example sentence.
   3. **Italian translation only as a last resort**, if they still do not understand after step 2.
   Keep each item to two or three messages. For a whole sentence, break it into parts and ask about the parts.
6. When the learner has no more questions, offer two quick check questions on the main idea and one detail (comprehension). Then ask whether to read another text or stop.

## Marking and logging

- Each item the learner named is one logged item. Level = the text's level, topic = the grammar topic number if the problem was structural (`-` for a word), category `unknown word` when a single word was the problem, `comprehension` when a sentence or idea was, `grammar` or `verb forms/tense` when a structure blocked understanding.
- Outcome: `correct` if the learner guessed the meaning from the clue, `partial` if the English explanation was needed, `wrong` if the Italian was needed.
- The two check questions count as items too (`correct` / `wrong`, category `comprehension` when wrong).
- `material_level` of the log is the level actually used; mention it in `notes` as `text level: B2`.

## New words

Every word the learner explored that they did not know can go to the dictionary through the new-words rule, with the Italian translation and the sentence from the text as example.

## Closing

Follow the log closing steps. Wrap-up of at most 6 lines: text level, items explored, how many were guessed from the clue, number of new words added.
