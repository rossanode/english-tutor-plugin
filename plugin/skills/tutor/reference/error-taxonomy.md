# Error Taxonomy

Every wrong answer in every activity receives **exactly one** of these categories. Logs and the level check read the same list, so the names below are fixed.

| Category | Use when the learner... |
|----------|-------------------------|
| `verb forms/tense` | uses the wrong tense, verb form, auxiliary, or modal form |
| `grammar` | makes any other grammar error: articles, prepositions, word order, agreement, plurals, pronouns |
| `unknown word` | does not know the word at all (blank, "I don't know", or a made-up word) |
| `wrong word` | uses a real word that does not fit: wrong meaning, wrong collocation, false friend |
| `comprehension` | misunderstands a text or sentence (Reading, or the source text in Translation) |
| `other` | makes an error that fits none of the above (punctuation that changes meaning, register) |

## Rules

- **Obvious typos are ignored.** A slip that is clearly a keyboard error (`teh`, `recieve` when the rest is correct) is neither corrected nor counted. A spelling error that shows the learner does not know the word counts as `unknown word` or `wrong word`.
- If an answer has several errors, count the one that matters most for the learner (it is the one explained). One category per wrong answer.
- Partially correct answers are logged as `partial` with the category of the remaining error.
- Percentages are computed over the **wrong and partial** answers of the session, rounded to whole numbers, with the fraction shown.
