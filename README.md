# gridsight-predictions

GridSight predicts which announced US data centers start construction within 12 months. This repository is a public, time-stamped record of its predictions, made before the outcomes are known.

## What is in the file

`gridsight_locked_predictions_2026-11-26.csv` holds 27 predictions made on 2026-11-26, one per open data center project first announced between 2025-11-26 and 2026-11-25.

- `p_build_12mo` is the model's probability that physical construction starts within 12 months of the developer first being publicly named for the project.
- Model: logistic regression trained on 220 past projects announced 2007-2025, using only facts known on announcement day.
- Each prediction resolves 12 months after its `announced_date`.

## How to check that nothing was changed

1. The commit history of this repository shows when the file was added.
2. The SHA-256 fingerprint of the file is:

   `18841f298954e45a45f4fca16f956b4db9bf78b68351b89589dcecc6cf32231d`

   On a Mac or Linux computer, download the file and run `shasum -a 256 gridsight_locked_predictions_2026-11-26.csv`. The output should match.

## Limits

A low probability means projects with similar announcement-day facts often stalled in the past. It is not a statement about any developer. A project that starts in month 13 counts as a miss and may still be built.

Project for the 2027 Presidential SI Challenge.
