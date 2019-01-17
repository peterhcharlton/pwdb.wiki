# Cardiac Output Case Study

## Introduction

...

## Reproducing this case study

### Requirements

You will need the following in order to export the database:
- The *pwdb_data.mat* file produced when [exporting the database](https://github.com/peterhcharlton/pwdb/wiki/Exporting-the-Database), which contains most of the data.
- The Matlab &reg; script for this case study: *co_case_study.m*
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
