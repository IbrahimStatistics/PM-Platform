# Data

This folder is not tracked by Git, except for this README.

## Dataset

Experimental database for detecting and diagnosing rotor broken bar in a
three-phase induction motor. IEEE DataPort, DOI 10.21227/fmnm-bn95,
licence CC BY 4.0. Cite the dataset in any publication or report.

## Layout

- `raw/`: original files exactly as downloaded. Never edit these.
- `interim/`: validated or converted intermediate files (created by scripts).
- `processed/`: features and model inputs (created by scripts).

## How to obtain

Download from IEEE DataPort (a free IEEE account is required) and extract
into `raw/`. The checksum manifest and validation report live in `docs/data/`.