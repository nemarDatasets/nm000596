[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000596-blue)](https://doi.org/10.82901/nemar.nm000596)

# PulvinarInfluence (Hermes & Bilderbeek, 2026)

Single-trial cortico-cortical evoked potential (CCEP) epochs recorded with intracranial EEG during single-pulse electrical stimulation of the pulvinar. This is a derivative dataset: the signals are the response windows released by the authors, not continuous recordings.

The study describes twelve patients (preprint, doi:10.1101/2025.03.11.642694). The OSF release holds files for nine of them, and all nine are included here.

The original source files (the release MAT files and tables) are not part of this NEMAR copy; NEMAR removed them on 2026-12-25. They are available from the OSF project, https://osf.io/vj29w/.

NEMAR BIDS release of OSF project vj29w 'PulvinarInfluence' (https://osf.io/vj29w/). The OSF project is released under CC-BY-NC-SA-4.0; the licence text is in `LICENSE`.


## Citation

- Dataset: Dora Hermes, Jordan Bilderbeek. "PulvinarInfluence". OSF, 2026. https://doi.org/10.17605/osf.io/vj29w. `Authors` in dataset_description.json lists these two creators of the OSF record. The OSF title is "PulvinarInfluence"; the creators and year are added to `Name` because the title alone is very short.
- Article: Jordan A. Bilderbeek, Nicholas M. Gregg, Maria Guadalupe Yanez-Ramos, Harvey Huang, Morgan Montoya, Peter Brunner, Jon T. Willie, Jamie J. Van Gompel, Gregory A. Worrell, Kai J. Miller, Dora Hermes. "Pulvinar Subregions Influence Select Cortical Pathways in Humans". J Neurosci 2026, doi:10.1523/jneurosci.1604-25.2026.

## Source

- Source dataset: OSF project vj29w "PulvinarInfluence", https://osf.io/vj29w, DOI 10.17605/osf.io/vj29w. OSF gives this project no version number; `Version` "1" in `SourceDatasets` stands for the project as last modified on 2026-06-22.
- Licence: OSF project vj29w explicitly carries "CC BY-NC-SA 4.0" (CC-BY-NC-SA-4.0); the official legal text is in `LICENSE`. This licence belongs to the OSF dataset that this deposit converts. It is distinct from the companion J Neurosci publication (doi:10.1523/jneurosci.1604-25.2026), which is cited for the study but is not the licence source.
- The OSF project has no README and no continuous iEEG: per subject only electrodes.tsv / channels.tsv, plus derivatives.

## Why this is a DERIVATIVE dataset
The only voltage time series in the release are the authors' single-trial response windows from the upstream COD files (`derivatives/COD/` in the OSF project): per recorded electrode `cod_elecs(i).V` = samples x trials, starting
just after each stimulation pulse. The first sample of each window lies 0.0031-0.0155 s after the pulse and the last sample
0.9995-0.9998 s after it (per file, from `t_win`); the pulse itself is never inside the window. They are written here, one run per subject x stimulation pair (`acq-<release label>`), trials concatenated
(`RecordingType` = epoched): runs are discontinuous at every trial boundary. The other COD fields (`cod`, `p_val`, `snr`,
`ep`, `projtR`, `parms_time`) are decomposition outputs and are available only in the release MAT files on OSF.

Processing before release: the preprint (doi:10.1101/2025.03.11.642694) describes trial segmentation, DC-offset correction, adjusted common average
re-referencing and baseline subtraction before the response analysis. The release does not state which of these steps are already applied to `cod_elecs(i).V`.

## Contents
- 9 participants (labels as released, e.g. `sub-07a`), 9 sessions (`ses-ieeg01`, one per participant), task `ccep`, 26 runs (BrainVision `.vhdr` recordings, one per stimulation pair), 524 trials, 0.1441 h of epoched signal (trials x window length; all electrodes of a run share the same trials).
- Sampling rates (per run, from the release time vectors `t_win`): 2000 Hz (8 runs), 2048 Hz (3 runs), 4800 Hz (15 runs). The release channels.tsv files list 2048 Hz for some subjects whose COD windows are sampled differently; the COD time vector is used.
- Channels per run (recorded electrodes, from the release channels.tsv and `code/conversion_report.json`): 114, 115, 116, 150, 159, 160, 162, 163, 164, 192, 193 (x2), 194 (x2), 198 (x2), 199, 200, 204 (x2), 205, 206, 225 (x4). Per run:

| participant | run (`acq-`) | channels | sampling (Hz) | trials |
|---|---|---|---|---|
| sub-01 | LK1LK2 | 194 | 2048 | 8 |
| sub-01 | LK2LK3 | 193 | 2048 | 13 |
| sub-01 | LK3LK4 | 192 | 2048 | 9 |
| sub-02 | RKpul1RKpul2 | 164 | 4800 | 5 |
| sub-02 | RKpul2RKpul3 | 163 | 4800 | 9 |
| sub-02 | RKpul3RKpul4 | 162 | 4800 | 6 |
| sub-03 | H1H26mA200 | 206 | 2000 | 24 |
| sub-03 | H2H36mA200 | 205 | 2000 | 33 |
| sub-03 | H3H46mA200 | 204 | 2000 | 27 |
| sub-03 | H4H56mA200 | 204 | 2000 | 37 |
| sub-05 | LPUL1LPUL2 | 116 | 4800 | 17 |
| sub-05 | LPUL2LPUL3 | 115 | 4800 | 20 |
| sub-05 | LPUL3LPUL4 | 114 | 4800 | 20 |
| sub-07a | RPLV2RPLV3 | 193 | 4800 | 34 |
| sub-07a | RPLV3RPLV4 | 194 | 4800 | 35 |
| sub-08 | RPV1RPV2 | 200 | 4800 | 12 |
| sub-08 | RPV2RPV3 | 199 | 4800 | 12 |
| sub-08 | RPV3RPV4 | 198 | 4800 | 12 |
| sub-08 | RPV4RPV5 | 198 | 4800 | 12 |
| sub-10 | RPV3RPV4 | 150 | 4800 | 12 |
| sub-11 | LK2LK3 | 160 | 4800 | 10 |
| sub-11 | LK3LK4 | 159 | 4800 | 12 |
| sub-12 | PR1PR26mA200 | 225 | 2000 | 41 |
| sub-12 | PR2PR36mA200 | 225 | 2000 | 40 |
| sub-12 | PR3PR46mA100 | 225 | 2000 | 32 |
| sub-12 | PR4PR56mA200 | 225 | 2000 | 32 |

- Channels: one per recorded electrode (`projection_electrode`), type and units (µV) from the release channels.tsv.
- Values: float32 BrainVision; each value equals the float32 cast of the release float64 value (read back for every run). The
  release values are not float32-representable, so the runs differ by float32 rounding (max relative difference 5.96e-08;
  code/precision_report.json); the exact float64 values are in the release COD MAT files on OSF.
- `events.tsv`: one `epoch` row per trial with the stimulation pair, the release label and the pulse time relative to the
  first sample of the epoch.
- Electrodes: the release electrodes.tsv per subject, all columns verbatim (coordinates, hemisphere, seizure_zone, Destrieux
  labels), as `space-Other` (the release does not state the space or units); only `size` 'NaN' (191 cells) and
  `hemisphere` '-' (254 cells) are written as n/a. In sub-03 the COD electrode labels differ from the release
  channels/electrodes labels (e.g. COD `A1` vs `AR1`); the COD labels are kept verbatim as channel names. The release MNI coordinate
  table and the release channels.tsv files are not included here; they are available on OSF.
- `PowerLineFrequency` = 60 (Mayo Clinic, USA; Bilderbeek et al.).

## Conversion

- Script: `code/convert_to_bids.py` (mode `osf`), with helpers in `code/bids_common.py`. Both are described in `code/README.md`; the input and scratch paths are placeholders listed in `code/PATHS.md`.
- Each run is written as BrainVision float32 (`.eeg`, `.vhdr`, `.vmrk`) with a sidecar `_ieeg.json`; every run is read back and compared with the release values (`code/summary.json`: `rt_all` true for all 26 runs).
- The script also writes a `sourcedata/` copy of the release. That copy is not part of this repository.

## Ethics

"SPES was delivered under a Mayo Clinic and Washington University in St. Louis Institutional Review Board approved study, and all patients provided informed consent."

Quoted from the study preprint (Bilderbeek et al. 2025, bioRxiv, doi:10.1101/2025.03.11.642694), later published as doi:10.1523/JNEUROSCI.1604-25.2026.

## Licence and ethics status

- Licence recorded for this deposit: CC-BY-NC-SA-4.0, from OSF project vj29w (https://osf.io/vj29w/), with the official text in `LICENSE`.
- `EthicsApprovals` in dataset_description.json holds the sentence quoted under Ethics.

## Privacy and Screening

- All 52/52 BrainVision header and marker files (`26` `.vhdr` and `26` `.vmrk` across 9 participants / 26 runs) passed automated identifier screening with 0 findings, and all 26/26 float32 `.eeg` recordings were verified finite with 0 NaN/Inf values and 0 flat channels (`0.1441 h` total).
- This version contains no MATLAB files. The release COD MAT files are present only in earlier commits of this repository.

## Directory layout

```
dataset_description.json          BIDS metadata (Name, License, DatasetType derivative, SourceDatasets = OSF vj29w)
README                            this file
CHANGES                           version history
LICENSE                           CC-BY-NC-SA-4.0 licence text
participants.tsv, participants.json
task-ccep_events.json             events column descriptions
code/                             conversion script, helper module, reports and PATHS.md
derivatives/neuralreport/         automated signal quality report
sub-<label>/ses-ieeg01/ieeg/      per participant: BrainVision runs, events, channels, electrodes
```

## At a glance

- 9 participants, 9 sessions (`ses-ieeg01`), 26 runs, 524 trials; task `ccep` (derivative BIDS conversion; details in Conversion above).
