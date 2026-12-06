---
layout: default
title: "Did Tuition Outrun Inflation? Ten Years of Public University Prices, Scraped and Checked"
description: "A data-centric look at published tuition at 10 US public universities, FY2017–FY2026, against CPI-U."
---

# Did tuition outrun inflation? Ten years of public university prices, scraped and checked

*DATA602 Group 10 — Abhay Nagar, Pranavi Settyvari, Soham Kakad, Prashanth Kothandaraman Kalanidhi · December 2026*

"College keeps getting more expensive" is one of those statements everyone agrees with. Measured in dollars, it's true. But a price that rises 2% a year while everything else rises 3.5% is quietly getting *cheaper*. So we asked a narrower question:

> **How did published undergraduate and graduate tuition at US public universities grow over the last ten fiscal years, by residency and enrollment status, compared with general inflation?**

To answer it, we built our own dataset from official university documents: **1,958 price records, 251 price series, 10 public universities, FY2017–FY2026**, joined to the Bureau of Labor Statistics Consumer Price Index.

## TL;DR

- Measured over the same years, **published tuition grew more slowly than inflation**. For undergraduate prices, average annual growth was **2.48%** against **3.47%** for CPI, a real change of **−0.95% per year**. Graduate prices: **2.15%** vs **3.31%**, or **−1.13% per year**.
- Tuition **kept pace with inflation until FY2021**. Then the 2021–2023 inflation surge pulled CPI ahead, and tuition never caught up.
- **Out-of-state undergraduate prices grew faster** (2.90% a year) than in-state ones (2.21%).
- The averages hide wide differences. Purdue held most rates flat (0.0% a year over six observed years), while some professional programs at Michigan and Wisconsin grew 5–6.5% a year.

## Building the dataset

No ready-made dataset covers program-level tuition at this detail, so we scraped it from the source. Every university publishes prices differently, and that turned out to be the main engineering problem.

| University | Source format | Records |
|---|---|---|
| University of Michigan–Ann Arbor | 10-year history PDF | 940 |
| University of Maryland, College Park | Annual schedule PDFs | 506 |
| Purdue University West Lafayette | Fee summary PDFs (two years each) | 206 |
| University of Wisconsin–Madison | Per-semester schedule PDFs | 112 |
| University of California, Los Angeles | JSON fee API behind a web page | 54 |
| University of Illinois Urbana-Champaign | Registrar HTML tables | 40 |
| University of Minnesota–Twin Cities | Historic tuition PDF | 40 |
| Indiana University Bloomington | Biennial fee PDFs | 20 |
| University of Iowa, Iowa State University | State legislative agency PDF | 20 each |
| BLS CPI-U (CUUR0000SA0) | Official Public Data API | — |

**The pipeline** is a single Colab notebook driven by one config file (`config/sources.json`):

1. **Configure.** Each source lists its document URLs by fiscal year and how to read them. Adding a university is a config change, not new code.
2. **Download politely.** A shared HTTP client caches every document, checks `robots.txt` before each university request, retries failures and waits 1.5 seconds between requests to the same site. BLS's `robots.txt` blocks crawlers, but its Public Data API is published for exactly this kind of scripted use, so it is the one documented exception.
3. **Detect and read.** The pipeline sniffs each response (text PDF, scanned PDF, HTML table, dynamic page, JSON) and routes it to a reader. Two config-driven readers do most of the work: `line_rules` for rate tables in PDFs and `rate_page` for registrar pages.
4. **Build.** Every record lands in one schema: university × fiscal year × level × enrollment × residency × program × rate type. Records are then joined to CPI averaged July–June, to match university fiscal years.

![Rows per university and fiscal year, with documented gaps boxed](assets/coverage-heatmap.png)
*Coverage by university and year. Boxed cells are documented gaps (no document was published or configured), not scraper failures.*

### Things that broke, and what we changed

- **A scanned PDF.** UMD's FY2019 schedule is an image. We found a text copy published by the University System of Maryland.
- **Numbers split by PDF extraction.** The Iowa table came out as `7 ,486`. We joined split digits, but only for the two Iowa sources, because the same rule could merge real values elsewhere.
- **`N/A` in a price column.** At first a Purdue line like `Resident N/A $12,992` was dropped whole, losing the year that did have a price. Now `N/A` keeps its column position.
- **Silent guessing.** When the UIUC reader couldn't find the row for an entering cohort, it fell back to the first row of the table. We made it fail loudly instead. A missing value is better than a wrong one.

## Cleaning without guessing

Our pilot taught us the most important rule of the project. Our first cleaning pass merged full-time and part-time rows that shared a printed rate, and deleted program rows that matched the general rate. Both choices changed the answer. After that, we adopted three rules:

