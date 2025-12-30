# ReTrade

Stata `.do`-file pipeline for the *ReTrade* project (“Re-Trading, Price Discovery and Efficiency under Alternative Exchange Institutions”).

This repo does **not** define custom Stata `program`s; the “public API” is the set of runnable `.do` modules and the global macros they require/produce.

## Documentation

- **API / component reference**: `docs/API_REFERENCE.md`

## Quickstart (typical run order)

In Stata:

```stata
* Set these to match your machine and data locations:
global my_path "/absolute/path/to/data-root"
global ServerData_path "/absolute/path/to/raw/StageI"
global path_RawSimData "/absolute/path/to/raw/Simulations"
global path_do "/absolute/path/to/this-repo"

do "$path_do/prepReTrade.do"

* Stage I (experimental sessions)
do "$path_do/crReTrade0.do"
do "$path_do/crReTrade1.do"
do "$path_do/crReTrade2.do"
do "$path_do/crReTrade3.do"

* Stage II (simulations; optional, if you have the raw sim data)
do "$path_do/crReTradeSim0.do"
do "$path_do/crReTradeSim1.do"
do "$path_do/crReTradeSim2.do"
do "$path_do/crReTradeSim3.do"
```

For full inputs/outputs and dataset contracts, see `docs/API_REFERENCE.md`.
