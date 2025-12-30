# ReTrade: Public API / Component Reference (Stata)

This repository is a **Stata `.do`-file pipeline** for building analysis-ready datasets for the *ReTrade* experimental project:

- **Stage I (Lab experiment sessions)**: builds cleaned subject-, period-, and action-level datasets.
- **Stage II (Simulations)**: builds analogous datasets for simulated sessions, including “wave 2” simulations and an optional simulation registry.

There are **no user-defined Stata `program` blocks** in this repo (no `program define ...`), so the “public API surface” is the set of runnable `.do` modules and the global macros they require/produce.

---

## Global configuration “API” (required macros)

Most scripts assume these globals exist (typically created by `prepReTrade.do`):

- **`$my_path`**: base directory that will contain the `ReTrade/ReTrade2/` project folder.
- **`$path_main`**: main project directory (`$my_path\ReTrade\ReTrade2` in the author’s environment).
- **`$ServerData_path`**: folder containing *raw* experimental CSV inputs (Stage I).
- **`$path_RawSimData`**: folder containing raw simulation CSV inputs, organized by agent type (Stage II).
- **`$path_data`**: output folder for `.dta` datasets created by the pipeline.
- **`$path_do`**: folder where `.do` files are located.
- **`$path_log` / `$path_graphs` / `$path_tables` / `$path_tempdata`**: supporting output folders.

And these global lists drive the batch import loops:

- **`$file_date_list`**: date-time suffixes for Stage I session files (e.g., `5-8-2017_13_59_10`).
- **`$quest_file_list`**: questionnaire file prefixes (e.g., `s1_20170508_152057`).
- **`$zia_f_date_list`, `$mia_f_date_list`**: simulation “wave 1” file date lists (ZIA/MIA).
- **`$zia_f_date_listW2`, `$mia_f_date_listW2`**: simulation “wave 2” file date lists (ZIA/MIA).

### Naming conventions for raw inputs (contract)

Stage I scripts expect raw files named like:

- `Summary_Data_<FileDate>.csv`
- `Action_Data_<FileDate>.csv`
- `Parameters_Data_<FileDate>.csv`
- `<QuestFile>_ESI.csv` (questionnaire)

Stage II scripts expect raw simulation files in subfolders:

- `$path_RawSimData/zia/` and `$path_RawSimData/mia/`
- With names like `Summary_Data_<FileDate>.csv`, `Action_Data_<FileDate>.csv`, `Parameters_Data_<FileDate>.csv`

---

## Primary entrypoints

### `prepReTrade.do` — configure paths, folders, and dependencies

- **Purpose**: defines all core global macros (paths + file lists), creates expected folders, and installs required Stata packages.
- **Inputs**: none (but it *uses* `c(username)` to pick machine-specific defaults).
- **Outputs**:
  - Creates directories under `$path_main` (Data/Do/Log/Graphs/Tables).
  - Defines global macros listed above.
- **Side effects / notes**:
  - Attempts to install packages: `estout`, `fprank`, `vioplot`, `matchit`, `freqindex`, `sxpose`, plus `ztree2stata`.
  - The default path logic is written for specific Windows usernames. If your username isn’t matched, you **must set** at least `$my_path` and `$ServerData_path` (and for simulations `$path_RawSimData`) yourself before running downstream steps.

**Example (portable pattern):**

```stata
* Minimal overrides (recommended on new machines / Linux)
global my_path "/absolute/path/to/data-root"
global ServerData_path "/absolute/path/to/raw/StageI"
global path_RawSimData "/absolute/path/to/raw/Simulations"

do "/absolute/path/to/this-repo/prepReTrade.do"

* Optional: point $path_do at this repo
global path_do "/absolute/path/to/this-repo"
```

### `master.do` — orchestrate full pipeline (author environment)

- **Purpose**: run the pipeline in order.
- **Inputs**: assumes `$my_path` and `$path_do` are already valid.
- **Outputs**: whatever the invoked modules create (see below).
- **Notes**:
  - `master.do` calls `do "$path_do\prepReTrade.do"` early, but `$path_do` is normally defined *inside* `prepReTrade.do`. In the author’s setup, `$path_do` likely comes from a `profile.do`.
  - Treat `master.do` as a *reference runner*. On a new machine, it’s often easier to run `prepReTrade.do` first, then call the numbered scripts.
  - The bottom “DATA ANALYSIS” section references additional `.do` files (e.g., `crVOI-*.do`) that are **not included** in this repository.

