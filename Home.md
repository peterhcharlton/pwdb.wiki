# A Database of Simulated Pulse Waves

This page provides an overview of pwdb, a database of simulated pulse waves. Detailed technical information is available from the pages listed on the right hand side. 

<span style="color:blue">**News:**</span> This set of wiki pages is currently being prepared for the release of the Pulse Wave Database (PWDB). We hope to release the database shortly. In the meantime, the preliminary version can be accessed [here](https://peterhcharlton.github.io/pwdb/datasets.html). We apologise for any inconvenience.

1. <a href="#what_is">What is pwdb?</a>

2. <a href="#why">Why is pwdb helpful?

3. <a href="#how_design">How is pwdb designed?

4. <a href="#where_download">Where can I download the database?

5. <a href="#how_more">How can I find out more?

6. <a href="#what_not">What does pwdb not do?

<a name="what_is" />

## What is pwdb?

pwdb is a database of simulated pulse waves designed to be representative of healthy adults aged 25-75 years old. First reported in [this article (in preparation)](https://peterhcharlton.github.io/pwdb/pwdb_article.html), it is available in Matlab &reg;, CSV and WaveForm DataBase (WFDB) formats. It is suitable for performing *in silico* assessments of pulse wave analysis algorithms, and for gaining novel insights into arterial pulse wave haemodynamics. It is accompanied by scripts for creating the database, and analysing the resulting pulse waves. The [pwdb project website](https://peterhcharlton.github.io/pwdb/index.html) contains additional material such as [publications](http://peterhcharlton.github.io/pwdb/publications.html) arising from the project.

<a name="why" />

## Why is pwdb helpful?

pwdb is a helpful resource for researchers in the field of pulse wave analysis. The database contains idealised pulse waves (flow velocity, luminal area, pressure and photoplethysmogram) at a range of common measurement sites (such as the brachial artery and the wrist). This is helpful for comparing pulse wave analysis algorithms.

For instance, perhaps you have developed a novel pulse wave analysis algorithm, and now you want to compare it to an existing algorithm. pwdb provides an initial test dataset with which to assess the performance of algorithms. It contains reference cardiovascular parameters (such as cardiac output and aortic stiffness), so you can compare the outputs of pulse wave analysis algorithms to reference values.

<a name="how_design" />

## How is pwdb designed?

pwdb was designed by adjusting the cardiovascular parameters of a computational model of pulse wave propagation to reflect those which are normally observed in a sample of healthy adults of different ages. The pulse waves for 1000s of virtual subjects were simulated using different sets cardiovascular parameters within physiologically plausible ranges.

A key feature of the database is that a novel approach was used to simulate photoplethysmogram (PPG) pulse waves, which are commonly acquired by smart wearables such as fitness bands. Consequently, it can be used to refine algorithms for use with smart wearables.

<a name="where_download" />

## Where can I download the database?

The database will be made available [here](https://peterhcharlton.github.io/pwdb/datasets.html).

This Wiki acts as a user manual for the Pulse Wave Database, providing additional technical details. The rest of the manual can be accessed via the links on the right-hand side.

Additional information is available on the wider [Pulse Wave Database project](http://peterhcharlton.github.io/pwdb/) webpages. They contain links to publications describing the use of pwdb.

<a name="how_more" />

## How can I find out more?

See the [article (in preparation)](https://peterhcharlton.github.io/pwdb/pwdb_article.html) describing the Pulse Wave Database for a detailed overview of the science behind it.

This Wiki acts as a user manual for the Pulse Wave Database, providing additional technical details. The rest of the manual can be accessed via the links on the right-hand side.

Additional information is available on the wider [Pulse Wave Database project](http://peterhcharlton.github.io/pwdb/) webpages. They contain links to publications describing the use of pwdb.

<a name="what_not" />

## What does pwdb not do?

As stated in the licence accompanying the source code, the algorithms used to create and analyse the database are not intended to be fit for any purpose. Please see the [licence](https://github.com/peterhcharlton/pwdb/blob/master/LICENSE) for further details.


***