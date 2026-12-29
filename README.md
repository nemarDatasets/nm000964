[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000964-blue)](https://doi.org/10.82901/nemar.nm000964)

# Longitudinal relation between neural sensitivity to theory of mind in infancy and explicit theory of mind reasoning in childhood: infant fNIRS belief-video recordings

This BIDS-NIRS dataset contains raw infant fNIRS intensity measurements from 34 children who later took part in a study of theory of mind. Each child has one continuous SNIRF recording. The childhood behavioral assessments are outside the scope of this conversion.

## Source

Yiyu Liu and Daniel C. Hyde deposited the data at https://osf.io/r463t. The conversion uses file version 1 of all 76 Homer recordings under Data/Raw/fNIRS and of BrainBehaviorToM.csv, uploaded on 13 December 2024. The version refers to the individual OSF files. The OSF project lists CC BY 4.0 (CC-BY-4.0). See LICENSE for the full terms.

The original [infant study](https://doi.org/10.1523/JNEUROSCI.0264-17.2018) and the [longitudinal study](https://doi.org/10.1016/j.cortex.2024.11.023) describe the acquisition and follow-up. The longitudinal paper reports its main analysis for 33 children after excluding one outlier. This dataset retains all 34 recordings from the OSF follow-up sample.

## Recordings and participants

The TechEn CW6 measured continuous-wave intensity at 690 and 830 nm. Acquisition and deposited sampling rates are both 50 Hz. Experiment 1 (group E1, 14 infants) used 12 source–detector pairs and Experiment 2 (E2, 20 infants) used 10. Each pair contributes two wavelength channels, giving 24 or 20 channels per recording. Physical intensity units are unspecified. The optode coordinates represent a flat probe layout.

The source run files for each infant contain the same continuous intensity series with different stimulus marks. The converter used the first file for the intensity matrix, time vector and probe geometry, and combined marks from all runs in the event tables. The 34 recordings total about 5.65 hours. The conversion omits auxiliary analog signals, Homer processing results, behavioral scores, task stimuli and native source files. The participant table retains the experiment and ages at both visits rounded to three-month intervals.

## Channel quality

All 736 channel entries were measured. In sub-01, 10 of the 24 entries are marked `bad` in the channels table: S1-D2, S2-D2, S4-D18, S4-D19 and S4-D20 at both wavelengths. Their light level is below 0.3% of the usual level of the recording (median over its channels), and neither of two tests found a heartbeat. The first test looks for a peak at the pulse frequency in the spectrum of the channel, for infants between 1 and 2.5 Hz; the second compares the channel with the common pulse of the bright channels. The other 33 recordings have no dark channel.

## Events

The task label `beliefvideos` refers to infants watching a person and puppet in three conditions. In direct perception (DP) the boxes are transparent. In true belief (TB) the person sees the object move. In false belief (FB) the person looks away during the move. These correspond to Homer condition names 1, 2 and 3 as interpreted by the source analysis script fNIRS_analysis_cortex.m. In two of the 76 files, four unused columns precede the active conditions. Use the events.tsv tables for all 228 onsets, 76 per condition. The SNIRF stimulus groups reflect the first run file only. The source marks onsets without durations.

## Ethics

The associated manuscript (doi:10.1016/j.cortex.2024.11.023) states in the Participants section

> During all phases, the study was conducted with approval of the University of Illinois Office for Protection of Human Subjects. Written informed consent was obtained from a parent or guardian of all children before data collection at both timepoints.

## Reuse

Internal conversion scripts containing machine-specific paths were removed from this repository for publication; the original source data are archived at https://osf.io/r463t. The optional analysis in `code/processing/` is separate from the raw measurements.

The [NeuralReport summary](derivatives/neuralreport/report.html) covers all 34 recordings.
