# Catch Log Summariser

## What it does
Reads a fish landings log, skips rows with invalid weights, totals the catch
by species and by landing site, checks its own results, writes a summary file,
and flags unusually heavy landings.

## Input
A CSV file named `landings.csv` in the project folder, with these columns:
`date`, `species`, `landing_site`, `weight_kg`.
Tested on a 10-row sample and a 150-row real dataset.

## How to run
From the project folder, with the virtual environment active:

    python main.py

## Output
On screen:
- Total weight by species and by landing site
- Row counts (total, good, skipped) and both checks
- Rows flagged as outliers (date | site | weight)

In `summary.txt` (overwritten on each run):
- Totals by species and by site
- Row counts and check results
- Unusual landings (weight > `THRESHOLD`), one line per landing as date|site|weight kg, or `None` if there are none.

## Checks
- **Row check:** good rows + skipped rows = total rows, so no row is lost.
- **Cross-check:** species total = site total, so no weight is lost or
  double-counted between the two groupings.

## Rules and assumptions
- A row is **bad** if `weight_kg` cannot be converted to a number (for
  example, blank or text). Bad rows are skipped and counted, not totalled.
- A row is an **outlier** if its weight is greater than `THRESHOLD`. The 60 kg
  threshold is arbitrary and set in the code at `THRESHOLD = 60`.
- A row of exactly 60 kg is **not** flagged (the rule is strictly greater than).

## Known limits
- File name is assigned at the beginning, threshold is fixed in the code.
- One threshold is used for every species.
- Blank species or landing site values are not checked.
- Negative weights are accepted.
- Totals can show float noise (e.g. 371.0000003 on larger datasets).

## Notebook version

The same analysis rebuilt with pandas in a Jupyter notebook.

To run:
1. In the project folder, with the virtual environment active: `jupyter lab`
2. Open `catch_summary.ipynb`
3. Kernel → Restart Kernel and Run All Cells

Writes `notebook_summary.txt` to the project folder.
Requires pandas and jupyterlab installed in `.venv`.
Differences from main.py's output are listed in SPEC.md.

## catch_trends.ipynb — catch trends over time

Reads landings_2026_full_year.xlsx, cleans it (rules in SPEC.md),
totals catch per month and per species, and draws the charts.
Run: `jupyter lab` → open catch_trends.ipynb → Restart Kernel and Run All.
The chart is saved as catch_by_species.png (ignored by Git).

### Findings (made-up practice data, 2026)
Total recorded catch was 41,101.5 kg from 294 landings. Catch peaked in
November (5,474.7 kg) and December (4,984.2 kg) and was lowest in July
(1,544.2 kg). October had the most landings (33), but November had the
most catch, so November landings were heavier on average.
Dagaa made up 32.0% of all catch; smaller species have their own chart
panels so dagaa does not flatten them.
Data quality: 6 duplicate rows removed; 9 landings have unknown weight
and are left out of totals, so totals slightly understate the true
catch; 11 rows had a value corrected, logged in the "note" column.
Chart gaps (ngisi in April, tasi in July) mean the weight is unknown, not
zero. Changu in July is a true zero (no landings).
Open question: is the Nov–Dec peak seasonal? Needs more years of data.