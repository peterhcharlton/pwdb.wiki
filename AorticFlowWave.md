# AorticFlowWave

A Matlab ® script for creating aortic inflow waveforms, with optional input parameters specifying their properties.

## Summary

Several models of the arterial circulation require an aortic flow wave as an input. This page describes _AorticFlowWave.m_, a Matlab &reg; script for creating aortic inflow waveforms under a range of conditions. It generates flow waves based on the aortic flow wave presented in [Mynard _et al._](https://doi.org/10.1007/s10439-015-1313-8).

## Using AorticFlowWave

_AorticFlowWave_ can be used to obtain either:

1. a baseline aortic inflow waveform with typical properties, or 
2. an aortic waveform with prescribed properties, such as a specific stroke volume. 

_AorticFlowWave_ can be called using
~~~~
inflow = AorticFlowWave(params);
~~~~
where _params_ is an optional input argument, a structure of input parameters (detailed <a href="#input_params">here</a>).

### Obtaining a baseline aortic inflow waveform

A baseline aortic inflow waveform can be obtained using 
~~~~
inflow = AorticFlowWave;
~~~~
where the optional input argument has been omitted, meaning that all optional parameters are set to their default, baseline values. This produces the flow waveform shown below.

![Baseline Aortic Flow Wave](https://user-images.githubusercontent.com/9865941/55386018-67cb3680-5526-11e9-953f-5d66dcd7b2c0.png)

**The baseline aortic inflow waveform, with default properties: HR = 75 bpm, SV = 83 ml, LVET = 282 ms, sampling frequency = 1000 Hz.**

The output variable, _inflow_, provides the specification of the generated inflow waveform (with values of parameters such as the heart rate, HR, and stroke volume, SV), and the values of the inflow waveform itself, specified as:

- _inflow.t_: a row vector of time values
- _inflow.v_: a row vector of inflow waveform values (ml / s).

### Obtaining bespoke aortic inflow waveforms

Bespoke aortic inflow waveforms can be obtained by specifying one of more <a href="#input_params">input parameters</a> to change them from their default values. For instance, varying the stroke volume from 50 to 100 ml (in increments of 10 ml) produces the following waveforms:

<a name="vary_sv" />

![Flow Waves with varying SV](https://user-images.githubusercontent.com/9865941/55390670-98639e00-552f-11e9-9aa7-5d92fb308ed0.png)

**Aortic inflow waveforms with SV varied from 50 to 100 ml whilst LVET is held at the default value of 283 ms.**

Similarly, one could adjust the left ventricular ejection time as shown in [this example](https://github.com/peterhcharlton/pwdb/wiki/AorticFlowWave#varying-left-ventricular-ejection-time).

## Examples

### Varying Stroke Volume

The <a href="#vary_sv">plot shown above</a> of varying SV can be reproduced using the following code:

~~~~
params.save_plot = true; params.plot_name = 'vary_sv'; params.plot_multiple = true;
SVs = 50:10:100;
for k = 1:6,
    params.SV = SVs(k);
    AorticFlowWave(params);
end
~~~~

### Varying Left Ventricular Ejection Time

Similarly, one could adjust the left ventricular ejection time from 250 to 350 ms to produce the following waveforms (which have the SV fixed at the default value of 83 ml):

![Flow Waves with varying LVET](https://user-images.githubusercontent.com/9865941/55390928-2cce0080-5530-11e9-91c9-4cdfeef3b6fa.png)

**Aortic inflow waveforms with LVET varied from 250 to 350 ms whilst SV is held at the default value of 83 ml.**

This plot can be reproduced using the following code:

~~~~
params.save_plot = true; params.plot_name = 'vary_lvet'; params.plot_multiple = true;
LVETs = 250:20:350;
for k = 1:6,
    params.LVET = LVETs(k);
    AorticFlowWave(params);
end
~~~~

<a name="input_params" />

## Input Parameters

The following properties of the flow waveform can be specified, resulting in a bespoke flow waveform:

- _params.HR_ : The heart rate (bpm).
- _params.SV_ : The stroke volume (ml).
- _params.CO_ : The cardiac output (l/min).
- _params.LVET_ : The left ventricular ejection time (secs).
- _params.T_Peak_Flow_ : The time of peak flow (secs).
- _params.T_dia_ : The time of the start of diastole (which is slightly later than LVET, as T_dia = LVET + duration of reverse flow)
- _params.rev_flow_ : The amount of reverse flow (0 indicates none, 1 indicates the amount prescibed by the default template, and values > 1 produce a larger notch).
- _params.T_ : The duration of the flow wave (i.e. 60/HR).
- _params.fs_ : The sampling frequency of the flow waveform (Hz).
- _params.contractility_const_ : A multiplication factor applied to the duration of the systolic uplslope of the flow waveform, designed to model changes in contractility.

In addition, the following properties determine whether a plot of the flow wave is generated and saved:

- _params.do_plot_ : A logical indicating whether or not to plot the generated flow waveform.
- _params.save_plot_ : A logical indicating whether or not to save the generated flow waveform.
- _params.plot_name_ : The filename given to a saved plot.
- _params.file_path_ : The directory in which to save the plot.
- _params.plot_multiple_ : Whether to allow multiple flow waves to be plotted on the same plot (see, for instance, [the examples](https://github.com/peterhcharlton/pwdb/wiki/AorticFlowWave#examples)).

All of these properties are optional, and will revert to their default values if not specified. Additional details are now provided for those properties marked by a *.