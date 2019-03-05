# pwdb_data.mat

*all the important data in a single Matlab ® file*

This page provides details of the contents of the *pwdb_data.mat* file. The file contains a single structure called *data*, with three fields:

* *data.config*: Details of the model configuration used for each virtual subject
* *data.waves*: The simulated PWs at common measurement sites for each virtual subject
* *data.haemods* Haemodynamic parameters extracted from PWs for each virtual subject

The contents of each of these fields are now described.

## *data.config*

This field contains details of the model configuration used for each virtual subject. It contains the following variables:

> Note that each of these are the values prescribed to the model before running the simulations. Therefore, the values of haemodynamic variables (such as heart rate) will be close to the actual simulated values, but not exactly the same.

Variable | Contents
--- | ---
*baseline_sim_for_all* | A logical indicating which of the virtual subjects is the baseline subject (*i.e.* the 25-year old subject with all of its cardiovascular properties set to baseline values).
*baseline_sim_for_age* | A logical indicating which virtual subjects are the baseline subjects for each age group (*i.e.* the subjects with all of their cardiovascular properties set to the baseline value for their age).
*hr* | The heart rate (HR) prescribed for each virtual subject, measured in beats per minute (bpm).
*hr_SD* | The number of standard deviations of the heart rate (HR) away from the age-specific baseline value, for each virtual subject.
*sv* | The stroke volume (SV) prescribed for each virtual subject, measured in millilitres (ml).
*sv_SD* | The number of standard deviations of the stroke volume (SV) away from the age-specific baseline value, for each virtual subject.
*lvet* | The left ventricular ejection time (LVET) prescribed for each virtual subject, measured in milliseconds (ms).
*lvet_SD* | The number of standard deviations of the left ventricular ejection time (LVET) away from the age-specific baseline value, for each virtual subject.
*pft* | The aortic peak flow time (PFT) prescribed for each virtual subject, measured in milliseconds (ms).
*pft_SD* | The number of standard deviations of the aortic peak flow time (PFT) away from the age-specific baseline value, for each virtual subject.
*rfv* | The reverse flow volume (RFV) prescribed for each virtual subject, measured in millilitres (ml).
*rfv_SD* | The number of standard deviations of the reverse flow volume (RFV) away from the age-specific baseline value, for each virtual subject.
*dbp* | The diastolic blood pressure (DBP) prescribed for each virtual subject, measured in Pascals (Pa).
*dbp_SD* | The number of standard deviations of the diastolic blood pressure (DBP) away from the age-specific baseline value, for each virtual subject.
*mbp* | The mean blood pressure (MBP) prescribed for each virtual subject, measured in mmHg.
*mbp_SD* | The number of standard deviations of the mean blood pressure (MBP) away from the age-specific baseline value, for each virtual subject.
*pvr* | The peripheral vascular resistance (PVR) prescribed for each virtual subject, measured in *tbc*.
*pvr_SD* | The number of standard deviations of the peripheral vascular resistance (PVR) away from the age-specific baseline value, for each virtual subject.
*pvc* | The scaling factor applied to the baseline 25-year old's peripheral vascular compliance (PVC) prescribed for each virtual subject.
*pvc_SD* | The number of standard deviations of the PVC scaling factor away from the age-specific baseline value, for each virtual subject.
*p_out* | The outflow blood pressure (Pout) prescribed for each virtual subject, measured in Pascals (Pa).
*p_out_SD* | The number of standard deviations of the outflow blood pressure (Pout) away from the age-specific baseline value, for each virtual subject.
*len* | The scaling factor applied to the age-specific baseline subject's proximal aortic length prescribed for each virtual subject.
*len_SD* | The number of standard deviations of the proximal aortic length away from the age-specific baseline value, for each virtual subject.
*dia* | The scaling factor applied to the age-specific baseline subject's larger artery diameter prescribed for each virtual subject.
*dia_SD* | The number of standard deviations of the larger artery diameter away from the age-specific baseline value, for each virtual subject.
*dia* | The scaling factor applied to the age-specific baseline subject's pulse wave velocity (PWV) prescribed for each virtual subject.
*dia_SD* | The number of standard deviations of the pulse wave velocity (PWV) away from the age-specific baseline value, for each virtual subject.
*age* | The age of each virtual subject (in years).

*data.config* also contains several structures. The contents of these structures are listed below:

*variations* fields | Contents
--- | ---
*param_names* | contains the names of the model input parameters
*params* | contains the number of standard deviations of each parameter away from the age-specific baseline value, for each virtual subject.

*desired_chars* fields | Contents
--- | ---
*pwv_cf* | The desired carotid-femoral PWV (m/s) values for each subject
*pwv_fa* | The desired femoral-ankle PWV (m/s) values for each subject
*pwv_br* | The desired brachial-radial PWV (m/s) values for each subject
*dia_asc_a* | The desired diameter of the ascending aorta (mm) for each subject
*dia_desc_thor_a* | The desired diameter of the descending thoracic aorta (mm) for each subject
*dia_abd_a* | The desired diameter of the abdominal aorta (mm) for each subject
*dia_car* | The desired diameter of the carotid artery (mm) for each subject
*len_prox_a* | The desired length of the proximal aorta (mm) for each subject

*network* fields | Contents
--- | ---
*segment_name* | The names of each of the 116 arterial segments used in the model
*inlet_node* | The inlet nodes of each of the 116 arterial segments, for each virtual subject
*outlet_node* | The outlet nodes of each of the 116 arterial segments, for each virtual subject
*length* | The lengths of each of the 116 arterial segments, for each virtual subject (in metres)
*inlet_radius* | The inlet radii of each of the 116 arterial segments, for each virtual subject (in metres)
*outlet_radius* | The outlet radii of each of the 116 arterial segments, for each virtual subject (in metres)

*constants* fields | Contents
--- | ---
*k* | The values of k1, k2 and k3 used in the equation describing arterial stiffness (*Eh*), for each virtual subject
*rho* | Blood density (kg/m3) for each virtual subject
*gamma_b0* | The value of *b0* used in the equation describing arterial wall viscosity, for each virtual subject
*gamma_b1* | The value of *b1* used in the equation describing arterial wall viscosity, for each virtual subject
*mu* | Blood viscosity (Pa s) for each virtual subject
*alpha* | The viscosity profile coefficient (unitless) for each virtual subject
*p_drop* | The assumed drop in mean arterial blood pressure from the aortic root to the periphery for each virtual subject

*system_chars* fields | Contents
--- | ---
*pvr* | The values of the peripheral vascular resistance (PVR), measured in Pa s / m3, for each virtual subject
*pvc* | The values of the total compliance, measured in m3 / Pa, for each virtual subject
*pvc_iw* | The values of the impedance-weighted peripheral compliance, measured in m3 / Pa, for each virtual subject
*ac* | The values of the total arterial compliance, measured in m3 / Pa, for each virtual subject
*c* | The values of the total compliance, measured in m3 / Pa, for each virtual subject
*tau* | The time constant, measured in s, for each virtual subject

## *data.waves*

abc