# Using the Pulse Wave Database

The Pulse Wave Database (PWDB) is a valuable resource for research into haemodynamics and PW indices. The background to the PWDB, and the methods used to create it, are described in Sections 1 and 2 of [this article](https://peterhcharlton.github.io/pwdb/pwdb_article.html). This page provides technical information on how to use the database in research.

## Accessing the Pulse Wave Database

The database is available [here](https://peterhcharlton.github.io/pwdb/datasets.html). It is available in three formats:

* Matlab &reg;
* Comma-Separated Value (CSV)
* WaveForm Database (WFDB) format

If you use Matlab &reg; in your research then I would advise beginning with the Matlab &reg; format of the database. This provides the data in one single (albeit large) file, and is the format used by the example Matlab &reg; scripts.

## File Contents

The database is provided in the following files:

* **pwdb_data.mat:** all the important data in a single Matlab &reg; file.
* **pwdb_data_w_paths.mat:** all the data, including pulse waves every 4cm from the aortic root to (i) the finger; (ii) the foot; (iii) the brain.
