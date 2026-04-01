<p align="center">
  <img src="2.png" width="600">
</p>

# BERTimbau Attention Analysis — Experiment Notebooks

Attention-based syntactic analysis of Brazilian Portuguese using BERTimbau
and UD Portuguese treebanks.

## Multi-Corpus Design

**All notebooks automatically discover and process every `.conllu` file**
in the data directory (`CONLLU_DIR` in `shared_config.py`). Results are
generated per corpus and then compared cross-corpus with statistical
summaries and visualisations.

## Repository Structure

```
shared_config.py                              # Constants, patterns, discovery, utilities
01_tokenizer_comparison.ipynb                 # RQ1: BertTokenizer vs BertTokenizerFast
02_grammatical_pattern_classification.ipynb   # Pattern extraction from UD treebanks
03_attention_extraction_pipeline.ipynb        # Core attention extraction → CSVs
04_RQ2_attention_distribution.ipynb           # RQ2: attention distribution analysis
05_RQ3_head_specialization.ipynb              # RQ3: head specialization + cross-corpus
06_control_comparison.ipynb                   # Control: syntactic vs distance-matched
07_tokenizer_alignment_verification.ipynb     # Alignment agreement verification
```

## Execution Order

Run notebooks **sequentially** (01 → 07).

- **03** produces the main CSVs used by **04** and **05**.
- **06** runs its own extraction (with control pairs).
- **07** is independent (verification).

### Adding a new corpus

Simply place the `.conllu` file in `CONLLU_DIR` and re-run. No code
changes are needed — `discover_corpora()` will find it automatically.

### Key outputs

Each notebook produces per-corpus CSVs **and** combined `*_all.csv`
files with a `Corpus` column. Cross-corpus comparisons include:

| Notebook | Cross-corpus output |
|---|---|
| 01 | Fragmentation rate, reconstruction accuracy side-by-side |
| 02 | Pattern distribution (absolute + proportional) |
| 04 | Top-5 layer–head overlap, mean attention comparison, 3D scatter |
| 05 | Peak head agreement, ANOVA, Pearson correlation matrix |
| 06 | Effect size comparison, significance heatmaps per corpus |
| 07 | Agreement rate bar chart, input_ids verification |

## Shared Configuration (`shared_config.py`)

| Item | Description |
|---|---|
| `MODEL_NAME` | `neuralmind/bert-base-portuguese-cased` |
| `CONLLU_DIR` | Directory to scan for `.conllu` files |
| `GRAMMATICAL_PATTERNS` | 8 pattern definitions (UD deprel rules) |
| `discover_corpora()` | Auto-find all `.conllu` files |
| `load_conllu_tokens()` | Parse CoNLL-U → dict |
| `merge_subtokens()` | Merge BERT `##` subtokens |
| `load_model()` | Load tokenizer + model |
| `corpus_color_map()` | Consistent colours across plots |

## Grammatical Patterns

| # | Pattern | UD deprel(s) |
|---|---|---|
| 1 | Ditransitive verb | obj + iobj on same VERB |
| 2 | Direct transitive verb | obj → VERB |
| 3 | Indirect/oblique complement | iobj → VERB |
| 4 | Subordinate clause | csubj, ccomp, advcl, xcomp, acl:relcl, mark |
| 5 | Passive voice | aux:pass, nsubj:pass |
| 6 | Copular predication | cop |
| 7 | Reflexive pronoun | expl* |
| 8 | Adverbial adjunct | advmod + ADV |

## Requirements

```
torch
transformers
conllu
pandas
numpy
matplotlib
seaborn
plotly
scipy
tqdm
kaleido
```
