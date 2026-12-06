---
layout: default
kicker: "DATA602 · Data-centric analysis"
title: "Did tuition outrun inflation?"
description: "Ten years of published prices at 10 US public universities, scraped from official documents, cleaned without guessing, and compared with CPI."
byline: "Abhay Nagar · Pranavi Settyvari · Soham Kakad · Prashanth Kothandaraman Kalanidhi — Group 10 · December 2026"
footer: "Tuition data: official schedules from each university and the Iowa Legislative Services Agency. Inflation: U.S. Bureau of Labor Statistics, CPI-U (CUUR0000SA0). AI disclosure: we used Claude (Anthropic) to help draft and debug pipeline code and to edit this post; every number comes from our notebook output and was checked against the source documents."
---

<p class="lead">“College keeps getting more expensive” is one of those statements everyone agrees with. In dollars, it’s true. But a price that rises 2% a year while everything else rises 3.5% is quietly getting <em>cheaper</em>. So we asked a narrower question.</p>

<div class="question">How did published undergraduate and graduate tuition at US public universities grow over the last ten fiscal years, by residency and enrollment status, compared with general inflation?</div>

To answer it, we built our own dataset from official university documents and joined it to the Bureau of Labor Statistics Consumer Price Index.

<div class="stats">
  <div class="stat"><div class="num">10</div><div class="label">public universities</div></div>
  <div class="stat"><div class="num">1,958</div><div class="label">published prices</div></div>
  <div class="stat"><div class="num">251</div><div class="label">price series over time</div></div>
  <div class="stat"><div class="num">24</div><div class="label">automatic quality checks, all passed</div></div>
</div>

<div class="tldr">
  <h2>Key findings</h2>
  <ul>
    <li>Over the same years, <strong>tuition grew more slowly than inflation</strong>: undergraduate prices 2.48% a year vs 3.47% for CPI (<strong>−0.95% a year</strong> in real terms); graduate prices 2.15% vs 3.31% (<strong>−1.13%</strong>).</li>
    <li>Tuition <strong>kept pace until FY2021</strong>. The 2021–23 inflation surge pulled CPI ahead and tuition never caught up.</li>
    <li><strong>Out-of-state undergraduate prices grew fastest</strong>: 2.90% a year vs 2.21% in-state.</li>
    <li>Averages hide very different strategies: Purdue held most rates flat, while some professional programs grew 5–6.5% a year.</li>
  </ul>
</div>

## What we found

### 1. Tuition tracked inflation until 2021, then fell behind

<figure>
  <img src="{{ '/assets/tuition-index-vs-cpi.png' | relative_url }}" alt="Line chart: average flat-annual tuition index for undergraduate and graduate prices against CPI-U, FY2017 to FY2026, all starting at 100">
  <figcaption>Average flat-annual tuition index (each series’ first year = 100) against CPI-U indexed to FY2017. CPI stops at FY2025 because FY2026 has only 11 published months.</figcaption>
</figure>

From FY2017 to FY2021 the average tuition index (about 112) ran slightly *above* CPI (108). Then inflation surged: CPI reached 116 in FY2022 and 131 in FY2025, while tuition kept its usual pace and reached about 120 for undergraduates and 122 for graduate programs by FY2025.

<div class="callout"><strong>Read FY2026 with caution.</strong> The tuition lines jump in FY2026, but there is no CPI point to compare against, and the set of price series changes that year (Purdue has no FY2026 document). Comparing the FY2026 tuition endpoint with the FY2025 CPI endpoint would compare different years, so we don’t.</div>

### 2. Over the same years, real growth was negative

<figure>
  <img src="{{ '/assets/cagr-nominal-cpi-real.png' | relative_url }}" alt="Bar charts: nominal growth by level and residency, and nominal vs CPI vs real annual growth by student level">
  <figcaption>Left: average nominal annual growth by level and residency. Right: nominal, CPI and real annual growth, computed for each price series over the same years.</figcaption>
</figure>

To compare like with like, we computed compound annual growth for each of the 251 series over the years where CPI is complete, then averaged across series. This gives every price equal weight, so Michigan’s 94 prices a year don’t drown out Iowa’s two.

<div class="table-wrap" markdown="1">

| Level | Tuition growth / yr | CPI / yr | Real growth / yr |
|---|---|---|---|
| Undergraduate | 2.48% | 3.47% | **−0.95%** |
| Graduate | 2.15% | 3.31% | **−1.13%** |

</div>

Out-of-state undergraduate prices grew fastest in nominal terms (2.90% a year vs 2.21% in-state). For graduate programs the pattern reverses slightly: 2.24% out-of-state vs 2.45% in-state.

### 3. The average hides very different strategies

<figure>
  <img src="{{ '/assets/fastest-slowest-series.png' | relative_url }}" alt="Bar chart of the fastest- and slowest-growing price series by nominal annual growth">
  <figcaption>Price series with at least three observed years, ranked by nominal annual growth.</figcaption>
</figure>

Purdue’s published rates were flat across the six years we observed. At the other end, professional programs such as Michigan’s Pharm.D. and M.D. and Wisconsin’s business master’s and undergraduate nursing grew 5–6.5% a year, well above inflation. One University of Maryland online master’s program fell 8.4% a year. No single average describes all of these.

## How we built the dataset

No ready-made dataset covers program-level tuition at this detail, so we collected it from the source. Every university publishes prices differently, and that turned out to be the main engineering problem.

<div class="table-wrap" markdown="1">

