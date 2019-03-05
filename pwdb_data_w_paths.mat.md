# pwdb_data_w_paths.mat

*a Matlab &reg; file containing pulse waves every 4cm from the aortic root to: (i) the finger; (ii) the foot; (iii) the brain.*

This page provides details of the contents of the *pwdb_data_w_paths.mat* file. The file contains a single structure called *data*, with three fields:

* *data.config*: Details of the model configuration used for each virtual subject
* *data.path_waves*: The simulated PWs along three arterial paths for each virtual subject
* *data.haemods* Haemodynamic parameters extracted from PWs for each virtual subject

The *data.config* and *data.haemods* fields are identical to those in the *pwdb_data.mat* file, as described [here](pwdb_data.mat). The contents of the *data.path_waves* structure are now described.

## *data.path_waves*