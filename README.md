# FIFA World Cup 2026 Analytics Dashboard (Power BI)
 
An interactive 5-page Power BI report analysing the FIFA World Cup 2026: **104 matches, 308 goals, 48 teams**. It covers team, player and match analytics and finishes with a tournament insights page.
 
> Built by **Habeeb** | [LinkedIn](ADD-YOUR-LINKEDIN-URL) | Tools: Power BI, Power Query, DAX
 
![Tournament Overview](images/01_overview.png)
 
## Dashboard pages
 
| Page | What it shows |
|---|---|
| **1. Tournament Overview** | KPI cards, match results table with colour-coded results, top teams by goals and wins, goals per day, stage and host-country slicers |
| **2. Team Performance** | Group standings, goals for vs against, xG vs actual goals, possession vs win %, Elo rating vs wins, win % by confederation |
| **3. Player Performance** | Top scorers and assists, goal contribution table, Player of the Match leaders, goalkeeper stats, market value vs goals |
| **4. Match Analytics** | Goals by minute, result types, home/draw/away split, biggest wins, winners vs losers (shots, corners), xG vs goals per match |
| **5. Insights** | Champions Spain, individual award winners and key findings |
 
Screenshots of every page are in the [`images/`](images) folder.
 
## Key findings
 
- **308 goals in 104 matches**, an average of 2.96 per match.
- **Goals come late:** 78 goals (about 25%) were scored between the 76th and 90th minute, the most of any period.
- **Winners out-shoot losers:** 14.7 shots per match against 9.5, and 6.0 shots on target against 2.8.
- **Golden Boot:** Mbappé scored 10 goals (4 assists); Messi 8; Bellingham 7. Olise led the assists with 8.
- **Biggest win:** Germany 7-1 Curacao. **Highest-scoring match:** France 4-6 England (10 goals).
- **Home sides won 48% of matches** (50 home wins, 24 draws, 30 away wins).
- **3 penalty shootouts**, all in the Round of 32.
 
## Data
 
15 CSV files were provided. 11 were loaded into the model:
 
`matches`, `matches_detailed`, `match_events`, `match_team_stats`, `player_stats`, `squads_and_players`, `teams`, `venues`, `referees`, `tournament_stages`, `match_lineups` (optional)
 
The three `match_prediction_*` files (features, X, targets y) were not used. They are machine-learning inputs that duplicate `matches`.
 
> **Data source:** ADD-THE-SOURCE-LINK-HERE. The CSV files are not included in this repository unless the source licence allows redistribution.
 
## Data model
 
- **`TeamMatch`**: built in Power Query by appending the home and away views of `matches`, giving **one row per team per match** (208 rows). This made wins, goals for/against, xG and points straightforward to calculate for each team.
- Team match statistics (possession, shots, corners, fouls, saves) were merged into `TeamMatch` on `match_id` + `team_id`.
- **`Players`**: `player_stats` merged with `squads_and_players` on `player_id` (1,248 players), with a short `Display Name` and the team name added.
- **`match_events`** has a `Minute Bucket` column (0-15, 16-30, 31-45, 46-60, 61-75, 76-90, 90+).
- One-to-many relationships connect `teams`, `matches`, `tournament_stages`, `venues`, `referees`, `TeamMatch`, `Players` and `match_events`.
 
## DAX measures
 
The main measures are listed in [`dax_measures.md`](dax_measures.md): Matches, Wins, Draws, Losses, Goals For/Against, Goal Difference, Points, Win %, Avg Possession, xG Diff, Player Goals/Assists, Goal Contributions, Minutes per Goal, POTM Awards and more.
 
## Data quality issues found and handled
 
| Issue | How it was handled |
|---|---|
| Match 96 (Switzerland v Colombia, Round of 16, 0-0) has no shootout score | Result set manually to a Switzerland win, since they played the quarter-final |
| Teams with zero wins returned blank instead of 0 and disappeared from scatter charts | Added `+ 0` to the Wins, Draws and Losses measures |
| Several player names are malformed (for example `GUIMARAESBruno Bruno`) | Corrected the ones on the top charts with Replace Values |
| 7 players are named only "Mc" (truncated in the source) | Left unchanged and noted; they have 1 goal combined |
| Player appearance counts are undercounted for some Spain players | Used official figures in text and a footnote on the goalkeeper table |
| `shots`, `shots_on_target`, `average_rating` empty in `player_stats` | Dropped the columns |
| Possession does not always add up to 100% per match in the source | Reported as-is, not used for fine comparisons |
 
## How to open the report
 
1. Download `FIFA_World_Cup_2026.pbix` from this repository.
2. Open it in **Power BI Desktop** (free).
3. If prompted, update the CSV file paths under **Transform data → Data source settings**.
 
## Credits
 
- Player and team photos on the Insights page: ADD-PHOTOGRAPHER-CREDITS (for example Wikimedia Commons, with licence).
- Award winners and award names are from the official FIFA World Cup 2026 awards.
- This is a learning project and is not affiliated with FIFA.
 
