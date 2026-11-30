# Behavioural finance of retail index-options trading in India

Public data files for a research series on retail trading of Nifty and Bank Nifty index options and the SEBI derivatives reforms of 2024–2027.

Author: Srijan Upadhyay · srijan.upadhyay09@gmail.com · ORCID iD: https://orcid.org/0009-0007-1671-068X

## Files

| File | Contents |
|---|---|
| `reform_database.csv` | Dated list of reforms (R01–R19): status, circular and effective dates, measure, scope, lever, source grade and source URL |
| `predictions_2026-11-27_original.csv` | Predictions P1–P8 exactly as written on 27 November 2026, before any test was run |
| `predictions.csv` | Current version of the predictions. P2 and P3 were amended on 29 November 2026; the original wording is kept in the `amendment_note` column |

## Source grades

- **A**: a SEBI or exchange document
- **B**: consistent secondary reports (broker notices, financial press)
- **C**: a single or conflicting secondary source

Grade B and C dates have not yet been checked against the circulars themselves.

## Amendment rule

The original predictions file is never edited. Any later change goes into `predictions.csv` as a dated amendment, with the earlier wording kept. The commit history of this repository is the record.

The file contents are dated 27 November 2026. The repository commits are dated later, so the commit date shows when the files were deposited and not when they were written.

## Status

No tests have been run yet. Results will be added to this repository with each article of the series.
