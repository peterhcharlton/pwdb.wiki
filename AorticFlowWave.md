# AorticFlowWave

A Matlab ® script for creating aortic inflow waveforms under a range of conditions.

## Summary

Several models of the arterial circulation require an aortic flow wave as an input. This page describes _AorticFlowWave.m_, a Matlab &reg; script for creating aortic inflow waveforms under a range of conditions. It generates flow waves based is based on the template aortic flow waves presented in [Mynard _et al._](https://doi.org/10.1007/s10439-015-1313-8).

## Using AorticFlowWave

_AorticFlowWave_ can be used to obtain either:

i) a baseline aortic inflow waveform, similar to those presented in \cite{O'Rourke2009}, or 
ii) an aortic waveform with prescribed properties, such as a specific stroke volume. 

_AorticFlowWave_ can be called using
~~~~
inflow = AorticFlowWave(params);
~~~~
where _params_ is an optional input argument, a structure of input parameters (detailed <a href="#bespoke_waves">here</a>).
