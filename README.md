# premier-league-home-performance-dashboard
Premier League Home Performance Dashboard — Power BI:
Interactive Power BI dashboard analyzing home performance across Premier League clubs using match-level results data (2024/25 season).

Project Overview:
This project investigates "home advantage" in the Premier League — which clubs score and concede the most at home, and how their home goal difference compares across the league. The dashboard is built to let a viewer filter by team and immediately see how that team's home output stacks up against the rest of the division.

Key Insights:
Across the season, Premier League clubs scored a combined 575 goals at home, averaging 1.51 goals scored and 1.42 goals conceded per home fixture.
Man City and Liverpool post the strongest home goal difference in the league, each finishing well above +20 at home.
Southampton and Ipswich sit at the opposite end, with a home goal difference below -30 — indicating a significant home disadvantage for newly promoted/struggling sides.
The gap between the top and bottom of the home goal-difference ranking is stark, highlighting how home form alone can separate title contenders from relegation-threatened clubs.

Tools & Techniques:
Power BI Desktop — data modeling, DAX measures, report design
DAX — custom measures including:
Home Goal Difference = SUM(FTHG) - SUM(FTAG)
Slicers — team-level filtering (list-style slicer)
KPI cards for quick top-line stats

Report Structure:
Page 1 — Home Performance Overview
KPI cards: total home goals, average goals scored at home, average goals conceded at home
Total Home Goals by Team (bar chart)
Home Goal Difference by Team — sorted from best to worst home form
Team slicer for interactive filtering

How to Use:
Download the .pbix file and E0.csv
Open the .pbix in Power BI Desktop
Use the HomeTeam slicer to filter all visuals down to a single club
Compare a team's total home goals against its home goal difference to see whether high scoring translates into a strong defensive record as well

Possible Extensions:
Home vs. Away average goals comparison (already modeled via DAX, not yet visualized on this page)
A full league table calculated from match results using FTR (points, wins/draws/losses)
Shot accuracy analysis using HS/HST (shots vs. shots on target)
Disciplinary analysis by referee using card data

About:
Built as part of a data analytics portfolio project while studying at Trinity College Dublin. Yaroslav Vovk
