# BIOSTAT 707 Checkpoint 1: cohort characterization and EDA

## How to run

Clone this repo, then download and unzip the PhysioNet Challenge 2012 `set-a`
data so that the repo root contains `data/set-a/<RecordID>.txt` (4,000 files)
and `data/Outcomes-a.txt`. From the repo root, run:

pixi run --locked checkpoint1

This installs R, Quarto, and all required packages on first use, renders
`checkpoint1.qmd`, and writes `output/checkpoint1.html`.


## What appears in `output/`

- **`checkpoint1.html`** — the rendered report 
- **`set-a_long.csv`** — a long ("skinny") table combining every patient's
  raw measurement file into one table, one row per
  (`RecordID`, `Time`, `Parameter`, `Value`) observation.
- **`set-a_wide.csv`** — a wide table with one row per patient (`RecordID`).
  Static admission fields (`Age`, `Gender`, `Height`, `ICUType`, `Weight`)
  are single columns; every other, time-varying parameter is summarized per
  patient as `<Parameter>_count/first/last/min/max/mean`; outcomes
  (`SAPS-I`, `SOFA`, `Length_of_stay`, `Survival`, `In-hospital_death`) are
  joined in by `RecordID`.
  