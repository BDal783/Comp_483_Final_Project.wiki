## **Key Differences**

The original AEGIS framework was designed specifically for the SARS-CoV-2 spike protein, limiting its application to a single protein system. To extend its functionality to a broader range of viral proteins, we modified several components of the pipeline.

Below, we summarize the key differences between the original and extended framework, along with the rationale for each change.

### Handling gaps and ambiguous amino acids

In the original AEGIS framework, ambiguous amino acids were removed, and gaps were replaced using the column-wise mode. For example, a sequence such as `AX-GYRCXP` would be transformed into `AKGYRCP`, where `K` represents the most frequent amino acid in the second column.

We found that this approach may not be biologically meaningful, as it introduces artificial substitutions based on statistical frequency rather than sequence uncertainty.

In our extended AEGIS pipeline, we introduce a configurable filtering step that removes sequences exceeding a defined proportion of ambiguous amino acids. In addition, gaps and ambiguous residues are retained within the one-hot encoding scheme rather than being discarded or imputed.

This approach preserves sequence uncertainty and may provide additional information relevant to viral mutation analysis.
  