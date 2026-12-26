[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002006-blue)](https://doi.org/10.82901/nemar.nm002006)

# Linares_Dataset (Beltrame et al., 2018)

This derivative contains forearm muscle near-infrared spectroscopy (NIRS) from 12 healthy participants during photobiomodulation. The measurements describe local oxygenation over the flexor carpi ulnaris. They have no EEG reference and do not measure brain activity.

## Source

Thomas Beltrame, *Linares_Dataset*, Figshare version 1, DOI 10.6084/m9.figshare.7396085.v1, https://doi.org/10.6084/m9.figshare.7396085.v1. The [versioned DataCite record](https://api.datacite.org/dois/10.6084/m9.figshare.7396085.v1) specifies CC-BY-4.0. See LICENSE for the terms.

The study is [Linares et al. (2020)](https://doi.org/10.1007/s10103-019-02861-x). Chapter 4 of the [first author's thesis](https://hdl.handle.net/20.500.14289/14362) identifies the paper by DOI and provides its Portuguese text with additional methods. Only Study 1 is represented here.

## Scope and processing

The sole source file, `Linares_Dataset.csv`, contributes all 11,373 rows. Each participant has one continuous SNIRF file at 1 Hz. Elapsed seconds define the time axis independently for each series. The combined sample duration is 11,373 seconds (3.1592 hours). The CSV itself and the original participant identifiers are omitted.

The Artinis Medical Systems Oxymon System acquired continuous-wave NIRS at 10 Hz using 762 and 844 nm light. The authors exported at 1 Hz by linear interpolation and averaged the measurements at 30 and 35 mm. The deposit provides neither the raw intensities nor separate traces for each distance.

Each SNIRF data block contains O2Hb (HbO) and HHb (HbR) in micromoles per litre. The two auxiliary arrays preserve the supplied tHb (sum) and DiffHb (difference) with their original rounding. The two channel rows describe the primary signals. Each combines both wavelengths. S1 and D1 represent one virtual pair for the average. Their local coordinates encode only the mean separation of 32.5 mm and have no anatomical interpretation. The epoch timestamp is a fixed anonymization placeholder.

## Task and events

`task-photobiomodulation` covers placebo and four 40-second LED exposures. Each events table groups consecutive rows with the same nonempty Comments value. PRE and POST mark periods before and after exposure, POST/PRE spans the interval between placebo and the first intervention, PLACEBO marks sham exposure, and INTERVENTION_01 through INTERVENTION_04 identify successive LED exposures. The 65 samples with empty comments remain in the signals without an event label.

## Ethics

Study 1, section 4.2, pp. 50–51 of the thesis, states in Portuguese

> Os dados foram coletados em setembro de 2017 e foi realizado de acordo com os princípios da Declaração de Helsinque (1964), aprovado pelo Comitê de Ética em Pesquisa em Seres Humanos da Universidade Federal de São Carlos, São Carlos, SP , Brasil, sob número de protocolo 13573013.1.0000.5504 e realizado de acordo com as normas que regulamentam as pesquisas envolvendo seres humanos (Resolução 466 de 2012, Conselho Nacional de Saúde). Após concordarem em participar do estudo, todos os participantes assinaram um termo de consentimento livre e esclarecido.

## Quality control and earlier conversion

The NeuralReport under `derivatives/neuralreport/` covers the 12 SNIRF files and their two primary channels. The earlier BrainVision export joined participants and treated elapsed time as a voltage. Its files are retained under `sourcedata/legacy/` for preservation only. Disregard its EEG labels, device metadata, units and sampling rate. It adds no participants or recording time.

## Directory layout

- `participants.tsv` and `participants.json` define the 12 participant labels.
- `sub-*/nirs/` contains one SNIRF recording, its acquisition JSON, a channels table and an events table per participant.
- The three root `task-photobiomodulation_*.json` files describe shared fields and event labels.
- `derivatives/neuralreport/` contains the HTML report, summary JSON, derivative description and README.
- `sourcedata/legacy/` contains the superseded BrainVision files, channel and scan tables and a corrected sidecar. BrainVision was an export format. The instrument was the Artinis Oxymon System.
