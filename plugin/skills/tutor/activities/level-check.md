# Level Check

Reads the session logs only, through the `level_stats` tool; there is no test. Thresholds live in one place: `../reference/level-check-thresholds.md`. Error names: `../reference/error-taxonomy.md`.

## Flow

1. Take the profile level from the profile the tutor read at the start.
2. Get the numbers with `level_stats` (do not count items by hand). It returns `sessions`, `items`, `by_level` (items and accuracy per material level; a partial answer counts as half), `topics` (items and accuracy per grammar topic number) and `categories` (count and share of wrong and partial answers). The profile level is not in the output.
3. Apply `level-check-thresholds.md` to the numbers:
   - Fewer sessions or items than the minimums: **insufficient data**. Say how many more are needed and stop. Do not give a verdict.
   - Otherwise take the accuracy at the profile level and at the level above, and give the verdict defined there.
4. Report in at most 12 lines, in English: the verdict, the evidence (accuracy per material level with fractions, sessions and items used), the 3 weakest grammar topics (names from `grammar-topics.md`), and the main error categories with their shares.
5. If the verdict suggests a change, say so as a suggestion and ask whether the learner wants to update the profile. **Change the profile only if the learner explicitly says yes**, and only the level: `profile_save` with `level` and `last_assessment` (today's date). The level name and the IELTS and TOEFL equivalents follow the level by themselves. Otherwise leave it untouched.

## Logging

This activity writes no session log. It reads logs; it does not produce items.
