# College-town home sales report

A responsive, browser-based publication exploring home-sale prices, market timing, property taxes, monthly sales, and campus proximity across 18 cities and 11 campus areas. The site is plain HTML, CSS, and JavaScript; GitHub Pages serves it directly from the repository root. Inter and JetBrains Mono are loaded from Google Fonts, with system-font fallbacks.

## Explore the data

The **Explore the Data** section filters valid-price sales by campus, city, sale year, exact bedroom count, price, living area, distance, year built, and reported garage/basement/fireplace features. Its KPIs, campus price chart, city-coordinate map, side-by-side comparison, and sortable, paginated listing table respond to the active filters. Clicking a city on the map selects it in the Explorer.

Garage, basement, and fireplace filters distinguish **Unknown** (a blank source value) from **No**. The dual-handle range control stays synchronized with its numeric bounds. Explorer filter, comparison, table-sort, page, and theme state are encoded in the URL query string for sharing. The map uses city median coordinates computed from the dataset; it does not depend on external map tiles.

The light/dark toggle changes page, form, map, and chart styling. Q1–Q6 remain independent of Explorer filters, and Q7–Q10 retain their own question-specific controls.

## Questions

The report contains ten numbered questions, plus the interactive Explorer, Insights, and Data & Methods:

- **Q1–Q6** show fixed comparisons calculated from the full dataset, independent of explorer controls: city medians, mean/median gaps, mean-price rank changes, 2024–2025 campus-area median-price changes, campus-area days on market, and aggregate property-tax burden.
- **Q7–Q10** update when you change bedroom, price, city, year, or campus selections: city prices by exact bedroom count, days on market by price range, monthly sales by city and year, and campus distance by budget and minimum bedrooms.

Charts include horizontal bar comparisons, connected rank dots, a slope chart, a monthly line chart, and a sale-level scatter plot. Chart marks use formatted values, contextual tooltips, and winner or selected-place highlights; chart rows and selected SVG points also support keyboard focus. Loading and zero-result states are announced to assistive technology.

## Insights

P1 compares the full recorded-price distribution with the valid-price scope and calculates the resulting median, mean, and city mean-rank changes from the CSV at page load. P2 explains a review workflow for AI-assisted analysis: ground the request in the data dictionary, check formulas and edge cases, and verify the resulting page before publishing.

## Calculation rules

- Unless a question explicitly says otherwise, a valid sale price is from **$10,000 to $5,000,000 inclusive**.
- Every CSV row is a sale. Rows are never deduplicated by street address; `listing_id` identifies a row.
- A city is grouped by both `city` and `state`. A campus area is grouped by `university`.
- Days on market is the calendar-day difference `contract_date - list_date`, calculated only when both dates are present. Missing dates are excluded, not treated as zero.
- Sale year and month come from `sale_date`. Q9 explicitly includes all rows with a sale date, regardless of price.
- Q2 and the all-row side of Q3 explicitly use every row with no price rule. Q3 ranks city means from highest to lowest, using competition ranks for ties.
- Q6 includes valid-price sales whose `tax_annual_amount` is greater than zero and less than 10% of `sale_price`; its ratio uses the tax and sale-price sums from those same rows.
- Means are displayed to cents. Medians retain half-dollar values when present.

The source contains implausible sale prices, missing listing/contract dates, and non-unique street addresses. Results follow the scopes shown with each question; reported values have not been independently verified against county records. See [`docs/data_description_sheet.md`](docs/data_description_sheet.md) for the full field descriptions and data notes.

In the Explorer, blank living-area and year-built values are included when the range is left at its full dataset extent and excluded when narrowed. Missing listing or contract dates do not contribute a days-on-market value.

## Data and publishing

The page reads [`data/college_town_home_sales.csv`](data/college_town_home_sales.csv) using a relative path and calculates its results in the browser. Serve the repository over HTTP or use its GitHub Pages site; opening the HTML directly as a local file may prevent the browser from loading the CSV. The existing Pages workflow publishes the repository files as-is when `main` is updated.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
