[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001641-blue)](https://doi.org/10.82901/nemar.nm001641)

This conversion contains the 160 deposited raw EEG recordings from all 40 participants in iNCog-EEG, covering resting baseline and three multitasking workload levels.

# iNCog-EEG (ideal vs. Noisy Cognitive EEG for Workload Assessment) Dataset

Source: iNCog-EEG (ideal vs. Noisy Cognitive EEG for Workload Assessment) Dataset
Pinned release: https://doi.org/10.6084/m9.figshare.30003127.v2 (version 2).
License: Creative Commons Attribution 4.0 International (CC-BY-4.0).

Scope and reconciliation
All 160 upstream EDF files were converted to BrainVision triplets. The outer ZIP and upstream README.txt are omitted; their documented condition key is repeated below. No source recording is omitted. The 40 source participant folders remain 40 separate participants. No participant demographic fields, acquisition dates, patient header text or recording header text are retained.

Each recording contains 32 channels: 16 scalp EEG channels referenced to A1/A2 as encoded in their names, and 16 additional channels named Add_lead1 through Add_lead16. The additional leads have no documented physiological type and are retained as MISC; they are not counted as EEG. All channel physical units are microvolts in the source EDF headers. BrainVision EEG channels retain microvolt storage, while the MISC channels use volt storage after MNE reads the source scaling; their header and channel-table units explicitly state V. Both acquisition and deposited sampling rates are 200 Hz. The source describes clean recordings for its first 30 participants and noisy recordings for its final 10; these descriptions are source group labels, not a claim of preprocessing performed here.

The deposited files last 53 to 93 seconds each, totaling 2.380000000 hours measured from EDF sample counts. The registry describes five-minute phases, but the deposited recordings are shorter; this conversion includes only the samples actually deposited, with no padding or reconstructed missing intervals. The source provides no within-file event annotations. No sample filtering, re-referencing, downsampling or artifact rejection was performed during conversion.

Label key
rest = source nw, no workload/resting baseline.
lowworkload = source lw, easy multitasking.
moderateworkload = source mw, medium multitasking.
highworkload = source hw, hard multitasking.
Multitasking combines mathematics, N-back memory matching, object tracking and response inhibition, as described by the registry. No individual component timing is available in these EDF files.

Ethics
The pinned registry states: "Ethical approval was granted by the Ethical Review Committee of Apollo Clinic - JMI Specialized Hospital, Dhaka, Bangladesh (IRB #AC-02-2025)."


## Participants
All optional demographic columns in participants.tsv are n/a (not provided in the upstream release).
