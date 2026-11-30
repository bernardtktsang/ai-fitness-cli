---
name: meal-logging
description: Log, update, and review meals with the Ascent AI CLI from food photos, text descriptions, voice corrections, or nutrition labels. Use when a user wants nutrition estimates saved, corrected, or compared against daily targets.
---

# Meal Logging

Use this skill when the user wants to estimate, save, update, or review meal logs through the `fitness` CLI.

## Ground Rules

- Use the CLI for meal reads and writes. Run `fitness doctor` if setup is uncertain.
- If the user sends a meal photo or meal description in a meal-logging context, estimate and save it directly. Treat corrections afterward as normal updates.
- Mark uncertain photo-based estimates as approximate in `notes` and invite corrections after saving.
- Do not ask for the meal time when the user says they just ate it. Omit timestamp fields and let the backend stamp the meal at save time.
- If the user gives a past/specific meal time, use `eaten_at` as a bare local datetime and include `timezone` when known, e.g. `"eaten_at": "2026-05-23T13:10:00", "timezone": "Asia/Hong_Kong"`.
- If `eaten_at` is a bare local datetime and `timezone` is omitted, the backend uses the user profile timezone.
- Offset-only `eaten_at` is accepted for exact absolute timestamps, but never combine an offset datetime with `timezone`.

## Analyze Input

Photo:

- Identify every visible item.
- Estimate portions using scale references such as fork, spoon, mug, hand, plate rim, or container size.
- Be conservative with styled overhead photos, which often make portions look larger.
- If hidden ingredients, oil, sauces, broth, shared dishes, or portion size are unclear, make a reasonable estimate and note the uncertainty. Ask only when the missing detail would materially change the log and cannot be reasonably estimated.

Text or voice:

- Parse the meal item by item.
- Estimate missing details such as cooked vs raw weight, portion count, oil/butter, broth consumed, sauce amount, drink size, or brand when context is sufficient. Ask only for details that would materially change the log.
- Treat direct corrections as authoritative and update the same meal.

Nutrition label:

- Read values from the label.
- Use per-serving values multiplied by servings consumed, or whole-package values when the user ate the whole package.
- For branded packaged foods, prefer the label or verified product nutrition over generic estimates.

## Estimate Nutrition

Estimate each item's calories, protein, carbs, and fat. The backend validates
meal JSON keys strictly, so use only the exact flat field names below. Do not
send nested `macros` or `nutrients` objects.

The server does the meal maths: never multiply portions or total macros
yourself. For each item give `amount` and `unit` (how much was eaten, e.g.
`250` `g` or `2` `egg`) plus `nutrition_per`, the amount in the same unit that
the nutrition values describe (`100` for per-100 g values, `1` for per-piece or
per-serving values). The backend scales calories, macros and optional
nutrients to `amount`, defaults `portion_description` to "amount unit", and
returns each item's scaled values and the meal totals. Omit `nutrition_per`
when the values already cover the whole item.

Prefer `g` (or `ml` for drinks) as the unit, estimating the weight for counted
or plated food (2 eggs: `amount` 100, `unit` `g`, `portion_description`
"2 eggs"). The server keeps g/ml amounts as the item's weight, which scales with
servings and lets the user adjust the item by grams in the app.

Always give `portion_description` as the everyday amount a person would say
("½ medium banana", "2 eggs", "1 bowl"), in the language you reply in, never
just the weight. The app shows it as "1 serving = …" next to the weight.

When time permits, check personal food history before re-estimating common or
recurring foods:

```bash
fitness foods search "rice" --json
fitness foods list --limit 30 --json
```

Use those results as prior logged references for this user, especially for
usual portions and repeated home-cooked foods. They are not a generic food
database, product-label source, or per-100g nutrition table.

For an unfamiliar, branded, packaged, restaurant, or regional food, use the
dedicated structured lookup before relying on a model-prior estimate:

