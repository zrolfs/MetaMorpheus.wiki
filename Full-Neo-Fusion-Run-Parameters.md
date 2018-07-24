![](https://user-images.githubusercontent.com/16883585/43155898-4690a9b8-8f3e-11e8-82bc-042848a3145b.jpg)

# Search Parameters
1. Max Missed Cleavages -- The maximum number of peptide-bond cleavages the protease is allowed to miss. For MHC-I-Ip and MHC-II-Ip searches, the maximum missed cleavages is equal to (maximum length - 1).
2. Protease -- The protease used for protein digestion. For MHC-I-Ip and MHC-II-Ip searches, this is the "non-specific" protease.
3. Initiator Methionine -- Truncation of the initiator methionine is common. It may be appropriate to change this option depending on the organism or other factors.
4. Max Modification Isoforms -- The maximum number of peptidoforms (PTM modified peptides) that can be generated from a single unmodified sequence.
5. Min and Max Peptide Len -- A restriction on the search space to limit the allowed peptide lengths. Larger ranges yield longer search times.
6. Max Mod for Peptides -- The maximum number of PTMs that can be present on a single peptidoform at once.
7. Ions to Search -- All of the ion types expected for the fragmention method used during data acquisition. INCLUDE BOTH N- AND C-TERMINAL ION TYPES HERE.
# Modifications
8. Modifications -- Fixed and variable modifications only! A modification should only be set as variable if you expect over 10% of all peptides in the sample to contain said modification. All other less abundant modifications (acetyl, phospho, methyl, etc) will be automatically identified by G-PTM-D. Neo-Fusion does not yet identify PSPs that contain PTMs.
# Searches To Run
9. Calibrate Files -- (RECOMMENDED). To forgo calibration, input appropriate precursor and product mass tolerances. Calibration outputs suggested file-specific tolerances that are automatically used in subsequent searches. To override these suggested tolerances, calibration must be done prior to a Neo-Fusion search and the file-specific .toml must be modified or deleted.
10. Identify Novel PTMs -- (RECOMMENDED). If the MS file and database were previously analyzed through G-PTM-D, uncheck this box. This task populates the database with common PTMs that were identified in the MS spectra using G-PTM-D. It results in a dramatically lowered false discovery rate for PSPs. 
11. Classic Search (Target) -- If a target search has previously been run, the PSM file can be loaded here to skip re-searching.
12. Classic Search (Decoy) -- If a decoy search has previously been run, the PSM file can be loaded here to skip re-searching.
13. Search N-Ions -- If a N-Ion search has previously been run, the PSM file can be loaded here to skip re-searching.
14. Search C-Ions -- If a C-Ion search has previously been run, the PSM file can be loaded here to skip re-searching.
# Neo-Fusion Specific Parameters
15. Max Missed Consecutive Fragments -- The maximum number of consecutive ion series fragments allowed. This parameter is necessary to control ambiguity and reduce the PSP FDR (Input between 0-2 is supported). As an example, with a Max Missed Consecutive Fragments of 2, the PSP sequence "P(1)E(2)P/T/I/D/E" would be saved, but "P(1)E(2)P(**3**)T/I/D/E" would be discarded.
16. Max Candidates per Spectrum -- The maximum number of possible PSPs sequences allowed by ambiguity. Increasing this parameter dramatically increases search time.
17. Max Intervening Distance Allowed (#AA) -- The maximum number of amino acids that can be between two parent peptides for the PSP to be considered cis. 
18. Search Normal Cis -- Parent peptides ligated together in the same order as they appear in the protein are considered cis.
19. Search Reverse Cis -- Parent peptides ligated together in a different order than they appear in the protein are considered cis.