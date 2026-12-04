[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001079-blue)](https://doi.org/10.82901/nemar.nm001079)

# Cerebrovascular Dynamics in LVAD Patients

## What this dataset is

BIDS (derivative) fNIRS dataset: Cerebrovascular Dynamics in LVAD Patients. This deposit contains 16 participant(s); 2 session label(s); 31 SNIRF recording(s); task(s): nirs. Source record: https://doi.org/10.7910/DVN/6NJD1E.
Derivative BIDS dataset converted from the Harvard Dataverse release doi:10.7910/DVN/6NJD1E (CC0-1.0; see SourceDatasets in dataset_description.json): prospective observational study of cerebral hemodynamics in end-stage heart failure patients receiving a left ventricular assist device (LVAD). Sixteen patients have a preoperative NINscan fNIRS session (ses-preop); fourteen also have a 1-month postoperative session (ses-postop; sub-01 has two post-op files, run-01 with a single 'A' event and run-02). participants.tsv carries age and sex from the source metadata spreadsheet.

Each recording holds NINscan continuous-wave amplitudes in device counts: per 25 Hz scan cycle (10 subframes at the 250 Hz device tick, re-derived from every event file's counter-vs-wall-clock slope), each of 8 source drives contributes an SRC (source on) and BKG (all sources off) reading on 8 detectors. The stored CW amplitude is the SRC reading copied unchanged; the paired BKG reading is in SNIRF aux channels BKG_S<pos>_D<det>_<wavelength> on the same time vector, so the demodulated intensity SRC - BKG (which readers should compute before optical-density conversion) is exactly recoverable with no processing applied. The 8 drives form 4 co-located dual-wavelength source positions (S1 = drives 0/1, S2 = 2/3, S3 = 4/5, S4 = 6/7) x 8 detectors x 2 wavelengths = 64 channels. Wavelengths 780/830 nm are as stated for this device in doi:10.1152/japplphysiol.00297.2017 (cited by the Dataverse description for device information). WARNING: which drive of each pair is 780 vs 830 nm is not stated in the release or the cited papers; the encoding used here (even drive = 830 nm, odd drive = 780 nm) is inferred from cardiac optical-density amplitudes (median odd/even ratio 0.87, n = 347 channel pairs) and must be confirmed with the data authors before quantitative hemoglobin conversion; swapping the pair order would exchange HbO and HbR. Optode positions and source-detector distances are not stated anywhere in the release: optodes.tsv is n/a and channel names encode drive-pair/detector indices only.

Events: the device event files list single-letter codes (A once at the start, B/C repeatedly, D at the end when present) with 250 Hz counters; they are kept verbatim as trial_types with onsets counter/250 s and unknown (n/a) durations. The release does not define the letters or name the task performed during the NINscan sessions; the generic BIDS task label 'nirs' is used. Not converted: the .nin ExG (EstG), accelerometer (ACCE), auxiliary (AUXC), temperature (TEMP) and force (FORC) segments and the 250 Hz source-4 heart-rate channel (HRS4/HRB4, the same source-detector pairs as drive 4 in the cycle data); the per-file Config gain tables; and the spreadsheet's MoCA and KCCQ overall scores (preoperative and 12-month) and 12-month days-alive-and-out-of-hospital, which remain in the source release.

## Citation and contact

Julia Scarpa. "Cerebrovascular Dynamics in LVAD Patients". https://doi.org/10.7910/DVN/6NJD1E. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC0-1.0 (as stated on Harvard Dataverse doi:10.7910/DVN/6NJD1E).
- Ethics approvals recorded in dataset_description.json: Weill Cornell Medicine Institutional Review Board (WCM IRB 24-03027250), as reported in Scarpa et al. (2025), Br J Anaesth, doi:10.1016/j.bja.2025.08.045 (PMC12662590).

## At a glance

- 16 participant(s); 31 SNIRF recording(s); task(s): nirs; device (sidecar): Massachusetts General Hospital NINscan; sampling 25.0 Hz (conversion is signal-identical; details in Conversion below).

## Conversion

Converted to SNIRF (`.snirf`) (`DatasetType`: `derivative`) using NINscan device firmware (tagged .nin recording), nemar-digestion agent converter (convert_dataverse6njd1e.py) without altering the underlying signal values. Sidecar sampling frequency: 25.0 Hz.
