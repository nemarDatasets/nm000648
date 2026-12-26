# Review packet: osf_2k9mt

> Superseded. This packet records the first conversion from the OSF project, before the authors published the recordings under CC BY 4.0 (https://doi.org/10.5281/zenodo.25597920, 2026-12-24). Its statements that the licence is unknown and that the copy is not for publication no longer apply; see the README and LICENSE at the dataset root.

- cid: osf:2k9mt | family: snirf | census format: snirf | device: unknown | licence: unknown | census hours 4.6 | census participants 5
- BIDS tree: <local>/fnirs-bids-20261104/<work>/osf_2k9mt/bids
- converter snapshot: <local>/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids (commit 4efc8a880f)
- dataset config: <local>/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids/configs/osf_2k9mt.json

## Gate report
```json
{
 "id": "osf_2k9mt",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 151,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 105,
   "warning:JSON_KEY_RECOMMENDED": 46
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 5,
  "ok": 5,
  "data_exact": 5,
  "n_times_ok": 5,
  "time_equal": 5,
  "mne_ok": 5
 },
 "events": {
  "expected": 2329,
  "tsv": 2329,
  "src_stim_rows": 2329,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 36,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 36,
 "bytes": 45053867,
 "subjects": 5,
 "hours": 4.6,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 5, 'duplicates_by_fingerprint': 0}; selected 5; ok 5; fail 0; subjects 5 (census measured 5); hours 4.6; subject rules {'bids': 5}
- errors: 0
- first and last recordings (of 5):
  - {"bids": "sub-P01/nirs/sub-P01_task-luriadna2_nirs.snirf", "n_times_src": 11114, "n_times_out": 11114, "n_ch_src": 78, "data_exact": true, "time_equal": true, "events_src": 324, "events_tsv": 324, "events_from": "snirf_stim", "fs": 3.90625, "duration_s": 2845.18, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 78}}
  - {"bids": "sub-P02/nirs/sub-P02_task-luriadna2_nirs.snirf", "n_times_src": 13806, "n_times_out": 13806, "n_ch_src": 78, "data_exact": true, "time_equal": true, "events_src": 523, "events_tsv": 523, "events_from": "snirf_stim", "fs": 3.90625, "duration_s": 3534.34, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 78}}
  - {"bids": "sub-P03/nirs/sub-P03_task-luriadna2_nirs.snirf", "n_times_src": 13237, "n_times_out": 13237, "n_ch_src": 78, "data_exact": true, "time_equal": true, "events_src": 438, "events_tsv": 438, "events_from": "snirf_stim", "fs": 3.90625, "duration_s": 3388.67, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 78}}
  - {"bids": "sub-P04/nirs/sub-P04_task-luriadna2_nirs.snirf", "n_times_src": 13322, "n_times_out": 13322, "n_ch_src": 78, "data_exact": true, "time_equal": true, "events_src": 523, "events_tsv": 523, "events_from": "snirf_stim", "fs": 3.90625, "duration_s": 3410.43, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 78}}
  - {"bids": "sub-P05/nirs/sub-P05_task-luriadna2_nirs.snirf", "n_times_src": 13208, "n_times_out": 13208, "n_ch_src": 78, "data_exact": true, "time_equal": true, "events_src": 521, "events_tsv": 521, "events_from": "snirf_stim", "fs": 3.90625, "duration_s": 3381.25, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 78}}
- aggregates over recordings: {'data_exact': 5, 'time_equal': 5, 'mne_ok': 5, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 5, 'events_from_snirf_stim': 5}

## Tree (top level + first subject; tree total 36 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-P01
- sub-P02
- sub-P03
- sub-P04
- sub-P05
- task-luriadna2_events.json
- sub-P01/nirs/sub-P01_task-luriadna2_nirs.snirf
- sub-P01/nirs/sub-P01_task-luriadna2_nirs.json
- sub-P01/nirs/sub-P01_optodes.tsv
- sub-P01/nirs/sub-P01_coordsystem.json
- sub-P01/nirs/sub-P01_task-luriadna2_channels.tsv
- sub-P01/nirs/sub-P01_task-luriadna2_events.tsv

## dataset_description.json
```
{
  "Name": "Neural Correlates of the Luria Neuropsychological Battery for Older Adults: Raw data and preprocessing pipeline for fNIRS pilot study",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "unknown",
  "Authors": [
    "Alzola, Patricia",
    "Díez, Emiliano",
    "Contador, Israel"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/2k9mt",
    "https://osf.io/2k9mt"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "4efc8a880f",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/2k9mt",
      "URL": "https://osf.io/2k9mt"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-P01
sub-P02
sub-P03
sub-P04
sub-P05

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Neural Correlates of the Luria Neuropsychological Battery for Older Adults: Raw data and preprocessing pipeline for fNIRS pilot study

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This repository contains the data and analytical resources from a pilot study involving community-dwelling older adults (N = 5). The primary goal of this research was to evaluate the feasibility of using functional near-infrared spectroscopy (fNIRS) during the application of the Luria [...]

## Source

- Repository: osf (osf:2k9mt)
- Dataset DOI: https://doi.org/10.17605/osf.io/2k9mt
- URL: https://osf.io/2k9mt
- Creators (repository metadata): Alzola, Patricia; Díez, Emiliano; Contador, Israel
- Publication year: 2026
- Licence stated by the source: unknown (no licence stated; private copy, not for redistribution)

## Contents of this copy

- Recordings converted: 5 of 5 selected (snirf files in the release); subjects: 5; total duration: 4.6 h.
- fNIRS recording files found by the census, by format: {'snirf': 5}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'ipynb': 2, 'docx': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): luriadna2.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 390}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 5 converted subjects. The release has no per-subject demographic table, so only participant_id is given.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 5 of 5 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). Coordinate frame: Optode positions as stored in the source SNIRF files, not transformed. The source files were written by MNE-Python with the tag MNE_coordFrame=4 (MNE head frame: RAS, origin midway between LPA and RPA, x through RPA, y through the nasion; the nasion, LPA and RPA are stored among the probe landmarks), in metres. The files do not state whether the positions were digitised or taken from a template.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 2329 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: 01_01|start_play; 01_04|start_play; 08_INST2|start_play; 08_INST|start_play; 08_TASK|start; 08_TIEMPO|stop_waiting; 09_START_TRAINING|start_play; 09_START|start; 01_04|start_recording; 09_TIME|stop_waiting; 10_INST2|start_play; 10_START_TRAINING|start_play.