```bash
fitness foods lookup "char siu rice" --portion-hint "one plate" --json
```

Use returned per-100g or per-serving fields according to their stated basis.
When lookup misses or the portion remains uncertain, estimate and mark the meal
provisional or approximate in its notes.

Item-level nutrition keys:

- `calories`
- `protein_g`
- `carbs_g`
- `fat_g`
- `fiber_g`
- `sugar_g`
- `sodium_mg`
- `saturated_fat_g`
- `caffeine_mg`
- `water_ml`
- `confidence`

Do not send meal-level nutrition fields such as `total_calories`, meal-level macros, or meal-level `confidence`.

Add optional nutrients when useful:

- `caffeine_mg` - coffee, tea, pre-workout (black coffee ~95 mg/cup)
- `fiber_g` - whole grains, vegetables, fruits
- `sodium_mg` - salt/sodium tracking
- `sugar_g` - total sugars
- `water_ml` - hydration tracking
- `saturated_fat_g` - saturated fat breakdown

Include optional item fields in the meal JSON when the user mentions them (e.g.,
"log a black coffee with caffeine").

For branded products, prefer the label first, then `fitness foods lookup`;
do not substitute arbitrary web browsing when the structured command can answer.

## Save A Meal

Build a JSON object and save with:

```bash
fitness meals save --file /tmp/meal.json --json
```

Example JSON:

```json
{
  "title": "Greek yogurt bowl",
  "items": [
    {
      "name": "Greek yogurt",
      "amount": 250,
      "unit": "g",
      "nutrition_per": 100,
      "calories": 59,
      "protein_g": 10,
      "carbs_g": 3.6,
      "fat_g": 0.4
    }
  ],
  "notes": "logged from photo; portions estimated",
  "source": "photo"
}
```

Timestamp rules:

- For "just now" meals, omit `eaten_at`; the backend logs the save time using the user timezone for agent-facing output.
- For earlier/scheduled local meals, send `eaten_at` without an offset, plus `timezone` if known.
- If `timezone` is omitted for a bare local `eaten_at`, the backend uses the user profile timezone.
- For externally sourced absolute times, send offset-only `eaten_at` with no `timezone`.

Rules:

- Do not include `quantity`; use `amount` + `unit` (+ `nutrition_per`), or `portion_description` for a free-text portion.
- Do not include nested `macros` or `nutrients`; use the flat keys listed above.
- Do not include meal-level nutrition fields such as `total_calories`, `protein_g`, `carbs_g`, or `fat_g`.
- Always set a short `title` (max 80 chars, e.g. "Chicken rice bowl"); the app shows it on the meal card. `meal_type` is legacy, no longer shown in the app, and can be omitted.
- To adjust portions after saving, prefer `fitness meals scale --meal-id <id> --servings-scale 1.5` or `fitness meals item-update` over resending the whole meal. After a mistaken save use `fitness meals delete --meal-id <id>` (a soft delete; `fitness deleted restore --type meal --id <id>` brings it back within 30 days).
- Prefer a temporary JSON file and remove it after a successful save.
- Capture and reuse the returned `meal_id` for corrections.

## Update Or Correct A Meal

For corrections, rebuild the full updated meal payload and call:

```bash
fitness meals update --meal-id <meal_id> --file /tmp/meal.json --json
```

Use the same meal when the user adds items after saving or correcting a meal. Do not create a new meal for each addition unless the user clearly starts a separate meal.

When the user says "half a banana", "only one slice", or similar, apply the correction directly (a new `amount`, or `fitness meals scale` / `item-update` with a servings scale), save it, and present the totals the backend returns.

**Update recalculation behavior:** `fitness meals update` recalculates
meal-level aggregate fields from the provided `items` array automatically: `total_calories`, `protein_g`, `carbs_g`, `fat_g`,
`fiber_g`, `sugar_g`, `sodium_mg`, `saturated_fat_g`, `caffeine_mg`, and
`water_ml`. The response includes a `nutrition_integrity` block:

