# SPEC: Unusual landings in summary.txt

Status: IMPLEMENTED

## 1. Reader
The Head of Programme at the NGO. They open summary.txt and never
see the terminal. They use unusual landings to decide which landing
sites to follow up with (record catch or data-entry error).

## 2. Decision
Yes. Unusual landings go into summary.txt, because the reader only
sees the file, not the screen.

## 3. Format
- A new section, placed LAST in the file, after CHECKS.
- Separated from CHECKS by one blank line, like the other sections. [M]
- Header: UNUSUAL LANDINGS (>60 kg)
- The number in the header is the threshold actually used, so the
  header and the rule can never disagree. [M]
- One line per unusual landing (row), not per site or per day. [M]
- Line format, no spaces: date|landing_site|weight kg
- Weight is the raw value from the CSV (69, not 69.0). [M]
- Landings appear in file order.
- Rule: a landing is unusual if weight > threshold (strictly
  greater). Exactly 60 is NOT unusual.

## 4. Expected lines (landings.csv, threshold 60)
The file must end with:

    UNUSUAL LANDINGS (>60 kg)
    22.09.2026|malindi|69 kg
    24.09.2026|kikadini|90.5 kg
    28.09.2026|kilindi|300 kg
    29.09.2026|kiongwe|82 kg

## 5. Edge case: zero unusual landings
The header still appears, with the line None under it:

    UNUSUAL LANDINGS (>400 kg)
    None

## 6. Acceptance tests
a) Normal case: run main.py, then `cat summary.txt`. Copy-paste the
   output and compare it line by line with section 4. Every line
   must match exactly.
b) Edge case: temporarily change the threshold to 400 (any value of
   300 or more gives zero). Run, then `cat summary.txt`. The ending
   must match section 5. Revert to 60. NEVER commit the test value. [M]
c) Regression: everything above the new section (species, sites,
   checks) is unchanged from the current summary.txt. [M]

## Notebook version (catch_summary.ipynb)

Same input (landings.csv), same validation rule and same THRESHOLD as
main.py. Output: notebook_summary.txt (not tracked by Git).

Intended differences from main.py:
- A landing site whose weights are ALL invalid is listed as `nan kg`
  (unknown), not 0 and not hidden. In landings.csv: mshembe.
  Reason: the landing happened; only its weight is unknown.
- Species and site totals are listed alphabetically
  (main.py: order of first appearance in the file).
- Weights in UNUSUAL LANDINGS are shown as decimals: `69.0 kg`
  (main.py: `69 kg`).

Tests:
- Matches the answer key, except the three differences above.
- THRESHOLD = 300 → UNUSUAL LANDINGS shows `None`.
- Cross-check: species sum = site sum = 677.5.

## catch_trends.ipynb — catch trends over time (Project 3)

**Reader:** Head of Programme.
**Question:** How did catch change month by month in 2026, per species,
and how far can the numbers be trusted?

**Input:** landings_2026_full_year.xlsx (sheet "landings", 300 rows,
columns date, landing_site, species, weight_kg). Made-up practice data.

**Cleaning decisions**
- Species: strip spaces, lower case; misspellings and English names
  mapped with SPECIES_FIXES (e.g. sardines → dagaa, tuna fish → tuna).
- Landing sites: strip spaces, capitalise; misspellings mapped with SITE_FIXES.
- Weights: remove " kg", comma decimals → dot, then to number.
  Values above MAX_KG (1000) are treated as grams and divided by 1000.
  Negative weights are made positive. Text or empty → unknown (NaN);
  the row is kept.
- Dates: year 2062 → 2026; four date formats read; dates more than
  MAX_GAP_DAYS (30) from BOTH neighbours are re-read as month.day.year;
  impossible dates take the previous row's date if it is in the same month.
- Duplicate rows are dropped after cleaning.
- Every changed value is logged in the "note" column.

**Outputs**
- Total kg per month; landings per month; average kg per landing
  (unknown weights skipped, not counted as 0).
- Species × month table (12 × 8). No landings → 0. Landings with
  unknown weight → NaN (shown as a gap on the chart, not as zero).
- Charts: one combined line chart + one panel per species
  (catch_by_species.png, not tracked in Git).

**Acceptance checks**
- 294 rows after cleaning · 6 duplicates dropped · 9 unknown weights ·
  0 negative · 0 above MAX_KG · 0 missing dates · only 2026.
- Grand total = 41101.5 kg (rounded to 1 decimal).
- Species table rows sum to the monthly totals (rounded) → True.
- July changu = 0.0 (true zero); April ngisi and July tasi = NaN.