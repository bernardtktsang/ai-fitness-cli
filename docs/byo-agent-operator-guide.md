# BYO Agent Operator Guide

Last updated: 2026-07-27

This guide is for a user-owned AI agent that operates Ascent AI through
the remote `fitness` CLI. It focuses on the durable operating loop after the
CLI has already been installed and configured.

For command/schema details, use the bundled skills:

```bash
fitness skills show ascent-ai-cli
fitness skills show meal-logging
fitness skills show fitness-program-design
fitness skills show coaching-best-practices
```

## First-Time Setup

The human user should install the CLI, create an Agent API key in the iOS app,
and run `fitness login` themselves. Agents should not ask users to paste API
keys into chat.

After setup, verify access:

```bash
fitness doctor
fitness context brief
```

## Operating Model

```text
iPhone HealthKit sync
  -> hosted Ascent AI API/Postgres
  -> user-owned agent runs fitness CLI
  -> user talks to that agent in their preferred chat/runtime
```

The hosted backend is the structured source of truth for HealthKit samples,
workouts, body metrics, nutrition logs, targets, programmes, dashboard state,
sync runs, and entitlement state.

The user's agent memory is for unstructured context: preferences, habits,
injuries, schedule constraints, coaching style, and long-running conversation.
Do not use agent memory as the structured nutrition or HealthKit database.

## Safety Rules

- Do not ask the user to paste API keys, `.env` files, or token values into chat.
- Do not print agent keys, sync keys, Hermes tokens, or secret environment variables.
- Do not store meal photos as app data. Save structured nutrition logs only.
- Do not write raw SQL against the production database for user fitness writes.
- Do not invent HealthKit values, body metrics, workouts, or meal logs. Read them with the CLI.
- Do not auto-log a meal from a photo alone. Wait for an explicit logging request or confirmation.
- Confirm destructive writes unless the user explicitly requested them: `fitness meals delete`, `fitness routines delete`, and `fitness sessions delete` (soft deletes; `fitness deleted restore` undoes them within 30 days).
- After important writes, read back the affected resource before telling the user it is settled.
- Use `--json` when parsing output programmatically.

## Daily Agent Loop

Start by checking current state:

```bash
fitness doctor
fitness context brief --json
fitness context trend --weeks 4 --json
fitness sync status --json
fitness targets show --json
```

Use narrower reads for specific questions:

```bash
fitness health summary --start YYYY-MM-DD --end YYYY-MM-DD --json
fitness health body --json
fitness context brief --include metrics --json
fitness workouts list --start YYYY-MM-DDT00:00:00+08:00 --end YYYY-MM-DDT23:59:59+08:00 --json
fitness meals summary --start YYYY-MM-DD --end YYYY-MM-DD --json
fitness meals list --date YYYY-MM-DD --json
```

Use the user's timezone when choosing dates. Date-range commands usually use
`--start` and `--end`; do not use `--start-date` or `--end-date`.

## Workout Corrections

List the relevant range before a manual write so an Apple Health/Watch workout
is not duplicated. Save manually only when the record is missing or the user
explicitly requests a correction:

```bash
fitness workouts save --file /tmp/workout.json --json
fitness workouts update --workout-id <uuid> --file /tmp/workout-update.json --json
fitness workouts delete --workout-id <uuid> --json
```

## Meal Logging

Before estimating a common recurring food, check personal food history when
time permits:

```bash
fitness foods search "rice" --json
fitness foods list --limit 30 --json
```

Food history is this user's prior logged food history. It is not a generic food
database and does not provide authoritative per-100g nutrition.

For unfamiliar, branded, restaurant, or regional foods, use the structured
foods lookup before estimating:

```bash
fitness foods lookup "char siu rice" --portion-hint "one plate" --json
```

For a meal being logged right now, omit all timestamp fields and let the backend
stamp the save time:

```json
{
  "meal_type": "lunch",
  "items": [
    {
      "name": "Chicken rice",
      "portion_description": "1 plate",
      "calories": 620,
      "protein_g": 34,
      "carbs_g": 72,
      "fat_g": 22,
      "confidence": 0.75
    }
  ],
  "notes": "estimated from photo; portions approximate",
  "source": "agent"
}
```

Save with:

```bash
fitness meals save --file /tmp/meal.json --json
```

For a past or specific local meal time, use `eaten_at` without an offset
plus `timezone`:

