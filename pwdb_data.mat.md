# pwdb_data.mat

*all the important data in a single Matlab ® file*

This page provides details of the contents of the *pwdb_data.mat* file. The file contains a single structure called *data*, with three fields:

* *data.config*: Details of the model configuration used for each virtual subject
* *data.waves*: The simulated PWs at common measurement sites for each virtual subject
* *data.haemods* Haemodynamic parameters extracted from PWs for each virtual subject

The contents of each of these fields are now described.

## *data.config*

This field contains details of the model configuration used for each virtual subject. It contains the following:

* *baseline_sim_for_all*: A logical indicating which of the virtual subjects is the baseline subject (*i.e.* the 25-year old subject with all of its cardiovascular properties set to baseline values).

Variable | Contents
--- | ---
*baseline_sim_for_all* | A logical indicating which of the virtual subjects is the baseline subject (*i.e.* the 25-year old subject with all of its cardiovascular properties set to baseline values).
*baseline_sim_for_age* | A logical indicating which virtual subjects are the baseline subjects for each age group (*i.e.* the subjects with all of their cardiovascular properties set to the baseline value for their age).
*hr* | The heart rate (HR) prescribed for each virtual subject, measured in beats per minute (bpm).
*hr_SD* | The number of standard deviations of the heart rate (HR) away from the age-specific baseline value, for each virtual subject.
*sv* | The stroke volume (SV) prescribed for each virtual subject, measured in millilitres (ml).
*sv_SD* | The number of standard deviations of the stroke volume (SV) away from the age-specific baseline value, for each virtual subject.