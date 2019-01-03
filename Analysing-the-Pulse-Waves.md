# Analysing the Pulse Waves

## Introduction

This page describes the steps taken to analyse the simulated pulse waves. Firstly, a range of parameters are derived from each of the pressure and PPG pulse waves using a pulse wave analysis algorithm. Secondly, a range of haemodynamic parameters are derived from the pulse waves.

## Requirements

You will need the following in order to analyse the simulated pulse waves:
- A *collated_data* file containing the PWDB data (produced in the [previous step](https://github.com/peterhcharlton/pwdb/wiki/Extracting-Simulation-Data#introduction)).
- The Matlab &reg; script for extracting the simulation data: *analyse_pwdb_waves.m*
- The Matlab &reg; script for setting the paths for post-processing: *setup_paths_for_post_processing.m*
- The Matlab &reg; scripts analysing pulse waves: *PulseAnalyse.m* and *TTAlgorithm*
- An installation of Matlab &reg;

## Steps

The process of extracting the simulation data is performed by running *analyse_pwdb_waves.m*. To use this script:
1. (This can be skipped if already done when [extracting simulation data](https://github.com/peterhcharlton/pwdb/wiki/Extracting-Simulation-Data#steps)) Open the *setup_paths_for_post_processing.m*, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
2. Open the *analyse_pwdb_waves.m* script in Matlab &reg; on the host operating system.
3. This script contains several functions. Navigate to the *setup_paths* function, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
4. Run the script.

The script performs the following steps:

### Extracting pulse wave parameters

Several parameters are derived from each of the pressure and PPG pulse waves in the database. This is performed in two stages. Firstly, fiducial points are identified on each pulse wave (such as the systolic peak and dicrotic notch). Secondly, features are measured from the positions of the fiducial points (such as the pulse pressure measured between the peak and foot of the pressure wave).

In addition, pulse wave velocities are calculated along several arterial paths.

### Extracting haemodynamic parameters

A range of haemodynamic parameters are derived from the commonly measured pulse waves (such as the brachial pressure wave, which is commonly used for assessing blood pressure).