```json
{
  "eaten_at": "2026-06-05T13:10:00",
  "timezone": "Asia/Hong_Kong",
  "meal_type": "lunch",
  "items": [
    {
      "name": "Beef noodle soup",
      "portion_description": "1 bowl, most broth left",
      "calories": 760,
      "protein_g": 38,
      "carbs_g": 86,
      "fat_g": 28,
      "sodium_mg": 1800,
      "confidence": 0.65
    }
  ],
  "source": "agent"
}
```

Accepted item-level nutrition keys are flat numeric fields:

```text
calories
protein_g
carbs_g
fat_g
fiber_g
sugar_g
sodium_mg
saturated_fat_g
caffeine_mg
water_ml
confidence
```

Do not send nested `macros`, `nutrients`, `nutrition`, item `quantity`, or
meal-level nutrition totals. Use `portion_description` for portion details.

## Meal Corrections

Use the returned meal ID for follow-up corrections. For corrections, rebuild the
full updated meal payload and replace the meal:

```bash
fitness meals update --meal-id <meal_id> --file /tmp/meal.json --json
```

When the user says "actually only half", "add the sauce", or "I drank the
broth", update the same meal unless they clearly started a separate meal.

When updating `items`, include the full corrected item list with complete
nutrition. The backend recalculates meal-level aggregate totals from `items`.

If the user explicitly wants a meal removed:

```bash
fitness meals delete --meal-id <meal_id> --json
```

Other meal edits: `fitness meals scale --meal-id <id> --servings-scale 1.5`, `fitness meals item-update`, `fitness meals item-delete`, `fitness meals add` (quick add); fix a mistaken save with `fitness meals delete` (restorable via `fitness deleted restore`). Always include a short `title` when saving a meal.

Read back the relevant day after correction:

```bash
fitness meals list --date YYYY-MM-DD --json
fitness meals summary --start YYYY-MM-DD --end YYYY-MM-DD --json
```

## Target And Programme Management

Pull current target context before writing:

```bash
fitness context brief --json
fitness targets show --as-of YYYY-MM-DD --json
fitness programme list --json
```

Target maps are flat numeric JSON objects. Important keys include:

```text
calories
protein_g
carbs_g
fat_g
fiber_g
sugar_g
sodium_mg
saturated_fat_g
caffeine_mg
water_ml
sleep_duration
steps
active_energy_kcal
total_energy_kcal
walking_running_distance_m
deficit_kcal
exercise_minutes
workouts
```

Energy target aliases such as `target_total_energy_kcal` and
`target_deficit_kcal` are normalized by the backend. Sleep aliases `sleep`,
`sleep_hours`, and `sleep_hr` normalize to `sleep_duration`. If `calories` plus
`total_energy_kcal` are provided, the backend derives `deficit_kcal`. If
`calories` plus `deficit_kcal` are provided, it derives `total_energy_kcal`.

Validate target JSON before saving when possible:

```bash
```

Save the active programme:

```bash
fitness programme save \
  --name "Lean Strength Block" \
  --start YYYY-MM-DD \
  --end YYYY-MM-DD \
  --goal "Lean gain while preserving conditioning" \
  --targets-file /tmp/targets.json \
  --planned-pace 0.2 \
  --payload-file /tmp/programme.json \
  --json
```

`--targets-file` holds the daily targets for the programme's dates. Without it no calorie
target is saved.

Activate the intended programme after saving or selecting it:

```bash
fitness programme activate --projection-id <uuid> --json
```

Before setting calories, read the server's energy estimate (what the user burns, as
three estimates with their evidence: details, devices and weight, plus a suggested burn worked
from them). Never invent maintenance: agree a pace in kg/week, then calories = suggested burn +
pace x 7,700 / 7, and pass the pace with `--planned-pace` and a one-line `--agreement-reason`
(add `--agreed-burn` when you use another burn). The server enforces safety limits on the weekly
average (1,200 kcal women / 1,500 kcal men or unspecified; not below resting burn without
`--confirmed-below-resting` after the user agrees; pace at most 1% of body weight a week; at most
250 kcal change per agreement; single days down to 500 kcal on at most 2 days a week). A
rejection starts with "Safety limit:" and saves nothing; relay it to the user:

```bash
fitness energy show --json
```

Save a phase-level daily target template:

```bash
fitness targets phase save \
  --phase-name "Base Building" \
  --start YYYY-MM-DD \
  --end YYYY-MM-DD \
  --targets-file /tmp/phase-targets.json \
  --planned-pace -0.25 \
  --weekly-overrides-file /tmp/weekly-overrides.json \
  --rationale "Base daily targets for the current training phase." \
  --json
```

