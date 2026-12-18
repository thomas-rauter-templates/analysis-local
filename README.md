# Project title

One or two sentences: which question does this analysis answer?

## Setup

```bash
conda env create -f environment.yml
conda activate my-project
```

## Data

Where the raw data comes from (accession, URL, version, download date) and how to get it.

## How to run

1. `src/preprocessing/...`
2. `src/analysis/...`
3. `src/plotting/...`

## Layout

| Folder | Content | In Git |
|---|---|---|
| `config/` | Small tracked inputs: sample sheets, parameters, QC thresholds and exclusions | yes |
| `data/raw/` | Original data, never edited | no |
| `data/preprocessed/` | Cleaned input shared by several analyses | no |
| `src/preprocessing/` | Code that reads `data/raw/` and writes `data/preprocessed/` | yes |
| `src/analysis/` | Code that writes to `results/intermediate/` and `results/plot_data/` | yes |
| `src/plotting/` | Code that reads `results/plot_data/` and writes `results/plots/` | yes |
| `src/qc/` | Quality checks on data and fitted models, e.g. model diagnostics | yes |
| `src/eda/` | Exploratory analysis: quick looks at the data, distributions, often notebooks | yes |
| `src/utils/` | Functions shared by several scripts, e.g. plot theme and colors | yes |
| `src/archive/` | Outdated scripts worth keeping | yes |
| `results/intermediate/` | Output of one specific analysis | no |
| `results/plot_data/` | The exact table behind each plot | no |
| `results/plots/` | Single plots, not assembled figures | no |
| `results/qc/` | Plots and tables from `src/qc/`, one subfolder per check | no |
| `results/eda/` | Plots and tables from `src/eda/`, kept together | no |
| `scratch/` | Experiments that will probably be deleted | no |
| `archive/` | Outdated data, results and whole scratch subprojects | no |
| `notes/` | Personal notes | no |

EDA plots are quick looks. When one becomes a real figure, rebuild it through `src/analysis/` → `results/plot_data/` → `src/plotting/`.

QC is not EDA: it checks data or a model against criteria set in advance and ends in a decision, such as excluding a sample. Record those decisions in `config/`, because `results/` is not in Git.

Folders that are not in Git have no backup there. Back up anything you cannot recreate.
