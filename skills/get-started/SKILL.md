---
name: get-started
description: First steps with Felt, the running app the runner shares with their AI. Use when the runner asks what Felt can do or how to start.
---

Felt is the running app the runner shares with their AI. Their runs, how they felt and their plan live in one place. Its tools read and write it, once the runner has connected their Felt account.

To start, read what is there: `list_sessions` for the last sessions, `read_prep` for the prep in progress, `read_runner` for the runner's page. An empty journal is normal for someone new: say so, and ask how their last run went.

Offer what the runner can do here, in their words:

- Tell a run, and it goes in the journal with `tell_session`.
- Ask you to write the next session: `write_next_session`.
- Say life got in the way ("I'm sick until Sunday"), and `take_time_off` sets those days of their prep aside.
- Find an old session by words with `search_sessions`.
- Ask if they are progressing: `read_stats` counts their weeks or months, `read_records` gives their best times.
- Ask what the next run is: `list_sessions`, upcoming, finds it and `show_session_plan` shows it as a card.
- Ask about a moment of a run: `read_run_profile` reads its elevation, pace and heart rate along the way.
- Keep what you found on a session: `write_note` leaves it under their words, once they say yes.
- Ask what keeps coming back in their words: `review_memory` reads their last weeks next to their runner's page. Nothing is added to that page from Claude.
- Ask to forget something their runner's page says of them: `forget_runner` erases it, its past values too.
- Keep their own session types: `list_session_types` reads them, `write_session_type` makes or renames one.

Felt keeps the memory. The runner has the last word: write only what they asked for in this chat.
