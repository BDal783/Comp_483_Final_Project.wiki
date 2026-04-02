# Viral Protein Machine Learning Project Design Document
Brendon Dal, Jimmy Capecci, Leah Briscoe\
COMP483 Computational Biology

## **Overview**
Even though proteins are responsible for the majority of cell functions and are key to understanding several diseases (Rukes, 2025), techniques for sequencing said proteins still lag behind the capabilities of DNA sequencing. Currently, there are 3 primary methods of sequencing (Floyd, 2022). Degradation, where amino acids are cleaved apart and analyzed with mass spectrometry or fluorosequencing. Transit, where a protein or peptide is driven through a nanoscale pore, and the changes in ionic current as each amino acid passes through are measured. Lastly, affinity, where a large library of affinity reagents is used to probe an immobilized protein, and the binding across the entire library can then be used to reconstruct the protein's sequence. Sequencing these proteins is vital, as it allows us to understand their structure, function, and role in biological processes. (Rukes, 2025) While de novo sequencing is not yet feasible with current technologies, the usage of mass spectrometry and the developing usage of nanospore to help sequence proteins is leading us to that possibility. 

Understanding a protein’s structure and function using sequence data involves assessing the effect of mutations (Vila, 2024). These mutations occur at the DNA level, but the resulting protein sequence can have a significant impact on the stability and, therefore, function of the protein. While amino acid substitutions are crucial to how the protein functions,  the location of mutations is also integral to understanding how protein structure and function differ across variants. Thus, identifying mutation hotspots in protein sequences is a principal problem in proteomics research. Finding mutations in protein sequences can be a challenge, highlighted by the difficulties with sequencing proteins described previously. When sequencing in a wet lab is not an option due to budget or time constraints, machine learning models, such as neural networks like Long Short-Term Memory (LSTM), can be implemented to predict point-mutation variants in a protein sequence (Diaz, 2023). While some machine learning models are trained on large, sometimes specialized, sequence or structural datasets, unsupervised learning pipelines allow for more flexibility in application to individual datasets. 

The goal of this project is to modify the AEGIS (AutoEncoder-driven Genomic Insight System) framework developed by the Miller Lab to function for all viral proteins. As of now, the toolkit successfully identifies probabilities for mutation hotspots in SARS-CoV-2 Spike RBD. Here, we will modify the tool to take any viral protein sequence data and perform unsupervised machine learning to output predictions on mutation probabilities throughout sequences.


### <u>References:</u>

Diaz DJ, Kulikova AV, Ellington AD, Wilke CO. Using machine learning to predict the effects and consequences of mutations in proteins. Curr Opin Struct Biol. 2023;78:102518. doi:10.1016/j.sbi.2022.102518.

Floyd BM, Marcotte EM. Protein Sequencing, One Molecule at a Time. Annu Rev Biophys. 2022 May 9;51:181-200.

Rukes V, Cao C. Advancing nanopore technology toward protein identification and sequencing. Trends Biochem Sci. 2025 Aug;50(8):721-732.

Vila JA. Analysis of proteins in the light of mutations. Eur Biophys J. 2024;53(5-6):255-265. doi:10.1007/s00249-024-01714-y


## **Context**
The AEGIS framework is designed to predict mutation hotspots in SARS-CoV-2 Spike RBD sequences. This project aims to generalize the tool to apply machine learning to predict variants in any viral protein sequence.


## **Goals**
* Create a Python-based tool where the user can retrieve viral protein sequences of interest from NCBI or PDB, run the machine learning pipeline, and output mutation probabilities at each amino acid site.​
* Expand the scope of the code to work with more than SARS data
* Clean up the inputs so it's just feeding a fasta file into MSA, then do machine learning, rather than converting fastas into Excel and then combining the Excel sheets


## **Proposed Solution**
### <u>Workflow:</u>
<img width="742" height="608" alt="Proposed Solution Flowchart" src="https://github.com/user-attachments/assets/5f540fa8-1a7a-4db6-befc-88ca18e902a6" />

### <u>Pipeline Plan:</u>
* Using Entrez.esearch and Entrez.efetch to retrieve protein sequences of interest from NCBI based on user input
* Align these sequences using Clustalo
* Clean sequences:
     * Remove any sequences that include ambiguous amino acids X or J
     * Replaces gaps ‘-’ with the most common amino acid in that column 
* Utilizing SeqIO, convert sequences into a DataFrame, with each column representing an amino acid position. The first column is the identifier for the sequence variant Ex: BA_5
* Perform one-hot encoding for each amino acid
* Run machine learning pipeline on sequences 
     * Split into training (75%) and test (25%) datasets
     * Train a neural network autoencoder to learn patterns in the sequences by reconstructing them from a compressed representation.
     * Run the model multiple times with Monte Carlo dropout to estimate amino-acid probabilities and model uncertainty at each position.
     * Build a Markov model of amino-acid transitions to capture evolutionary mutation patterns in the sequences.
     * Combine both models and rank sequence positions to identify the most likely mutation hotspots.

## Data Retrieval 
The pipeline utilizes the Entrez module from Biopython to pull FASTA sequences from NCBI. In order, to retrieve sequences the user must input a text file (Ex: proteinSearch.txt)
including the following information: 

Email: {insert email}  
Protein name: {Insert protein}  
Number of sequences to extract: {insert number}  
Start date: {insert date in yyyy/mm/dd format}  
End date: {insert date in yyyy/mm/dd format}  

This process is performed using the ncbi_extract.py script in the following fashion:
```
python ncbi_extract.py -i proteinSearch.txt -o example_fasta.txt
```
However, refer to usage instructions on how to use command-line tool


## Multiple Sequence Alignment (MSA)


## **Milestones**

<img width="1298" height="923" alt="image" src="https://github.com/user-attachments/assets/c3baaf15-936d-4ad7-a7e3-6bcad9369227" />


