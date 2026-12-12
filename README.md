# Comparative Evolutionary Conservation Analysis of Human TP53 Across Vertebrates

**A computational analysis of TP53 protein sequence conservation across ten vertebrate species.**

## Overview

The tumour suppressor protein p53, encoded by the *TP53* gene, plays a central role in cellular responses to DNA damage, genomic instability and other forms of cellular stress. Its biological importance makes the evolutionary conservation of its protein sequence an interesting subject for comparative analysis.

This project investigates the evolutionary conservation of human TP53 by comparing its protein sequence with TP53 orthologues from nine additional vertebrate species.

Using sequence retrieval, multiple sequence alignment and site-wise conservation analysis, the study examines how sequence conservation varies across the protein and its broadly defined functional regions.

## Research Question

**How does TP53 protein sequence conservation vary across vertebrate species, and how are conservation patterns distributed across different functional regions of the human p53 protein?**

## Objectives

- Retrieve TP53 protein sequences from a predefined panel of vertebrate species.
- Compare sequence similarity relative to human TP53.
- Perform multiple sequence alignment to examine conserved and variable positions.
- Quantify site-wise conservation using amino-acid frequency and Shannon entropy.
- Compare conservation patterns across selected functional regions of human p53.
- Explore the evolutionary preservation of different regions of this important tumour suppressor protein.

## Species Included

The analysis uses the following ten-species panel:

| Species | Scientific name |
|---|---|
| Human | *Homo sapiens* |
| Chimpanzee | *Pan troglodytes* |
| Rhesus macaque | *Macaca mulatta* |
| Mouse | *Mus musculus* |
| Rat | *Rattus norvegicus* |
| Dog | *Canis lupus familiaris* |
| Cattle | *Bos taurus* |
| Chicken | *Gallus gallus* |
| Western clawed frog | *Xenopus tropicalis* |
| Zebrafish | *Danio rerio* |

Human TP53 (UniProt accession: **P04637**) was used as the reference sequence.

## Methodology

The computational workflow consists of five major stages.

### 1. Protein Sequence Retrieval

Protein sequences were retrieved from UniProtKB and the specified reference sequence was used for comparison. Retrieval records, accession information, organism identifiers and sequence lengths were documented.

### 2. Sequence Validation

Retrieved records were checked against the expected organism and TP53 identity to reduce the risk of including unrelated proteins.

### 3. Multiple Sequence Alignment

The validated sequences were aligned using **MAFFT**, allowing comparison of conserved and variable amino-acid positions across species.

### 4. Conservation Analysis

The analysis included:

- Pairwise amino-acid sequence identity relative to human TP53.
- Amino-acid occupancy at individual alignment positions.
- Consensus amino-acid frequency.
- Site-wise Shannon entropy.
- Conservation summaries across selected functional regions.

### 5. Visualization and Results Export

The analysis generated comparative tables, conservation summaries and graphical representations of the observed patterns. Results were exported in reusable formats for further inspection.

## Functional Regions Examined

The human TP53 protein was divided into approximate functional regions for comparative analysis.

| Region | Amino-acid positions |
|---|---:|
| Transactivation domain | 1–60 |
| Proline-rich region | 64–92 |
| DNA-binding domain | 94–292 |
| Tetramerisation domain | 323–356 |
| C-terminal regulatory region | 363–393 |

These boundaries are simplified analytical intervals and should not be interpreted as exact experimentally established domain boundaries.

## Key Findings

The analysis revealed differences in TP53 sequence conservation across the selected vertebrate species.

The principal observations were:

- Human and chimpanzee TP53 showed identical amino-acid sequences in the retrieved dataset.
- Sequence identity varied across the more evolutionarily distant vertebrate species.
- The DNA-binding region displayed the lowest mean Shannon entropy among the five regions examined.
- The proline-rich region displayed the highest mean Shannon entropy.
- Conservation patterns were not uniform throughout the protein, highlighting differences in evolutionary constraint across its regions.

These findings describe sequence-level patterns within the selected species panel and do not independently establish functional consequences.

## Repository Structure

```text
TP53-Evolutionary-Conservation-Analysis/
│
├── README.md
│
├── notebooks/
│   └── TP53_Evolutionary_Conservation_Analysis_FINAL.ipynb
│
├── data/
│   ├── TP53_validated_sequences.fasta
│   ├── TP53_multiple_sequence_alignment.fasta
│   ├── retrieval_manifest.csv
│   └── rejected_candidate_records.csv
│
├── results/
│   ├── pairwise_identity.csv
│   ├── sitewise_conservation.csv
│   ├── functional_region_summary.csv
│   └── analysis_summary.json
│
├── figures/
│   ├── pairwise_identity.png
│   ├── sitewise_conservation.png
│   └── regional_conservation.png
│
└── docs/
    ├── REFERENCES.md
    └── PROJECT_SCOPE_AND_LIMITATIONS.md
```

*The directory listing represents the intended organization; filenames should match the actual uploaded files.*

## Tools and Technologies

- **Python** – computational analysis and data processing
- **Biopython** – protein sequence handling
- **Pandas and NumPy** – data manipulation and numerical analysis
- **MAFFT** – multiple sequence alignment
- **Matplotlib and Seaborn** – scientific visualization
- **UniProtKB** – protein sequence retrieval
- **Google Colab** – cloud-based computational environment

## Reproducibility

The Jupyter notebook contains the computational workflow, from sequence retrieval and validation through alignment, conservation calculations and visualization.

The repository includes sequence records, intermediate outputs and software-version information to support transparency and reproducibility.

To reproduce the analysis:

1. Open the notebook in Google Colab.
2. Execute the cells in sequential order.
3. Allow the required dependencies and sequence records to be retrieved.
4. Review the generated alignment, tables and figures.

## Limitations

This is an exploratory comparative protein-sequence analysis.

Important limitations include:

- The analysis is restricted to a predefined panel of ten vertebrate species.
- Results depend on the availability and annotation quality of database records.
- Sequence similarity alone does not establish functional equivalence.
- Shannon entropy measures sequence variability, not biological activity.
- Functional-region boundaries are approximate.
- Multiple sequence alignment may be influenced by insertions, deletions and low-complexity regions.
- No experimental validation, structural modelling, codon-based selection analysis or clinical variant assessment was performed.

Consequently, the findings should not be interpreted as evidence of altered tumour-suppressor activity or clinical significance.

## Future Directions

Potential extensions include:

- Expanding the species panel to additional vertebrate lineages.
- Performing phylogenetic analysis using appropriately validated orthologues.
- Investigating conservation at structurally important amino-acid positions.
- Integrating protein structural information.
- Exploring the evolutionary conservation of clinically relevant TP53 variants.

## Author

**N. Hamsa Nandini Reddy**  
B.Tech Biotechnology  
Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad

## Project Status

Completed exploratory computational analysis. Further phylogenetic, structural and experimental validation would be required to extend the conclusions.

## References

See [`docs/REFERENCES.md`](docs/REFERENCES.md) for the database resources, software references and relevant scientific literature.
