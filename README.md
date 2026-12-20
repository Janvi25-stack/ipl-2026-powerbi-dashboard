# IPL 2026 Tournament Analytics Dashboard

An interactive Power BI dashboard built from ball-by-ball IPL 2026 data.

![Dashboard](final%20.png)

## Demo
[Watch the demo video](https://drive.google.com/file/d/1r3--g36vmV0jQHCPr82MMyYurvkjro-5/view?usp=drive_link)

## Key Questions Answered
- Which teams scored the most runs?
- Who are the top 10 batters and bowlers?
- How do runs vary over by over?
- How are wickets taken (caught, bowled, lbw and so on)?

## Dashboard Features
- **KPI cards:** Total Runs, Total Wickets, Total Matches, Total Extras
- **Charts:** Runs by Team, Runs by Over, Top 10 Batters, Top 10 Bowlers, Wicket Types
- **Slicers:** Teams, Match Details, Players, Innings & Over, Wicket Details
- **Theme:** custom dark-blue and gold design

## Data Preparation (Power Query)
1. Removed three columns that were completely empty (`penalty`, `other_wicket_type`, `other_player_dismissed`)
2. Converted `noballs` from text to a whole number
3. Replaced nulls with 0 in `wides`, `noballs`, `byes` and `legbyes`
4. Split `team_score` (e.g. "7/0") into `Team Runs` and `Team Wickets`
5. Kept nulls in `wicket_type` and `player_dismissed`, since empty means no wicket fell

## DAX Measure
```dax
Total Wickets =
CALCULATE(
    COUNTROWS(ipl_2026_ball_by_ball),
    ipl_2026_ball_by_ball[player_dismissed] <> ""
)
