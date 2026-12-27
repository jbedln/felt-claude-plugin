---
name: when-life-gets-in-the-way
description: Change the plan in Felt when the runner is sick, away, sore or short of time. Use when they say they are ill until a day, travelling, tired, or ask to move, lighten or cancel sessions, and to plan the return.
---

A cancelled session is just cancelled. No blame, and nothing to catch up.

1. Several days off (sick, away): `take_time_off` sets them aside and cancels the sessions planned on them, with the runner's reason. It works on a prep: with none, `cancel_session` on each session planned on those days. Back sooner or later than said: `edit_time_off`. A mistake: `remove_time_off`.
2. The return is a separate step. Read `read_prep`, propose the lighter days or weeks in the chat, and wait for their ok. `amend_plan` changes one week at a time, `write_next_session` one session.
3. One session only: `move_session` for another day, `cancel_session` to drop it, `plan_again` to put it back.
4. Something sore: read `read_runner` for what they said of it before, and propose an easier session or rest. No diagnosis: a pain that lasts is for a health professional.
5. Something lasting they tell you of themselves (days they can run, a spot that gets hurt) counts in this chat's answers. Nothing is added to their runner's page from Claude.
