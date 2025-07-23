
---

## 📚 Contents

- **PDC database** (`db_pdc/`):  
  FASTA-formatted PDC allele sequences from the NCBI Pathogen Detection Reference Gene Catalog (accessed 2025-06-03) and curated mutation annotations.

- **OprD reference database** (`db_oprd/`):  
  Reference sequences from PAO1, LESB58, UCBP-PA14, MTB-1, FRD1, and F23197 strains for integrity assessment of the *oprD* gene.

- **Snippy gene list** (`snippy_gene_list/`):  
  Text file listing the 221 chromosomal genes analyzed by Snippy for mutation-driven resistance. Includes metadata fields.

- **Polymorphisms database** (`polymorphisms/`):  
  List of >5,000 naturally occurring polymorphisms curated from 100 wild-type strains. Used to filter out non-resistance SNPs.

---

## 🔄 Versioning

Each database folder contains a `VERSION.txt` file with update information. Changes are tracked via Git and semantic versioning. Refer to tags/releases in this repository to link a specific analysis version with a database snapshot.

---

## 📖 How to cite

If you use this database in your research, please cite the main PaREx article:

> López-Causapé C, Bonet M, et al. *PaREx: an open-source pipeline for automated resistome analysis of Pseudomonas aeruginosa whole-genome sequences*. [Preprint/Journal name, Year].

---

## 🔗 Related repositories

- [PaREx pipeline](https://github.com/ARPBIG/PaREx)
- [PDC Analyzer Web Tool](URL_if_applicable)

---

## 📄 License

This repository is distributed under the [CC BY-NC-ND 4.0 License](http://creativecommons.org/licenses/by-nc-nd/4.0/).
