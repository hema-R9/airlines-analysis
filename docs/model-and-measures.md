# Model and measures

## Shape

A star schema, 12 tables and 12 relationships, with four fact tables and five dimensions plus a bridge.

| Table | Role | Key columns |
|---|---|---|
| `Fact_Routes` | one row per route | `origin_iata`, `dest_iata`, `distance_km`, `distance_band`, `origin_city`, `dest_city` |
| `Fact_Reviews` | one row per passenger review | `review_text`, `review_year`, `cabin_class`, `type_of_traveller`, `verified`, `recommended`, `match_type`, and the `*_real` rating columns |
| `Fact_ReviewScores` | unpivoted review scores | `Category Label` and the score value, so every rating dimension sits in one column |
| `Fact_Accidents` | one row per safety event | `event_type`, `Event Type Label`, `fatalities`, `Is Fatal`, `aircraft_type`, `Airline Age Band`, `year` |
| `Dim_Airlines` | airline dimension | `airline`, `airline_id`, `country`, `Country (Valid)`, `status`, `Founding Decade`, `Years Active Band` |
| `Dim_Airport` | airport dimension | `iata`, `city`, `Airport Label` |
| `Dim_Aircraft` | aircraft dimension | `aircraft_code` |
| `Dim_Date` | shared date dimension | `Date`, `Year`, `Month Start` |
| `Dim_Year` | year helper for the 5-year period bands | `Year`, `Period 5Y` |
| `Bridge_Route_Equipment` | route to aircraft bridge | `Checks Passed` |

Seven of the tables are derived: built in Power Query from the five source workbooks rather than loaded straight from them.

## Helper tables

Some questions needed a table rather than a measure:

- `Lens Helper` and `Safety Metric` drive the parameter selections that let one page switch between Network, Reputation and Safety views.
- `Top N Table`, `Min Reviews Table`, `Min Routes Table` hold the thresholds the ranking pages filter on.
- `Network Weight Table`, `Reputation Weight Table`, `Safety Weight Table` hold the weights behind the composite scores on Risk vs Reputation.
- `Route DNA` and `Direction` break routes into segments and directions for the balance measures.
- `Coverage Helper`, `Cutoff Date`, `End Date`, `SparklineData` support coverage cards, as-of filtering and the sparklines in the airline profile.
- `Data_Decisions` and `QA_Checks` hold the data quality documentation and the reconciliation checks as data.

## Measures

239 DAX measures, all in a single `_Measures` table, grouped into 15 display folders. The folders let three people write DAX in parallel: each of us owned a range of folders and the pages that used them, and nothing collided.

The measures fall into five groups:

- **Network:** airlines, routes, airports served, connectivity, airport balance, distance bands, domestic versus international.
- **Reputation:** average rating, rating by category, recommended share, rating movement by year, review counts and coverage.
- **Safety:** accidents, accident rate per 1,000 routes and per 10 airline-years, fatal share, hull loss, fatalities, airline age at event.
- **Composite:** the weighted scores behind the scorecard and the risk versus reputation page.
- **QA and coverage:** row counts, coverage percentages and the difference between report totals and source totals.

[`measure-catalogue.md`](measure-catalogue.md) lists the measures the report pages reference.
