# SCFT-Dict: Sense-level Chengyu Dictionary with Frequency and Transparency

A Sense-level Chengyu dictionary with **Frequency** and **Transparency** annotations, designed to support behavioral diagnostics of Chengyu understanding in Large Language Models (LLMs).

## Overview

| Metric | Value |
|--------|-------|
| Total Chengyu Entries | 26,558 |
| Total Senses | 39,185 |
| Entries with Synonyms | 19,412 |
| Entries with Antonyms | 6,058 |

## Data Fields

Each entry in `SCFT-Dict.json` contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `ID` | string | Unique identifier for each Chengyu |
| `Idiom` | string | The Chengyu (Chinese idiom) text |
| `Frequency` | int | Corpus frequency from the BCC corpus |
| `Pragmatic_transparency` | list[int] | Pragmatic transparency ratings (1-5) for each sense |
| `Semantic_transparency` | list[int] | Semantic transparency ratings (1-5) for each sense |

> **Note:** Due to licensing restrictions, only ID, Idiom, Frequency, Pragmatic Transparency (1-5), and Semantic Transparency (1-5) are provided. Explanations, example sentences, synonyms, and antonyms are not included.

## Annotation Details

### Semantic Transparency

The semantic transparency of a Chengyu is based on the **semantic similarity** between its literal meaning and its holistic figurative meaning.

### Pragmatic Transparency

The actual pragmatic meaning of a Chengyu in a sentence can be characterized by the semantic difference between the full sentence containing the Chengyu and a control sentence in which the Chengyu is replaced with a placeholder. In dense vector space, we use the **difference vector** as an embedding-derived proxy of pragmatic transparency.

## Data Sources

- **Base Data:** Xinhua Dictionary of Chengyu (《新华成语词典》) and Zhonghua Dictionary of Chengyu (《中华成语词典》)
- **Frequency:** BCC Corpus (BCC 语料库)

## Citation

If you use this dictionary in your research, please cite:

Gongbo Tang, Ying Yuan, Wenjiang Luo. Behavioral Diagnostics of Chengyu Understanding in LLMs: Frequency, Transparency, and Contextual Shifts[J]. *Data Intelligence*, Advance online publication. DOI: 10.3724/2096-7004.di.2026.0600.

```bibtex
@article{chengyu2026,
  author = "Gongbo Tang,Ying Yuan,Wenjiang Luo",
  title = "Behavioral Diagnostics of Chengyu Understanding in LLMs: Frequency, Transparency, and Contextual Shifts",
  journal = "Data Intelligence",
  pages = "-",
  url = "https://www.sciengine.com/doi/10.3724/2096-7004.di.2026.0600",
  doi = "https://doi.org/10.3724/2096-7004.di.2026.0600"
}
```
