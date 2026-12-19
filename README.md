# Did faster settlement change trading costs?

On May 28, 2024, the U.S. cut the time it takes to settle a stock trade from two business days to one. For a company like Unilever, the U.S. listing moved to T+1 while the London listing stayed on T+2. I used that split to compare trading in the same company on either side of the change.

[Read the paper](paper/main.tex) · [View the event study](paper/eventstudy_REAL.png) · [Download the panel](data/t1_panel_full.csv)

## What changed across 19 pairs of listings?

I found no clear change in spreads. The difference-in-differences estimate was 0.010 log points, with a 95% confidence interval from −0.56 to 0.58. That leaves room for substantial changes in either direction. I estimated spreads from daily highs and lows because the data lack bid and ask quotes.

Volatility looked more convincing at first. The estimate of −0.198 implies a decline of about 18%. But the two markets were already diverging before the reform, and the estimate changed sign with a different control group. I wouldn't attribute the decline to faster settlement.

The sample mattered, too. With the first eight pairs, I got a statistically significant spread estimate of −1.05. It disappeared when I expanded the sample to 19 firms. Each firm counts as one cluster, even though the panel contains 7,184 listing-days.

![Weekly estimates for log spreads around the settlement change](paper/eventstudy_REAL.png)

## Reproduce the main estimates

From the repository root, run the [Python analysis](code/ECON381_T1_run.py) inside the data directory. It reads the included panel and writes `descriptive_stats.csv` and `eventstudy_REAL.png` there.

```bash
python -m pip install numpy "pandas>=2.2,<3" matplotlib
cd data
python ../code/ECON381_T1_run.py
```

The output should show 19 firms, 38 listings and 7,146 usable observations for log spreads. The console heading still says eight clusters from the pilot sample. The estimator groups by firm in the loaded data.

For the [Stata analysis](code/ECON381_T1_analysis.do), the [Yahoo Finance downloader](code/ECON381_T1_data_pull.py) uses `yfinance` and writes a separate `t1_panel.csv`. The [Python](code/ECON381_T1_sim_demo.py) and [Stata](code/ECON381_T1_selfcontained_DEMO.do) demos use simulated observations.

Sean Qin · ECON 381-2, Northwestern University · June 2026  
I used Claude (Anthropic) to help prepare the analysis.