1. **Never impute.** A blank is filled only when the source document itself states the value, and every change is logged.
2. **Flag, don't delete.** Odd records stay in the data with a flag (`rate_shared_ft_pt`, `differential_not_captured`, `qa_flag_yoy_break`, `qa_flag_source_break`).
3. **Exclude only for a logged reason.**

On the final run, 1,971 scraped records became 1,958. We excluded 13: one price printed as $0, and 12 repeated across overlapping UMD documents. We filled 11 blank enrollment values from the source text. Four records with *conflicting* prices for the same observation are kept and flagged rather than resolved by picking one.

Before the file is saved, **24 hard checks** must pass. Among them:

- every scraped record is kept or excluded exactly once;
- prices are unchanged from the scrape;
- real change equals (1 + nominal) / (1 + CPI) − 1 on every row;
- CPI-based values exist only for fiscal years with 12 published months.

That last check matters: BLS never published October 2025 CPI, so FY2026 has no inflation-adjusted values at all.

## What we found

### 1. Tuition tracked inflation until 2021, then fell behind

![Flat-annual tuition index vs CPI-U, FY2017–FY2026](assets/tuition-index-vs-cpi.png)
*Average flat-annual tuition index (each series' first year = 100) vs CPI-U indexed to FY2017. CPI ends at FY2025 because FY2026 is incomplete.*

From FY2017 to FY2021, the average tuition index (about 112) ran slightly *above* CPI (108). Then inflation surged: CPI reached 116 in FY2022 and 131 in FY2025. Tuition kept its usual pace and reached about 120 (undergraduate) and 122 (graduate) by FY2025.

**Read FY2026 with caution.** The tuition lines jump in FY2026, but there is no CPI point to compare against, and the set of series changes that year (Purdue has no FY2026 document). Comparing the FY2026 tuition endpoint with the FY2025 CPI endpoint would compare different years, so we don't.

### 2. Over the same years, real growth was negative

![Nominal vs CPI vs real CAGR by student level](assets/cagr-nominal-cpi-real.png)
*Left: average nominal annual growth by level and residency. Right: nominal, CPI and real annual growth computed over the same years for each series.*

To compare like with like, we computed compound annual growth for each of the 251 series over the years where CPI is complete, then averaged across series. This gives each price equal weight, so Michigan's 94 rows a year don't drown out Iowa's 2.

| Level | Tuition growth / yr | CPI / yr | Real growth / yr |
|---|---|---|---|
| Undergraduate | 2.48% | 3.47% | **−0.95%** |
| Graduate | 2.15% | 3.31% | **−1.13%** |

Out-of-state undergraduate prices grew fastest in nominal terms (2.90% a year vs 2.21% in-state). For graduate programs the pattern reverses slightly (2.24% out-of-state vs 2.45% in-state).

### 3. The average hides very different strategies

![Fastest- and slowest-growing price series](assets/fastest-slowest-series.png)
*Series with at least three observed years, ranked by nominal annual growth.*

Purdue's published rates were flat across the six years we observed. At the other end, professional programs (Michigan's Pharm.D. and M.D., Wisconsin's business master's and undergraduate nursing) grew 5–6.5% a year, above inflation. One UMD online master's program fell 8.4% a year. A single policy-level average would miss all of this.

## What this data can't tell you

- **List price ≠ net price.** Grants, scholarships and discounts aren't included, so this says nothing about what a typical student pays.
- **Ten public flagships, eight in the Midwest.** Results don't generalize to private, community or for-profit colleges.
- **Unequal weight.** Michigan and Maryland make up about three quarters of the records. Record-weighted averages mostly describe them, which is why we compare at the series level.
- **Not every price compares.** Rates are per credit, per semester, per year or per program, and some include mandatory fees. We compare growth rates and indexes, never dollar levels across types.
- **Gaps and breaks.** Purdue (FY2017, 2020, 2021, 2026), UCLA (FY2017) and UW–Madison (FY2021–22) have documented gaps. Iowa State's nonresident series changes basis in FY2026.

## Takeaways for anyone building a dataset like this

1. **The schema is the product.** Defining "one published price" precisely (level × enrollment × residency × program × rate type) is what made ten very different sources comparable.
2. **Fail loudly.** Every silent fallback we found was hiding a wrong number.
3. **Cleaning choices are analysis choices.** Logging and flagging kept our results honest when tidying the table would have changed them.
4. **Compare like with like.** Same series, same years, same inflation window. Our first summary mixed tuition through FY2026 with CPI through FY2025 and looked more dramatic than it should have.

---

*Code, data dictionary and datasheet: [GitHub repository](https://github.com/pranavi-s/DATA602_Fall2026_Group10) (course access). Inflation data: U.S. Bureau of Labor Statistics, CPI-U series CUUR0000SA0. Tuition data: official schedules published by each university and the Iowa Legislative Services Agency. AI disclosure: we used Claude (Anthropic) to help draft and debug pipeline code and to edit this post; all numbers come from our notebook output and were checked against the source documents.*