Use `weekly_overrides` only for weekly totals that should not be multiplied by
7, such as:

```json
{
  "exercise_minutes": 350,
  "workouts": 5,
  "deficit_kcal": 2100
}
```

Save repeating day-type rules with a target schedule:

```bash
fitness targets schedule save \
  --start YYYY-MM-DD \
  --end YYYY-MM-DD \
  --default-targets-file /tmp/default-targets.json \
  --weekday-targets-file /tmp/weekday-targets.json \
  --json
```

Update the same schedule in place after obtaining its ID from `fitness context brief
--include programmes --json` or `fitness targets show --json`:

```bash
fitness targets schedule save \
  --projection-id <uuid> \
  --weekday-targets-file /tmp/weekday-targets.json \
  --json
```

Weekday keys should be lowercase English day names:

```json
{
  "monday": {
    "calories": 2600,
    "protein_g": 170,
    "total_energy_kcal": 2850
  },
  "sunday": {
    "calories": 2200,
    "protein_g": 165,
    "total_energy_kcal": 2500
  }
}
```

Save one-off daily overrides only for a specific date:

```bash
fitness targets daily save \
  --date YYYY-MM-DD \
  --targets-file /tmp/daily-targets.json \
  --rationale "Adjusted for travel day." \
  --json
```

After any target write, read back:

```bash
fitness targets show --as-of YYYY-MM-DD --json
```

## Dashboard Updates

Read current display preferences and valid metric keys first:

```bash
fitness dashboard metrics show --json
```

Set which metrics the app shows in Today and Week, and optionally which one is
emphasized as the large Today hero card (`--primary-today` must also appear in
`--today`; the app renders it only as the hero, never as a duplicate row; pass
`none` to clear it):

```bash
fitness dashboard metrics set \
  --primary-today deficit_kcal \
  --today deficit_kcal,calories,protein_g,steps \
  --week deficit_kcal,exercise_minutes,workouts,protein_g \
  --json
```

The user can edit the same preferences by hand in the iOS app, so do not
overwrite them without the read above.

Dashboard notes (the old `recommendation write`) are not part of the v2 command surface;
deliver advice in chat.

## Export, Delete, And Support Expectations

For hosted beta users, agents should be able to explain these expectations:

- The backend stores structured HealthKit-derived samples, workouts, body metrics, nutrition logs, targets, programme state, dashboard state, sync history, user profile, entitlement state, and scoped API key metadata.
- Meal photos should not be stored as application data; the durable record is the structured nutrition log.
- Users should revoke agent keys they no longer use from the iOS app.
- Account export/delete should be handled through the hosted support path until self-serve account controls exist.
- Agents should not promise medical advice, diagnosis, treatment, or guaranteed fitness outcomes.

## Troubleshooting

If anything seems off:

```bash
fitness doctor --json
fitness config show --json
fitness sync status --json
fitness context brief --json
```

Common cases:

- `fitness doctor` says not logged in: ask the user to run `fitness login`; do not ask for the key in chat.
- Health data looks stale: check `fitness sync status --json` and ask the user to open the iOS app if background sync has not run recently.
- Meal save succeeded but daily summary looks stale: check `fitness meals list --date YYYY-MM-DD` before assuming the save failed.
- Validation fails on meal JSON: remove nested macro/nutrient objects, item `quantity`, and meal-level nutrition totals.
- Validation fails on targets: use flat numeric target maps and accepted metric keys.
- A destructive write is requested ambiguously: confirm which meal/session/routine to delete before running it.

## Minimal Agent Prompt

Use this as a seed instruction for a user-owned shell-capable agent:

```text
For fitness, health, nutrition, workout, dashboard, target, or progress
questions, use the `fitness` CLI. Run `fitness doctor` if setup is uncertain.
Use `fitness context brief --json` before personalized answers when current
state matters. Use `--json` when parsing output.

Never ask me to paste API keys or secrets into chat. If login is needed, ask me
to run `fitness login` myself. Do not print secret environment variables.

For meals, do not log from a photo unless I ask you to log it or confirm the
estimate. For meals I am logging right now, omit `eaten_at`. For past local
meal times, use local `eaten_at` and `timezone`.

For writes, use temporary JSON files and verify important changes by reading
them back. Confirm destructive deletes unless I explicitly asked for the exact
delete. Do not use raw SQL for user fitness writes.
```
