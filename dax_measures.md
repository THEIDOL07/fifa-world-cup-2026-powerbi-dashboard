# DAX Measures

Measures used in the FIFA World Cup 2026 dashboard. Table names are in the formulas. Your measure names may differ slightly (for example `Player_Goals`).

## Team measures (`TeamMatch`)

```dax
Matches = DISTINCTCOUNT(TeamMatch[match_id])
Wins = CALCULATE(COUNTROWS(TeamMatch), TeamMatch[Result] = "W") + 0
Draws = CALCULATE(COUNTROWS(TeamMatch), TeamMatch[Result] = "D") + 0
Losses = CALCULATE(COUNTROWS(TeamMatch), TeamMatch[Result] = "L") + 0
Goals For = SUM(TeamMatch[GF])
Goals Against = SUM(TeamMatch[GA])
Goal Diff = [Goals For] - [Goals Against]
Win % = DIVIDE([Wins], [Matches])
Points = [Wins] * 3 + [Draws]
Avg Possession = AVERAGE(TeamMatch[possession_pct])
xG For = SUM(TeamMatch[xGF])
xG Against = SUM(TeamMatch[xGA])
xG Diff = SUM(TeamMatch[GF]) - SUM(TeamMatch[xGF])
Avg Elo = AVERAGE(teams[elo_rating])
Avg Shots = AVERAGE(TeamMatch[total_shots])
Avg Shots on Target = AVERAGE(TeamMatch[shots_on_target])
Avg Corners = AVERAGE(TeamMatch[corners])
```

## Match measures (`matches`)

```dax
Match Count = COUNTROWS(matches)
Total Goals = SUM(matches[total_goals])
Avg Goals per Match = DIVIDE([Total Goals], [Match Count])
All Goals = CALCULATE(COUNTROWS(match_events), match_events[event_type] IN {"Goal", "Own Goal"}) + 0
Match xG = SUM(matches[home_xg]) + SUM(matches[away_xg])
Shootouts = CALCULATE([Match Count], matches[result_type] = "Penalties") + 0
```

## Player measures (`Players`, `match_events`)

```dax
Player Goals = CALCULATE(COUNTROWS(match_events), match_events[event_type] = "Goal") + 0
Player Assists = CALCULATE(COUNTROWS(match_events), match_events[event_type] = "Assist") + 0
Yellow Cards = CALCULATE(COUNTROWS(match_events), match_events[event_type] = "Yellow Card") + 0
Red Cards = CALCULATE(COUNTROWS(match_events), match_events[event_type] = "Red Card") + 0
Goal Contributions = [Player Goals] + [Player Assists]
Total Cards = [Yellow Cards] + [Red Cards]
Cards per Match = DIVIDE([Total Cards], [Match Count])
Player Count = DISTINCTCOUNT(Players[player_id])
Minutes Played = SUM(Players[minutes_played])
Appearances = SUM(Players[matches_played])
Minutes per Goal = DIVIDE([Minutes Played], [Player Goals])
Market Value = SUM(Players[market_value_eur])
Clean Sheets = SUM(Players[clean_sheets])
Total Saves = SUM(Players[saves])
Goals Conceded = SUM(Players[goals_conceded])

POTM Awards =
CALCULATE(
    COUNTROWS(matches),
    TREATAS(VALUES(Players[player_id]), matches[player_of_the_match_id])
)
```

## Power Query: key transformations

`TeamMatch` result column, with a manual fix for match 96 (no shootout recorded in the source):

```m
if [GF] > [GA] then "W"
else if [GF] < [GA] then "L"
else if [match_id] = 96 then (if [team_id] = 8 then "W" else "L")
else if [pen_for] = null then "D"
else if [pen_for] > [pen_against] then "W"
else "L"
```

`Minute Bucket` on `match_events`:

```m
if [minute] <= 15 then "1) 0-15"
else if [minute] <= 30 then "2) 16-30"
else if [minute] <= 45 then "3) 31-45"
else if [minute] <= 60 then "4) 46-60"
else if [minute] <= 75 then "5) 61-75"
else if [minute] <= 90 then "6) 76-90"
else "7) 90+"
```
