# Regulation Reset: Do New F1 Rules Bring the Teams Closer?

Formula 1 rewrote its technical rules in 2014, 2017, 2022 and 2026. This project measures how far each team
was from the fastest qualifying lap in every session from 2014 to 2026, then shows in a Tableau story whether
each new rulebook pulled the field together or pushed it apart.

- **Tableau Public:** https://public.tableau.com:9443/views/RegulationResetDoNewF1RulesBringtheTeamsCloser/RegulationReset?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
- **Workbook:** `tableau/regulation_reset.twbx`, opens in Tableau Desktop or Tableau Public Desktop 2026.2 or newer
- **Data:** [Jolpica-F1 API](https://github.com/jolpica/jolpica-f1), up to 2026 round 22. Made by Filan.

<img src="docs/renders/round6_story_web.png" alt="Regulation Reset story dashboard" width="600">

## What the data shows

Gap to pole is how much slower a team's best qualifying lap was than the fastest lap of that session, in
percent. 0% is the fastest team, and 1% is about 0.9 s on a 90-second lap. Wet sessions and teams slower than
107% of pole are left out.

1. The field closed up for 12 seasons, then 2026 spread it out again. The slowest team's typical gap fell from
   4.93% in 2014 to 1.83% in 2025, and jumped to 4.24% in 2026.
2. In 2014–16 Mercedes was the fastest team in 51 of 55 dry sessions.
3. 2023 was the most one-sided season: Red Bull won 95.5% of the races. A year later, 2024 was the most open
   season of the period (HHI 0.27).
4. Mercedes led the constructors' table in 9 of 13 seasons.
5. In 2026 Mercedes leads after round 22, and Red Bull is closing in: its typical gap fell from 0.55% in
   rounds 1–11 to 0.23% in rounds 12–23.

So a new rulebook does not always shake up the order. The 2022 rules kept the field tight, while the 2026
rules spread it out.

## The workbook

Two dashboards, both 1200 px wide:

- **Regulation Reset** tells the story in five chapters (the field, who was fastest, who won, the
  championship table, 2026 so far) and ends with a one-line answer.
- **Explorer** lets readers pick a rulebook, a season or a team and see the gap race by race, by team and by
  season.

The `.twbx` holds the workbook, the cleaned CSV and a Hyper extract of the same rows. Tableau Public only saves
workbooks whose data is an extract, so the file goes to Public as it is. It uses the standard Tableau fonts
and has no extensions, web objects or external images. Publishing steps are in `docs/publish_to_public.md`.

## What's in this repository

```
tableau/regulation_reset.twbx   the workbook (data and Hyper extract packed inside)
tableau/regulation_reset.twb    the same workbook as plain XML, for reading
data/raw/{season}/              API responses as downloaded, one JSON file per call
data/manual/                    hand-made inputs
    team_lineage.csv              constructor_id -> lineage (rebrands grouped)
    regulation_eras.csv           era definitions
    wet_sessions_override.csv     manual wet flags (season, round, is_wet, note)
data/clean/                     clean tables, plus tableau_flat.csv used by the workbook
docs/renders/                   screenshots of the published dashboards
```

The data was downloaded, cleaned and checked with a private Python pipeline, which also generates the
workbook. Only its outputs are published here.

## Data source and license

Data comes from the [Jolpica-F1 API](https://github.com/jolpica/jolpica-f1) (`https://api.jolpi.ca/ergast/f1`),
an Ergast-compatible successor to the retired Ergast API. Check the Jolpica repository for the current
terms of use and attribution.
This project is not affiliated with Formula 1 or the FIA.

## Tables (data/clean/)

Every table with a race grain carries `race_id` = `season * 100 + round` (2014 round 1 = `201401`).

| Table | Grain | Columns |
|---|---|---|
| dim_race | race | race_id, season, round, race_name, circuit_id, circuit_name, country, date, era_id |
| dim_team | constructor_id | constructor_id, team_name_display, lineage_id, lineage_name |
| dim_era | era | era_id, era_name, season_start, season_end, description |
| fact_quali_driver | driver per qualifying | race_id, season, round, driver_id, constructor_id, position, q1_s, q2_s, q3_s, best_time_s |
| fact_quali_team | team per qualifying | race_id, season, round, constructor_id, lineage_id, best_time_s, pole_time_s, gap_to_pole_pct, team_quali_rank, is_pole_team, is_wet, is_wet_candidate, excluded_107 |
| fact_race_result | driver per race | race_id, season, round, driver_id, constructor_id, lineage_id, grid, finish_position, status, points, is_win |
| fact_standings | team per round | race_id, season, round, constructor_id, lineage_id, standing_position, points, wins |
| tableau_flat | team per qualifying | `fact_quali_team` plus race, era and lineage names, the team's race wins and points, and its final championship position |

`tableau_flat.csv` is the only table the workbook uses. Its flags are 0/1 integers, so Tableau reads them the
same way in every locale. The other tables write booleans as `True` / `False`.

## Metric definitions

- **Lap times** (`q1_s`, `q2_s`, `q3_s`): `"1:29.708"` → `89.708` seconds. Empty or missing → blank (null).
- **Driver `best_time_s`**: fastest of the driver's Q1, Q2 and Q3 times.
- **Team `best_time_s`**: fastest lap by either team driver in any Q session. Blank if neither driver set a time.
- **`pole_time_s`**: fastest team `best_time_s` in that qualifying session.
- **`gap_to_pole_pct`**: `(best_time_s / pole_time_s - 1) * 100`. The fastest team is 0.
- **`team_quali_rank`**: 1 = fastest team; ties share a rank; teams with no time rank last.
- **`is_pole_team`**: team `best_time_s` equals `pole_time_s`.
- **`excluded_107`**: `True` if `best_time_s > 1.07 * pole_time_s`, or if the team set no time.
  The row is kept, only flagged. Filter it out for gap analysis.
- **`is_wet_candidate`**: `True` if the session's `pole_time_s` is more than 105% of the median pole time
  at the same `circuit_id` across all seasons of the same era. A heuristic flag, nothing is dropped.
- **`is_wet`**: value from `data/manual/wet_sessions_override.csv` if the session is listed there, else `False`.
- **`finish_position`**: classified order from the API (every car gets a number, including retirements
  and disqualifications; read `status` for those). **`is_win`**: `finish_position == 1`.
- **`fact_standings`**: constructors' championship after each round.

The dashboard's season figures:

- **Typical gap** (Median Gap %): median `gap_to_pole_pct` of the kept rows (not `excluded_107`, not `is_wet`).
- **Slowest team's gap** (Field Spread %): per session, the gap of the slowest kept team; then the season median.
- **Dominance score** (HHI): sum of squared win shares per lineage in a season. 1 means one team won every race.

## Using the CSVs in Power BI (Indonesian locale)

The CSVs use **UTF-8, comma separator and dot decimal** (`89.708`). Indonesian regional settings use a comma
as the decimal separator, so a default import can read `89.708` as 89708 or as text. When importing:

1. Get Data → Text/CSV → choose the file → **Transform Data**.
2. Set File Origin to **65001: Unicode (UTF-8)** and Delimiter to **Comma**.
3. For decimal columns, use *Change Type → Using Locale…* → Decimal Number → **English (United States)**.
   Or set *File → Options → Current File → Regional Settings → Locale for import* to English (United States)
   before importing.

Blank cells are nulls. Suggested model: `dim_race[race_id]` 1→* each fact; `dim_team[constructor_id]` 1→*
each fact; `dim_era[era_id]` 1→* `dim_race[era_id]`.

## Known caveats

- **Wet sessions.** A wet or drying session inflates the gaps and can reorder the field. `is_wet_candidate`
  only catches sessions where the *pole* time itself is slow. Because team best time takes the fastest lap
  from any Q session, a session where only Q2 or Q3 was wet (the dry Q1 lap counts) usually is not flagged.
  A circuit visited only once in an era can never be flagged (its median is itself). Confirmed wet sessions
  are listed in `data/manual/wet_sessions_override.csv`.
- **Fastest lap vs official pole.** `pole_time_s` is the fastest lap in any session, so the "pole team" can
  differ from the team of the official pole sitter (for example, when Q1 was quicker than Q3).
- **107% rule.** `excluded_107` reuses the sporting 107% threshold as a data filter for crashes, mechanical
  failures and no-time sessions. It does not mean the team was barred from the race.
- **Team rebrands.** `constructor_id` changes with names (e.g. `toro_rosso` → `alphatauri` → `rb`). Use
  `lineage_id` to follow one factory across names. In 2018 Force India entered administration mid-season and
  continued as Racing Point Force India with its points reset to zero in the official standings. The API
  keeps a single `force_india` entry for all of 2018 with points carried over (59 after round 12, 77 after
  round 13), so `fact_standings` for that team differs from the official 2018 table from round 13 on.
- **Sessions without lap times.** The API lists qualifying positions but empty Q1/Q2/Q3 for 2025 Miami (R6)
  and 2026 Qatar (R22). Their gap columns are blank and every team row is `excluded_107`.
- **Marussia and Manor** are kept as two lineages, as specified, although Manor was the same Banbury team
  after Marussia's 2015 administration.
- **2026 is in progress.** The data stops at round 22; the finale has not been raced yet.
- **Track layout changes** within an era (e.g. Albert Park 2022, Barcelona 2023) shift median pole times
  slightly; the 105% threshold is wide enough for these, but keep it in mind.
