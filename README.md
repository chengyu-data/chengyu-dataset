# Chengyu dataset: Information and native speaker ratings

[![DOI](https://img.shields.io/badge/DOI-10.17605/OSF.IO/3TDA7-blue.svg)](https://doi.org/10.17605/OSF.IO/3TDA7)
[![License: CC-BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This repository provides linguistic information and native speaker ratings for 1,015 *chengyu*-like expressions, compiled as part of PhD research (Ganon-Davey, 2026) investigating how first-language Chinese users understand and categorise *chengyu*  成语 'Chinese idiomatic expressions'.  

## Quick links

- **[Browse the dataset interactively](https://chengyu-data.github.io/chengyu-dataset/data-browser.html)** - Searchable, sortable, filterable datatable
- **[Download dataset (.xlsx)](https://doi.org/10.17605/OSF.IO/3TDA7)** - Full dataset with 66 variables × 1,015 expressions  
- **[Read the documentation](https://chengyu-data.github.io/chengyu-dataset/documentation.html)** - Complete variable descriptions and sources
- **[Project homepage](https://chengyu-data.github.io/chengyu-dataset)** - Full overview and research findings

## Citation

### How to cite this dataset

When using this dataset, please cite:

> Davey, J. (2026). *Chengyu dataset: Information and native speaker ratings* [Data set]. Open Science Framework. [https://doi.org/10.17605/OSF.IO/3TDA7](https://doi.org/10.17605/OSF.IO/3TDA7)

### Primary research

This dataset was compiled as part of the following PhD research:

> Ganon-Davey, J. (2026). *What makes a *chengyu*? Native speaker intuitions for categorising Chinese idiomatic expressions* [PhD thesis, Australian National University]. ANU Open Research Repository. [https://doi.org/10.25911/XSK9-E083](https://doi.org/10.25911/XSK9-E083)

When reporting findings based on this dataset, please cite the dataset itself (above). The thesis citation provides theoretical and methodological context for the research design and data collection.

### Citing data subsets

When using specific subsets of data from this dataset, please acknowledge the original sources in addition to citing this dataset. Source information for all variables is provided in the documentation.

## Licence

This dataset is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International Licence](https://creativecommons.org/licenses/by-nc/4.0/). You are free to share and adapt the material for non-commercial purposes, provided you give appropriate credit.

## Dataset contents

### Original empirical data (Ganon-Davey, 2026)
- Native speaker ratings (n=196 respondents) for recognition, *chengyu* acceptability, compositionality, and character engagement
- Experimental acceptability judgements (n=59 participants) with reaction times

### Published descriptive norms
- Psycholinguistic ratings from Li et al. (2016), Zhang & Ji (2016), Zheng (2019), and Zheng et al. (2022)
- Familiarity, meaningfulness, compositionality, literality, predictability, and L2 knowledge measures

### Corpus frequency data
- Raw and normalised frequencies from four major Chinese corpora (BCC, CCL, zhTenTen17, GigaWord 2)

### Linguistic information
- Semantic information: explanations, translations, synonyms, antonyms, sentiment
- Structural features: syntactic structure, structural symmetry, *xingshi* 形式 patterns
- Etymology: historical origins, dynastic periods, source texts
- Character-level data: frequency ranks, stroke counts

## Key research findings

*Chengyu* 成语 (literally 'set phrases') are conventionalised four-character expressions that often derive from classical Chinese texts, historical events, or stories. This PhD research (Ganon-Davey, 2026) provides empirical evidence that native speakers conceptualise *chengyu* differently than dictionaries suggest, revealing *chengyu* to be a culturally negotiated category with flexible boundaries.

- **Dictionary classifications don't predict native speaker judgements**: Dictionary-listed *chengyu* were rejected 40% of the time
- **Semantic opacity matters**: Transparent compositional meanings reduce *chengyu* acceptance
- **Structural irregularity is valued alongside noncompositionality**: Compositional AABB expressions were accepted least often (36.7% of trials), noncompositional ABCD expressions most often (79.1%)
- **Fast intuitive recognition**: Mean reaction time of 1,153 ms suggests predominantly intuitive categorisation

## Repository structure

```
chengyu-dataset/
├── README.md                          # This file
├── data/
│   └── Chengyu dataset.xlsx          # Full dataset (66 variables × 1,015 expressions)
├── docs/                              # GitHub Pages site files
│   ├── index.html                     # Project overview
│   ├── data-browser.html              # Interactive datatable
│   └── documentation.html             # Full documentation
└── scripts/
    └── create_github_pages.R          # R script to generate HTML files
```

## Version history

- **1.2 (19/12/2026)**: `chengyu_acceptability_prop_rc3`, `dictionary_agreement_prop_rc3` and `reaction_time_ms_rc3` recalculated for the 48 dictionary-listed expressions under the trial-exclusion rule described in the documentation (reaction times are now arithmetic means rather than geometric means). `reaction_time_log_rc3` removed (66 variables). Documentation corrections (citation, CCL corpus year, variable names, `freq_level` description).
- Earlier versions: 1.0 (16/01/2026), 1.1 (12/06/2026).

## Data availability

This dataset is made freely available for non-commercial research and educational purposes. Information derived from Jiao et al. (2011) is included with the permission of its authors and Taylor & Francis.

- **Permanent repository**: Open Science Framework (OSF) -  [https://doi.org/10.17605/OSF.IO/3TDA7](https://doi.org/10.17605/OSF.IO/3TDA7)
- **Interactive browser**: GitHub Pages - https://chengyu-data.github.io/chengyu-dataset
- **Format**: Microsoft Excel (.xlsx) with 66 variables
- **Documentation**: Full variable descriptions, measurement details, source information, and references

## Contact

**Compiled by**: Janet Ganon-Davey  
**Email**: main.gem4761@fastmail.com  
**Institution**: Australian National University

For questions about this dataset or to report errors, please [open an issue](../../issues) or contact main.gem4761@fastmail.com.

---

*Dataset version 1.2 | Last updated: 19/12/2026*
