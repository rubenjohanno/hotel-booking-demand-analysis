# Hotel Booking Demand Analysis & Dashboard

An interactive business intelligence dashboard developed with **Google Looker Studio** to analyze hotel booking performance, seasonality, hotel comparisons, customer segments, and distribution channels.

## Project Overview

This project explores the Hotel Booking Demand dataset, covering City Hotel and Resort Hotel bookings in Portugal from July 2015 to August 2017.

The objective is to transform booking records into structured performance metrics and interactive visualizations through data validation, KPI development, comparative analysis, and dashboard reporting.

## Interactive Dashboard

[**View the Interactive Dashboard**](https://datastudio.google.com/reporting/244196e5-69d4-4e52-8177-0256ba6f319c/page/TlJ0C)

The dashboard contains three pages:

1. **Executive Summary** — Overview of booking performance and key KPIs.
2. **Seasonality & Hotel Comparison** — Monthly performance patterns and comparisons between City Hotel and Resort Hotel.
3. **Segments & Channels** — Booking distribution across market segments, distribution channels, guest countries, customer types, and lead-time categories.

## Dashboard Preview

### Page 1 — Executive Summary

![Executive Summary](dashboard/executive-summary.png)

### Page 2 — Seasonality & Hotel Comparison

![Seasonality & Hotel Comparison](dashboard/seasonality-hotel-comparison.png)

### Page 3 — Segments & Channels

![Segments & Channels](dashboard/segments-channels.png)

## Dataset

- **Dataset:** Hotel Booking Demand
- **Original Research:** Antonio, N., de Almeida, A., & Nunes, L. (2019)
- **Publication:** Data in Brief, Volume 22, Pages 41–49
- **DOI:** [10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126)
- **TidyTuesday Dataset:** [February 11, 2020](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11)
- **Coverage:** July 2015 – August 2017
- **Records:** 119,390 rows
- **Attributes:** 32 columns
- **Hotel Types:** City Hotel and Resort Hotel
- **Geographical Scope:** Portugal

The raw CSV is not included in this repository. It can be accessed through the TidyTuesday dataset source linked above.

## Tools & Technologies

- **Google Looker Studio** — Dashboard development, calculated fields, KPI visualization, and interactive reporting.
- **Microsoft Excel** — Data validation, metric reconciliation, and analytical checks.

## Analytical Scope

- Booking performance and realization status
- Weighted Average Daily Rate (ADR)
- Estimated Booking Value
- Average Length of Stay (LOS)
- Booking lead time
- Monthly booking patterns
- City Hotel vs. Resort Hotel comparison
- Market segment and distribution channel analysis
- Guest country and customer type distribution

## Key Metrics

| Metric | Definition |
| --- | --- |
| Total Bookings | All booking records: 119,390 |
| Realized Bookings | Bookings with `is_canceled = 0`: 75,166, including 680 bookings with zero nights |
| Non-Realized Bookings (%) | `is_canceled = 1`: 44,224 / 119,390 = 37.04%. Includes 43,017 Canceled and 1,207 No-Show bookings; this is not a cancellation-only rate |
| Weighted ADR | Sum of `ADR × total nights` divided by total valid nights, for valid stays only (73,419 bookings) |
| Estimated Booking Value | Sum of `ADR × total nights` for valid stays. This is an estimate, not actual revenue. No currency is shown because the dataset does not specify the currency |
| Average LOS | Total nights from realized bookings with `total_nights > 0`, divided by the number of those bookings (74,486 bookings) |
| Median Lead Time | Median lead time across all bookings, measured in days |

## Data Handling & Limitations

- The primary dataset retains all 119,390 original records.
- There are 31,994 additional rows identical across all 32 columns (26.80% of the dataset). The dataset does not provide a booking ID, so identical rows cannot be confirmed as duplicate bookings. No rows were removed from the primary dataset.
- Valid stay metrics use records satisfying `is_canceled = 0`, `adr > 0`, and `total_nights > 0`.
- Average LOS uses realized bookings with `total_nights > 0`, including records with `ADR ≤ 0`. Its population therefore differs from the valid-stay population used for Weighted ADR and Estimated Booking Value.
- Occupancy Rate and RevPAR are not calculated because room-capacity data is unavailable.
- The dataset covers 26 months: July–December 2015, all of 2016, and January–August 2017. 2016 is the only complete calendar year; the monthly seasonality heatmap therefore focuses on 2016.
- Guest Country represents the guest's country of origin, not the hotel's location.
- Number and month display formats in the dashboard follow the Looker Studio locale settings.

## Data Source & Attribution

The dataset originates from the research published by:

Antonio, N., de Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49. [https://doi.org/10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126)

The dataset was accessed through the [TidyTuesday project (February 11, 2020)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).

The source publication is open access under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Attribution to the original authors and source is retained.

**Changes made:** Derived analytical fields and calculated metrics were added for dashboard reporting and analysis. The original dataset values were not modified, and no original records were removed from the primary dataset.

This project is an independent portfolio project and is not affiliated with or endorsed by the original dataset authors.

## Project Objective

This project demonstrates practical skills in data validation, analytical metric development, data reconciliation, business intelligence, and interactive dashboard reporting.