| University | Source format | Records |
|---|---|---|
| University of Michigan–Ann Arbor | 10-year history PDF | 940 |
| University of Maryland, College Park | Annual schedule PDFs | 506 |
| Purdue University West Lafayette | Fee summary PDFs, two years each | 206 |
| University of Wisconsin–Madison | Per-semester schedule PDFs | 112 |
| University of California, Los Angeles | JSON fee API behind a web page | 54 |
| University of Illinois Urbana-Champaign | Registrar HTML tables | 40 |
| University of Minnesota–Twin Cities | Historic tuition PDF | 40 |
| Indiana University Bloomington | Biennial fee PDFs | 20 |
| University of Iowa · Iowa State University | State legislative agency PDF | 20 each |

</div>

The whole pipeline is one Colab notebook driven by a single config file, `config/sources.json`:

<ol class="steps">
  <li><strong>Configure.</strong> Each source lists its document URLs by fiscal year and how to read them, so adding a university is a config change, not new code.</li>
  <li><strong>Download politely.</strong> A shared client caches every document, checks <code>robots.txt</code> before each university request, retries failures and waits 1.5 seconds between requests to the same site. BLS’s official Public Data API is the one documented exception to the crawler rules.</li>
  <li><strong>Detect and read.</strong> Each response is identified (text PDF, scanned PDF, HTML table, dynamic page, JSON) and sent to a reader; two config-driven readers handle rate tables in PDFs and registrar pages.</li>
  <li><strong>Build.</strong> Every record lands in one schema — university × fiscal year × level × enrollment × residency × program × rate type — and is joined to CPI averaged July–June to match university fiscal years.</li>
</ol>

<figure>
  <img src="{{ '/assets/coverage-heatmap.png' | relative_url }}" alt="Heatmap of rows per university and fiscal year with documented gaps boxed in red">
  <figcaption>Coverage by university and year. Boxed cells are documented gaps where no document was published or configured, not scraper failures.</figcaption>
</figure>

### Things that broke, and what we changed

- **A scanned PDF.** UMD’s FY2019 schedule is an image, so we used a text copy published by the University System of Maryland.
- **Numbers split by PDF extraction.** The Iowa table came out as `7 ,486`. We join split digits, but only for the two Iowa sources, because the same rule could merge real values elsewhere.
- **`N/A` in a price column.** A Purdue line such as `Resident N/A $12,992` used to be dropped whole, losing the year that did have a price. Now `N/A` keeps its column position.
- **Silent guessing.** When the UIUC reader couldn’t find an entering cohort’s row, it fell back to the first row of the table. It now fails loudly instead: a missing value is better than a wrong one.

## Cleaning without guessing

Our pilot taught us the most important rule of the project. A first cleaning pass merged full-time and part-time rows that shared a printed rate and deleted program rows that matched the general rate, and both choices changed the answer. From then on:

1. **Never impute.** A blank is filled only when the source document itself states the value, and every change is logged.
2. **Flag, don’t delete.** Unusual records stay in the data with a flag.
3. **Exclude only for a logged reason.**

<div class="stats">
  <div class="stat"><div class="num">1,971</div><div class="label">records scraped</div></div>
  <div class="stat"><div class="num red">13</div><div class="label">excluded, each with a logged reason</div></div>
  <div class="stat"><div class="num gold">11</div><div class="label">blanks filled from the source text</div></div>
  <div class="stat"><div class="num">0</div><div class="label">values imputed</div></div>
</div>

The 13 exclusions are one price printed as $0 and 12 records repeated across overlapping UMD documents. Four records with *conflicting* prices for the same observation are kept and flagged rather than resolved by picking one. Before the file is saved, 24 hard checks must pass: every scraped record is kept or excluded exactly once, prices are unchanged from the scrape, real change equals (1 + nominal) / (1 + CPI) − 1 on every row, and CPI-based values exist only for years with 12 published months.

## What this data can’t tell you

<div class="limits">
  <div class="limit"><strong>List price ≠ net price</strong>Grants, scholarships and discounts aren’t included, so this says nothing about what a typical student pays.</div>
  <div class="limit"><strong>Ten public flagships</strong>Eight are in the Midwest. Results don’t generalize to private, community or for-profit colleges.</div>
  <div class="limit"><strong>Unequal weight</strong>Michigan and Maryland make up about three quarters of the records, which is why we compare at the series level.</div>
  <div class="limit"><strong>Not every price compares</strong>Rates are per credit, per semester, per year or per program, and some include fees. We compare growth, never dollar levels across types.</div>
  <div class="limit"><strong>Gaps and breaks</strong>Purdue (FY2017, 2020, 2021, 2026), UCLA (FY2017) and UW–Madison (FY2021–22) have gaps; Iowa State’s nonresident series changes basis in FY2026.</div>
  <div class="limit"><strong>No full 2026 yet</strong>BLS never published October 2025 CPI, so FY2026 has no inflation-adjusted values.</div>
</div>

## Takeaways for anyone building a dataset like this

1. **The schema is the product.** Defining “one published price” precisely is what made ten very different sources comparable.
2. **Fail loudly.** Every silent fallback we found was hiding a wrong number.
3. **Cleaning choices are analysis choices.** Logging and flagging kept the results honest when tidying the table would have changed them.
4. **Compare like with like.** Same series, same years, same inflation window. Our first summary mixed tuition through FY2026 with CPI through FY2025 and looked more dramatic than it should have.
