# Reproducing the Input Files

## Introduction

This page describes the steps taken to generate input files for the model of pulse wave propagation, in order to use the model to simulate pulse waves. Having established in the [literature review](https://github.com/peterhcharlton/pwdb/wiki/Reproducing-the-Lit-Review) the normal ranges for each of the input parameters, the next step was to provide these as inputs to the computational model. This was performed by creating a set of text input files for each virtual subject, specifying the input parameters to be used to simulate that subject's pulse waves.

## Requirements

You will need the following in order to generate the input files:
- The file containing the arterial network geometry: *pwdb_116_artery_model.txt* (provided in the [article](https://peterhcharlton.github.io/pwdb/pwdb_article.html)'s supplementary material).
- The Matlab &reg; script for calculating the input parameters for each of the virtual subjects in the database: *calculate_pwdb_input_parameters.m*
- The Matlab &reg; script for generating an aortic flow wave for given parameters (such as heart rate and stroke volume): *AorticFlowWave.m*
- The Matlab &reg; script for generating the input files: *create_pwdb_input_files.m*
- An installation of Matlab &reg;

If you do not have a Matlab &reg; installation, then you can still access the arterial network geometry data, which is in tab-delimited format.

## Steps

Take the following steps to generate the input files:
1. Open the *calculate_pwdb_input_parameters.m* script in Matlab &reg;.
2. This script contains several functions. Navigate to the *setup_up* function, and adjust *up.savefolder* to the path of the directory where you would like the input parameters file to be saved.
3. Adjust the database configuration, specfied by *up.db_config* in the *setup_up* function, to your needs. the options are:
   - a
   - b
4. Run the script using the following command:
```
[parameters] = calculate_pwdb_input_parameters;
```
5. This will produce a variable in the Matlab &reg; Workspace named *parameters*. This contains the input parameters required to generate Nektar1D input files for each of the virtual subjects.