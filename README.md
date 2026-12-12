# Comparative Evolutionary Conservation Analysis of Human TP53

This reproducible notebook compares the canonical human TP53 protein with a predefined panel of vertebrate TP53 proteins. It retrieves records from UniProt and NCBI, validates gene annotation and taxonomy, performs MAFFT alignment, and calculates pairwise identity, site-wise conservation, and broad region summaries.

## Run
Open `notebooks/TP53_Evolutionary_Conservation_Analysis_FINAL.ipynb` in Google Colab and run all cells. Network access is required. The final cell downloads `TP53_Evolutionary_Conservation_Results_FINAL.zip`.

## Chimpanzee reference correction
Chimpanzee uses NCBI RefSeq `XP_001172077.2`, associated with *Pan troglodytes* TP53 Gene ID 455214. The previous UniProt accession A0A2I3S1V8 is deliberately not used in this version.

## Interpretation
This is an exploratory sequence-conservation analysis, not a formal orthology study or functional assay. Conservation does not prove function, pathogenicity, or clinical utility. The panel is small and alignment uncertainty is possible, especially in disordered regions.
