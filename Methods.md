## AEGIS

All methods are integrated into a single script, `aegis.py`, which serves as the main entry point for the pipeline. The script leverages the **subprocess** and **argparse** modules to provide a streamlined command-line interface. For general usage of the command-line tool, refer to the project [README](https://github.com/BDal783/Comp_483_Final_Project/blob/main/README.md). The sections below describe how each component of the pipeline works.

## Data Retrieval

This pipeline uses the **Entrez module from Biopython** to retrieve FASTA sequences from NCBI.

To fetch sequences, the user must provide a text file (e.g., `proteinSearch.txt`) with the following format:

```text
Email: your_email@example.com  
Protein name: protein_name  
Number of sequences to extract: N  
Start date: YYYY/MM/DD  
End date: YYYY/MM/DD  
```

Sequences are retrieved using the following command:

```
python ncbi_extract.py -i infile -o proteins.txt
```

The input file (`infile`, e.g., `proteinSearch.txt`) contains the protein query information, and the output file (`proteins.txt`) is a multi-FASTA file containing the retrieved protein sequences.

## filtering
Low-quality reads are filtered using the `filter.py` script with a default 5% threshold, meaning any reads containing 5% or more ambiguous amino acids (X) are removed from analysis.






