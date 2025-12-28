# PaREx-databases

**PaREx-databases** is a companion repository to the [PaREx ](https://github.com/ARPBIGIDISBA/PaREx), providing curated reference data for the automated resistome analysis of *Pseudomonas aeruginosa* from whole-genome sequencing (WGS) data.

This repository includes the reference sequences, curated allele collections, and gene lists required to detect acquired and mutational resistance determinants, with a focus on the analysis of *oprD* and *ampC (PDC)* alleles, as well as SNV-based resistome characterization.

---

## 📁 Repository structure
```
parex-databases/
├── gene_absence/
│   ├── fasta_sequences/
│   └── VERSION.txt
├── piuAD/
│   ├── nucleotide/
│   ├── protein/
│   └── VERSION.txt
├── oprD/
│   ├── nucleotide/
│   ├── protein/
│   └── VERSION.txt
├── PDC/
│   ├── PDCs_seq/
│   └── VERSION.txt
│   └── PDC-1nt.fasta
├── snippy/
│   ├── GENES_POL.xlsx
│   └── Pseudomonas_aeruginosa_PAO1_107.gbk
├── resfinder/
│   ├── VERSION.txt
│   └── INTRINSIC_RESISTANCE_GENES.txt
├── LICENSE
└── README.md
```
---

## 📚 Contents

### `gene_absence/`
Reference sequences used for gene deletion detection in the new *Pa*REx gene absence module:
- `fasta_sequences/`: Contains reference sequences for genes PA2023 and PA4514
- `VERSION.txt`: Version and strain information.

### `piuAD/`
Reference sequences used to assess the structural integrity of the *piuA* and *piuD* genes using BLAST+:
- `nucleotide/`: piuA and piuD nucleotide sequences from reference *P. aeruginosa*
- `protein/`: Translated PiuA and PiuD protein sequences for further analysis.

### `oprD/`
Reference sequences used to assess the structural integrity of the *oprD* gene using BLAST+:
- `nucleotide/`: Contains nucleotide sequences from reference *P. aeruginosa* strains (PAO1, LESB58, PA14, etc.).
- `protein/`: Contains translated OprD protein sequences for further analysis.
- `VERSION.txt`: Metadata and source version information.

### `PDC/`
Curated Pseudomonas-derived cephalosporinase (PDC) allele collection and mutation annotations:
- `PDCs_seq/`: FASTA-formatted sequences of known and novel PDC alleles.
- `VERSION.txt`: Source information, database version, and curation details.
- `PDC-1nt.fasta`: Nucleotide sequences of PDC alleles for nucleotide-based analyses.

### `snippy/`
Resources used for mutational resistome profiling with Snippy:
- `GENES_POL.xlsx`: Curated list of 221 chromosomal resistance genes and known polymorphisms.
- `Pseudomonas_aeruginosa_PAO1_107.gbk`: Reference genome used for variant calling.

### `resfinder/`
Resources used for mutational resistome profiling with ResFinder:
- `VERSION.txt`: Metadata and source version information.
- `INTRINSIC_RESISTANCE_GENES.txt`: List of intrinsic resistance genes in *Pseudomonas aeruginosa*.

---


## 🔄 Versioning

Each database subfolder contains a `VERSION.txt` file detailing the origin, version, and curation process of the sequences or annotations. For reproducibility, specific versions of these datasets should be cited or tagged in releases.

---

## 📖 How to cite

If you use this repository in your work, please cite the main PaREx article:

> López-Causapé C, et al. *PaREx: an open-source pipeline for automated resistome analysis of Pseudomonas aeruginosa whole-genome sequences*. [Journal/preprint, year].

---

## update the databases
``` git pull ```

## 🔗 Related resources

- [PaREx pipeline (main repo)](https://github.com/ARPBIG/PaREx)

---

## 📄 License

This repository is distributed under the [CC BY-NC-ND 4.0 License](http://creativecommons.org/licenses/by-nc-nd/4.0/).
