# Decision log

Structural choices made during the build, with the reason behind each one. The same list is kept as data in the `Data_Decisions` table inside the model, so the documentation travels with the report.

## 1. One report, three lenses

The brief asked for network, reputation and safety in one place. We built one model and one report rather than three, with a lens selector on the executive summary and shared dimensions underneath, so an airline selected on one lens stays selected on the next.

## 2. Star schema instead of one wide table

The five workbooks overlap on airline and airport, but at different grains: routes are origin to destination, reviews are per passenger, accidents are per event. A single wide table would have multiplied rows against each other. Four fact tables sharing `Dim_Airlines`, `Dim_Airport` and `Dim_Date` keeps each grain correct and lets the DAX control the relationship between them.

## 3. No rows deleted during cleaning

Every correction is a derived column or an exclusion inside a measure. Deleting a row makes every total drift away from the source file, and afterwards nobody can tell a cleaning decision from a mistake. The QA page compares report totals with source totals, which only works if the row counts stay put. See [`data-quality.md`](data-quality.md).

## 4. All DAX in one measure table, split by display folder

Three people wrote measures in parallel. One `_Measures` table with 15 display folders, and one owner per folder range, meant no merge conflicts in the model and a predictable place to look for a measure.

## 5. Drill-through and tooltip pages instead of repeating visuals

The airline profile and the two tooltip pages carry the detail. Pages link to them instead of repeating the same twelve cards on every page, which is what kept the report at 21 pages rather than 40.

## 6. Helper pages hidden from the page strip

`Reviews Analysis: Tables` and `Reviews Analysis: Influencers` are marked hidden and reached from buttons on the reviews page. They hold the detail behind the charts without lengthening the page strip a viewer has to walk through.

## 7. Custom visuals only where a native visual cannot do the job

The word cloud, dumbbell, radar, Sankey and key influencers visuals come from AppSource, which means they install per machine and can fail to render on a machine that does not have them. Each of those slots has a native fallback that carries the same message: a top-N bar chart of the review words instead of the word cloud, a clustered bar of old versus new rating instead of the dumbbell. If a custom visual does not render, replace it with the native version rather than leaving an empty box on the page.

## 8. QA as a page, not a spreadsheet

The reconciliation checks live on page 20 and in the `QA_Checks` table, showing the difference between report totals and source totals with a pass or fail per check. A check that lives in the report gets run every time the report opens; one in a separate spreadsheet does not.

## 9. Single `.pbix` as the delivered artifact

Development used the Power BI project folder format (PBIP), which keeps the report definition as text and merges cleanly between machines. What gets handed in and shared is the single `.pbix` file, because that is what opens on a machine with Power BI Desktop and nothing else.
