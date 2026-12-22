# TaDREB1-Gene-Analysis-Wheat
Introductory in-silico analysis of TaDREB1 in bread wheat.
# In-Silico Characterization and Comparative Analysis of the TaDREB1 Gene in Bread Wheat

## Project Overview

This project presents an introductory in-silico analysis of the TaDREB1 gene sequence from bread wheat (*Triticum aestivum*). The selected record is described as belonging to the D-genome and was retrieved from the NCBI database under accession number **DQ195068.1**.

The purpose of this project was to gain practical experience with publicly available biological databases and online bioinformatics tools for DNA sequence analysis.

## Sequence Information

- **Gene:** TaDREB1
- **Organism:** *Triticum aestivum* (bread wheat)
- **Genome:** D-genome
- **NCBI accession:** DQ195068.1
- **Reported sequence length:** 1,748 bp

## Aim and Objectives

The aim was to perform a basic in-silico analysis of the selected TaDREB1 DNA sequence.

The objectives were to:

- Retrieve the TaDREB1 DNA sequence from NCBI.
- Analyse nucleotide composition and GC/AT percentages.
- Identify similar sequences using BLASTN.
- Compare selected related sequences using multiple sequence alignment.
- Predict restriction enzyme recognition sites and possible DNA fragments.

## Bioinformatics Tools Used

| Tool / Database | Purpose |
|---|---|
| NCBI GenBank | DNA sequence retrieval |
| Sequence Manipulation Suite (SMS) DNA Stats | Nucleotide composition analysis |
| NCBI BLASTN | Sequence similarity searching |
| CUSBiO | Multiple sequence alignment, as reported in the project |
| RestrictionMapper | Restriction-site analysis |
| NEBcutter | Restriction-site and fragment prediction |

## Key Results

- **Reported sequence length:** 1,748 bp
- **GC content:** 51.72%
- **AT content:** 48.28%

### Nucleotide Composition

| Nucleotide / Composition | Count | Percentage |
|---|---:|---:|
| Adenine (A) | 404 | 23.11% |
| Guanine (G) | 507 | 29.00% |
| Cytosine (C) | 397 | 22.71% |
| Thymine (T) | 440 | 25.17% |
| AT | 844 | 48.28% |
| GC | 904 | 51.72% |

### BLASTN Results

Selected non-self matches reported in the project are listed below. Percentage identity should be considered together with query coverage.

| Accession | Description in project results | Query cover | Identity |
|---|---|---:|---:|
| DQ195070.1 | Wheat A-genome TaDREB1 | 96% | 96.66% |
| DQ195069.1 | Wheat B-genome TaDREB1 (partial CDS) | 43% | 97.06% |
| AF303376.1 | Wheat AP2-containing protein (Dreb1) mRNA | 60% | 99.90% |
| JN191708.1 | Wheat cultivar PBW 343 Dreb gene | 27% | 99.37% |

The query record's self-match (DQ195068.1) showed 100% identity and 100% query coverage, as expected when a sequence is searched against a database containing the same record.

### Multiple Sequence Alignment and Restriction Mapping

Multiple sequence alignment was used for a visual comparison of selected related sequences. Exact SNP or indel counts were not calculated from a complete readable alignment output.

RestrictionMapper and NEBcutter were used to explore possible restriction-enzyme recognition sites. The project report lists BamHI, EcoRI and HindIII in a predicted triple digest, with reported fragment sizes of 868 bp, 713 bp, 102 bp and 65 bp. These are computational predictions and were not experimentally verified.

## Conclusion

This project provided introductory practical experience with DNA sequence retrieval, nucleotide composition analysis, BLASTN sequence similarity searching, multiple sequence alignment and restriction mapping. It helped develop familiarity with commonly used online bioinformatics resources and basic sequence-analysis methods.

## Limitations

- The study was based on computational analysis of a publicly available DNA sequence.
- The alignment was interpreted visually; exact SNP and indel counts were not calculated from a complete alignment file.
- Restriction sites and fragment sizes were predicted using software and were not confirmed experimentally.
- No gene-expression analysis, laboratory experiment or plant stress-tolerance test was performed.
- The project does not experimentally establish TaDREB1 gene function or drought tolerance.

## References and Data Resources

1. [NCBI GenBank – TaDREB1 record, accession DQ195068.1](https://www.ncbi.nlm.nih.gov/nuccore/DQ195068.1)
2. [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
3. [Sequence Manipulation Suite (SMS) – DNA Stats](https://www.bioinformatics.org/sms2/dna_stats.html)
4. [RestrictionMapper](https://www.restrictionmapper.org/)
5. [New England Biolabs – NEBcutter](https://nc3.neb.com/NEBcutter/)

---

**Project type:** Independent introductory bioinformatics project  
**Field:** Biotechnology / Plant Molecular Biology