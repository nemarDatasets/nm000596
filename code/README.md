# Conversion code

## Files

- `convert_to_bids.py`: conversion script. Usage: `python convert_to_bids.py osf <out_tree>` (modes `weiss`, `mrc`, `osf`). Prints `CONVERT_DONE` when every run reads back exactly.
- `bids_common.py`: helper functions (TSV/JSON writers, BrainVision header writer, MAT header scrubbing, electrode helpers). The root directory is read from the `R` environment variable.
- `conversion_report.json`: per-run report (channels, sampling rate, trials, round-trip check, MD5).
- `precision_report.json`: per-run float32 rounding check against the release float64 values.
- `summary.json`: run-level summary of the conversion.

## Source files

The script also writes a `sourcedata/` copy of the release, and `summary.json` reports the check of that copy (`sourcedata_identical_after_header`). The copy is not part of this repository; the release files are at https://osf.io/vj29w/.

## Requirements

Third-party Python packages imported (not shipped): `h5py`, `mne`, `numpy`, `scipy`. Every other import resolves to the Python standard library or to a file in this `code/` folder.

## Paths

The scripts use placeholders (`<PATH_TO_DATA>`, `<PATH_TO_WORK>`) where the release input and scratch locations go. `PATHS.md` lists each placeholder, its line and what to substitute.
