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

1. `src/analysis/...`
2. `src/plotting/...`

## Layout

| Folder | Content | In Git |
|---|---|---|
| `config/` | Small tracked inputs: sample sheets, parameters | yes |
| `data/raw/` | Original data, never edited | no |
| `data/preprocessed/` | Cleaned input shared by several analyses | no |
| `src/analysis/` | Code that writes to `results/intermediate/` and `results/plot_data/` | yes |
| `src/plotting/` | Code that reads `results/plot_data/` and writes `results/plots/` | yes |
| `src/archive/` | Outdated scripts worth keeping | yes |
| `results/intermediate/` | Output of one specific analysis | no |
| `results/plot_data/` | The exact table behind each plot | no |
| `results/plots/` | Single plots, not assembled figures | no |
| `scratch/` | Experiments that will probably be deleted | no |
| `archive/` | Outdated data, results and whole scratch subprojects | no |
| `notes/` | Personal notes | no |

Folders that are not in Git have no backup there. Back up anything you cannot recreate.
