# Workshop Notes: Evolutionary Genomic Medicine
## City St George's, University of London — April 2026
### Module: Evolutionary Genomic Medicine
### Lecturers: Dr Konstantina Drosou & Dr Ursula Paredes Esquivel

---

## Key concepts from the module

### What is conservation?
- Evidence of selection conserving DNA across evolutionary time
- Measured using multispecies alignment (UCSC Genome Browser, Ensemble, phyloP)
- Tools: UCSC Genome Browser tracks (100 Vertebrate Conservation, PhyloP, PhastCons)
- Conservation = similarity across species → suggests functional importance
- Change in conserved regions becomes "more suspicious" clinically

### Types of non-coding conservation

Not all non-coding conservation is the same:

| Level | Description |
|-------|-------------|
| Ultra conserved regions | Identical across all vertebrates |
| Vertebrate-wide | Conserved from fish to mammals |
| Mammalian (ENCODE) | Conserved across mammals |
| Primate / hominid | Conserved within primates |
| Human divergent | Changed specifically in human lineage → **HARs** |

**Key point:** Enhancers and TFBSs are located within intergenic or intronic areas and associated with neurodevelopment and skeletal development.

---

### Human Accelerated Regions (HARs)

- ~2,700 regions in the human genome
- Highly conserved across vertebrates but with accelerated substitution in humans
- Most are non-coding — likely regulatory (enhancers)
- AUTS2 gene contains **3 HARs** out of ~50 in the entire human genome
- HARs and autism: Doan et al. (2016) showed mutations in HARs disrupt cognition and social behaviour

---

### Functional conservation beyond sequence

Key insight from Phan et al. (2025):

- Most functionally conserved enhancers **lack sequence conservation** but have conserved gene expression
- A synteny approach finds **5× more enhancers** than alignment alone
- Reveals "indirectly conserved" elements with reshuffled TFBSs
- Alignment alone **underestimates functional regulatory conservation**

This has major implications for clinical genomics — variants in "non-conserved" regions may still be functionally important.

---

### Selection, introgression, and ancient DNA

From Dr Ursula Paredes lecture:

- Present day disease risk is not random
- Some medically relevant alleles reflect past adaptation (e.g. APOL1)
- Selection changes allele frequencies
- Introgression can import risk or adaptive haplotypes
- **Neanderthal DNA can still affect disease risk** (e.g. SARS-CoV-2 severity — 3p21.31 locus)
- Present-day genomic data are historical products

Key papers referenced:
- Svante Pääbo — Nobel Prize 2022 for ancient DNA research
- APOL1 G1/G2 risk variants: protection against T. brucei but risk for CKD

---

### Proximate vs ultimate explanations in genomic medicine

(Nikko Tinbergen, Ralph Nesse framework)

| Type | Question |
|------|----------|
| Proximate | Why do some people not suffer, whereas I do? |
| Ultimate | Why do some genetic variants persist, if they are so harmful? |

Both questions matter for genomic medicine. Evolutionary thinking adds the "ultimate" dimension.

---

### Course structure overview (5-day module)

| Day | Topic |
|-----|-------|
| 1 | Why evolutionary genomics belongs in genomic medicine |
| 2 | Phylogenetic shadows and genomic health |
| 3 | Non-coding evolutionary conserved regions (ECRs) |
| 4 | Genomic evolved differences |
| 5 | Immune escape, red queens, medical phylogenetics in pandemics and cancer |

---

## Tools mentioned

- **UCSC Genome Browser** — conservation tracks, multi-species alignment
- **Ensembl** — variant annotation
- **phyloP** — per-base conservation scores
- **Galaxy** — bioinformatics workflow platform
- **ENCODE** — regulatory element database
- **GTEx** — tissue expression data

---

## Key papers to follow up

1. Capra JA et al. (2013) Many human accelerated regions are developmental enhancers. *Phil Trans R Soc B* 368:20130025
2. Doan RN et al. (2016) Mutations in human accelerated regions disrupt cognition and social behavior. *Cell* 167(2):341-354
3. Phan BN et al. (2025) Functional conservation defined by chromatin architecture and TFBS. *bioRxiv*
4. Pääbo S (2022) Nobel Prize lecture — ancient DNA and human evolution
5. Genovese G et al. (2013) Association of trypanolytic ApoL1 variants with kidney disease in African Americans. *Science* 329(5993):841-845

---

## Personal reflection

The central insight that stayed with me: **frequency is history in numeric form.**

Allele frequencies aren't just statistics — they encode the selective pressures, migrations, adaptations, and bottlenecks that shaped human populations over millennia. Reading a genome without evolutionary context is like reading a text without knowing the language it evolved from.

The clinical implication: genomic variants need evolutionary, tissue-specific, and population context before they become medically interpretable. This is what the shift from single-gene testing to whole-genome analysis demands — not just more data, but a different framework for reading it.