**Example (robust runner):**

```stata
global my_path "/absolute/path/to/data-root"
global ServerData_path "/absolute/path/to/raw/StageI"
global path_RawSimData "/absolute/path/to/raw/Simulations"
global path_do "/absolute/path/to/this-repo"

do "$path_do/prepReTrade.do"

do "$path_do/crReTrade0.do"
do "$path_do/crReTrade1.do"
do "$path_do/crReTrade2.do"
do "$path_do/crReTrade3.do"
```

---

## Stage I (experimental sessions) modules

### `crReTrade0.do` — build subject-level and period-level “base” datasets + demographics

- **Purpose**:
  - Reads all `Summary_Data_<FileDate>.csv` session files.
  - Builds:
    - `Summary0.dta`: subject × period results (excluding subject 0 aggregates)
    - `PeriodSummary00.dta`: period aggregates (subject 0 rows)
  - Reads questionnaire CSVs and creates:
    - `SocioDemo.dta`: survey + pay file merge + quiz attempts (PII mostly removed)
  - Creates `Quiz0.dta` (intermediate; not kept as final output)
- **Inputs**:
  - Globals: `$ServerData_path`, `$path_data`, `$file_date_list`, `$quest_file_list`
  - Raw files:
    - `Summary_Data_<FileDate>.csv` for each `FileDate` in `$file_date_list`
    - `<QuestFile>_ESI.csv` for each `QuestFile` in `$quest_file_list`
  - External package: `matchit` (used to match survey names to pay-file names)
- **Outputs** (written to `$path_data`):
  - `Summary0.dta`
  - `PeriodSummary00.dta`
  - `SocioDemo.dta`
- **Side effects / important behavior**:
  - **Drops Session 3** (`session==3` with `session_datetime=="5-15-2017_11_31_41"`) due to client software issues.
  - Reads *names* and *IP addresses* from pay sections of the raw CSV. It **erases** some intermediate datasets (`pay0.dta`, `Quest0.dta`) after merging. However, `SocioDemo.dta` still includes `ip_address` (treat as sensitive).
  - Creates treatment indicators based on which price field is populated:
    - `treatment==1` for CDA (uses `averageprice`/`endingprice`)
    - `treatment==2` for UPDA (uses `marketprice`)
    - Adds `upda` and `cda` dummies.

**Example:**

```stata
do "$path_do/crReTrade0.do"
use "$path_data/Summary0.dta", clear
describe
```

### `crReTrade1.do` — build action-level dataset (bids/asks/trades)

- **Purpose**: imports all `Action_Data_<FileDate>.csv` files and appends them into `Action0.dta`.
- **Inputs**:
  - Globals: `$ServerData_path`, `$path_data`, `$file_date_list`
  - Raw files: `Action_Data_<FileDate>.csv`
- **Outputs**:
  - `Action0.dta`
  - `Action_old_11.dta` (a reduced/compatibility copy saved with Stata 11 format)
- **Key variables / transformations**:
  - Encodes `auto` → `automatic` (0/1 labeled).
  - Encodes `action` → `actiontype` with labels (Bid/Offer/Trade/etc.).
  - Constructs `treatment`, `upda`, `cda`.
  - Renames `player` → `subject`, creates unique `id = session*100 + subject`.
  - Creates per-session-period counts: `totalBids`, `totalOffers`.
  - Drops Session 3 (same condition as Stage I).

**Example:**

```stata
do "$path_do/crReTrade1.do"
use "$path_data/Action0.dta", clear
tab actiontype treatment
```

### `crReTrade2.do` — fix and enrich period aggregates (prices/volume; merge action counts)

- **Purpose**:
  - Recomputes aggregate period totals/weighted prices from `Summary0.dta`.
  - Fixes a known issue where UPDA prices appear in the wrong column in `PeriodSummary00.dta`.
  - Adds `totalBids`, `totalOffers`, and `totalAction` to period aggregates (from `Action0.dta`).
