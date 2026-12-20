# Linares_Dataset (Beltrame et al., 2018)

Source: https://doi.org/10.6084/m9.figshare.7396085.v1 (DOI 10.6084/m9.figshare.7396085.v1). The associated publication is Linares, S. N., Beltrame, T., Ferraresi, C., Galdino, G. A. T., & Catai, A. M., “Photobiomodulation effect on local hemoglobin concentration assessed by near-infrared spectroscopy in humans,” *Lasers in Medical Science* (2020), https://doi.org/10.1007/s10103-019-02861-x.

This BIDS dataset contains 1 participant (`sub-01`), no `ses-*` directories (0 sessions), and 1 continuous BrainVision recording: `sub-01_task-linaresdataset_eeg.vhdr`. Its duration is 45.488 seconds (0.0126 hours), sampled at exactly 250.0 Hz. The recording has 5 channels: `Time (s)`, `O2Hb`, `HHb`, `tHb`, and `DiffHb`. The tabular `Time (s)`, `O2Hb`, and `HHb` NIRS traces (as well as the two total/difference hemoglobin traces) were packaged into BrainVision `eeg` containers during this conversion; the BIDS channel type is therefore `EEG` for all five packaged channels.

The recording metadata reports `PowerLineFrequency: n/a` and `SoftwareFilters: n/a`. There are no `*_events.tsv` files because the source recording has no event-marker table or event annotations; it is represented as one continuous recording.

`participants.tsv` contains the single anonymized participant, with unavailable demographic fields recorded as `n/a`. `sub-01/sub-01_scans.tsv` records the BrainVision header and uses `acq_time: n/a` because acquisition time is anonymized. The dataset is licensed under CC-BY-4.0; the repository `LICENSE` contains the official NEMAR publication text.

## Ethics

The study was approved by the Research Ethics Committee of the Federal University of Sao Carlos (UFSCar), Sao Carlos, SP, Brazil (Plataforma Brasil CAAE: 80989017.6.0000.5504; ReBEC registration: RBR-6vgmtb), and participants provided written informed consent (Linares et al., *Lasers Med Sci* 2020, doi:10.1007/s10103-019-02861-x).

## Quality control

`derivatives/neuralreport/` contains four files: `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. The report summarizes 1 analyzed subject, 1/1 recording loaded, 0.0126 hours, 250.0 Hz, and 5 channels, with no worker-specific tags.

## Directory layout

```text
.
├── .bidsignore
├── .gitignore
├── .nemar/
│   └── metadata.json
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── participants.json
├── participants.tsv
└── sub-01/
    ├── eeg/
    │   ├── sub-01_task-linaresdataset_channels.tsv
    │   ├── sub-01_task-linaresdataset_eeg.eeg
    │   ├── sub-01_task-linaresdataset_eeg.json
    │   ├── sub-01_task-linaresdataset_eeg.vhdr
    │   └── sub-01_task-linaresdataset_eeg.vmrk
    └── sub-01_scans.tsv
```
