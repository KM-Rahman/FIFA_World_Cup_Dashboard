# FIFA World Cup Dashboard (1930–2022)

A two-page interactive Microsoft Excel dashboard exploring FIFA World Cup tournament history and team-level performance from 1930 to 2022.

## Project Overview

The workbook presents historical World Cup information through two connected dashboard pages:

- **Dashboard Page 1 — Overall World Cup Analysis:** tournament-level indicators, winners, audience and attendance figures, goals, matches, participating teams, award holders, and disciplinary-card totals.
- **Dashboard Page 2 — Team-Level Analysis:** team selection and comparison of goals for, goals against, points, wins, losses, and draws.

Two football-shaped navigation buttons appear at the top-left of both dashboard pages:
- **Green football:** navigates to Dashboard Page 1.
- **Red football:** navigates to Dashboard Page 2.

These football icons are functional page-navigation controls. The football-player image on Page 2 is static decorative artwork; it does not change with the selected team.

## Dashboard Preview

### Dashboard Page 1 — Overall World Cup Analysis

![FIFA World Cup Dashboard Page 1](screenshots/FIFA_WC_Dashboard_Page_1.png)

### Dashboard Page 2 — Team-Level Analysis

![FIFA World Cup Dashboard Page 2](screenshots/FIFA_WC_Dashboard_Page_2.png)

## Dashboard Features

### Page 1: Overall Tournament Analysis

The first page includes:
- Total Audience
- Maximum Audience in a Single Match
- Total Goals in the World Cup
- Matches Played vs Goals comparison
- World Cup winners
- Golden Ball, Golden Boot, and Golden Gloves award-holder displays
- Yellow Card and Red Card totals
- Number of World Cups
- Number of participating teams
- World Cup tournament logos

### Page 2: Team-Level Analysis

The second page includes:
- Team selection panel
- Goals For vs Goals Against comparison
- Total Points
- Wins, Losses, and Draws
- Treemap of goals scored by teams
- Team performance comparison bars

The supplied screenshot shows Colombia selected, with 32 goals for, 30 goals against, 9 wins, 10 losses, 3 draws, and 30 points.

## Workbook Structure

The Excel workbook contains seven worksheets:

| Worksheet | Purpose |
|---|---|
| `WC Database - Year` | Tournament-level historical records |
| `WC Database - Team` | Aggregated team performance records |
| `ClipArts` | Decorative images and visual assets |
| `Pivot Tables-1` | Supporting tournament-level PivotTable summaries |
| `Pivot Tables-2` | Supporting team-level PivotTables and charts |
| `Dashboard Page-1` | Overall World Cup dashboard |
| `Dashboard Page-2` | Team-specific dashboard |

## Source Data

The project owner identifies the data source as Internet-based. A specific source website or URL was not supplied with the workbook, so this repository does not attribute the dataset to a particular website.

### WC Database - Year

The tournament-level worksheet includes fields such as:

- Date
- Host Country
- Winner
- Teams
- Matches Played
- Goals Scored
- Top Scorer
- Top Scorer Name
- Total attendance
- Highest attendances in a match
- Highest attendances Venue
- Yellow Card
- Red Card
- Golden Ball
- Golden Gloves

### WC Database - Team

The team-level worksheet includes:

- Team
- Goals For
- Goals Against
- Win
- Draw
- Loss
- Points

## Dataset Snapshot

The following totals are calculated from the supplied `WC Database - Year` worksheet.

| Measure | Workbook-derived value |
|---|---:|
| World Cup editions | 22 |
| Teams participated (sum of Teams field) | 489 |
| Matches played (sum) | 962 |
| Goals scored (sum) | 2,720 |
| Total attendance (sum) | 43,936,730 |
| Yellow cards (sum) | 2,576 |
| Red cards (sum) | 157 |
| Sum of `Highest attendances in a match` field | 1,850,547 |
| Maximum individual value in that field | 173,850 |

The Team worksheet contains 82 team records. Its `Goals For` column sums to 2,689, while the Year worksheet's `Goals Scored` column sums to 2,720. This difference is retained and disclosed rather than silently reconciled.

### Important Metric Interpretation

The dashboard displays **1,850.55 Thousand** for “Max Audience in a Single Match.” In the Year worksheet, the sum of the 22 `Highest attendances in a match` values is 1,850,547. The largest individual value in that field is 173,850.

Therefore, the displayed 1,850.55-thousand figure corresponds to a **sum aggregation across the tournament records**, not one individual match's attendance. This distinction is also explained in the case study PDF.

## Excel Features and Techniques

The workbook visibly uses:
- Excel Tables for the source data
- PivotTables for tournament-level and team-level summaries
- PivotCharts for team comparisons
- A team-selection slicer
- Two dashboard pages connected by football-shaped navigation buttons
- Separate worksheets for source data, supporting analysis, visual assets, and dashboard presentation

## Repository Contents

```text
FIFA_World_Cup_Dashboard/
├── README.md
├── Dashboard/
│   └── FIFA_World_Cup_Dashboard.xlsx
├── Case_Study/
│   └── FIFA_World_Cup_Dashboard_Case_Study.pdf
└── screenshots/
    ├── FIFA_WC_Dashboard_Page_1.png
    ├── FIFA_WC_Dashboard_Page_2.png
    ├── WC_Database_Year.png
    ├── WC_Database_Team.png
    ├── Pivot_Tables_1.png
    └── Pivot_Tables_2.png
```

## Case Study Report

The accompanying PDF documents the dashboard pages, workbook structure, supporting PivotTables, workbook-derived figures, and important interpretation notes.

[View the FIFA World Cup Dashboard Case Study PDF](Case_Study/FIFA_World_Cup_Dashboard_Case_Study.pdf)

## How to Use

1. Download `Dashboard/FIFA_World_Cup_Dashboard.xlsx`.
2. Open it in a desktop version of Microsoft Excel.
3. Use the green and red football navigation buttons to switch between the two dashboard pages.
4. On Dashboard Page 2, use the team-selection control to explore team-level performance.
5. Use the supporting worksheets to inspect source data and PivotTable analysis.

For the best experience, use a desktop Excel version that supports the workbook's PivotTables, PivotCharts, slicers, and navigation controls.

## Notes and Limitations

- The source data is described by the project owner as Internet-based; no exact source URL was provided.
- The workbook's Year and Team worksheets have different aggregate goal totals (2,720 vs 2,689). The discrepancy is disclosed, not corrected.
- The Page 1 “Max Audience in a Single Match” displayed figure is a sum of the `Highest attendances in a match` field, not the maximum individual match attendance.
- The Page 2 player image is decorative and static, not dynamically linked to the selected team.
- The workbook is included in its original `.xlsx` format. Avoid re-saving it through tools that may not preserve Excel PivotTables, slicers, or related workbook features.

## Author

**Kazi Mahfujur Rahman**
