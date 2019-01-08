# Reproducing the Analysis

These pages provide instructions on how to reproduce the analysis of the pulse wave database reported in [this article](https://peterhcharlton.github.io/pwdb/pwdb_article.html). These are provided for two reasons.

Firstly, these instructions allow other researchers to reproduce the work described in the article, ensuring that the methodology is documented in its entirety.

Secondly, this process may be a useful starting point for researchers using the database for their own research. 

## Requirements

Broadly, the three items required to reproduce the analysis are:
- [The PWDB database](https://peterhcharlton.github.io/pwdb/pwdb.html): in Matlab &reg; format.
- [pwdb code](https://github.com/peterhcharlton/pwdb/archive/master.zip): the code used to analyse the database, including the *analyse_pwdb.m* and *PulseAnalyse.m* scripts.
- [Matlab &reg;](https://uk.mathworks.com/products/matlab.html): the software for which the pwdb code is written.

## Steps

The steps required to reproduce the analysis of the Pulse Wave Database are:
1. Create a folder in which to store the analysis of the database, called *pwdb_1*.
2. Create a subfolder within this folder called *exported_data* (*i.e.* this subfolder will have the path '.../pwdb_1/exported_data/' ).
3. Obtain a copy of the PWDB in Matlab &reg; format from [here](https://peterhcharlton.github.io/pwdb/pwdb.html), and save it in the *exported_data* folder.
4. 

Each of these steps is described in a separate page (see links to the right).