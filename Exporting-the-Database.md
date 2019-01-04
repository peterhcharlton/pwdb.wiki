# Exporting the Database

## Introduction

This page describes the steps taken to export the pulse wave database into several different formats to allow researchers to conduct further research using the database. The formats provided are:
- CSV: Comma-Separated Value format
- WFDB: [WaveForm DataBase](https://physionet.org/tutorials/creating-records.shtml) format
- mat: Matlab &reg; format

## Requirements

You will need the following in order to export the database:
- The files produced in the previous two steps [extracting data](https://github.com/peterhcharlton/pwdb/wiki/Extracting-Simulation-Data) and [analysing pulse waves](https://github.com/peterhcharlton/pwdb/wiki/Pulse-Wave-Analysis): *collated_data.mat*, *haemodynamic_params.mat*, and *pulse_wave_params.mat*.
- The Matlab &reg; script for exporting the database: *export_pwdb.m*
- The Matlab &reg; script for setting the paths for post-processing: *setup_paths_for_post_processing.m*
- An installation of Matlab &reg;

## Steps

The process of extracting the simulation data is performed by running *export_pwdb.m*. To use this script:
1. (This can be skipped if already done previously) Open the *setup_paths_for_post_processing.m*, and adjust: (i) *PATHS.shared_folder* to the path of the shared folder; and (ii) *PATHS.storage_folder* to the path of a folder in which to store the outputs.
2. Open the *export_pwdb.m* script in Matlab &reg; on the host operating system.
3. Run the script, specifying the number of the PWDB to be analysed (e.g. number 2). The script can be run using a command such as:
```
export_pwdb(2);
```

The script performs the following steps:

### Create files containing PWs

Files are created in CSV, WFDB and Matlab &reg; formats containing PWs at common measurement sites. These are stored in the */exported_data/PWs/* folder.