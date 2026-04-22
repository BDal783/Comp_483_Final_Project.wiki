## **Key Differences**

The original AEGIS framework was designed specifically for the SARS-CoV-2 Spike RBD sequences, limiting its application to a single protein system. To extend its functionality to a broader range of viral proteins, we modified several components of the pipeline.

Below, we summarize the key differences between the original and extended framework, along with the rationale for each change.

### Handling gaps and ambiguous amino acids

In the original AEGIS framework, ambiguous amino acids were removed, and gaps were filled using the column-wise mode. For example, a sequence like `AX-GYRCXP` would be converted to `AKGYRCP`, where `K` represents the most frequent amino acid in that column. We found this approach doesn’t fully reflect biological reality, since it replaces missing or uncertain residues with a statistically “most likely” amino acid instead of preserving uncertainty in the sequence.

In our updated AEGIS pipeline, we added a configurable filtering step that removes sequences if they exceed a set threshold of ambiguous amino acids. We also keep gaps and ambiguous residues in the one-hot encoding scheme instead of removing or imputing them. This approach preserves uncertainty in the data rather than forcing a deterministic guess, which may be useful for capturing variability in viral mutation patterns.

### Multiple-sequence alignment

The original AEGIS tool utilizes ClustalΩ for multiple sequence alignment. While ClustalΩ is a widely used alignment tool, it can be relatively slow and is less commonly used in modern large-scale pipelines.

In our updated framework, we instead use MAFFT, which is faster and more suitable for large viral protein datasets. MAFFT also includes an `--auto` option, which allows it to automatically select an appropriate alignment strategy based on the input data, making it more flexible and robust for varying sequence sizes and complexities.a. 
  