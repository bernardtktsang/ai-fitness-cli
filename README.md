# Ascent AI CLI

Command-line access to Ascent AI data for you and for shell-capable AI
agents.

The `fitness` command lets an agent read and write fitness data through the
hosted Ascent AI API without seeing your API key. You run `fitness login`
yourself; your agent runs normal shell commands after that.

For the durable operating workflow after setup, read
[docs/byo-agent-operator-guide.md](docs/byo-agent-operator-guide.md).

## Quick Start

### Give This To Your Agent

Ask your agent to read this README, then give it this instruction:

```text
Install and configure Ascent AI CLI from:
https://github.com/bernardtktsang/ai-fitness-cli

Use shell/terminal commands.

Install with:
uv tool install git+https://github.com/bernardtktsang/ai-fitness-cli.git

If uv is not available, install with pipx instead:
pipx install git+https://github.com/bernardtktsang/ai-fitness-cli.git

Do not ask me to paste API keys into chat.
If login is needed, ask me to run `fitness login` myself in my terminal.

After I finish login, run:
fitness doctor
fitness context brief

List every Ascent AI skill bundled with the installed CLI:
fitness skills list

If you have a local skill repository, install all bundled Ascent AI skills into it:
fitness skills export --dest <your-skill-repository-path> --force

If you do not have a skill repository, read each listed skill directly:
fitness skills show <skill-name>

After setup, use this operator guide for the day-to-day agent workflow:
https://github.com/bernardtktsang/ai-fitness-cli/blob/main/docs/byo-agent-operator-guide.md
```

### Manual Setup

Use this if you are setting up the CLI yourself.

Check what install tools are available:

```bash
command -v python3 pip3 uv pipx
```

Install with `uv`:

```bash
uv tool install git+https://github.com/bernardtktsang/ai-fitness-cli.git
```

Or install with `pipx`:

```bash
pipx install git+https://github.com/bernardtktsang/ai-fitness-cli.git
```

If neither is available, use a manual venv:

```bash
python3 -m venv ~/.local/share/ai-fitness-cli
source ~/.local/share/ai-fitness-cli/bin/activate
pip install --upgrade git+https://github.com/bernardtktsang/ai-fitness-cli.git
mkdir -p ~/.local/bin
ln -sf ~/.local/share/ai-fitness-cli/bin/fitness ~/.local/bin/fitness
```

Verify the command:

```bash
fitness --help
```

Log in from your own terminal:

```bash
fitness login
```

Open Ascent AI on your iPhone, go to `Settings -> AI Agent`, generate an Agent
API key, and paste it into the terminal prompt. Do not paste the key into chat
with an agent.

Check access:

```bash
fitness doctor
fitness context brief
```

## Useful Commands

```bash
fitness doctor
fitness context brief
fitness context trend --weeks 4
fitness sync status
fitness health summary --start 2026-05-01 --end 2026-05-16
fitness meals list --date 2026-05-16
fitness foods search rice --json
fitness foods lookup "char siu rice" --portion-hint "one plate" --json
fitness workouts list --start 2026-05-01 --end 2026-05-16
fitness workouts save --file /tmp/workout.json --json
fitness routines list --readiness
fitness routines save --name Push --exercise "barbell-bench-press:3x8-10@60"
fitness sessions list --start 2026-05-01 --end 2026-05-16
fitness deleted list
fitness programme list
fitness dashboard metrics show
fitness targets show
fitness energy show
```

For meal logging, omit `eaten_at` when the meal is being logged right now. For a past or specific local meal time, use `eaten_at` as a local naive datetime plus `timezone`, for example `{"eaten_at": "2026-06-06T19:30:00", "timezone": "Asia/Hong_Kong"}`. Offset-only `eaten_at` is accepted, but do not combine an offset datetime with `timezone`.

CLI date/datetime input uses the backend user timezone by default when no offset is supplied. Supported timestamped commands also accept `--timezone IANA/Name` as an input/display override, for example `fitness workouts list --start 2026-05-01 --end 2026-05-16 --timezone Asia/Hong_Kong`. Do not combine offset datetimes with an explicit timezone.

Use `fitness --help` or `fitness <command> --help` for the full command list.


## Update Log

Keep this section updated whenever CLI behavior, bundled skills, examples, or
backend-facing command contracts change.

### 2026-12-23 - Recommended target and pace (backend item 436)

