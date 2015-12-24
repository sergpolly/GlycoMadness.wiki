# Welcome to the GlycoMadness wiki!

## Notes regarding the dataset features.

### Peptide sequence ambiguity. 
MS detects short peptide and then maps them to some existing proteome database of your choice.
This creates ambiguity issues: the very same peptide can be acknowledged by multiple protein id-s.
This situation is handled graciously for the most part, yielding a single data-entry for a given peptide, but with multiple UNIPROT id-s itemized in a comma separated list in a column named "Protein accession numbers".
Slightly less pretty thing happens, when this list of accession numbers (uniprot id-s) does get split between columns "Protein accession numbers" and "Other Proteins".
And the worse situation observed so far is when there are multiple data entries for the same peptide with potentially overlapping lists of accession numbers.
Because peptide sequences are the best candidates to become unique identifier for the whole dataset, including peptide spectrum, we must resolve existing ambiguity.