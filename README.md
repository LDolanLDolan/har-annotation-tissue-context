# Human Accelerated Regions: From Evolutionary Coordinates to Tissue Context

> *Human Accelerated Regions (HARs) are among the most intriguing features of the human genome — non-coding sequences conserved across hundreds of millions of years of evolution, yet dramatically changed in the human lineage. This project asks: what does that change mean biologically?*

---

## Background

The human genome contains approximately 2,700 Human Accelerated Regions — short non-coding sequences that are nearly identical across vertebrates but show a striking number of human-specific substitutions. Most HARs fall in intergenic or intronic regions, suggesting they act as **regulatory elements** — enhancers, promoters, or chromatin organisers — rather than coding sequences.

Understanding HARs matters for:
- **Neurodevelopment**: many HARs regulate brain-expressed genes
- **Disease**: HARs overlap regions implicated in autism (AUTS2 contains 3 of ~50 HARs)
- **Evolution**: HARs may encode part of what makes human cognition distinct
- **Genomic medicine**: variants in HARs may have been overlooked in clinical interpretation

---

## Project aim

Move from genomic coordinates to biological meaning by asking:

1. Which genes are near HARs?
2. Do HARs overlap regulatory features (enhancers, TFBS)?
3. Are nearby genes active in particular tissues?
4. How might evolutionary and chromatin context improve disease variant interpretation?

---

## Workflow

```
HAR BED coordinates
        ↓
Nearest gene annotation (Galaxy / pybedtools)
        ↓
Regulatory overlap (ENCODE enhancers, TFBS)
        ↓
Tissue expression context (GTEx / g:Profiler)
        ↓
Pathway enrichment analysis
        ↓
Visualisation + interpretation
        ↓
Future: context-aware annotation engine
```

---

## Repository structure

```
har-annotation-tissue-context/
├── README.md                          # This file
├── data/
│   ├── har_regions.bed                # HAR genomic coordinates (BED format)
│   └── DOWNLOAD.md                    # Instructions for downloading source data
├── results/
│   ├── har_nearest_genes.csv          # HAR → nearest gene annotation
│   ├── har_enrichment_results.csv     # Pathway/tissue enrichment results
│   └── har_regulatory_overlap.csv     # Overlap with ENCODE regulatory features
├── notebooks/
│   └── har_annotation_analysis.ipynb  # Full analysis notebook
├── figures/
│   └── tissue_context_summary.png     # Generated figure
└── notes/
    └── workshop_notes.md              # Background notes on evolutionary genomics
```

---

## Requirements

```bash
pip install pandas matplotlib seaborn pybedtools jupyter
```

Or use Google Colab — no installation needed.

---

## Data sources

| Dataset | Source | URL |
|---------|--------|-----|
| HAR coordinates | Capra et al. / UCSC | https://genome.ucsc.edu |
| Gene annotations | GENCODE v44 | https://www.gencodegenes.org |
| Regulatory features | ENCODE | https://www.encodeproject.org |
| Tissue expression | GTEx | https://gtexportal.org |
| Pathway enrichment | g:Profiler | https://biit.cs.ut.ee/gprofiler |

---

## Results summary

| Analysis | Result |
|----------|--------|
| HARs annotated | 50 |
| Unique nearby genes | ~45 |
| Top pathway enrichment | Brain / neural development |
| ECMDB confirmed | — |
| Key HAR of interest | AUTS2 region (3 HARs) |

*(Update with your real results after running the notebook)*

---

## Interpretation

HARs are not meaningful simply because they have genomic coordinates. Their biological importance emerges when placed into context — regulatory, tissue-specific, and evolutionary.

This project treats annotation as a bridge between:
- evolutionary history (why is this region conserved?)
- non-coding regulation (what does it do?)
- tissue-specific expression (where does it matter?)
- disease relevance (when does it go wrong?)

A key insight from evolutionary genomics: **alignment alone underestimates functional conservation**. A synteny approach finds 5× more conserved enhancers than sequence alignment alone, revealing "indirectly conserved" elements with reshuffled transcription factor binding sites (Phan et al. 2025).

---

## Future direction: context-aware annotation engine

A natural extension of this project would be a lightweight annotation engine that takes any genomic region and returns:

1. Nearest gene and distance
2. Overlapping regulatory feature (enhancer, promoter, TFBS)
3. Tissue activity profile (GTEx)
4. Conservation score (phyloP / phastCons)
5. Disease relevance (Open Targets / ClinVar)

This would move annotation from a position-based lookup to a **context-aware interpretation system** — directly applicable to clinical variant interpretation in genomic medicine.

---

## Skills demonstrated

- BED file handling and genomic interval operations
- Galaxy bioinformatics workflow
- UCSC Genome Browser navigation and annotation
- Python data analysis (pandas, matplotlib)
- Pathway and tissue enrichment interpretation
- Evolutionary genomics concepts (HARs, conservation, synteny)
- GitHub project documentation

---

## References

- Capra JA et al. (2013) Many human accelerated regions are developmental enhancers. *Phil Trans R Soc B* 368:20130025
- Doan RN et al. (2016) Mutations in human accelerated regions disrupt cognition and social behavior. *Cell* 167(2):341–354
- Phan BN et al. (2025) Functional conservation defined by chromatin architecture and TFBS. *bioRxiv*
- Kanehisa M and Goto S (2000) KEGG. *Nucleic Acids Research* 28(1):27–30

---

## Author

Part of MSc Medical Genomics research portfolio.
GitHub: [LDolanLDolan](https://github.com/LDolanLDolan)

---

## Licence

MIT — free to use and adapt with attribution.