- **Inputs**:
  - `$path_data/Summary0.dta`
  - `$path_data/PeriodSummary00.dta`
  - `$path_data/Action0.dta`
- **Outputs**:
  - `$path_data/PeriodSummary0.dta`
- **Notes**:
  - For UPDA, the script assumes prices may be stored in `earnings` and replaces `marketprice`, `price_avg`, `price_last` accordingly.

**Example:**

```stata
do "$path_do/crReTrade2.do"
use "$path_data/PeriodSummary0.dta", clear
summ price_avg price_last totalAction, detail
```

### `crReTrade3.do` — import parameters and merge into final Stage I datasets

- **Purpose**:
  - Reads `Parameters_Data_<FileDate>.csv` files and builds:
    - `GameSetup0.dta` (session-level settings)
    - `PeriodTime0.dta` (period-level durations)
    - `Params0.dta` (merged session + period parameters)
  - Merges `Params0.dta` into:
    - `PeriodSummary0.dta` → `PeriodSummary.dta`
    - `Summary0.dta` → `Summary.dta`
  - Renumbers periods so practice periods become negative indices.
- **Inputs**:
  - Raw: `Parameters_Data_<FileDate>.csv`
  - Intermediate: `PeriodSummary0.dta`, `Summary0.dta`
  - Globals: `$ServerData_path`, `$path_data`, `$file_date_list`
  - External package: `sxpose`
- **Outputs**:
  - `$path_data/GameSetup0.dta`
  - `$path_data/PeriodTime0.dta`
  - `$path_data/Params0.dta`
  - `$path_data/PeriodSummary.dta`
  - `$path_data/Summary.dta`
- **Special cases**:
  - Session 13 is treated as missing a parameter file for some fields; the script allows partial merges and reconstructs `numberOfPeriods` from observed data.

**Example:**

```stata
do "$path_do/crReTrade3.do"
use "$path_data/Summary.dta", clear
tab treatment
summ time_period numberOfPeriods practicePeriods
```

---

## Stage II (simulations) modules

### `crReTradeSim0.do` — build simulation summary + period aggregates + pay/IP

- **Purpose**: imports simulation `Summary_Data_*.csv` files for ZIA and MIA and builds:
  - `SimSummary0.dta` (subject × period)
  - `SimPeriodSummary00.dta` (period aggregates)
  - `SimPay0.dta` (pay section; includes `ip_address`)
- **Inputs**:
  - Globals: `$path_RawSimData`, `$path_data`, `$zia_f_date_list`, `$mia_f_date_list`
  - Raw files under `$path_RawSimData/zia` and `$path_RawSimData/mia`
- **Outputs**:
  - `$path_data/SimSummary0.dta`
  - `$path_data/SimPeriodSummary00.dta`
  - `$path_data/SimPay0.dta`
- **Notes**:
  - Generates `sim_treatment` (0=ZIA, 1=MIA), `sim_run`, and a synthetic `session` id series starting at 77000+.
  - Merges pay/IP info into `SimSummary0.dta` at the end.

### `crReTradeSim1.do` — build simulation action-level dataset

- **Purpose**: imports simulation `Action_Data_*.csv` for ZIA and MIA and builds `SimAction0.dta`.
- **Inputs**:
  - Globals: `$path_RawSimData`, `$path_data`, `$zia_f_date_list`, `$mia_f_date_list`
- **Outputs**:
  - `$path_data/SimAction0.dta`
  - `$path_data/SimAction_old_11.dta`
- **Notes**:
  - Drops queue/orderbook variables to keep the dataset manageable.
  - Computes `totalBids`/`totalOffers` by `sim_run session period`.

### `crReTradeSim2.do` — fix/enrich simulation period aggregates (and merge action counts)

- **Purpose**: creates `SimPeriodSummary0.dta` from `SimSummary0.dta` + `SimPeriodSummary00.dta`, with UPDA price fixes and action counts merged in.
- **Inputs**:
  - `$path_data/SimSummary0.dta`
  - `$path_data/SimPeriodSummary00.dta`
  - `$path_data/SimAction0.dta`
- **Outputs**:
  - `$path_data/SimPeriodSummary0.dta`

