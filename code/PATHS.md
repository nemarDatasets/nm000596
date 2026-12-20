# Placeholder paths in `code/`

The conversion scripts read the release input and write scratch files at locations that are not included in the dataset. Each location is a placeholder. To re-run a script, replace each placeholder with the location named in the last column.

| file | line | placeholder | what to use instead |
|---|---|---|---|
| `code/bids_common.py` | 5 | `<PATH_TO_DATA>` (default of env var `R`) | directory that holds the release input; or set `R` in the environment |
| `code/convert_to_bids.py` | 25 | `<PATH_TO_DATA>` | same root directory as `R` |
| `code/convert_to_bids.py` | 85 | `<PATH_TO_WORK>/zenodo-1242647/sourcedata_zenodo` | local copy of the Zenodo 1242647 release (weiss mode) |
| `code/convert_to_bids.py` | 340 | `<PATH_TO_WORK>/mrc-conflict/extracted/humanLFPconflicttask/humanLFPconflicttask` | extracted MRC BNDU release (mrc mode) |
| `code/convert_to_bids.py` | 515 | `<PATH_TO_WORK>/osf-vj29w/sourcedata_dl/files/pulvinar_osf` | local copy of OSF project vj29w files (osf mode) |
| `code/convert_to_bids.py` | 614 | `<PATH_TO_WORK>/osf-vj29w/bids/dataset_description.json` | a dataset_description.json to start from (osf mode) |

Any temporary directory works for the `<PATH_TO_WORK>` entries.
