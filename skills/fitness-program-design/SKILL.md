---
name: fitness-program-design
description: Design and maintain fitness programs with the Ascent AI CLI. Use when a user asks for a training plan, workout schedule, macro targets, phase targets, hybrid strength/cardio programming, injury-aware replanning, or a review of meals against active targets.
---

# Fitness Program Design

Use this skill for program design, target setting, phase planning, and injury-aware adjustments for users who have the `fitness` CLI installed and configured.

## Ground Rules

- Use the CLI as the primary source of truth. Run `fitness doctor` if setup is uncertain.
- Do not infer current health, workout, nutrition, or target data from memory when the CLI can read it.
- Ask for missing human constraints before locking a plan: equipment, training days, session duration, schedule limits, injuries, goal, timeline, cardio preferences, and dietary restrictions. For calorie targets, run `fitness energy show` first; ask for sex, birth date, height, weight and activity only when it reports `profile_missing`. When the user says to go ahead, or has already given enough, stop asking: choose sensible defaults, save the plan in the same turn, and state your assumptions afterwards.
- Explain data gaps briefly. Distinguish reliable device data from stale, missing, or user-estimated values.
- Verify all writes by reading the relevant data back.
- Save durable coaching context to agent memory when the user states a dietary restriction, physical limitation or injury, lifestyle preference such as training time or rest days, goal update, stated dislike, or recurring context you would otherwise have to re-ask. Use short noun keys like `diet.vegetarian`, `injury.left-knee`, `preference.evening-workouts`, `goal.shift`, or `dislike.running`. Do not save structured data the CLI can read, such as current targets, today's meals, active programmes, or volatile one-off details. Stay within the 2200-character memory budget by deleting stale entries before adding more.

## Initial Data Pull

Run the narrowest set of commands needed for the request. For a full programme design, use:

```bash
fitness doctor
fitness context brief --include sync,metrics,profile,programmes,goals --json
fitness context trend --weeks 4 --json
fitness health trends --start YYYY-MM-DD --end YYYY-MM-DD --sections health,body,nutrition,workouts --json
fitness routines list --readiness --json
fitness sessions list --start YYYY-MM-DD --end YYYY-MM-DD --json
```

Use the user's timezone when choosing dates and timestamps.

## Assess The Data

Summarize:

- Strong data: recent workouts, steps, heart rate, sleep, VO2 max, body metrics, or consistent meal logs.
- Missing or stale data: body composition, dietary macros, workout heart rate, profile demographics, injuries, or old nutrition imports.
- Planning implications: what can be calculated confidently and what needs user confirmation.

## Profile And Zones

If profile fields are missing or stale, ask the user for confirmation, then update:

```bash
fitness profile update --profile-file /tmp/profile.json --json
```

Useful profile fields include demographics, body metrics, heart-rate baselines/zones, injuries, mobility notes, training preferences, equipment, programme duration, and preferred cardio.

If max heart rate is unknown, use a standard estimate such as `220 - age` only as a temporary value. Prefer measured or user-provided max heart rate when available.

## Targets

Always read the server's energy estimate before setting or changing calorie targets. It shows three independent estimates of what the user burns, each with its evidence: `details` (what we'd expect from their answers), `devices` (what Apple Watch or iPhone measured over 28 days, with its `source`) and `weight` (logged intake against the weight trend, with a +/- range and `likely_logging_gap`), plus their `range` and `average` and the current target's pace. An estimate that is not ready yet reports its `progress`. Nothing adjusts the burn or the targets on its own. Never invent or estimate maintenance yourself; cite its numbers.

```bash
fitness energy show --json
```

- Use `burn_kcal` (the `details` estimate until a burn is agreed); mention where the other estimates sit. If it reports `profile_missing`, ask for the missing answers and say the number is rough until then; do not make one up.
- Agree the pace with the user first, in kg per week. Then calories = burn + pace x 7,700 / 7 (negative pace for loss, e.g. -0.5 kg/week is burn - 550).
- Lean gain: about +0.1 to +0.25 kg a week. Fat loss: usually -0.25 to -0.75 kg a week. Recomposition or maintain: pace 0, at maintenance with high protein and progressive training.
- Save with a phase, schedule or programme and pass `--planned-pace` (kg/week), so the app shows the pace they planned. A daily override takes no pace.
- If `likely_logging_gap` is true, say plainly that some days look under-logged and are left out, so the weight estimate may be off.
- Targets change only when the user agrees; do not promise reminders or scheduled check-ins.
- Evidence guidance, not a hard limit: intake below ~1,200 kcal/day, or loss faster than ~1% of body weight per week, raises the risk of muscle loss and under-fuelling. If a requested target goes past either, flag it once and briefly, offer a safer option, then respect the user's choice and set what they ask for. Do not repeat the warning.

Macros are a conversation, not a formula. Once the pace is agreed, run `fitness energy show --pace <kg/week> --json`: its `suggested_targets` is an evidence-based starting point and `basis` says how it was worked out. Calories and protein (about 1.6-2.2 g/kg, higher in a deficit) carry the strong evidence; the carb/fat split matters far less when calories match, so decide it with the user from their preferences and training. Share the suggestion briefly, tailor it together, and keep fat at or above about 0.5 g/kg.

Give the expected weekly weight change.

## Weekly Split Design

Build around the user's constraints and recovery:

- Separate heavy lower body sessions and high-intensity cardio by at least one day when practical.
- Put the hardest conditioning or lifting session where the user is most likely to be fresh.
- Back-to-back lifting days are fine if stress differs by muscle group or intensity.
- Keep at least one real recovery day in most plans.
- Adjust cardio modes around injuries, equipment, and user preference.

Example hybrid structure:

```text
Mon: Rest or mobility
Tue: Tempo or intervals
Wed: Lower strength
Thu: Zone 2 cardio
Fri: Cross-train or easy cardio
Sat: Upper strength
Sun: Full body moderate
```

## Save Programmes And Targets

Use the CLI's programme and target commands. Prefer JSON files for structured payloads:

```bash
fitness programme list --json
fitness programme save --name "..." --start YYYY-MM-DD --end YYYY-MM-DD --goal "..." --payload-file /tmp/programme.json --json
fitness programme activate --projection-id <uuid> --json
fitness energy show --json
fitness targets phase save --phase-name "..." --start YYYY-MM-DD --end YYYY-MM-DD --targets-file /tmp/targets.json --planned-pace -0.5 --rationale "..." --json
fitness targets schedule save --start YYYY-MM-DD --end YYYY-MM-DD --default-targets-file /tmp/default-targets.json --weekday-targets-file /tmp/weekday-targets.json --json
fitness targets daily save --date YYYY-MM-DD --targets-file /tmp/date-targets.json --status active --json
fitness targets deactivate --projection-id <uuid> --json
fitness targets show --as-of YYYY-MM-DD --json
```

Target layers:

- Phase targets: baseline daily values for the date range.
- Phase `weekly_overrides`: flat weekly totals such as workouts or exercise minutes; these are not weekday rules.
- Schedule `weekday_targets`: recurring day-of-week values for training/rest patterns.
- Schedule `date_overrides` or `targets daily save`: one-off date-specific changes for exceptions.

When updating an existing plan, first read `fitness programme list` and
`fitness targets show` (or `fitness context brief --include programmes`), then edit the
existing programme, phase, or schedule in place. Use `fitness targets schedule
save --projection-id <uuid> ...` for schedule changes. Do not create another active
programme, phase, or overlapping schedule for the same intent. If a genuinely new
item supersedes an older one, run `fitness targets deactivate --projection-id <uuid>`
on the superseded one before finishing (deactivation is reversible; there is no hard delete).

After saving, run `fitness targets show` for relevant training, rest, and
exception dates and confirm normalized daily values match the intended plan.

## Log A Workout

When the user reports a workout that is not already in Apple Health (for example a session
described in chat), log it to the backend so it counts toward the active programme:

```bash
fitness workouts save --file /tmp/workout.json --json
```

The JSON body accepts `workout_type` (a HealthKit activity-type name such as `strength_training`
or `running`), `start_time`, and `end_time` (all required), plus optional `duration_seconds`,
`active_energy_kcal`, `total_energy_kcal`, `distance_m`, `avg_heart_rate_bpm`, `max_heart_rate_bpm`,
and `notes`. Timestamps follow the same rule as `meals save`: send naive local datetimes with
`--timezone` (or rely on the user's profile timezone), or send offset datetimes, but do not combine
an offset with `--timezone`. When `duration_seconds` is omitted it is derived from the interval.

```json
{
  "workout_type": "strength_training",
  "start_time": "2026-06-12T18:00:00",
  "end_time": "2026-06-12T18:55:00",
  "active_energy_kcal": 320,
  "avg_heart_rate_bpm": 118,
  "notes": "Push day"
}
```

Do not send provenance or identity fields: `source_name`, `source_bundle_id`, `external_uuid`, and
`metadata` are set server-side (agent-origin), so the write is rejected if you include them. Each save
inserts a new workout; re-read with `fitness workouts list` to confirm it landed.

## Review Meals Against Plan

When asked to review meals or a day of eating:

```bash
fitness targets show --as-of YYYY-MM-DD --json
fitness meals summary --start YYYY-MM-DD --end YYYY-MM-DD --json
fitness meals list --date YYYY-MM-DD --json
```

Compare calories, protein, carbs, and fat against the active target. Call out the specific foods driving any overage or shortfall, then suggest concrete swaps.

## Injury-Aware Redesign

When a new injury changes training capacity:

1. Pull current context, targets, workouts, and recent activity.
2. Compare pre-injury and post-injury activity using actual device data where available.
3. Avoid assuming TDEE collapses just because training stops; crutches, altered gait, inflammation, and healing can keep expenditure higher than expected.
4. Do not default to a large surplus. Use measured maintenance unless appetite, weight trend, or clinical guidance supports otherwise.
5. Keep protein adequate, usually around normal high-protein targets; extra protein does not fully overcome immobilization-related anabolic resistance.
6. Create a clear recovery phase, extend the timeline if needed, and verify the active targets after saving.

If the user challenges conventional recovery advice, search current evidence from reliable medical or sports-nutrition sources before committing.

## Common Pitfalls

- Do not save targets without at least one numeric baseline target.
- Do not assume stale HealthKit nutrition macros represent the user's current diet.
- Do not treat missing catalog metrics as merely delayed; they may not be tracked or ingested.
- Do not rely on API/CLI success alone. Always read back persisted programmes, schedules, or targets.
- Do not lock a generic template when schedule, equipment, or injuries are genuinely unknown and the user has not asked you to go ahead; if they have, save sensible defaults and say what you assumed.
