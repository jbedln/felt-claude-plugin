---
name: plan-training
description: Set a goal and write a training plan or the next session in Felt. Use when the runner asks what goal they can aim for, wants a plan for a race, asks what to run next, or wants a session on their watch.
---

The plan starts from the weeks they really ran.

1. Read first: `read_stats` for the last weeks, `read_records` for their best times, `read_runner` for the days they can run and their fragile spots, `list_preps` and `read_prep` for a prep in progress.
2. A goal: give a range with what it rests on, and say what is uncertain. Never promise a time.
3. A race: `find_race` finds its date. No date there: ask, never guess.
4. Show the plan in the chat, week by week, and wait for their ok. Once they agree, `write_prep` makes the prep and `write_plan` writes the plan in it. A prep that already has a plan: a dry run of `write_plan` first, and show what changes.
5. The next session: read what is planned with `list_sessions`, upcoming. One is there: show it. None, or they want another: propose it, and write it with `write_next_session`, with its reason, once they say yes or asked you to write it.
6. A plan file they dropped in Felt: `read_plan_file`.
7. To see a session: `show_session_plan`. To put it on a Garmin, COROS or Suunto watch: `send_to_watch`, only when they ask.

Felt makes no plan of its own. You write it, and the runner has the last word.