- New: `fitness profile pace --kg-per-week -0.4` saves the weekly pace agreed while the
  calorie target stays as it is; `--declined` records that the user would rather not set one.
- New: `programme save --targets-json/--targets-file` saves daily targets with the
  programme, for its dates. Without them the server sets no calorie target and says so, and
  it rejects targets placed inside `--payload-file`.
- `fitness energy show` now includes the recommended target: the latest suggested burn at the
  agreed pace, inside the safety limits. The weight estimate is ready with 14 logged days and
  4 weigh-ins, the first and last at least 21 days apart.
- `fitness-program-design` skill: lead with the recommended target instead of keeping the old one.

### 2026-11-30 - Suggested burn, agreements and safety limits (backend item 419)

- `fitness energy show` now also lists the suggested burn (a fixed weighting of
  the three estimates, with its reason), what was agreed last time, the real pace
  from the weight trend, and the safety limits target saves enforce.
- New on `targets phase save`, `targets schedule save` and `programme save`:
  `--agreed-burn` (the burn used, when not the suggested one), `--agreement-reason`
  (one line shown to the user) and `--confirmed-below-resting` (also on
  `targets daily save`; only after the user agrees).
- The server rejects target saves past the safety limits with a reason starting
  "Safety limit:". `fitness-program-design` skill: work calories from the
  suggested burn, recommend one action, ask about logging first when the weight
  estimate is far below, relay rejections.

### 2026-11-28 - Energy estimate (backend item 414)

