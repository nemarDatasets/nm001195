# Four-speaker EEG dataset (Yan et al., 2024)

This BIDS conversion contains raw, continuous EEG from 16 Mandarin-speaking adults with normal hearing. Each listener attended to one of four simultaneous talkers during 40 trials in an anechoic chamber. The label `task-fourtalkerattention` denotes this four-talker auditory attention experiment.

## Source

Yan, Yujie, Xu, Xiran, Zhu, Haolin, Tian, Pei, Ge, Zhongshu, Wu, Xihong and Chen, Jing (2024). **Four-speaker EEG dataset**. Zenodo, https://zenodo.org/records/10803229 (DOI 10.5281/zenodo.10803229). The record DOI identifies the release. Zenodo gives no separate version string, so `SourceDatasets` uses 1.0.0 for this initial release.

## Scope and conversion

The source archive `EEG_raw.zip` contains one folder per listener. All 16 continuous EEG files and all 16 companion event files are included. The BDF headers use placeholder participant and recording fields and a fixed start of 01.01.85 at 00.00.00. The 16 session metadata files (`recordInformation.json`) are omitted because they contain identifying information. The original speech audio is outside the Zenodo release.

The subject directories contain one EEG BDF per listener, with channel and event tables and acquisition metadata. Durations range from 3,969 to 5,494 seconds and total 70,657 seconds (19.63 hours). The quality report is in `derivatives/neuralreport/report.html`.

## Reading the events

The 16 BDFs in `sourcedata/` preserve the recorder's event lists for comparison with the BIDS tables. They contain an empty signal and an annotation channel. They contribute no additional EEG recording time. The current tree references 32 BDFs in total, including the 16 event files previously omitted when their annotations were converted to tables.

Use the `*_events.tsv` tables for analysis. To read an event BDF directly, use `mne.read_annotations`. A raw signal reader can truncate annotations at the end of the short empty signal. Onsets refer to the accompanying EEG timeline, as in the authors' Neuracle importer. The sample index is the onset in seconds multiplied by 1,000 and rounded.

All 1,284 markers retain their original integer codes and zero durations. Each recording contains codes 1 through 40, usually in pairs about 60 seconds apart. Thirteen event lists contain 80 markers, two contain 81 and one contains 82. Extra occurrences of codes 7, 12 and 22 have been retained.

The `attended_azimuth_deg` column combines the authors' trial assignments in `sb_dir/1.mat`, used by `preprocess_IIR.m`, with the class definitions in Yan et al. The [authors' analysis repository](https://github.com/xuxiran/AAD_4direction_code/tree/8264199ad976cd6d1bd3f7a5c12e08cd53865bde) supplies the assignments.

| Trial codes | Cued azimuth |
| --- | --- |
| 1–10 | +30° |
| 11–20 | −30° |
| 21–30 | +90° |
| 31–40 | −90° |

## Acquisition and signal quality

The Neuracle NeuSen wireless system recorded 64 channels at 1,000 Hz. The files retain 59 scalp EEG channels, four EOG channels and one ECG channel. The BDF prefilter fields indicate DC to 250 Hz. The acquisition reference, ground and mains frequency are undocumented. The conversion preserves the acquisition sampling rate and signal samples. The paper describes further filtering, re-referencing and downsampling for analysis.

The BDF physical dimension reads `?V`. The channel tables use `n/a` because the voltage prefix cannot be verified. Check the scaling before interpreting absolute amplitudes. One P3 channel is marked bad because it stays at the negative amplifier limit.

## Ethics

Zenodo Methods, Participants, and section 2.1 of Yan et al. report the approval.

> The design of the experiment was planned in accordance with ethics guidelines and was approved by the Peking University Institutional Review Board.

## Licence and citation

The Zenodo release uses CC-BY-4.0. See `LICENSE`. Please cite the dataset and both papers identified by the authors.

- Yan et al. (2024). [Auditory Attention Decoding in Four-Talker Environment with EEG](https://doi.org/10.21437/Interspeech.2024-739). Interspeech, 432–436.
- Xu et al. (2024). [A DenseNet-Based Method for Decoding Auditory Spatial Attention with EEG](https://doi.org/10.1109/ICASSP48485.2024.10448013). ICASSP, 1946–1950.

## Recording Parameters and File Organization

All 16 EEG recordings (`sub-01` through `sub-16`) were acquired at a sampling rate of **1000 Hz** (64 channels: 59 EEG, 1 ECG, 4 EOG).

### BIDS Directory Layout
- `dataset_description.json`, `participants.tsv`, `README.md`, `CHANGES`, `LICENSE`: dataset-level metadata and documentation.
- `sub-01/eeg/` through `sub-16/eeg/`: raw BioSemi/Neuracle `.bdf` EEG recordings with corresponding `*_eeg.json`, `*_channels.tsv`, and `*_events.tsv` sidecars.
- `sourcedata/sub-01/` through `sourcedata/sub-16/`: 16 per-subject NeuSen Recorder event annotation files (`*_task-fourtalkerattention_events.bdf`).
- `derivatives/neuralreport/report.html`: automated QC report.
