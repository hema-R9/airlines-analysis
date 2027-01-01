# Airlines Analysis: global airline market in Power BI

Graduation project from the Route data analysis track. One Power BI report over five Excel sources that answers three questions about the global airline market:

- **Network:** who flies where, and how balanced each airline's route network is.
- **Reputation:** what passengers actually say, and which rating drivers move the score.
- **Safety:** where the real risk sits, by event type, hull loss and fatalities.

## What is inside

| | |
|---|---|
| Source files | 5 Excel workbooks |
| Airlines | 12,188 |
| Routes | 59,627 |
| Passenger reviews | 20,815 |
| Safety events | 919 |
| Model | 12 tables, 12 relationships, 7 derived tables |
| Measures | 239 DAX measures in 15 display folders |
| Report | 21 pages, 249 visuals |

The report itself is [`Airlines_Final.pbix`](Airlines_Final.pbix) in the repository root. Open it with Power BI Desktop (64-bit recommended).

## Pages

| # | Page | What it does |
|---|---|---|
| 00 | Home | Entry page with buttons to each section |
| 01 | Executive Summary | The three lenses (Network, Reputation, Safety) side by side |
| 02 | Reviews By Date Summary | Rating movement over time, old versus new airlines |
| 03 | Network Overview | Route counts, connectivity and a decomposition of the network |
| 04 | Country Summary | Market by country, with a scatter of size versus balance |
| 05 | Reviews Analysis | Rating drivers, key influencers, word cloud |
| 06 | Reviews Analysis: Tables | Detail tables behind the review charts (hidden, reached by button) |
| 07 | Reviews Analysis: Influencers | Key influencer breakdown (hidden, reached by button) |
| 08 | Safety Analysis | Events by type and year, with a Sankey of event flow |
| 09 | Airline Scorecard | Scored ranking with drill-through to the airline profile |
| 10 | Airline Profile | Drill-through page: 15 KPIs for one airline (hidden, reached by drill-through) |
| 11 | Airport and Route Explorer | Airport traffic, route distance bands, connectivity |
| 12 | Aircraft and Equipment | Fleet composition by aircraft type |
| 13 | Traveller and Cabin | Cabin class, traveller type and service ratings |
| 14 | Airline Lifecycle | Founding decades, active years, airlines started and ended |
| 15 | Safety Deep Dive | Fatal versus non-fatal events, hull loss, airline age at event |
| 16 | Risk vs Reputation | Safety against reputation, weighted scores |
| 17 | Data Quality and Documentation | What was cleaned and how every number reconciles |
| 18 | Airline Tooltip | Tooltip page for airline visuals |
| 19 | Airport Tooltip | Tooltip page for airport visuals |
| 20 | QA | Automated checks against the source totals |

Full inventory with visual counts: [`docs/report-pages.md`](docs/report-pages.md). The layout frames the pages were designed on are in [`docs/design/`](docs/design/).

## Model

A star schema over four fact tables (`Fact_Routes`, `Fact_Reviews`, `Fact_ReviewScores`, `Fact_Accidents`) and five dimensions (`Dim_Airlines`, `Dim_Airport`, `Dim_Aircraft`, `Dim_Date`, `Dim_Year`), with a route-equipment bridge and a set of helper tables for parameters, top-N tables and weighted scores. All DAX lives in one `_Measures` table, split into 15 display folders so the three of us could build pages in parallel without touching each other's code.

Details: [`docs/model-and-measures.md`](docs/model-and-measures.md) and [`docs/measure-catalogue.md`](docs/measure-catalogue.md).

## Data preparation

The five workbooks did not join cleanly: reviews that pointed at no airline, missing values, broken text encoding (names arriving as `Star PerÃ©`), dates written in three different formats, and duplicates across sources.

The rule we held to: **no row was deleted**. Every correction is either a new column (a derived value) or an exclusion inside a measure, so every control total still matches the source file. The `Data_Decisions` table in the model lists each trap with the decision taken and what it affected, and the `QA_Checks` table on page 20 compares the report totals with the source totals.

Notes: [`docs/data-quality.md`](docs/data-quality.md).

## Decisions

[`docs/decision-log.md`](docs/decision-log.md) records the structural choices and why we made them.

## Repository layout

```
Airlines_Final.pbix     the report
data/                   notes on the source workbooks (the workbooks themselves are not committed)
docs/                   data quality, model, measure catalogue, page inventory, decision log
docs/design/            layout frames used while designing the pages
```

## Credits

Built by a team of three as our graduation project on the Route data analysis track: data preparation and model, the measure library, and the report pages. Thanks to our instructors and mentors at Route for the guidance and the follow-up through the project.
