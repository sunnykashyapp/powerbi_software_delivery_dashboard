# Software Delivery & Quality Dashboard (Power BI)

A 3-page Power BI report that shows whether a software company ships on time, ships with good quality, and what production failures cost. Built for zoomcharts using the dataset provided by the challenge.

![Page 1 - Delivery Timing](screenshots/page1-delivery-timing.png)

## Business questions

1. Do releases ship on or before the planned date, and which teams fall behind?
2. Is testing good enough, and does test automation affect failures and defects?
3. How many production incidents happen, how long do they take to resolve, and what does the downtime cost?

## Dataset

- Source: [https://zoomcharts.com/en/microsoft-power-bi-custom-visuals/challenges/zoomcharts-power-bi-challenge-october-2026?_gl=1*4rgls7*_up*MQ..*_ga*MTEwMTIzNTY3Ni4xNzk2MTE4NDU3*_ga_4XDGB09EGV*czE3OTYxMTg0NTckbzEkZzAkdDE3OTYxMTg0NTckajYwJGwwJGgw]
- 643 releases from January 2024 to December 2025
- 15 teams, 36 products, 6,226 release items
- 7 benchmark targets (for example 90% on-time releases, 5% test failure rate, 2 hours resolution time)

## Data model

Star schema built in Power BI:

- **Fact table:** `FactReleasePerformance` (one row per release)
- **Dimensions:** `DimDate`, `DimProduct`, `DimTeam`, `DimRelease` (Major, Minor, Patch)
- **Lookup tables:** `DowntimeCost` (cost per minute by product), `Benchmarks` (target values), `ReleaseItems`
- 7 relationships, including an inactive relationship on the planned release date

## Report pages

| Page | Focus | What it shows |
|------|-------|---------------|
| 1. Delivery Timing | Are releases on time? | Total, early, on-time and delayed releases, average delay, on-time % gauge against target, on-time % by team and quarter, delay bands, releases by type |
| 2. Testing Quality | Is quality good enough? | Automation rate, test failure rate, production defects per release, defect escape rate, fail rate by product and month, features vs pre-release defects |
| 3. Incidents & Cost | What do failures cost? | Incidents per release, resolution hours, downtime minutes and cost, cost by product, module, team and quarter |

All pages have product, team and year filters and navigation buttons.

![Page 2 - Testing Quality](screenshots/page2-testing-quality.png)
![Page 3 - Incidents and Cost](screenshots/page3-incidents-cost.png)

## Key findings

- **Delivery:** only about 65% of releases shipped on or before the planned date, against a 90% target. The 222 late releases were about 4.1 days late on average, against a 3-day benchmark.
- **Quality:** the test failure rate was 4.1%, inside the 5% target, but about 30% of all defects escaped to production.
- **Automation matters:** releases with 70% automation or less had a 5.4% test failure rate against 3.4% for the others, and 0.41 production incidents per release against 0.30.
- **Cost:** downtime totalled 11,632 minutes, about $2.95M. Two products (Core and BillingPro) made up about 72% of that cost, and one team (Atlas) about 28%.
- **Weakest teams on delivery:** Pulse, Vertex, Orion and Titan had on-time rates between 31% and 47%.

## DAX highlights

The report uses 165 measures. Many of them drive dynamic titles, KPI badges and conditional colours. Three of the analytical ones:

```DAX
Defect Escape Rate =
DIVIDE (
    SUM ( FactReleasePerformance[Production Defects] ),
    SUM ( FactReleasePerformance[Pre-release Defects] )
        + SUM ( FactReleasePerformance[Production Defects] )
)
```
Share of all defects that were only found after release.

```DAX
Resolution Hours Calc =
DIVIDE (
    SUMX (
        FactReleasePerformance,
        FactReleasePerformance[Avg Incident Resolution Hours]
            * FactReleasePerformance[Production Incidents]
    ),
    SUM ( FactReleasePerformance[Production Incidents] )
)
```
A weighted average, so releases with more incidents count for more than releases with one.

```DAX
Total Downtime Cost =
SUMX (
    FactReleasePerformance,
    FactReleasePerformance[Downtime Minutes]
        * LOOKUPVALUE (
            DowntimeCost[Downtime Cost per Minute ($)],
            DowntimeCost[Product ID], FactReleasePerformance[Product ID]
        )
)
```
Looks up each product's cost per minute and multiplies it by that release's downtime.

Other techniques: `RANKX` and `TOPN` for highlighting the worst performers, `ALLSELECTED` for share-of-total, `LOOKUPVALUE` to compare against the benchmark table, and calculated columns for delay days and delay bands.

## Tools

Power BI Desktop, Power Query, DAX

## Files

```
software-delivery-quality-powerbi/
├── README.md
├── software.pbix
├── dashboard.pdf
└── screenshots/
    ├── page1-delivery-timing.png
    ├── page2-testing-quality.png
    └── page3-incidents-cost.png
```

## How to open

1. Download `software.pbix`.
2. Open it in Power BI Desktop (free from Microsoft).
3. If Power BI asks about the data source, point it to the challenge dataset from the link above.

Or just open `dashboard.pdf` to see all pages.

## Notes

- The dataset came with the challenge and was already clean, so most of the work here is data modelling, DAX and dashboard design.
- Walkthrough video: [YOUTUBE LINK, optional]

## Author

Sunny Kashyap | [LinkedIn](LINK) | kashyapsunny0134@gmail.com
