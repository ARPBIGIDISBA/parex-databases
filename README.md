# *Pa*REx-databases

**PaREx-databases** is the companion repository to the [PaREx ](https://github.com/ARPBIGIDISBA/PaREx), providing curated reference datasets for the automated resistome analysis of *Pseudomonas aeruginosa* from whole-genome sequencing (WGS) data.

---

## 📁 Repository structure
```
parex-databases/
├── gene_absence/
│   ├── fasta_sequences/
│   └── VERSION.txt
├── oprD/
│   ├── nucleotide/
│   ├── protein/
│   └── VERSION.txt
├── PDC/
│   ├── PDCs_seq/
│   ├── PDC-1nt.fasta
│   └── VERSION.txt
├── piuAD/
│   ├── nucleotide/
│   ├── protein/
│   └── VERSION.txt
├── snippy/
│   ├── GENES_POL.xlsx
│   ├── Pseudomonas_aeruginosa_PAO1_107.gbk
│   └── VERSION.txt
├── resfinder/
│   ├── VERSION.txt
│   └── INTRINSIC_PAER_GENES.txt
├── LICENSE
└── README.md
```
---

## 📚 Contents

### `gene_absence/`
Reference sequences used for gene deletion detection in the new *Pa*REx gene absence module:
- `fasta_sequences/`

### `oprD/`
Reference sequences used to assess the structural integrity of the *oprD* gene using BLAST+:
- `nucleotide/`: Contains nucleotide sequences from reference *P. aeruginosa* strains.
- `protein/`: Contains protein sequences from reference *P. aeruginosa* strains.

### `PDC/`
Curated Pseudomonas-derived cephalosporinase (PDC) allele database:
- `PDCs_seq/`: FASTA-formatted sequences of PDC alleles.
- `PDC-1nt.fasta`: Nucleotide sequences of PDC alleles for nucleotide-based analyses.

### `piuAD/`
Reference sequences used to type the siderophore receptor genes *piuA*/*piuD* with BLAST+:
- `nucleotide/`: Nucleotide sequences of *piuA* (PA4514) and *piuD* (PALES_48941).
- `protein/`: Protein sequences of *piuA* (PA4514) and *piuD* (PALES_48941).

### `snippy/`
Resources used for mutational resistome profiling with Snippy:
- `GENES_POL.xlsx`: Curated list of 221 chromosomal genes involved in antibiotic resistance and natural ocurrying polymorphisms.
- `Pseudomonas_aeruginosa_PAO1_107.gbk`: Reference genome used for variant calling.

### `resfinder/`
Resources used for mutational resistome profiling with ResFinder:
- `INTRINSIC_PAER_GENES.txt`: List of intrinsic resistance genes in *Pseudomonas aeruginosa*.

---


## Versioning

Each subfolder contains a `VERSION.txt` file detailing the origin, version, and curation process of the sequences or annotations. For reproducibility, specific versions of these datasets should be cited or tagged in releases.

---

## Command to update the databases
``` git pull ```

## How to cite

If you use this repository in your work, please cite the following:

> López-Causapé C, et al. *Pa*REx: an open-source pipeline for the automated analysis of Pseudomonas aeruginosa resistomes from whole-genome sequences. Antimicrob Agents Chemother 0:e01326-25.https://doi.org/10.1128/aac.01326-25
---

## License

This repository is distributed under the [CC BY-NC-ND 4.0 License](http://creativecommons.org/licenses/by-nc-nd/4.0/).

