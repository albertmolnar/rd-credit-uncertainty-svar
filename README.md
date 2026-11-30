# Credit Supply, Uncertainty and U.S. Private R&D Investment

Replication code and data for:

> Albert Molnár, "Credit Supply, Uncertainty and U.S. Private R&D Investment: Evidence from a Sign-Restricted VAR," in *Proc. 2026 10th International Symposium on Innovative Approaches in Smart Technologies (ISAS)*, IEEE, 2026 (to appear).
> Keleti Károly Faculty of Business and Management, Óbuda University.

The paper itself is not included in this repository. Its copyright has been transferred to IEEE; once it is published, it will be available from IEEE Xplore.

The code estimates a Bayesian structural VAR for the United States (1986Q1–2019Q4). It identifies credit supply, uncertainty and aggregate supply shocks with sign and relative-magnitude restrictions. It then estimates lag-augmented local projections, constructs the R&D capital stock following the BEA R&D Satellite Account (Sliker, 2007), and produces every table and figure in the paper.

## Requirements

- MATLAB R2026a (earlier releases from R2020a should work). No toolboxes are required.
- Run time is about 6–10 minutes on a laptop.
- The random seed is fixed (`cfg.seed` in `code/lib/default_config.m`), so the same MATLAB release reproduces the posterior draws exactly.

## How to run

In MATLAB, change to the `code` folder and run:

```matlab
main                 % data, VAR, identification, local projections, robustness, coverage check
make_paper_outputs   % compact figures and tables used in the paper
report_numbers       % prints the numbers quoted in the text
```

Optional:

```matlab
rd_capital_analysis  % R&D capital stock: benchmark regression and sensitivity to the depreciation rate
check_deflator       % baseline with nominal instead of deflated R&D (Section III-B)
```

Outputs are written to `code/output/` (tables as `.tex`, figures as `.pdf`, a log file). `export_to_paper.m` is the author's helper that copies them into a local `paper/` folder; it is not needed to reproduce the results.

## Data

All series are public. The quarterly dataset is built from the raw files in `code/data_raw/`. These are the vintage used in the paper, downloaded on 16 October 2026. Daily and monthly series are averaged to quarters.

| File | Series | Source | Code |
|---|---|---|---|
| `RD_NOM.csv` | Private fixed investment, IPP: research and development (nominal, SAAR) | BEA via FRED | Y006RC1Q027SBEA |
| `GDP.csv` | Gross domestic product (nominal, SAAR) | BEA via FRED | GDP |
| `GDPDEF.csv` | GDP implicit price deflator | BEA via FRED | GDPDEF |
| `GS1.csv` | 1-year Treasury constant maturity yield (daily) | Federal Reserve H.15 via FRED | DGS1 |
| `EPU.csv` | Economic Policy Uncertainty index for the US (daily) | Baker, Bloom and Davis via FRED | USEPUINDXD |
| `EBP.csv` | Excess bond premium (monthly) | Federal Reserve Board, [ebp_csv.csv](https://www.federalreserve.gov/econres/notes/feds-notes/ebp_csv.csv) | – |
| *not included* | Moody's Baa yield minus 10-year Treasury (daily) | Moody's via FRED | BAA10Y |
| *not included* | CBOE Volatility Index (daily) | Cboe via FRED | VIXCLS |

The BEA and Federal Reserve series are U.S. government data and are marked "Public Domain: Citation Requested" on FRED. Please cite them as U.S. Bureau of Economic Analysis and Board of Governors of the Federal Reserve System, retrieved from FRED, Federal Reserve Bank of St. Louis. The EPU index is by Baker, Bloom and Davis (www.policyuncertainty.com), who publish it under a Creative Commons Attribution 4.0 licence; please cite S. R. Baker, N. Bloom and S. J. Davis, "Measuring economic policy uncertainty," *Quarterly Journal of Economics*, 131(4), 2016. The excess bond premium is published by the Federal Reserve Board (Favara, Gilchrist, Lewis and Zakrajšek, FEDS Notes, 2016).

Real GDP is GDP/GDPDEF×100. Real R&D investment is nominal R&D deflated by the GDP deflator, because an R&D price index was not available to the author.

**BAA10Y and VIXCLS are copyrighted** by Moody's and Cboe and are therefore not redistributed here. They are used only in two robustness checks, Table VI rows "Baa–10y spread for EBP" and "VIX for EPU". If the files are missing, `main.m` tries to download them from FRED. If the download fails, those two rows are skipped and everything else is unaffected. You can also download them manually from FRED as CSV or XLSX and save them in `code/data_local/` as `BAA10Y.xlsx` and `VIXCLS.xlsx`.

## Repository structure

```
code/
  main.m                 full pipeline
  make_paper_outputs.m   compact figures/tables for the paper
  export_to_paper.m      copies outputs into paper/ and builds the Overleaf zip
  report_numbers.m       numbers quoted in the text
  rd_capital_analysis.m  R&D capital stock (Sliker, 2007)
  check_deflator.m       nominal-R&D robustness check
  lp_coverage_check.m    Monte Carlo coverage of the local-projection intervals (called by main.m)
  lib/                   functions (VAR estimation, posterior sampling, sign restrictions,
                         local projections, unit-root tests, perpetual inventory, ...)
  data_raw/              raw data (vintage used in the paper)
```

## Use of generative AI

This disclosure follows the IEEE policy on AI-generated content.

- **Tool:** Claude Opus 5.5 (Anthropic), a large language model, used through the Claude Code agent.
- **15–24 October 2026:** it wrote the MATLAB code in this repository and ran it on the author's computer. It also proposed the research design, drafted the paper text and compiled the initial bibliography.
- **5 November 2026:** it checked the paper against the IEEE PSPB Operations Manual.
- **30 November 2026:** it drafted the AI disclosure, checked the references and prepared the camera-ready files and this README.
- **Data:** none of the data in `code/data_raw/` were generated by AI. The simulated samples in `lp_coverage_check.m` are draws from the estimated VAR and are labelled as such.
- **Responsibility:** the author reviewed the code, the results and the references and is responsible for all content.

The paper carries the same statement in its Acknowledgment section.

## Licence

- **Code:** MIT licence (see `LICENSE`). The licence covers the code only.
- **Data:** subject to the terms of the original providers listed above.
- **Paper:** not included in this repository; © 2026 IEEE.
