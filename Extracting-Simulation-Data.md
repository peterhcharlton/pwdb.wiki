# Extracting Simulation Data

## Introduction

This page describes the steps taken to extract simulation data from the text files produced by the simulations. Data were extracted by importing them into Matlab &reg;, and then saving them in Matlab &reg; format files. 

## Requirements

You will need the following in order to extract the simulation data:
- The files produced by the simulations, which should be stored in the shared folder (as described in the [previous step](https://github.com/peterhcharlton/pwdb/wiki/Running-the-Simulations#running-the-simulations-1)).
- The Matlab &reg; script for extracting the simulation data: *extract_pwdb_simulation_data.m*
- The Matlab &reg; script for importing History (*.his*) file data into Matalb &reg;: *AorticFlowWave.m*
- The Matlab &reg; script for generating the input files: *ConvertHistoryFiles.m*
- An installation of Matlab &reg;

## Steps

The process of extracting the simulation data is performed by running *extract_pwdb_simulation_data.m*. To use this script:
1. Open the *extract_pwdb_simulation_data.m* script in Matlab &reg; on the host operating system.
2. This script contains several functions. Navigate to the *setup_paths* function, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
3. Run the script.

The script performs the following steps:

### Copying simulation files from the shared folder

Firstly, the simulation

