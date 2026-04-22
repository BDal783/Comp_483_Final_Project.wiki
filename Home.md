# Viral Protein Machine Learning Project
Brendon Dal, Jimmy Capecci, Leah Briscoe\
COMP483 Computational Biology


## **Project Overview**
The AEGIS framework is designed to predict mutation hotspots in SARS-CoV-2 Spike RBD sequences. This project aims to generalize the tool to apply machine learning to predict variants in any viral protein sequence. The goal of this project is to modify the AEGIS (AutoEncoder-driven Genomic Insight System) framework developed by the [Miller Lab](https://github.com/mccainwa/Dr.Miller-Lab-MP/blob/main/Instructions.md) to function for all viral proteins. As of now, the toolkit successfully identifies probabilities for mutation hotspots in SARS-CoV-2 Spike RBD. Here, we will modify the tool to take any viral protein sequence data and perform unsupervised machine learning to output predictions on mutation probabilities throughout sequences.


## **Goals**
* Create a Python-based tool where the user can retrieve viral protein sequences of interest from NCBI or PDB, run the machine learning pipeline, and output mutation probabilities at each amino acid site.​
* Expand the scope of the code to work with more than SARS data
* Clean up the inputs so it's just feeding a fasta file into MSA, then do machine learning, rather than converting fastas into Excel and then combining the Excel sheets