# pwdb_pw_indices.csv

This spreadsheet contains pulse wave indices extracted from the simulated pulse waves.

Each column header (*e.g. AorticRoot_SBP*) states the measurement site (*e.g. AorticRoot*, as defined [here](pwdb_data.mat#arterial_sites)), followed by the variable type. The variable types are:

Column Header | Details
---|---
*Age* | Age, in years
*SBP* | systolic blood pressure, in mmHg
*DBP* | diastolic blood pressure, in mmHg
*MBP* | mean blood pressure, in mmHg
*PP* | pulse pressure, in mmHg
*Qmax* | maximum flow rate, in m3/s
*Qmin* | minimum flow rate, in m3/s
*Qmean* | mean flow rate, in m3/s
*Umax* | maximum flow velocity, in m3/s
*Umin* | minimum flow velocity, in m3/s
*Umean* | mean flow velocity, in m3/s
*Amax* | maximum luminal area, in m3
*Amin* | minimum luminal area, in m3
*Amean* | mean luminal area, in m3
*P1T* | time of p1, in secs
*P1V* | blood pressure at p1, in mmHg
*P2T* | time of p2, in secs
*P2V* | blood pressure at p2, in mmHg
*PsysT* | time of the systolic peak, in secs
*PsysV* | blood pressure at the systolic peak, in mmHg
*PPGaT* | time of the 'a' point on the PPG, in secs (TBC...)
*PPGaV* | PPG value at the 'a' point (when the PPG is normalised to occupy the range of zero to one)(TBC...)
*AI* | Augmentation index, calculated from the pressure wave
*AP* | Augmentation pressure
*RI* | Reflection index, calculated from the PPG wave
*PTT* | Time between the onset of the pressure wave at the aortic root, and the onset of the current pressure wave, in secs

Note that PPG-derived values are only provided at peripheral sites