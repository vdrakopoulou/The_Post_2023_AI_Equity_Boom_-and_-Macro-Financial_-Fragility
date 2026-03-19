# The_Post_2023_AI_Equity_Boom_-and_-Macro-Financial_-Fragility
# AI Fragility 

This repository is a runnable replication package for the paper:

**The Post-2023 AI Equity Boom and Macro-Financial Fragility: Volatility-State Dependence and Persistent Integration with U.S. Technology**

The bundle is organized to reproduce the data pipeline, estimation steps, and exported tables and figures for the manuscript and appendices.

## What the bundle does

The code downloads free market and macro-financial data, constructs the AI leadership factor and robustness variants, estimates structural breaks, two-state Markov-switching models, DCC-GARCH correlations, HAC-robust fragility regressions, local projections, event-study statistics, placebo tests, and exports publication-ready tables and figures.

A curated **25-event AI news catalog is embedded directly in Python code** in `src/events_catalog.py`. The bundle also ships with a matching drop-in `inputs/ai_events.csv` and `inputs/ai_events_sources.csv`, so the event-study layer runs out of the box. If you want to use your own event set, replace `inputs/ai_events.csv`; if you also provide a matching `inputs/ai_events_sources.csv`, the appendix event-catalog table will use your audit file instead of the built-in one.

## Folder structure

```text
ai_fragility_replication_bundle/
├── README.md
├── REPLICATION_APPENDIX.md
├── requirements.txt
├── run_all.py
├── write_builtin_events.py
├── scripts/
│   ├── 00_run_full_pipeline.py
│   ├── 01_download_data.py
│   ├── 02_process_data.py
│   ├── 03_estimate_models.py
│   ├── 04_export_results.py
│   └── 05_write_builtin_events.py
├── src/
│   ├── config.py
│   ├── pipeline.py
│   ├── data.py
│   ├── factors.py
│   ├── breaks.py
│   ├── markov.py
│   ├── dcc.py
│   ├── regressions.py
│   ├── eventstudy.py
│   ├── events_catalog.py
│   ├── reporting.py
│   └── utils.py
├── inputs/
│   ├── ai_events.csv
│   ├── ai_events_sources.csv
│   ├── ai_events_template.csv
│   └── event_template_notes.md
├── data/
│   ├── raw/
│   └── processed/
└── output/
    ├── tables/
    └── figures/
```

## Installation

Create a clean environment and install the requirements.

```bash
pip install -r requirements.txt
```

## Data sources

The bundle uses only free sources.

- **Yahoo Finance via `yfinance`** for listed equities, ETFs, and the optional MOVE download
- **FRED via `pandas-datareader`** for BAA, AAA, VIX, and the 10-year Treasury yield fallback used in the MOVE proxy
- **Official issuer and policy announcements** for the built-in AI event catalog documented in `inputs/ai_events_sources.csv`

## Core variables

### AI basket
`NVDA, MSFT, AMD, GOOGL, SMCI, SOXX, BOTZ, AIQ`

### Benchmark ETFs
`SPY, QQQ, FEZ, EWU, EWJ, KSA, UAE`

### Macro-financial variables
- `BAA_AAA_SPREAD = BAA - AAA`
- `RATE_VOL = ^MOVE if available, otherwise rolling volatility of daily DGS10 changes`
- `MFI_exVIX = mean[z(BAA_AAA_SPREAD), z(RATE_VOL)]`
- `VIX = VIXCLS`
- `EventShock = shock_sign * surprise_weight on event dates from the event catalog`

## Stage-by-stage execution

### Run the entire replication package

```bash
python run_all.py
```

or

```bash
python scripts/00_run_full_pipeline.py
```

### Run one stage at a time

```bash
python scripts/01_download_data.py
python scripts/02_process_data.py --no-refresh
python scripts/03_estimate_models.py --no-refresh
python scripts/04_export_results.py --no-refresh
```

The `--no-refresh` flag tells the code to use cached raw downloads when they already exist.

## Built-in event catalog and custom overrides

The bundle now includes a populated event file by default:

- `inputs/ai_events.csv`
- `inputs/ai_events_sources.csv`

These files are generated from the embedded catalog in `src/events_catalog.py`. If you delete them, the pipeline still falls back to that built-in catalog. If you want to rewrite the drop-in files from code, run:

```bash
python write_builtin_events.py
```

or

```bash
python scripts/05_write_builtin_events.py
```

If you want to use your own event list, replace `inputs/ai_events.csv` with the same schema:

- `event_date` in `YYYY-MM-DD`
- `event_name`
- `event_type`
- `shock_sign` as `1` or `-1`
- `surprise_weight` as a numeric event weight

If you also provide a matching `inputs/ai_events_sources.csv`, the appendix event-catalog output will include your custom audit trail. If you provide only `inputs/ai_events.csv`, the bundle will still run and will mark the event-catalog appendix table as user-supplied.

## Outputs

Main-text tables are exported to:

- `output/tables/main_text`

Appendix tables are exported to:

- `output/tables/appendix`

Main-text figures are exported to:

- `output/figures/main_text`

Appendix figures are exported to:

- `output/figures/appendix`

Each table is written as both `.csv` and `.tex`. Each figure is written as both `.png` and `.pdf`.

## Main-text outputs covered by the bundle

- Table 1. Variable Definitions, Data Sources, and Sample Construction
- Table 2. Descriptive Statistics and Unconditional Correlations
- Table 3. Structural Break Dates in the Full Sample and AI-Era Subsample
- Table 4. Markov-Switching Estimates and Expected Regime Durations
- Table 5. DCC-GARCH Correlations Between AI_FACTOR and Benchmark Markets
- Table 6. Predictive Regressions of Macro-Financial Fragility
- Table 7. Event-Study CARs and Event-Based Fragility Responses
- Table 8. Robustness to Alternative AI Factor Definitions
- Table 9. Robustness to Alternative Orthogonalization Schemes
- Table 10. Lag, Timing, and Predictive Robustness Tests
- Table 11. Sensitivity to Alternative Fragility Measures
- Table 12. Placebo Tests for Event Dates and Fragility Transmission
- Figure 1. AI_FACTOR and Benchmark Market Performance Over Time
- Figure 2. Smoothed Probabilities of the Fragile Regime
- Figure 3. Conditional Correlation Between AI_FACTOR and QQQ
- Figure 4. Conditional Correlations Between AI_FACTOR and Regional Markets
- Figure 5. Local Projection Responses of MFI_exVIX to AI_RESID
- Figure 6. Event-Window CARs for Major AI News Dates

## Appendix outputs added for the event layer

- Appendix Table J1. AI Event Catalog and Source Audit
- Appendix Table J2. Event-Study Results by Individual Event and Window
- Appendix Table J3. Local Projection Coefficients for AI_RESID and Event-Based Shocks

## Notes and caveats

The structural-break routine is a Bai-Perron-style multiple-mean break implementation written in Python. If you need exact one-for-one agreement with a specific software package, compare the selected dates to your preferred implementation. The DCC stage uses univariate GARCH(1,1) estimation from `arch` followed by a constrained DCC likelihood step. Because the environment here has no external internet access, the bundle was syntax-checked and packaged, but live downloads were not executed in this workspace.
