# Data quality notes

Five Excel workbooks, four of which had to be joined to each other before anything could be charted. What we found and how we handled it.

## The rule

No row was deleted from any source table. Every correction is one of two things:

1. **A derived column.** The original column stays as it arrived, and a new one carries the cleaned value (`Country (Valid)`, `Event Type Label`, the `*_real` rating columns, `distance_band`, `Airline Age Band`, `Founding Decade`, `Years Active Band`).
2. **An exclusion inside a measure.** Where a row cannot be counted, the measure filters it out instead of the row disappearing from the table.

The reason: the report has to reconcile with the source files. A deleted row makes every total drift, and nobody can tell afterwards whether the difference is a mistake or a cleaning decision. With the rule above, the row count never moves and the QA page can compare every total against the source.

## What was wrong

| Trap | Handling |
|---|---|
| Reviews that matched no airline in the airlines table | Kept, with a `match_type` column marking how each review was matched. Review measures filter to matched reviews, and a coverage card shows how much of the review set that is. |
| Missing values in the rating columns | The `*_real` columns carry the numeric value only when it exists; averages use `AVERAGE` over the real column so blanks are skipped rather than counted as zero. |
| Broken text encoding in airline names (`Star PerÃ©` for `Star Perú`) | Repaired in a derived column, with the original name left in place. |
| Dates written in three different formats across the files | Normalised into one date dimension, with the review year and month parsed from the raw text. |
| Airline start and end years missing or inconsistent | `Founding Decade` and `Years Active Band` group the missing cases instead of dropping them, so the lifecycle page shows "missing" as its own band. |
| Airline status disagreeing with the accident and route data | Kept as reported; the lifecycle measures count started and ended airlines separately from the status flag. |
| Route endpoints with no matching airport record | Kept in `Fact_Routes`; airport-level measures use the airport dimension, so unmatched routes still count at network level. |
| Reviews with a rating but no written text | Kept. Text measures (word cloud, key influencers) use the rows that have text; score measures use every rated row. |

## Where to check it

- Page 17, **Data Quality and Documentation**, lists the traps, the decision taken for each, and what each one affected.
- Page 20, **QA**, runs the checks and shows the difference between report totals and source totals, with a pass or fail per check.
- The `Data_Decisions` and `QA_Checks` tables in the model hold the same information as data, so the documentation sits next to the numbers it explains.
