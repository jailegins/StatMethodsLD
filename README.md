# BIOSTAT 707 Checkpoint 1 and Checkpoint 2
## Checkpoint 1
### How to run

Clone this repo, then download and unzip the PhysioNet Challenge 2012 `set-a`
data so that the repo root contains `data/set-a/<RecordID>.txt` (4,000 files)
and `data/Outcomes-a.txt`. From the repo root, run:

pixi run --locked checkpoint1

This installs R, Quarto, and all required packages on first use, renders
`checkpoint1.qmd`, and writes `output/checkpoint1.html`.


### What appears in `output/`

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
  
## BIOSTAT 707 Checkpoint 2: feature engineering and supervised modeling

### How to run

From the repo root, with `data/set-a/<RecordID>.txt` and `data/Outcomes-a.txt`
in place (same data as Checkpoint 1), run:

pixi run --locked checkpoint2

This renders `checkpoint2.qmd` and writes `output/checkpoint2.html`. Checkpoint 2
is fully self-contained: it reads directly from `data/` and does not depend on
Checkpoint 1 having been run first.

# Checkpoint 3: external validation

Evaluates the final model from Checkpoint 2 (LASSO logistic regression) on
set-b and set-c. Nothing is refit or tuned on those sets.

### How to run
From the project root:

    pixi run --locked checkpoint3

This renders `checkpoint3.qmd` to `output/checkpoint3.html`.

Checkpoint 3 needs the model saved by Checkpoint 2
(`output/cp2_final_model.rds` and `output/cp2_oof_predictions.csv`).
[Pick one of the next two lines.]
- The `checkpoint3` task runs `checkpoint2` first automatically.
- Run `pixi run --locked checkpoint2` first, then `pixi run --locked checkpoint3`.

### What appears in `output/`

- **`checkpoint2.html`** — the rendered report: predictor construction from the
  0–48 hour window, three models (a regularized logistic regression, a
  non-linear logistic regression using restricted cubic splines, and a random
  forest) compared against the SAPS-I and SOFA clinical risk scores via nested
  cross-validation, and the final model choice.
- **`cp2_final_model.rds`** — the final chosen model (the regularized logistic
  regression), refit on all of set-a, saved together with its fitted
  preprocessing (imputation/scaling values) so it can be applied to new data
  without re-fitting. Saved for use in Checkpoint 3.
- **`cp2_oof_predictions.csv`** — out-of-fold predicted risk for every patient,
  from all five candidates (the three fitted