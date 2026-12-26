---
name: log-a-run
description: Keep a run in Felt from what the runner says or the watch file they send. Use when the runner tells how a run went, asks to log it, or asks to add a .fit, .gpx or .tcx file they send.
---

The runner's words are the part no watch records. Keep them faithful.

1. Look before you write: `list_sessions` with the planned and the told sessions of the last days says whether one was planned that day, and whether the run already came in from the watch.
2. Write it with `tell_session`: their words, their language, short sentences. In the fields, only the numbers they said.
3. A planned session that does not look like the run: ask whether this was that session. Never choose for them.
4. They sent a watch file and asked to add it: `add_watch_numbers` adds what the file holds, as it holds it.
5. A run on the wrong day is moved with `move_session`, never told a second time.
6. They want it back as it was: `restore_session`.

When they told you about a run and said nothing of how it felt, ask once, in one short question. No answer is fine.