- New: `fitness energy show` (`get_energy_estimate`): what the user burns a day,
  worked out by the server (maintenance parts with sources, formula and Apple
  Health blend, the adjustment learned from weight and logged intake, confidence,
  `likely_logging_gap`, and the target's pace at this burn and as agreed). The
  backend registry is now 27 tools.
- New: `--planned-pace` (kg/week, negative = losing) on `targets phase save`,
  `targets schedule save` and `programme save`, sent as `planned_pace_kg_per_week`.
- `fitness-program-design` skill: read `fitness energy show` before setting
  calories; calories = burn + pace x 7,700 / 7; never invent maintenance.

### 2026-11-11 - Tool surface v2.1

- Aligned to the backend's 26-tool v2.1 registry. `fitness doctor` now reports
  `tool_surface=v2.1` (probes `list_memory`; an older server reports unavailable).
- New: `routines save --routines-file` (several routines, all-or-nothing; the
  single-routine flags now send a one-item list to `save_routines`, plus `--days`),
  `routines days --days mon,thu`, `exercises progress` (was `exercises history`,
  kept as an alias), `sessions sync-routine [--dry-run] [--new-routine-name]`,
  `suggest-next --routine`, `memory list`. Routine arguments accept id, slug or
  name (`--routine`, same flag as `--routine-id`).
- Removed: `sessions apply-to-routine` and `sessions save-as-routine` (use
  `sessions sync-routine`).
- Duplicate-protected writes print `duplicate of <id>` (JSON: `duplicate_of`).

### 2026-11-11 - Tool surface v2

- Every command now maps to one operation of the backend's shared v2 agent tool
  registry (the same 22 tools at the time as the in-app coach and the MCP connector):
  `POST /v1/agent/commands` takes the tool name as `command`. Older dotted
  command names (`meals.save`, `context.brief`, ...) are gone; update the CLI and
  the server together. `fitness doctor` reports `tool_surface=v2`.
- New: routines with per-set targets (`sets` list or the single-target shortcut,
  `routines save --exercise "slug:3x8-10@60"`), upsert by name, `routines edit`
  (atomic ops), `routines pin`, `routines move`, `routines list --readiness`;
  `sessions edit`, `sessions delete`, `sessions apply-to-routine --preview|--apply`,
  `sessions save-as-routine`; `deleted list` and `deleted restore`;
  `profile week-start`; `exercises rename|archive|unarchive`; `context day`;
  `health trends`; `foods lookup`.
- Deletes (`meals`, `workouts`, `routines`, `sessions`) are soft deletes restorable
  for 30 days.
- Removed: `progress show`, `targets explain` (use `targets show` / `context brief`),
  `targets validate`, `targets schedule list|show|update|delete` (save with
  `--projection-id` updates; `targets deactivate` retires), `projections *`,
  `recommendation write`, `health catalog` (`context brief --include metrics`),
  `foods get|history`, `nutrition lookup` (now `foods lookup`), `meals undo`
  (use `meals delete` + `deleted restore`), `exercises prs` (included in
  `exercises history`). `meals list` takes `--date`.

### 2026-07-27 - Ascent AI branding and production API

- Updated user-facing CLI, documentation, and bundled skill branding from AI
  Fitness Buddy / AI Health Sync to Ascent AI.
- Changed the default production backend to
  `https://api.ascent-ai-fitness-coach.com`.
- Existing configs that contain the former production URL are migrated at
  request time; custom and self-hosted backend URLs are unchanged.
- Updated login guidance to the current iOS path: `Settings -> AI Agent`.

### 2026-06-20 - Agent workout write

- Added `fitness workouts save`, mapping to the backend `workouts.save` agent
  command for agent-logged workouts (insert-only).
- The JSON body takes `workout_type`, `start_time`, and `end_time` (required)
  plus optional duration, energy, distance, heart-rate, and `notes` fields.
  Timestamps follow the `meals save` rule; do not combine an offset with
  `--timezone`.
- Provenance and identity fields (`source_name`, `source_bundle_id`,
  `external_uuid`, `metadata`) are set server-side and must not be sent.
- Documented the write in the `fitness-program-design` skill and added CLI tests.

### 2026-06-20 - Coaching best-practices skill

- Added the bundled `coaching-best-practices` skill: summarize progress and
  encourage when on track (reusing the enriched `fitness context brief`), propose
  habit stacking at plan setup, and ask the user their self-chosen reward.
- The skill reuses existing allowlisted `fitness` commands and adds no new tool
  surface; reward and habit-stack choices are unstructured agent-memory context,
  not backend writes.
- Updated the operator guide skill list and CLI tests to cover the new skill.

### 2026-11-07 - Meal titles and edit commands

- `meals save`/`update` accept a short `title`; guidance tells agents to always set one.
- Added `meals add` (quick add), `meals scale`, `meals item-update`, `meals item-delete`, and `meals undo` (about 60 seconds after creation).

### 2026-06-05 - Strict itemized meal writes

- Updated meal logging guidance so `meals save` and item-replacement
  `meals update` use complete item-level nutrition.
- Agents should send `items` with `calories`, `protein_g`, `carbs_g`, and
  `fat_g` on each item.
- Agents should not send meal-level nutrition fields such as `calories`,
  `total_calories`, `protein_g`, `carbs_g`, or `fat_g`.
- Updated bundled meal logging skills and CLI test fixtures to match the new
  backend write contract.

## Agent Skills

The CLI includes optional skill folders for agents. List them with:

```bash
fitness skills list
```

Read a skill directly:

```bash
fitness skills show <skill-name>
```

Export all skills into an agent skill repository:

```bash
fitness skills export --dest <your-skill-repository-path> --force
```

## Hermes

For Hermes, install the CLI, log in yourself, then run:

```bash
fitness hermes setup \
  --restart-gateway

fitness doctor
```

`fitness-configure-hermes` is also installed as a script-friendly alias for the
same setup flow.

## Config and Secrets

`fitness login` stores the Agent API key in:

```text
~/.ai-fitness/config.json
```

The file is written with `0600` permissions. Environment variables override the
config:

```bash
export FITNESS_API_URL=https://api.ascent-ai-fitness-coach.com
export FITNESS_API_KEY=afb_agent_...
```

## Troubleshooting

### `externally-managed-environment`

Your Python install is managed by the operating system or package manager. Use
`uv` or `pipx` instead of direct pip installs.

If you understand the risk and specifically need a user-level pip install on a
Debian/Ubuntu system, this may work:

```bash
python3 -m pip install --user --break-system-packages --upgrade \
  git+https://github.com/bernardtktsang/ai-fitness-cli.git
```

### `No module named pip`

```bash
sudo apt install python3-pip
```

### `fitness: command not found`

Make sure `~/.local/bin` and `~/.cargo/bin` are on PATH:

```bash
export PATH="$HOME/.local/bin:$HOME/.cargo/bin:$PATH"
```

Add that line to `~/.bashrc` or `~/.zshrc` if you want it to persist.

### Agent cannot run `fitness`

If login succeeds but an agent cannot use the CLI, the agent probably does not
have shell or terminal access enabled.
