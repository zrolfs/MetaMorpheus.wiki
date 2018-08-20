Neo-Fusion requires several tasks to run and is largely built upon [MetaMorpheus](https://github.com/smith-chem-wisc/MetaMorpheus). These tasks include:

**1. Calibration (Recommended)**: Calibrating MS files improves higher accuracy and sensitivity, as well as improving the speed of subsequent searches. (Time: Long)

**2. G-PTM-D (Recommended)**: Global-PTM-Discovery populates the database with common PTMs identified in your sample, which reduces false positive spliced peptides. (Time: Long)

**3. Nonspliced target search**: Nonspliced peptides are identified for each spectrum to be used later for false discovery rate determination. (Time: Short)

**4. Nonspliced decoy search**: Reversed peptide sequences are generated to later determine the false discovery rate of the nonspliced peptides identified in task 3. (Time: Short)

**5. Aggregate results**: Aggregate the target and decoy search results from tasks 3 and 4 and assign q-values to each nonspliced peptide-spectral match. (Time: Instant)

**6. N-terminus Search**: Only theoretical ions from the N-terminus are generated in the database. This search identifies the N-terminus of spliced peptides. (Time: Moderate)

**7. C-terminus Search**: Only theoretical ions from the C-terminus are generated in the database. This search identifies the C-terminus of spliced peptides. (Time: Moderate)

**8. Spliced Peptide Candidate Discovery**: Results from the N- and C- termini searches in tasks 6 and 7 are spliced together to yield full spliced sequences. These sequences are analyzed for ambiguities and all possible spliced peptides are generated that might explain a given spectrum. Spectra that contain more ambiguity than allowed are discarded. (Time: Long)

**9. Cis-Spliced Identification**: The cis-spliced peptides that were exported in task 8 are scored and saved. (Time: Very Short)

**10. Database Update**: Changes the searched database from the exported cis-spliced peptides to the exported trans-spliced peptides. (Time: Instant)

**11. Trans-Spliced Identification**: the trans-spliced peptides that were exported in task 8 are scored and saved. (Time: Very Short)

**12. Database Update**: Changes the searched database from the exported trans-spliced peptides to the exported nonspliced peptides. (Time: Instant)

**13. Nonspliced identification (Round 2)**: Nonspliced sequences were already identified in task 3, but those were possibly limited by the search space (searching trypsin, searching 8-16 mers). Neo-Fusion exported ambiguities that were identified in the database as a separate nonspliced database to account for missed peptides arising from semi-specific and nonspecific cleavages or peptides longer or shorter than expected. (Time: Very Short)

**14. FDR determination**: Cis-spliced, trans-spliced, and nonspliced results are aggregated and analyzed to determine a level of confidence for the discovered spliced peptides. (Time: Short)
