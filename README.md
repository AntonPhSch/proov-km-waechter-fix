# KM-Wächter — legacy fix and breakdown-risk analysis

My solution to [The Legacy Fix](https://projectstudy.in/explore/experience-legacy-fix), a ProoV guided project.
KM-Wächter is a (fictional) 2013-era Python service that decides when each of Vossberg Mobility's
6,000 cars needs a service and prints a nightly fleet-health report. It shipped with hidden bugs, a red
test suite and dated code. The task was to fix and modernize it with an AI coding agent (IBM Bob) while
directing and auditing the agent's work — the original brief is in [`TASK.md`](TASK.md).

**Status:** all tests pass, `verify.py` reports 11 / 11 checks PASS.

## What I fixed

| Area | Problem | Fix |
|---|---|---|
| `km_wachter.py` | Integer division (`//`) floored wear to a multiple of 100, so a car at 99 % wear read as 0 % and was never flagged | True division; 14,900 / 15,000 km now reads 99.3 % and is flagged |
| `km_wachter.py` | A car with no last-service reading was falsely flagged | Treated as "unknown" and not flagged |
| `fleet_report.py` | Report crashed (`KeyError`) on a car with no reading; average wear was wrong | A car without a reading counts as 0 % wear instead of crashing the report; average wear corrected |
| `fleet_utils.py` | km→miles factor was inverted (1.609 instead of 0.621371), so the UK partner report was ~2.6× too large | Corrected constant |
| Helpers | Dead code and 2013-era style | Dead code removed; f-strings, type hints, docstrings, no `== True` / needless `else` |
| Tests | Missing test for a car without a reading | Added to `test_fleet_report.py` |

The service rules were left untouched: 15,000 km interval, 80 % warning threshold, and the values in
`settings.cfg`.

## Breakdown-risk analysis

`analyze.py` uses `fleet_history.csv` (120 cars, labelled with whether they later broke down) to find
which factors actually predict a breakdown.

| Feature | Healthy cars (mean) | Broke down (mean) |
|---|---|---|
| `km_since_service` | 7,261 km | 11,678 km |
| `load_factor` | 0.51 | 0.60 |
| `avg_daily_km` | 131 | 160 |
| `odometer_km` | 53,302 km | 53,448 km |
| `age_years` | 5.9 | 5.9 |

The obvious guess — older, higher-mileage cars break down — is not supported by the data: total
mileage and age are virtually identical in both groups. The risk score (0–100) is a weighted blend of
min-max-normalised `km_since_service` (55 %), `load_factor` (25 %) and `avg_daily_km` (20 %), so the
team can service risky cars before the 80 % rule would flag them.

What the agent got wrong and how I checked its work is written up in [`NOTES.md`](NOTES.md).

## Run it

Requires Python 3.10+.

```sh
pip install pytest pandas
pytest             # test suite
python verify.py   # acceptance check for every requirement
python analyze.py  # breakdown-risk ranking
```

## Files

| File | Purpose |
|---|---|
| `km_wachter.py` | Wear calculation and service decision |
| `fleet_report.py` | Nightly fleet-health report |
| `config_loader.py`, `fleet_utils.py`, `log_util.py` | Settings parser, unit conversion and formatting, logger |
| `settings.cfg` | Maintenance rules read at runtime |
| `test_km_wachter.py`, `test_fleet_report.py` | Test suite |
| `verify.py` | Acceptance check provided with the challenge |
| `analyze.py`, `fleet_history.csv` | Breakdown-risk analysis and its data |
| `TASK.md` | Original challenge brief |
| `NOTES.md` | My audit notes |

Vossberg Mobility and KM-Wächter are fictional and were invented for the challenge.
