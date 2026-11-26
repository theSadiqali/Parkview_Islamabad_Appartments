# Park View City Islamabad — Apartment Market Research + Data Science

A data-backed market research package on Park View City Society, Islamabad — market report plus a reproducible Jupyter analysis pipeline (EDA, statistics, clustering, regression, yield modeling, investment scoring).

## Contents

| Path | Description |
|---|---|
| `report/parkview-city-islamabad-apartments-market-research.md` | Main report: executive summary, society profile, CDA regulatory status, master plan, Nov 2026 apartment snapshot, project profiles, rental & yield analysis, **data-science findings (§9A)**, investment recommendations, macro context, risks |
| `notebooks/parkview_city_analysis.ipynb` | Executed Jupyter notebook: EDA, feature engineering, bootstrap CIs, K-Means product clusters, grouped-CV regression/classification, Monte Carlo yields, scenario engine, composite investment scores |
| `data/listings_long.csv` | **Primary dataset** — 96 normalized observations (apartment/plot/commercial/house, sale/rent) with source URL, snapshot date, price basis, and delivery risk per row |
| `data/apartment_price_snapshot_nov2026.csv` | Society-wide apartment medians by bedroom count (1 Nov 2026 snapshot) |
| `data/apartment_projects.csv` | Project-by-project pricing, sizes, payment terms, and status |
| `data/society_blocks.csv` | Master-plan block/sector reference with development and possession status |
| `data/macro_indicators.csv` | National and society-level indicators with source labels |
| `data/ml_findings.json` | Machine-generated findings exported by the notebook (cluster profiles, model metrics, yield distributions, investment scores) |
| `data/sources.json` | Auditable registry of every source used, what was extracted, and access dates |
| `requirements.txt` | Pinned Python dependencies for the notebook |

## Running the analysis

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/parkview_city_analysis.ipynb
```

The notebook is already executed — outputs and plots are embedded. Re-run all cells to regenerate `data/ml_findings.json`.

## Source policy

- **Linked sources:** milkiyat.com only. Every hyperlink in the report resolves to a milkiyat.com page.
- **Named, not linked:** Capital Development Authority, ParkView City (developer), State Bank of Pakistan, PACRA, World Bank, and press reports — cited as text references for regulatory and macro facts.
- **Data caveats:** All prices are asking-price indicators at the stated snapshot dates, not confirmed transactions. Developer plan prices, advertised resale asks, and quoted project rates are kept as separate price bases throughout. ML results are descriptive (n≈26 apartment observations) — directional, not predictive.

## Key headline figures (Nov 2026)

- Apartment medians: 1-bed PKR 2.05 Cr (~PKR 27k/sqft) · 2-bed PKR 3.89 Cr (~PKR 30k/sqft) · 3-bed PKR 6.42 Cr (~PKR 30k/sqft)
- Downtown premium: 1.40x median PKR/sqft vs mature residential blocks
- Gross yield (Monte Carlo medians): 1-bed ~5.7% · 2-bed ~3.8%
- Society depth: 1,300+ active listings; median sale 1.1 Cr/marla
- Regulatory: CDA NOC approved over original 1,067.90 kanal; extended 5,828.75 kanal LOP approved July 2025, NOC pending
- Rates: SBP policy rate 12%; construction sector growing ~14.6% (1HFY26)
