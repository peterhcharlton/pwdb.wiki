# Analysing the Pulse Waves

## Introduction

This page describes the steps taken to analyse the simulated pulse waves. Firstly, a range of parameters are derived from each of the pressure and PPG pulse waves using a pulse wave analysis algorithm. Secondly, a range of haemodynamic parameters are derived from the pulse waves.

## Requirements

You will need the following in order to analyse the simulated pulse waves:
- A *collated_data* file containing the PWDB data (produced in the [previous step](https://github.com/peterhcharlton/pwdb/wiki/Extracting-Simulation-Data#introduction)).
- The Matlab &reg; script for extracting the simulation data: *analyse_pwdb_waves.m*
- The Matlab &reg; script for setting the paths for post-processing: *setup_paths_for_post_processing*
- The Matlab &reg; scripts analysing pulse waves: *PulseAnalyse.m* and *TTAlgorithm*
- An installation of Matlab &reg;

## Steps

The process of extracting the simulation data is performed by running *analyse_pwdb_waves.m*. To use this script:
0. (This can be skipped if already done when [extracting simulation data](https://github.com/peterhcharlton/pwdb/wiki/Extracting-Simulation-Data#steps)) Open the *setup_paths_for_post_processing.m*, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
1. Open the *analyse_pwdb_waves.m* script in Matlab &reg; on the host operating system.
2. This script contains several functions. Navigate to the *setup_paths* function, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
3. Run the script.

The script performs the following steps:

### Copying simulation files from the shared folder