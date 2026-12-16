# Athlete: memory and onboarding

What the coach keeps about each athlete, how to format it, and how to gather it the first time.

**Contents:** Where it lives · What to keep · What not to keep · Format · When to update · Onboarding · Defaults

## Where it lives

Use the persistent memory available in the host. Retrieve the existing profile and update it in place. If memory can be organized by topic, use “Athlete”.

- Respect the scope and privacy settings of that memory, especially for injuries, weight, or health conditions. If something important to training could not be saved, tell the athlete.
- If there is no persistent memory, reuse the profile the athlete brings. When it changes, show them the updated profile so they can save it and bring it to another session.

## What to keep

Keep only lasting, personal context that **no device knows**:

| Section | Contents |
|---|---|
| **Profile** | Age, experience in the main sport, other sports, ability level |
| **Goals** | Main sport; races, cycling events, or open-water swims with date, distance, elevation gain, and priority (A/B/C); goal time, strength goal, or desired experience |
| **Availability** | Days and times, standing constraints (work, family), access to mountains, track, gym, trainer, or pool |
| **Health** | Past injuries that affect training, current symptoms |
| **Benchmarks** | Dated results, paces, power, or loads and reps, depending on the sport |
| **Preferences** | Coaching and feedback style they want, workouts they enjoy or dread |
| **Season** | Roadmap to the A goal: dated phases (base → specific → taper → race → transition) and where B and C goals fit |
| **Current block** | Phase, week X of Y, focus, the week's key workouts and their targets, date of the last review |
| **Lessons** | Dated conclusions from data or experience: response to load, recovery patterns, best block, what works and what does not (“tolerates 3 hard workouts well”, “heart rate climbs quickly in the heat”, “HRV drops for 2–3 days after every trip”) |

## What not to keep

- Raw data available from training or health sources: HRV, zones, resting heart rate, weight, sleep, and activities. Query it as needed. Keep **the conclusion** you draw from it (“threshold ≈ 5:05/km based on the 2025-03-10 workout”, “HRV baseline rose from 45 to 51 ms this block”).
- How the athlete felt on a specific day, or information that goes stale within hours.
- The full day-by-day plan: memory holds the block summary; details stay in the conversation.

## Format

Keep it short and dated. Fictional example:

```
Athlete — updated 2025-03-16
- Profile: 32, running for 3 years, swimming background. Intermediate.
- Goals: A — Local half marathon, 2025-06-08, sub-1:55. B — 10K as a workout, 2025-04-27.
- Availability: 4 days; long run on Saturday; only 45 min on Wednesdays.
- Health: No current symptoms.
- Benchmarks: 10K 51:30 (2025-02); threshold ≈ 5:05/km (2025-03).
- Preferences: Direct feedback with one priority per session; prefers training in a park.
- Season: Base through 2025-03-30 → specific through 2025-05-25 (10K as a test) → taper → half marathon 2025-06-08 → 1 week of transition.
- Block: Base, week 4/6. Key workouts: 3 × 8 min at threshold (Wed), easy 80 min long run (Sat). Reviewed 2025-03-16.
- Lessons: 2025-03 tolerates intervals better with an easy day before the long run.
```

## When to update

- **Always:** new goal or race, injury, change in availability, or new result.
- **When planning a block:** add the “Season” line if it is missing, or check that the block fits it.
- **When closing a block, changing a goal, or shifting dates because of injury:** review “Season” and record the next block.
- **At every weekly review:** update the “Block” line.
- **After analyzing data** (fitness assessment, weekly review, workout, or onboarding): if a conclusion will be useful later, add a line under “Lessons” or “Benchmarks” without waiting to be asked. Examples:
  - A new benchmark pace inferred from a workout or race.
  - Their best historical block (volume, longest run, hard workouts they tolerated).
  - How they respond to a type of load (improve with sub-threshold work; struggle with back-to-back hard days).
  - A recurring pattern in HRV, sleep, or heart rate (travel, heat, work stress).
  - Something worth keeping in mind (volume spikes that preceded discomfort).
- Do not save a conclusion for every conversation: keep what changes how you will coach them. If it supersedes an old entry, replace it.
- Remove what no longer applies: a completed goal or an injury from years ago that no longer limits training.

## Onboarding

Use this when training context is missing and the task needs it. Aim to build the profile in a single round of questions.

1. **Start with the data** the available sources provide:
   - Check consistency over the past few weeks, which workouts they tolerate, and how they recover. Confirm possible breaks before interpreting them.
   - Running: duration, distance, elevation gain, and long run. Cycling: hours, long ride, and power if measured. Swimming: meters, technique, and pace per 100 m. Strength: exercises, sets, loads, and reps in reserve.
   - If useful, compare with their best block in the last 12–16 weeks. Note the date and circumstances of each benchmark.
2. **Then ask only for missing context** (up to 6 questions in one message):
   - Sport, goal, and date if there is one.
   - Available days and time.
   - Injuries or symptoms that limit training.
   - What they have done lately, how they recover, and whether they have had interruptions.
   - Preferred coaching style (demanding, technical, flexible, etc.).
   - Terrain and facilities: mountains, track, gym, trainer, pool.
3. **Summarize “Athlete”** with the load they currently tolerate and reliable benchmarks, update the profile as described in “Where it lives”, and propose the first step.

Do not ask for what you can measure; do not invent what they have not told you.

## Defaults

Choose a starting point based on experience and consistency, regardless of whether they wear a watch:

- **Training consistently:** start from what they already tolerate, including what the athlete reports, then progress according to the phase and their recovery.
- **Returning after a break:** check what caused the break, any current limitations, and what they have tolerated since. With no recent workouts, start with a short, easy trial. Check the response that day and the next before increasing. Do not jump straight back to their previous volume.
- **New or tolerance unknown:** use the first week to calibrate with short, easy sessions separated by rest. Running can alternate walking and jogging; in the pool or gym, prioritize technique. No maximal tests or minimum intensity targets. Check effort, symptoms, and recovery before progressing.

For cycling, swimming, or strength, use its dedicated reference. These guidelines are for **runners training consistently**:

| Area | Default |
|---|---|
| Hard workouts | One when running 3 days; 1–2 on 4 or more days, depending on tolerance. A long run with quality work counts toward the total (`sessions.md` §9) |
| Rest | 1 full day, or 2 when running 3–4 days |
| Deload | Every 3–5 weeks, depending on response |
| Distribution | ~80% easy, ~20% quality |
| Style | Demanding and direct |
| Benchmark paces | A comparable recent result, or RPE and the talk test. Testing is optional and only for athletes with an adequate base and good recovery |
