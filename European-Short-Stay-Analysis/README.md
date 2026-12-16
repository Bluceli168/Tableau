# European Short-Stay Rentals in 2025 | Regional Demand and Seasonality

**Tableau · Excel · Data Validation · Parameter-Driven Rankings · Dashboard Actions · Seasonality Heatmap**

[Explore the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/bluce.li8807/viz/2025Eushort-stayanalysis/Dashboard1)

## Project overview

A short-stay operator planning autumn staffing and marketing needs to know whether the busiest destinations in summer still attract guests towards the end of the year. I analysed Eurostat data on **972.7 million guest nights across 258 European regions** in 2025 to compare annual demand with the October–December market.

- **Regional demand** — Which regions led the full year, and how did their rankings change in Q4?
- **Seasonality** — Which of the ten largest annual markets depended most on a short summer peak?
- **Operational planning** — Where would a year-round staffing plan make sense, and where should operators investigate seasonal capacity?

## Analysis approach

I checked the Excel data at regional level, excluded aggregate and incomplete records, and verified that each region’s 12 monthly figures summed to its annual total. In Tableau, I pivoted the monthly columns into a date field and a guest-night measure. I used regional codes alongside names to distinguish destinations.

I linked three views in one dashboard. A parameter switches the bar ranking between **Full Year** and **Q4-2025**. Selecting a bar filters the monthly trend to that region while preserving the full January–December timeline. The heatmap keeps the annual top ten fixed, so each region’s seasonal pattern remains comparable as the ranking changes.

## Transferable applications

- **Hospitality and transport** — Compare annual traffic with peak months before scheduling staff or adding routes.
- **Retail and logistics** — Identify markets where annual sales rankings understate fourth-quarter fulfilment needs.

## Dashboard

[![Tableau dashboard showing Andalucía’s monthly guest nights, regional rankings and a seasonality heatmap for the ten largest annual markets](https://public.tableau.com/views/2025Eushort-stayanalysis/Dashboard1.png?:showVizHome=no)](https://public.tableau.com/app/profile/bluce.li8807/viz/2025Eushort-stayanalysis/Dashboard1)

**Try it.** Switch to Q4-2025 and select Canarias. Then switch to Full Year and select Jadranska Hrvatska. Compare the two monthly curves with their rows in the heatmap.

## Key findings

**Annual volume alone can mislead a Q4 staffing decision.** Jadranska Hrvatska recorded 8.7 million more guest nights than Canarias over the year. In Q4, Canarias recorded just over five times as many.

| Region | Annual rank | 2025 guest nights | Q4 guest nights | Q4 share of year |
|---|---:|---:|---:|---:|
| Andalucía, Spain | 1 | 50.29m | 9.89m | 19.7% |
| Jadranska Hrvatska, Croatia | 2 | 39.49m | 1.62m | 4.1% |
| Canarias, Spain | 4 | 30.78m | 8.16m | 26.5% |

- **Andalucía** led both rankings. August alone accounted for 7.97 million guest nights, nearly as many as the entire fourth quarter.
- **Canarias** rose from fourth to second in Q4. Its final three months contributed slightly more than a quarter of annual demand.
- **Jadranska Hrvatska** recorded 58.8% of its annual guest nights in July and August alone. The dashboard annotation highlights this concentration.

## Business recommendations

For Q4, prioritise staffing and marketing reviews in Andalucía and Canarias. In Jadranska Hrvatska, plan flexible summer staffing and test off-season promotions on a small scale. Check property availability, occupancy, rates and operating costs before committing budget.

## Design and limitations

The [original Eurostat article](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20260702-1) reports EU growth in Q1 2026 and maps regional demand in Q4 2025. This Makeover Monday analysis focuses on **2025**. Ranked bars make regional volumes easier to compare, and the heatmap shows each month’s share of local annual demand against an equal-month benchmark of 8.33%.

- **Coverage** — The figures cover participating platforms. A guest night counts one guest staying one night, so two guests staying three nights contribute six guest nights. The metric does not measure bookings or revenue.
- **Geography** — The sample includes 14 regions in Norway, Switzerland and Liechtenstein. The combined figure covers the selected European regions and should not be reported as an EU total. Missing observations were excluded rather than assigned zero.
- **Interpretation** — One year shows when demand peaked in 2025. Several years of data would be needed to assess whether the pattern recurs.

## Files and sources

- [Project.twbx](Project.twbx) — Packaged Tableau workbook with its data extract.
- [Source_Data.zip](Source_Data.zip) — Original Excel download and the prepared Excel workbook used in Tableau.
- [Eurostat regional platform tourism data](https://ec.europa.eu/eurostat/databrowser/view/tour_ce_omn12/default/table?lang=en) · [Makeover Monday](https://makeovermonday.co.uk/)

Analysis and dashboard by Bluce Li.
