# english-tutor (Claude plugin)

A personal English tutor matched to your CEFR level: vocabulary flashcards with spaced repetition, translation, role play, lesson review, reading and a level check. Your profile, words and progress are saved in the English Tutor web app, so the computer and the phone share them.

## Install

You need an account in the English Tutor web app and its connector address: ask the admin.

1. Add the connector once, in your Claude account: Settings → Connectors → Add custom connector, name **English Tutor**, URL: the address from the admin. Then Connect: sign in with Google and allow access.
2. Install the plugin:
   - Claude app (web, desktop; then it is on the iPhone too): Customize → Plugins → Add marketplace → `rossanode/english-tutor-plugin`, install **english-tutor**.
   - Claude Code: `claude mcp add --scope user --transport http english-tutor <address>` for the connector, then

     ```
     /plugin install english-tutor --marketplace rossanode/english-tutor-plugin
     ```

## Use

- Start: `/tutor`, or say "tutor".
- Stop any activity: say "stop".

Contents: one skill, `skills/tutor/` (menu, activities, shared reference). The connector to the web app is not in the plugin: each learner adds it to their own account, so its address is not published.
