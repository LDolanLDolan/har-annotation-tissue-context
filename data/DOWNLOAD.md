# Data Download Instructions

## HAR coordinates (official source)

The `har_regions.bed` file in this directory contains 50 example HAR coordinates
for demonstration. For the full dataset:

**Source:** Capra et al. (2013) / UCSC Genome Browser
**URL:** https://genome.ucsc.edu/cgi-bin/hgTables

Steps:
1. Go to UCSC Table Browser
2. Assembly: hg38 (Human)
3. Group: Comparative Genomics
4. Track: Human Accelerated Regions
5. Output format: BED
6. Download and save as `data/har_regions.bed`

Alternatively, the HAR list from Doan et al. (2016) is available in the
supplementary data of the paper (Cell 167(2):341-354).

---

## GENCODE gene annotations

**URL:** https://www.gencodegenes.org/human/
**File:** gencode.v44.annotation.gtf.gz
**Use:** For nearest gene annotation in Galaxy or pybedtools

---

## ENCODE regulatory features

**URL:** https://www.encodeproject.org
**File:** ENCFF174GQQ (GRCh38 cCREs - candidate cis-regulatory elements)
**Use:** For enhancer/promoter overlap analysis

---

## GTEx tissue expression

**URL:** https://gtexportal.org/home/downloads/adult-gtex
**File:** GTEx_Analysis_v8_eQTL_expression_matrices
**Use:** For tissue-specific expression of HAR-linked genes

---

## Note on genome build

All coordinates in this project use **GRCh38/hg38**.
If working with older HAR datasets (hg18/hg19), use UCSC liftOver to convert:
https://genome.ucsc.edu/cgi-bin/hgLiftOver
