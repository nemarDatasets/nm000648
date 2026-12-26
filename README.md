# An fNIRS Study using the Luria Neuropsychological Battery for Older Adults: Pilot fNIRS Data, Analysis Plan, and Preliminary Code

fNIRS recordings from a pilot study with 5 community-dwelling older adults during the Luria Neuropsychological Diagnosis for Adults 2 (Luria DNA-2) battery. BIDS-NIRS conversion of the authors' SNIRF files.

## Source

- Zenodo record: https://zenodo.org/records/25597920 (DOI https://doi.org/10.5281/zenodo.25597920), published 2026-12-24.
- Creators: Alzola Bordón, Patricia; Díez, Emiliano; Contador, Israel (University of Salamanca).
- Study protocol: preregistered by the authors on OSF Registries on 2026-09-11 (registration NEJPB; link in `ReferencesAndLinks` of dataset_description.json). It is the protocol, not the source of the recordings.
- Related article listed by the Zenodo record: https://doi.org/10.1111/jnp.70096

## Licence

CC BY 4.0, as stated by the Zenodo record. See LICENSE.

## Ethics

From the authors' OSF preregistration of this study protocol (NEJPB, linked in `ReferencesAndLinks`), which also describes the pilot testing with N = 5 participants:

> This protocol has been approved by the Bioethics Committee of the University of Salamanca (ID: 1167) and adheres to the fundamental principles set out in the Declaration of Helsinki (1964-2013).

## Contents

- 5 participants (sub-P01 to sub-P05, the labels used by the source), one recording each, task `luriadna2`, 4.6 h in total.
- NIRx NIRScout, 16 sources, 16 detectors, 78 continuous-wave channels (39 pairs at 760 and 850 nm), sampled at 3.90625 Hz (3.91 Hz when rounded).
- 2329 events in the events.tsv files; `trial_type` is the stimulus name stored in the source SNIRF file.
- derivatives/fnirs-montage/: montage description. derivatives/neuralreport/: signal quality report.
- participants.tsv holds only participant_id; the source gives no per-participant demographics.

## Conversion

The signal and time arrays of all 5 recordings were compared with `fNIRS_pilot_snirfs.zip` of the Zenodo record and are identical. SNIRF metadata tags were reduced during conversion (subject label, technical tags only; measurement date and time are the placeholders 1970-01-01 and 00:00:00Z). Optode positions are kept as stored in the source files.

## Not included

The analysis plan document and the two preliminary notebooks of the Zenodo record are not part of this copy, and there is no sourcedata/ folder. Get them from the Zenodo record.

## Code

code/ holds the conversion scripts and the reports written when the data were first converted from the OSF project. Those reports predate the Zenodo record, so their licence and source statements are out of date; this README and dataset_description.json are current. Re-running the conversion needs the source files downloaded from the Zenodo record.
