# North Sea Spring Bloom: 16S rRNA Amplicon Re-analysis

How does the bacterioplankton community at Helgoland Roads (North Sea) change over a spring phytoplankton bloom?
This project re-analyses public 16S rRNA amplicon data from raw reads to figures, so that every step can be reproduced.

**Data:** ENA project [PRJEB51721](https://www.ebi.ac.uk/ena/browser/view/PRJEB51721): 16S rRNA amplicon sequencing of surface seawater at Helgoland, spring bloom 2018.

> Status: in progress

## Roadmap
- [ ] **1. Check the dataset.** On the ENA page, note the number of samples, read length, single- or paired-end, primers/region, and the linked paper. Record this in `docs/dataset_notes.md`.
- [ ] **2. Download.** Get the run table and fastq files with a script (`scripts/01_download.sh`), not by hand.
- [ ] **3. Quality and primers.** Import into QIIME2, view quality plots, remove primers with cutadapt. Write down why you chose each setting.
- [ ] **4. Denoise.** DADA2: choose truncation lengths from the quality plots; report reads kept per step.
- [ ] **5. Taxonomy.** Classify with SILVA; remove chloroplast and mitochondria reads.
- [ ] **6. Export to R.** Feature table, taxonomy and metadata into R (`scripts/02_analysis.R`).
- [ ] **7. Analysis.** Sequencing depth, alpha diversity over time, NMDS/PERMANOVA against date and available environmental data, top taxa through the bloom.
- [ ] **8. Figures and write-up.** 4-5 clean figures and a short Results section in this README.

## Repository layout
