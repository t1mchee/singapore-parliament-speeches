# Singapore Parliament Speeches Dataset

Extracted factual claims from Singapore Parliamentary debates (2006-2025), with hedging analysis and semantic vagueness measures.

## Overview

This dataset contains **355,756 factual claims** extracted from official Hansard records of the Singapore Parliament, spanning the 11th through 15th Parliaments (November 2006 - May 2025).

### Key Features

- **Claim-level extraction**: Individual factual statements parsed from parliamentary speeches
- **Speaker identification**: Matched to MPs with type classification (Elected, NMP, NCMP)
- **Hedge detection**: Linguistic markers of uncertainty identified and categorized
- **Semantic dispersion**: Novel measure of vagueness based on range of plausible interpretations
- **Electoral context**: Pre-election indicators and constituency data

## Files

| File | Description | Size | Rows |
|------|-------------|------|------|
| `data/claims_raw.csv` | Basic claims with metadata | ~74 MB | 355,756 |
| `data/claims_analysis.csv` | Full analysis-ready dataset | ~94 MB | 355,756 |
| `data/claims_raw_sample.csv` | Sample for quick exploration | ~200 KB | 1,000 |
| `data/claims_analysis_sample.csv` | Sample with all variables | ~260 KB | 1,000 |

> **Note**: Large files are stored with [Git LFS](https://git-lfs.github.com/). Install Git LFS before cloning.

## Data Dictionary

### claims_raw.csv

| Column | Type | Description |
|--------|------|-------------|
| `claim_id` | string | Unique claim identifier |
| `speech_id` | string | Parent speech identifier |
| `claim_text` | string | The extracted claim text |
| `mp_name` | string | Speaker name |
| `speech_date` | date | Date of speech |
| `speech_topic` | string | Debate topic |
| `is_quantitative` | bool | Contains numerical content |
| `confidence` | float | Extraction confidence score |

### claims_analysis.csv

Includes all columns from `claims_raw.csv` plus:

| Column | Type | Description |
|--------|------|-------------|
| **Speaker Variables** | | |
| `mp_type` | string | Elected, NMP, or NCMP |
| `constituency` | string | Electoral constituency |
| `is_opposition` | bool | Opposition party member |
| **Hedge Features** | | |
| `has_hedge` | bool | Contains any hedge term |
| `hedge_count` | int | Number of hedge terms |
| `hedge_density` | float | Hedges per word |
| `approximator_count` | int | "about", "around", "roughly" |
| `epistemic_adverb_count` | int | "probably", "possibly", "perhaps" |
| `modal_epistemic_count` | int | "may", "might", "could" |
| `quantity_hedge_count` | int | "some", "several", "many" |
| `tentative_count` | int | "seems", "appears", "suggests" |
| `degree_hedge_count` | int | "somewhat", "fairly", "rather" |
| **Vagueness Measures** | | |
| `lexical_semantic_dispersion` | float | Range of plausible interpretations (0-1) |
| `numerical_semantic_dispersion` | float | Range of numerical interpretations (0-1) |
| **Electoral Context** | | |
| `days_to_election` | int | Days until next general election |
| `pre_election_period` | bool | Within 12 months of election |
| `constituency_margin` | float | Previous election vote margin |
| `constituency_competitive` | bool | Margin < 15% |

## MP Types

| Type | N Claims | Description |
|------|----------|-------------|
| Elected | 334,556 | Elected MPs representing constituencies |
| NCMP | 12,144 | Non-Constituency MPs (opposition "best losers") |
| NMP | 9,056 | Nominated MPs (appointed, no electoral pressure) |

## Coverage

- **Period**: November 2006 - May 2025
- **Parliaments**: 11th, 12th, 13th, 14th, 15th
- **Elections covered**: 2006, 2011, 2015, 2020
- **Unique MPs**: 268

## Methodology

### Claim Extraction
Claims were extracted from Hansard transcripts using GPT-4o-mini with a structured prompt designed to identify discrete factual statements.

### Hedge Detection
A hybrid approach combining:
1. Lexical pattern matching for 10+ hedge categories
2. Machine learning verification using fine-tuned classifiers

### Semantic Dispersion
Vagueness is measured as the diversity of plausible interpretations:
1. Generate multiple interpretations per hedged claim (GPT-4o-mini)
2. Embed interpretations using `all-mpnet-base-v2` (768-dim)
3. Compute mean pairwise cosine distance

Higher dispersion = more vague claim (wider range of possible meanings).

## Citation

If you use this dataset, please cite:

```bibtex
@misc{singapore-parliament-speeches,
  author = {Chee, Timothy},
  title = {Singapore Parliament Speeches Dataset},
  year = {2024},
  publisher = {GitHub},
  url = {https://github.com/t1mchee/singapore-parliament-speeches}
}
```

## Related Work

This dataset was created for research on strategic vagueness in political communication, testing predictions from:

> Thaler, M., Sunstein, C., & Gabaix, X. (2024). Numbers tell, words sell: Strategic communication under lying aversion. *Working Paper*.

## License

This dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The underlying Hansard records are public government documents from the [Singapore Parliament website](https://www.parliament.gov.sg/publications/hansard).

## Contact

For questions or issues, please open a GitHub issue or contact [your email].

