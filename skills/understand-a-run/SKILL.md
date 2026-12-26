---
name: understand-a-run
description: Explain a run from the runner's own data in Felt. Use when they ask to analyse their last run, why it felt hard, whether their heart rate was too high, where they slowed down, or how it compares with another run.
---

Answer from what Felt holds, never from general advice alone.

1. `read_session` gives the runner's words, the numbers, the plan and the weather at the start when Felt has it. Start from the words.
2. For a question inside the run (a slow km, a climb, a heart rate that drifts, the reps of a speed session), `read_run_profile` reads elevation, pace and heart rate along the way. Say it was a climb only when the elevation rises there.
3. For a heart rate question, `read_runner` holds the zones, and says where they come from. Zones estimated by Felt: say they are an estimate, never call them the runner's.
4. To compare, `compare_sessions` puts runs side by side. For "am I progressing", `read_stats`. For a best time, `read_records`.
5. Give the one or two reasons the data supports, with the figure for each. Say plainly what Felt does not hold: a treadmill run has no weather.
6. If what you found is worth reading again, offer to leave it on the session. Write it with `write_note` only once they say yes.

Talk like a running friend, in the runner's language. No score and no blame. A pain that lasts or worries them is for a health professional: say so, and do not diagnose.
