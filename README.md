# FUND-qc-data

Data files built from public sources, read by a QuantConnect backtest.
Files are read by a fixed commit id, never by branch name, so every run is tied to one version of the data.

This repository holds data only: no code, no keys and no personal details.
Every commit passes an automatic content check first.

Sources:
- SEC EDGAR (public filings: quarterly form indexes, submissions and filing headers).
- One list of tickers and CIKs of a local universe on 10 days (no prices, no volumes).

`manifest.json` holds, for each file: the build date, the source, the build command, the row count and a SHA-256.

## Files

### `earnings_events_1991_1995.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 25,677

### `earnings_events_1996_2000.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 238,015

### `earnings_events_2001_2005.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 229,227

### `earnings_events_2006_2010.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 200,692

### `earnings_events_2011_2015.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 159,677

### `earnings_events_2016_2020.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 131,801

### `earnings_events_2021_2025.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 131,284

### `earnings_events_2026_2030.csv`

- Source: SEC EDGAR submissions: earnings events classified as in fund.data.earnings (task 1.15). 8-K with item 2.02 (item 12 before August 2004), or the periodic report itself, with the reaction day. Only regular and provisional. Built by fund.data.earnings_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build earnings_events`
- Columns: cik, reaction_day, kind, source, period_end
- Rows: 23,645

### `edgar_fundamentals_2006_2010.csv`

- Source: SEC EDGAR companyfacts (and XBRL instance files), parsed as in fund.data.fundamentals from 2009: single quarters of revenue and operating cash flow, and cash. One row per value version, with available_from. Built by fund.data.edgar_facts_history
- Built on: 2026-12-07, with `uv run python -m fund.tools.qc_data build edgar_fundamentals`
- Columns: cik, metric, concept_rank, period_start, period_end, value, available_from
- Rows: 100,337

### `edgar_fundamentals_2011_2015.csv`

- Source: SEC EDGAR companyfacts (and XBRL instance files), parsed as in fund.data.fundamentals from 2009: single quarters of revenue and operating cash flow, and cash. One row per value version, with available_from. Built by fund.data.edgar_facts_history
- Built on: 2026-12-07, with `uv run python -m fund.tools.qc_data build edgar_fundamentals`
- Columns: cik, metric, concept_rank, period_start, period_end, value, available_from
- Rows: 576,869

### `edgar_fundamentals_2016_2020.csv`

- Source: SEC EDGAR companyfacts (and XBRL instance files), parsed as in fund.data.fundamentals from 2009: single quarters of revenue and operating cash flow, and cash. One row per value version, with available_from. Built by fund.data.edgar_facts_history
- Built on: 2026-12-07, with `uv run python -m fund.tools.qc_data build edgar_fundamentals`
- Columns: cik, metric, concept_rank, period_start, period_end, value, available_from
- Rows: 535,847

### `edgar_fundamentals_2021_2025.csv`

- Source: SEC EDGAR companyfacts (and XBRL instance files), parsed as in fund.data.fundamentals from 2009: single quarters of revenue and operating cash flow, and cash. One row per value version, with available_from. Built by fund.data.edgar_facts_history
- Built on: 2026-12-07, with `uv run python -m fund.tools.qc_data build edgar_fundamentals`
- Columns: cik, metric, concept_rank, period_start, period_end, value, available_from
- Rows: 503,788

### `edgar_fundamentals_2026_2030.csv`

- Source: SEC EDGAR companyfacts (and XBRL instance files), parsed as in fund.data.fundamentals from 2009: single quarters of revenue and operating cash flow, and cash. One row per value version, with available_from. Built by fund.data.edgar_facts_history
- Built on: 2026-12-07, with `uv run python -m fund.tools.qc_data build edgar_fundamentals`
- Columns: cik, metric, concept_rank, period_start, period_end, value, available_from
- Rows: 60,232

### `filer_history.csv`

- Source: SEC EDGAR quarterly form indexes (full-index form.idx), 1996 to the build date. Built by fund.data.edgar_full_index
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build filer_history.csv`
- Columns: cik, from_date, to_date, status
- Rows: 50,501

### `fund_filings.csv`

- Source: SEC EDGAR quarterly form indexes: filing dates of N-CSR, N-CSRS, N-Q, NPORT-P, N-CEN and N-30D
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build fund_filings.csv`
- Columns: cik, filed
- Rows: 374,308

### `local_universe_sample.csv`

- Source: The local eligible universe (fund.universe.classify, task 1.14) on 10 days, from Massive prices and SEC EDGAR
- Built on: 2026-12-03, with `uv run python -m fund.tools.qc_data build local_universe_sample.csv`
- Columns: date, ticker, cik
- Rows: 20,178

### `periodic_filings_1991_1995.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 29,676

### `periodic_filings_1996_2000.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 272,054

### `periodic_filings_2001_2005.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 268,123

### `periodic_filings_2006_2010.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 232,741

### `periodic_filings_2011_2015.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 184,350

### `periodic_filings_2016_2020.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 144,996

### `periodic_filings_2021_2025.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 144,643

### `periodic_filings_2026_2030.csv`

- Source: SEC EDGAR submissions (periodic reports: form, period end, filing date). Built by fund.data.edgar_history. available_from = the NYSE trading day after the filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build periodic_filings`
- Columns: cik, form, period_end, filed, available_from
- Rows: 25,792

### `revenue_overlap_sample.csv`

- Source: SEC EDGAR companyfacts and XBRL instance files: quarterly revenue of 50 random companies, 2010 to 2026-08, as in fund.data.fundamentals.revenue_quarters
- Built on: 2026-11-30, with `uv run python -m fund.tools.qc_data build revenue_overlap_sample.csv`
- Columns: cik, ticker, period_start, period_end, value, concept, derived, filed, available_from, first_value, first_filed, first_available_from
- Rows: 2,766

### `sec_names.csv`

- Source: SEC EDGAR quarterly form indexes: company name at the first filing that used it, by filing date
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build sec_names.csv`
- Columns: cik, from_date, name
- Rows: 78,299

### `sic_history.csv`

- Source: SEC EDGAR filing headers (<accession>.hdr.sgml, ASSIGNED-SIC). Built by fund.data.edgar_sic_history
- Built on: 2026-12-06, with `uv run python -m fund.tools.qc_data build sic_history.csv`
- Columns: cik, from_date, sic
- Rows: 42,551