```json
"nutrition_integrity": {
  "item_calories_complete": true,
  "item_total_mismatch": false,
  "known_item_calories": 995.0,
  "missing_item_calorie_count": 0,
  "total_calories_source": "item_sum",
  "warnings": []
}
```

When `item_total_mismatch` is `false` and `total_calories_source` is `"item_sum"`, the totals match the item-level data exactly.

**Save vs Update flag difference (common pitfall):**
- Both `meals save` and `meals update` accept the shared `--file` alias.
- The generated long-form flags are `--meal-file` for save and `--meal-update-file` for update.

Prefer `--file` unless you specifically need the long-form flag.

## Daily Context

Useful commands before or after logging:

```bash
fitness context brief --json
fitness targets show --as-of YYYY-MM-DD --json
fitness meals summary --start YYYY-MM-DD --end YYYY-MM-DD --json
fitness meals list --date YYYY-MM-DD --json
```

If a daily nutrition summary lags behind a recent save, check `fitness meals list` before assuming the meal failed.

## Presenting Results

Use concise plain text, especially for chat or mobile contexts:

```text
Saved lunch: 640 cal / 42P / 58C / 22F

Items:
- Chicken rice: 520 cal / 36P / 55C / 14F
- Iced tea: 120 cal / 0P / 30C / 0F
```

For meal ideas or variations, use short numbered options with ingredients and totals. Avoid markdown tables unless the user specifically wants them.

## Common Pitfalls

- In meal-logging contexts, do not block on confirmation before saving a photo-based estimate; save with uncertainty in `notes` and correct afterward if needed.
- If an image appears in a clearly unrelated conversation, briefly infer whether it is a meal-log request from context before asking what to do.
- **Meal timestamps are optional on save:** For meals being logged right now, omit all timestamp fields and let the backend stamp the save time.
- **Use local meal time for past/specified meals:** Use `eaten_at` as a bare datetime such as `2026-05-17T19:00:00` and `timezone` such as `Asia/Hong_Kong`.
- **Bare local time fallback:** If `eaten_at` is a bare local datetime and `timezone` is omitted, the backend uses the user profile timezone.
- **Absolute timestamps may use offsets:** Offset-only `eaten_at` such as `2026-05-17T12:00:00+08:00` or `2026-05-17T12:00:00Z` is accepted, but do not include `timezone` with it.
- **Meal item field `quantity` is rejected:** Do not include `quantity` in meal items. Use `amount` + `unit` for the weight and `portion_description` for the everyday amount (e.g., "½ hash brown"); keep the item `name` to the food itself.
- **No nested macro/nutrient objects:** Do not send `macros`, `nutrients`, `nutrition`, or similar nested objects. The backend accepts flat keys only and will reject unknown keys.
- **Calorie key:** Use `calories` inside each item. Do not use meal-level `calories`, meal-level `total_calories`, or item-level `total_calories`.
- **Meal JSON timestamp fields:** Use `eaten_at` for local wall-clock meal times and include `timezone`; never use `local_eaten_at`, `eaten_at_timezone`, or `logged_at`.
- **Date arguments:** `meals list` takes one `--date`; range reads such as `meals summary` use `--start` and `--end` (not `--start-date`). Example: `fitness meals list --date 2026-05-10`. Future meal times are rejected.
- **Assume save time for just-now meals:** When the user confirms they just ate a meal (e.g., "yup," "just ate it," "just now"), do not ask what time and do not invent a timestamp. Only ask for a specific time if the user says they ate it much earlier or later.
- Estimate raw vs cooked weights for meat when not specified, and note the assumption.
- Estimate broth, sauces, oils, or shared portions when not specified, and note the assumption.
- When a user questions a total, review the calculation item by item instead of defending the estimate.
- Expect multiple correction rounds for restaurant meals, hot pot, noodle soup, buffets, and family-style dishes.