### `crReTradeSim3.do` — import simulation parameters and build final simulation datasets

- **Purpose**: reads `Parameters_Data_*.csv` for simulations, builds `SimParams0.dta`, then merges into:
  - `SimSummary.dta`
  - `SimPeriodSummary.dta`
- **Inputs**:
  - Raw simulation parameter CSVs
  - `$path_data/SimSummary0.dta`
  - `$path_data/SimPeriodSummary0.dta`
- **Outputs**:
  - `$path_data/SimGameSetup0.dta`
  - `$path_data/SimPeriodTime0.dta`
  - `$path_data/SimParams0.dta`
  - `$path_data/SimSummary.dta`
  - `$path_data/SimPeriodSummary.dta`

---

## Stage II (simulations, wave 2) modules

Wave 2 scripts mirror the wave 1 simulation pipeline but read from `$zia_f_date_listW2` / `$mia_f_date_listW2` and write `*w2` / `*W2` datasets.

### `crReTradeSim0w2.do`

- **Outputs**:
  - `$path_data/SimSummary0w2.dta`
  - `$path_data/SimPeriodSummary00w2.dta`
- **Notes**:
  - Handles missing raw files by checking for return code `_rc==601` and continuing.
  - Drops rows with no price (`averageprice==.` and `marketprice==.`) before defining `treatment`.

### `crReTradeSim1w2.do`

- **Outputs**:
  - `$path_data/SimAction0w2.dta`
  - `$path_data/SimActionw2_old_11.dta`
- **Notes**:
  - Drops “structurally empty” rows where `market!=period` and all key columns are missing.

### `crReTradeSim2w2.do`

- **Outputs**:
  - `$path_data/SimPeriodSummary0w2.dta`
- **Notes**:
  - Includes a specific hard-coded correction:
    - `replace marketprice=132 if marketprice==13 & sim_run==1047 & period==496`
  - Does not force full matches when merging action counts; it retains merge diagnostics in variables like `Merge_ActionPeriodSummary`.

### `crReTradeSim3w2.do`

- **Outputs**:
  - `$path_data/SimParams0w2.dta`
  - `$path_data/SimSummaryW2.dta`
  - `$path_data/SimPeriodSummaryW2.dta`
- **Notes**:
  - Keeps merge diagnostics instead of asserting perfect matches (`MergeParamsSummary`, `MergeParamsPeriodSummary`).

---

## Simulation registry module

### `crReTradeSimRegistry.do` — registry of wave 2 simulations

- **Purpose**: reads a text registry (metadata about simulation runs) and saves a Stata dataset.
- **Inputs**:
  - `$path_data/Simulations/RegistroSimulations.txt`
  - (Optionally) `$path_data/SimPay0.dta` if you execute the merge section at the end.
- **Outputs**:
  - `$path_data/SimRegistry.dta` (saved as `$path_data\SimRegistry` in the script)
- **Important note**:
  - The script contains a standalone line `x` before a merge. In Stata, `x` is not a standard command in most setups; if it errors, comment it out or remove it before running.

---

## Analysis helpers (exploratory scripts)

These are not part of the dataset-building pipeline; they assume final datasets already exist and primarily produce graphs/tables interactively.

### `prelim1SummaryPeriod.do`

- **Uses**: `PeriodSummary.dta` and `SimPeriodSummary.dta` (or similarly named datasets).
- **Does**: constructs efficiency measures, plots histograms/boxplots/lines by treatment, and runs quick descriptive tabs.
- **Notes**: contains a debugging line `x` (may error if not defined in your environment).

### `prelim2SummaryIndividual.do`

- **Uses**: `Summary.dta` and `SimSummary0.dta`
- **Does**: computes “role” predictions/errors (net buyer/seller), summarizes by treatment/half, and includes preserved collapses for period-level inspection.
- **Notes**: contains debugging lines (`x`) and partially-complete blocks; treat as a working notebook-style script.

### `prelim3SummaryAction.do`

- **Uses**: `Action0.dta`
- **Does**: transaction price scatterplots by session, constructs “potentially losing bids/asks” measures, and plots by period/treatment.
- **Notes**: contains a debugging line `x`.

