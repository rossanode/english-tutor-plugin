# Lesson Review

Shared rules (language, stopping, silent logging, new words, marking): `../reference/activity-conventions.md`. Grammar topic numbers: `../reference/grammar-topics.md`. Error categories: `../reference/error-taxonomy.md`. Log activity: `lesson-review`. Exercise feedback uses exactly the rules of the translation activity (`translation.md`, sections Marking and Feedback).

## Flow

1. **Pick the lesson.** Call `lesson_list` (name and title, in natural order: 9.1, 9.2, ..., 10_revision). Show them as a numbered list, at most ten at a time, with "more" for the next ones, and wait for the answer. If the catalog is empty, say in one line that no lesson has been added yet and offer the menu again.
2. **Get the lesson summary** with `lesson_get`. It has `# Lesson <name>`, `## Topics` (grammar topics with their numbers from `grammar-topics.md`), `## Key rules`, `## Key vocabulary` (word, Italian translation) and `## Practice points` (the 6-10 points worth drilling).
3. **Overview.** Present the lesson in at most 12 lines: topics, the key rules with one example each, and 5-8 key words. Then ask if the learner is ready for exercises.
4. **Exercises.** Italian-to-English translation sentences, one at a time, drawn from the practice points and the key vocabulary, in a sensible order (rule by rule). Level-appropriate and short (6-12 words). Cover each practice point at least once; add a second sentence on points the learner gets wrong. Give feedback as in the translation activity.
5. After each practice point has been covered, give a 2-line recap and ask whether to continue with more sentences, choose another lesson, or stop.

## Logging

After every sentence log the item. Level = the lesson's CEFR level (from the summary, else the profile level), topic = the grammar topic number of the practice point, category per the taxonomy. `notes` records the lesson name.

Unknown words can go to the dictionary through the new-words rule.

## Closing

Follow the log closing steps. Wrap-up of at most 6 lines: lesson name, sentences done, accuracy, the weakest practice point, number of new words added.
