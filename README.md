[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001320-blue)](https://doi.org/10.82901/nemar.nm001320)

# Grammatical category and the neural processing of phrases - EEG data

This NEMAR copy contains the 20 raw 32-channel BrainVision EEG recordings (20 participants, one continuous recording per participant, 17.25 h) converted from Zenodo version 3 (https://doi.org/10.5281/zenodo.4385970) of "Grammatical category and the neural processing of phrases - EEG data"; the record's 5 companion text files remain in the Zenodo release.

## What this dataset is

Raw scalp EEG (BrainAmp DC, 32 channels, 1000 Hz, BrainVision) from 20 right-handed native English speakers who listened to isochronous streams of monosyllabic words (320 ms per word) built from two-word sequences of four conditions (adjective-noun, adjective-verb, mixed phrase, random) plus two filler conditions, with an attention question after each stream. One continuous recording per participant (`task-phrasetracking`). EEG only: the record's text files are not included. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: Grammatical category and the neural processing of phrases - EEG data
- Source record: Burroughs, Amelia; Kazanina, Nina; Houghton, Conor (2020). Zenodo, version 3, https://doi.org/10.5281/zenodo.4385970 (published 2020-09-30; the newest of the record's three versions, concept DOI 10.5281/zenodo.4019709).
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`).
- Publication: Burroughs, A., Kazanina, N., & Houghton, C. (2021). Grammatical category and the neural processing of phrases. Scientific Reports, 11, 2446. https://doi.org/10.1038/s41598-021-81901-5 . Its data availability statement cites the record's concept DOI 10.5281/zenodo.4019709, and the record's description names the article. Preprint: https://doi.org/10.1101/2020.12.22.423994 .

## What was converted and what was left out

- Converted: the 20 BrainVision recordings of the record (participants P1 to P20; header, marker and data file each), one BIDS recording per participant. The source file names also carry the recording date; the dates are not used. In 4 headers or marker files the source refers to a data or marker file under a different name; that reference was pointed at the file of the same name stem.
- Left out: the record's 5 text files (`markers.README`, `file_list.README`, `file_list.txt`, `file_list_full.txt`, `file_list_P1-4.txt`). They remain available in the source record.
- The BrainVision signal data were not modified. In the 20 marker files the date and time of the `New Segment` marker was replaced by `19000101000000000000`; all other marker positions, types and descriptions are unchanged.

## Participants and recordings

- Participants: 20. The publication states that twenty right-handed native English speakers took part; the record holds one recording for each of P1 to P20, labelled `sub-P01` to `sub-P20`. `participants.tsv` lists the labels only.
- Recordings: 20 continuous recordings, one per participant, 17.25 h in total, measured from the file headers (48 to 59 minutes each).
- Task label `phrasetracking`: listening to the frequency-tagged word streams described in the publication (words at 3.125 Hz, two-word phrases at 1.5625 Hz).
- Events: `events.tsv` lists the BrainVision markers as recorded (`Stimulus/S<code>`, plus `DC Correction` markers). The record's `markers.README` gives the code ranges of six stream types (advp 0-24, rrrv 30-54, rrrr 60-84, avav 90-114, anan 120-144, phmi 150-174) and the response buttons (201 enter, 202 y, 203 n). It also states that the marker files of P5 to P20 are fully corrected, while those of P1 to P4 are corrected only for the avav, anan and phmi streams. The publication names four conditions (AN, AV, MP, RR) and two filler conditions but does not give the mapping to these codes, so no mapping is added here.

## Channels

Each recording has 32 EEG channels (10-20 layout including TP9, TP10, PO9 and PO10) at 1000 Hz, as described in the publication (32 Ag/AgCl electrodes, FCz reference; the reference is not stored as a channel).

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Participants): "Ethical approval for our experimental procedures were obtained from the University of Bristol Faculty of Science ethics board."

## Citation

Please cite the source record (Burroughs, Kazanina & Houghton, 2020, "Grammatical category and the neural processing of phrases - EEG data", https://doi.org/10.5281/zenodo.4385970) and the publication (https://doi.org/10.1038/s41598-021-81901-5).
