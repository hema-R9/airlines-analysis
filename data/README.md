# Source data

The five source workbooks are course material and are not committed here. They live in the project's `Data Source` folder next to the report.

What they contain:

| Workbook | Grain |
|---|---|
| Airlines | one row per airline: name, country, status, start and end year |
| Routes | one row per route: origin and destination airport, distance |
| Passenger reviews | one row per review: airline, cabin class, traveller type, ten rating columns, review text |
| Safety events | one row per accident or incident: airline, aircraft type, event type, fatalities, year |
| Lookup workbook | airport and aircraft reference data used to build the two dimensions |

Row counts as loaded into the report: 12,188 airlines, 59,627 routes, 20,815 reviews, 919 safety events.

To rebuild the report on another machine, put the workbooks back in the same folder names and refresh the Power Query sources. The cleaning steps are in the queries, not in the files, so nothing has to be re-done by hand.
