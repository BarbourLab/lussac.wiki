Lussac is an **automated** and **configurable** analysis pipeline for post-processing and merging multiple  spike-sorting analyses.

The goal is to improve the yield and quality of data from multielectrode extracellular recordings by merging the outputs of different spike-sorting algorithms and/or multiple analysis runs with different parameters.

For more information, check out our preprint: link to come.


## Lussac: origins

When we started development of Lussac, our goal was to improve the processing of cerebellar **complex-spike**, which are a challenging problem with extracellular recordings of the cerebellar cortex.

This resulted in a principled method for automating the post-processing and for combining multiple analyses from different packages and using different parameters, a finding that was not of benefits only to the cerebellum.


## Beta version

Lussac is still in **Beta** version. We are working on an improved version (using the newest version of SpikeInterface, ProbeInterface, more intuitive use, improved modules, and more...).

We would love some feedback on the beta version to try to make the improved version useful for everyone.


## Results

We tested our algorithm using a **synthetic** data set simulating cortical pyramidal cells and interneurons activity ([Jun et al. 2017](https://www.biorxiv.org/content/10.1101/101030v2), [Gratiy et al. 2018](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0201630)) available through [SpikeForest](https://spikeforest.flatironinstitute.org/). Since all spike times of all neurons are known, we could easily compare our algorithm to standard runs of a single spike-sorting algorithm in terms of recovery and contaminating events.

TODO: insert figure.