## Known gaps

- no associated paper identified.
- no licence stated by the source.


```
## sample sub-P01/nirs/sub-P01_task-luriadna2_nirs.json
```
{
  "TaskName": "luriadna2",
  "SamplingFrequency": 3.90625,
  "NIRSChannelCount": 78,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 16,
  "RecordingDuration": 2845.18,
  "RecordingType": "continuous"
}

```
## sample sub-P01/nirs/sub-P01_task-luriadna2_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D8 760	NIRSCWAMPLITUDE	S1	D8	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D9 760	NIRSCWAMPLITUDE	S2	D9	760.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D8 760	NIRSCWAMPLITUDE	S3	D8	760.0	n/a	good
S3_D9 760	NIRSCWAMPLITUDE	S3	D9	760.0	n/a	good
S4_D1 760	NIRSCWAMPLITUDE	S4	D1	760.0	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D11 760	NIRSCWAMPLITUDE	S4	D11	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S5_D10 760	NIRSCWAMPLITUDE	S5	D10	760.0	n/a	good
S5_D16 760	NIRSCWAMPLITUDE	S5	D16	760.0	n/a	good
S6_D2 760	NIRSCWAMPLITUDE	S6	D2	760.0	n/a	good
S6_D4 760	NIRSCWAMPLITUDE	S6	D4	760.0	n/a	good
S6_D12 760	NIRSCWAMPLITUDE	S6	D12	760.0	n/a	good
S7_D3 760	NIRSCWAMPLITUDE	S7	D3	760.0	n/a	good
S7_D5 760	NIRSCWAMPLITUDE	S7	D5	760.0	n/a	good
S7_D14 760	NIRSCWAMPLITUDE	S7	D14	760.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S9_D7 760	NIRSCWAMPLITUDE	S9	D7	760.0	n/a	good
S10_D4 760	NIRSCWAMPLITUDE	S10	D4	760.0	n/a	good
S10_D13 760	NIRSCWAMPLITUDE	S10	D13	760.0	n/a	good
S11_D5 760	NIRSCWAMPLITUDE	S11	D5	760.0	n/a	good
S11_D15 760	NIRSCWAMPLITUDE	S11	D15	760.0	n/a	good
S12_D4 760	NIRSCWAMPLITUDE	S12	D4	760.0	n/a	good
S12_D12 
```
## sample sub-P01/nirs/sub-P01_task-luriadna2_events.tsv
```
onset	duration	trial_type	value
293.725074	0.0	start_experiment	268.0
295.780266	0.0	rs_oe	267.0
376.049203	0.0	start_experiment	268.0
377.708487	0.0	rs_oe	267.0
455.402678	0.0	start_experiment	268.0
457.069309	0.0	rs_oe	267.0
487.131229	0.0	rs_ce	266.0
517.22032	0.0	rs_oe	267.0
547.310404	0.0	rs_ce	266.0
577.497108	0.0	rs_oe	267.0
607.578262	0.0	rs_ce	266.0
637.87256	0.0	rs_oe	267.0
667.969985	0.0	rs_ce	266.0
705.37503	0.0	end_resting_state	262.0
831.04976	0.0	start_item_resting|item_01	269.0
858.060993	0.0	stop_item_resting|item_01	286.0
866.886024	0.0	01_INST|start_play	31.0
876.415739	0.0	01_01|start_play	1.0
881.335445	0.0	01_01|start_recording	2.0
884.249329	0.0	01_01|stop_recording	3.0
885.984999	0.0	01_02|start_play	4.0
887.473453	0.0	01_02|start_recording	5.0
889.869483	0.0	01_02|stop_recording	6.0
890.552564	0.0	01_03|start_play	7.0
892.508065	0.0	01_03|start_recording	8.0
893.540354	0.0	01_03|stop_recording	9.0
895.295363	0.0	01_04|start_play	10.0
897.483838	0.0	01_04|start_recording	11.0
898.361629	0.0	01_04|stop_recording	12.0
900.335485	0.0	01_05|start_play	13.0
902.453909	0.0	01_05|start_recording	14.0
904.133856	0.0	01_05|stop_recording	15.0
906.424319	0.0	01_06|start_play	16.0
909.644339	0.0	01_06|start_recording	17.0
912.55949	0.0	01_06|stop_recording	18.0
913.215202	0.0	01_07|start_play	19.0
916.083865	0.0	01_07|start_recording	20.0
918.280771	0.0	01_07|stop_recording	21.0
919.295828	0.0	01_08|start_play	22.0
921.145753	0.0	01_08|start_recording	23.0
923.60
```
## sample sub-P01/nirs/sub-P01_optodes.tsv
```
name	type	x	y	z
S1	source	-0.0370883	0.110824	0.0512002
S2	source	0.0337928	0.110741	0.0515071
S3	source	-0.00126631	0.119756	0.02673
S4	source	-0.00176274	0.0971384	0.10147
S5	source	-0.00243796	-0.0474073	0.128626
S6	source	-0.0533869	0.0890464	0.0735446
S7	source	0.0496117	0.0892939	0.0738442
S8	source	-0.0413445	-0.0117796	0.13495
S9	source	0.0368664	-0.0113972	0.135367
S10	source	-0.0721639	0.0730645	0.0179371
S11	source	0.0684915	0.0734965	0.0186764
S12	source	-0.0791259	0.0514093	0.05737
S13	source	0.0753101	0.0522688	0.057877
S14	source	-0.0600157	-0.0466713	0.100324
S15	source	0.0561054	-0.0462695	0.101057
S16	source	-0.00223314	0.0284335	0.141276
D1	detector	-0.00150014	0.116144	0.0665073
D2	detector	-0.0310163	0.0947875	0.0934339
D3	detector	0.0273115	0.0949071	0.0935335
D4	detector	-0.0665711	0.0814158	0.0470168
D5	detector	0.0627979	0.0817659	0.0475306
D6	detector	-0.0347287	-0.0472886	0.121559
D7	detector	0.0303764	-0.0470675	0.122089
D8	detector	-0.0306929	0.11544	0.0206075
D9	detector	0.0277208	0.11523	0.0210002
D10	detector	-0.00239829	-0.0112413	0.145012
D11	detector	-0.00201181	0.0653502	0.125507
D12	detector	-0.0647669	0.0581426	0.0908426
D13	detector	-0.080942	0.044093	0.0206568
D14	detector	0.0606513	0.0588241	0.0911772
D15	detector	0.0772242	0.0450068	0.0213482
D16	detector	-0.00235726	-0.0725018	0.0976718

```
## sample sub-P01/nirs/sub-P01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "m",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source SNIRF files, not transformed. The source files were written by MNE-Python with the tag MNE_coordFrame=4 (MNE head frame: RAS, origin midway between LPA and RPA, x through RPA, y through the nasion; the nasion, LPA and RPA are stored among the probe landmarks), in metres. The files do not state whether the positions were digitised or taken from a template."
}

```
