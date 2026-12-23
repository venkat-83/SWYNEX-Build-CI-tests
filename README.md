# Task 02: Build CI tests (fictional practice case)

## Workflow
`data/practice-data.csv` -> lint gate -> test gate -> data gate -> `output/validation-report.json`

Each job in `.github/workflows/ci.yml` uses `needs`, so a failure blocks the later gates.

## Setup and run (Python 3.10+, Bash)
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements-dev.txt
    ./run_ci.sh
    python3 make_evidence.py

## Rules (assumed from the sample data and dictionary; confirm with the task owner)
| Field | Rule |
|---|---|
| run_id | `RUN-` plus 4 digits, unique, kept as text |
| stage | received, processing, shipped, complete |
| status | open, pending, closed |
| duration_seconds | whole number of seconds, 0 or more |
| version | `Version N`, N a positive integer |

The header must match exactly, at least one record is required, and missing values are
reported, never filled. Exit codes: 0 pass, 1 rule violation, 2 unusable input.

## Changes and inputs
- No earlier task output was available, so the baseline was rebuilt from the supplied input.
- The original data is unchanged; the output is a separate report.
- `tests/fixtures/` holds synthetic test inputs made for this task.
- `data/mock-input.json` has the same 24 records as the CSV; the pipeline reads the CSV.

## Evidence
`evidence/validation-results.csv` (from the supplied template), `T01`-`T04` logs,
`local-ci-run.log` and `lint-gate-failure.log`.

## Limitations
- Tested locally only. The GitHub Actions workflow has not been run on GitHub.
- No cross-field rules: for example `stage=complete` with `status=open` is accepted.
- Whole seconds only.
