# Search Parameters
1. Max Missed Cleavages -- The maximum number of peptide-bond cleavages the protease is allowed to miss. For MHC-I-Ip and MHC-II-Ip searches, the maximum missed cleavages is equal to (maximum length - 1).
2. Protease -- The protease used for protein digestion. For MHC-I-Ip and MHC-II-Ip searches, this is the "non-specific" protease.
3. Initiator Methionine -- Truncation of the initiator methionine is common. It may be appropriate to change this option depending on the organism or other factors.
4. Max Modification Isoforms -- The maximum number of peptidoforms (PTM modified peptides) that can be generated from a single unmodified sequence.
5. Min and Max Peptide Len -- A restriction on the search space to limit the allowed peptide lengths. Larger ranges yield longer search times.
6. Max Mod for Peptides -- The maximum number of PTMs that can be present on a single peptidoform at once.
7. Ions to Search -- All of the ion types expected for the fragmention method used during data acquisition. INCLUDE BOTH N- AND C-TERMINAL ION TYPES HERE.
8. Modifications -- Fixed and variable modifications only! A modification should only be set as variable if you expect over 10% of all peptides in the sample to contain said modification. All other less abundant modifications (acetyl, phospho, methyl, etc) will be automatically identified by G-PTM-D. Neo-Fusion does not yet identify PSPs that contain PTMs.
9. Calibrate Files --