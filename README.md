# Body image and implicit interoception dataset

Body image and implicit interoception dataset (raw EEG and EGG)

This is a BIDS conversion of the open dataset "Body image and implicit interoception dataset" from Anglia Ruskin University (ARU) Figshare, version 2, DOI 10.25411/aru.13296314, licensed CC-BY-4.0, by Jennifer Todd and Jane Aspell. The original publication is https://doi.org/10.1016/j.cortex.2021.07.006.

Conversion scope:
- Source: Figshare article 13296314 v2, 108 files (87 data files plus duplicates). The source contains BrainVision recordings named participant XXX.vhdr/.vmrk/.eeg for 36 participants.
- Converted: 29 participants where .eeg data were available at source (participants 008,018,019,022,025,026,028,029,033,036,037,041,042,043,046,047,049,051,052,061,063,064,068,070,071,072,078,079,080). Each converted to one BIDS run with task-bodyimage.
- Omitted: 7 participants whose .vhdr referred to missing .eeg files at source (053,054,055,073,074,075,077) – their .eeg was not present in the Figshare record and could not be converted. Also omitted duplicate prefixed files (25619*_participant) that were download artifacts containing identical content to the clean files, and body image data.xlsx (behavioral spreadsheet not converted, referenced by DOI). No raw files were altered; signal data copied byte-for-byte.

Participants:
- Upstream states 36 participants. This BIDS tree contains 29 participants with available EEG recordings (participants_tree=29, participants_upstream=36). The 7 participants without EEG files at source are documented above; this reconciles the count difference and no participants were merged or split. Each sub- label corresponds to one real person (sub-008, sub-018, etc.).

Task and labels:
- task-bodyimage: implicit interoception paradigm assessing heartbeat evoked potentials and gastric-alpha phase-amplitude coupling during body image questionnaire conditions, as described in Todd & Aspell, Cortex 2021. Session labels absent (single session per participant). Run 01 only.
- Channel types: 32 EEG channels (Fp1..PO10) and 6 electrogastrography channels (EGG1-6) recorded at 500 Hz, 16-bit, with no filtering or preprocessing applied at source (raw BrainVision Recorder 1.21). EGG channels are typed as MISC (electrogastrography) per BIDS, EEG as EEG.

Recording hours: header-measured sum across 29 BrainVision files (Calculated from BrainVision headers, 500 Hz sampling, duration = n_samples/sfreq).
Channel counts: 38 per recording (32 EEG + 6 EGG). Sampling rates: acquisition 500 Hz, deposited 500 Hz (no resampling).

Ethics: "Prior to data collection, ethics approval was obtained from relevant ethics committee at Anglia Ruskin University (approval code: FST/FREP/17/75)." Source: Todd et al., Cortex 2021 paper for this cohort.

License: CC-BY-4.0 as per source record https://aru.figshare.com/articles/dataset/Body_image_and_implicit_interoception_dataset/13296314/2.

Source citation: Versioned DOI https://doi.org/10.25411/aru.13296314 version 2, title "Body image and implicit interoception dataset", authors Jennifer Todd and Jane Aspell, published 2021-04-14.


## Channel Mapping & Release Scope
Each recording in this release contains 32 EEG channels (`Fp1`–`PO10`, typed `EEG`) and 6 electrogastrography channels (`EGG1`–`EGG6`, typed `MISC` in `channels.tsv`). No ECG channel is present in these converted recordings (ECG was not included in this release).

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `task-bodyimage_eeg.json`, `CHANGES`, `LICENSE`, `README.md`
- `sub-*/eeg/`: 29 subject directories (`sub-008`..`sub-080`), each containing one BrainVision recording (`sub-*_task-bodyimage_run-01_eeg.{vhdr,vmrk,eeg}`) with BIDS sidecars (`_eeg.json`, `_channels.tsv`, `_events.tsv`)
- `derivatives/neuralreport/`: NeuralReport QC summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`)
