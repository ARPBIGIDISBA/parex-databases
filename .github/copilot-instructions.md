# Copilot Instructions for PaREx-databases

## Project Overview
PaREx-databases is a curated reference data repository for the automated resistome analysis of *Pseudomonas aeruginosa* from whole-genome sequencing data. This is a companion repository to the main [PaREx pipeline](https://github.com/ARPBIG/PaREx).

## Repository Structure & Database Organization

### Core Database Structure
```
parex-databases/
├── oprD/                    # OprD gene structural integrity assessment
│   ├── nucleotide/          # Reference nucleotide sequences (PAO1, LESB58, PA14)
│   ├── protein/             # Translated OprD protein sequences
│   └── VERSION.txt          # Metadata and source version
├── PDC/                     # Pseudomonas-derived cephalosporinase alleles
│   ├── PDCs_seq/            # FASTA-formatted PDC allele sequences
│   └── VERSION.txt          # Curation details and version info
├── snippy/                  # Mutational resistome profiling resources
│   ├── GENES_POL.xlsx       # 221 chromosomal resistance genes list
│   └── Pseudomonas_aeruginosa_PAO1_107.gbk  # Reference genome
├── resfinder/               # ResFinder resources
│   ├── VERSION.txt          # Database version metadata
│   └── INTRINSIC_RESISTANCE_GENES.txt  # Intrinsic resistance gene list
└── gene_absence/            # Gene deletion detection (new module)
    ├── VERSION.txt          # Version and strain information
    └── fasta_sequences/     # Reference sequences for absence detection
```

## Database Versioning & Curation

### VERSION.txt Files
Each database directory contains a `VERSION.txt` file with:
- Database version date (format: YYYY-MM-DD)
- Curator information (ARPBIG Group)
- Source database information
- Strain/sequence collection details
- Maintenance contact information

### Key Database Sources
- **PDC alleles**: NCBI Pathogen Detection Reference Gene Catalog
- **oprD sequences**: Reference strains (PAO1, LESB58, PA14)
- **Snippy reference**: PAO1_107 genome annotation
- **Gene absence**: Custom curated sequences for PA2023, PA4514 strains

## Integration with PaREx Pipeline

### Database Path Configuration
The main PaREx pipeline references this repository via `DATABASE_PATH` in `general.json`:
```json
{
    "DATABASE_PATH": "/path/to/parex-databases"
}
```

### Pipeline Module Dependencies
- **oprD_run.py**: Uses `oprD/nucleotide/` and `oprD/protein/` for BLAST analysis
- **PDC_run.py**: References `PDC/PDCs_seq/` for cephalosporinase allele detection
- **snippy_run.py**: Uses `snippy/Pseudomonas_aeruginosa_PAO1_107.gbk` as reference genome
- **resfinder_run.py**: Utilizes `resfinder/INTRINSIC_RESISTANCE_GENES.txt`

## Development Guidelines

### Adding New Database Content
1. Place sequences in appropriate subdirectories (maintain `.fasta` extensions)
2. Update corresponding `VERSION.txt` with:
   - New version date
   - Source information
   - Curation notes
3. Test integration with pipeline modules before committing

### Maintaining Database Integrity
- Keep consistent file naming conventions
- Ensure FASTA format compliance
- Validate sequences before adding to collections
- Document any structural changes in VERSION.txt files

### Update Workflow
```bash
git pull  # Standard update command mentioned in README
```

## File Format Standards
- **Sequence files**: FASTA format (`.fasta` extension)
- **Reference genomes**: GenBank format (`.gbk`)
- **Gene lists**: Text files or Excel format
- **Metadata**: Plain text `VERSION.txt` files

## Key Contacts
- Carla Lopez (carla.lopez@ssib.es)
- Matias Bonet (matiasbonet@oceandrivers.com)
- ARPBIG Group (curators)

## License
CC BY-NC-ND 4.0 License - Review license terms before redistribution or modification.