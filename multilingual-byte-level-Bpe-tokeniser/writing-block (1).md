# Multilingual Byte-Level BPE Tokenizer for African Languages

## 1. Project Description

This project focuses on building a multilingual tokenizer for English, French, Hausa, Swahili, Yoruba and Amharic.

It was developed for the AI Research Foundations Multilingual Tokenization Challenge, where the objective is to build a tokenizer with a vocabulary limited to 10,000 tokens while minimising token fertility on the four scored African languages.


Instead of relying on a pretrained tokenizer, this project implements a Byte-Level Byte Pair Encoding (BPE) tokenizer from scratch using the Hugging Face Tokenizers library.

A major part of the work involves understanding the training data and addressing multilingual noise before training. This includes handling mixed-language text, language-specific writing systems and diacritics.

### What this project covers

- Multilingual corpus exploration and profiling.
- Identifying language contamination and noisy training examples.
- Designing language-specific text filtering rules.
- Unicode normalization using NFC.
- Byte-Level pre-tokenization and decoding.
- Training a BPE tokenizer under a fixed vocabulary budget.
- Evaluating tokenizer performance across multiple languages.

### Skills and competencies developed

This project provides practical experience in:

- Natural Language Processing (NLP).
- Subword tokenization algorithms.
- Byte Pair Encoding (BPE).
- Multilingual text preprocessing.
- Unicode representation and normalization.
- Working with low-resource African languages.
- Dataset quality assessment and language-specific filtering.
- Designing evaluation procedures for multilingual tokenizers.
- Understanding the relationship between vocabulary allocation and tokenization efficiency.

## 2. Experimental Environment and Reproducibility

### Dataset

The project uses the public dataset:

`Similoluwa/african-multilingual-tokenizer-challenge`


### Environment and dependencies

The notebook uses Python and the following main libraries:

- `tokenizers==0.22.1` – Tokenizer construction and training.
- `datasets>=4.0,<5` – Dataset loading.
- `pandas` – Data manipulation.
- `matplotlib` – Visualization.

### Repository and dataset access

Challenge repository:

https://github.com/aims-ai-research-foundations/airf-multilingual-tokenizer-challenge

Hugging Face dataset:

https://huggingface.co/datasets/Similoluwa/african-multilingual-tokenizer-challenge

The notebook can download the public dataset directly and retrieve the utility file from the challenge repository when it is not already available locally.


### Reproducing the experiment

1. Install the required dependencies.
2. Load the public training and validation splits.
3. Inspect the distribution of text across languages.
4. Apply the language-specific filtering strategy.
5. Train the Byte-Level BPE tokenizer.
6. Evaluate the tokenizer using the challenge scoring utility.
7. Run the submission checks and export the tokenizer.

## 3. Results and Conclusions

### Validation performance

The trained tokenizer achieved the following validation result:

**Overall challenge score: 1.9277**

Vocabulary size: 10,000 tokens.

| Language | Tokens per word | Unknown-token rate | Score |
|---|---:|---:|---:|
| English | 1.984 | 0.0000 | 1.984 |
| French | 2.070 | 0.0000 | 2.070 |
| Hausa | 1.637 | 0.0000 | 1.637 |
| Swahili | 1.839 | 0.0000 | 1.839 |
| Yoruba | 1.849 | 0.0000 | 1.849 |
| Amharic | 2.386 | 0.0000 | 2.386 |


The tokenizer achieved a zero unknown-token rate across all six languages. This is an important result because unknown tokens receive a substantial penalty in the challenge evaluation.


Amharic has the highest fertility among the four scored languages, at 2.386 tokens per word. Hausa has the lowest, at 1.637.

This suggests that the same vocabulary budget does not provide identical tokenization efficiency across languages.


### Conclusion

This project demonstrates how tokenizer design involves more than selecting a subword algorithm. Corpus quality, Unicode handling, language-specific characteristics and vocabulary allocation all influence the final result.

The experiment produced a 10,000-token Byte-Level BPE tokenizer with zero unknown-token occurrences on the reported validation evaluation and an overall challenge score of 1.9277.

One of the main lessons from this work is that multilingual tokenization requires careful attention to the linguistic properties of each language, particularly when working with low-resource languages that do not receive equal representation in conventional NLP systems.

The project provided hands-on experience with tokenizer training and evaluation, while highlighting the challenges of building multilingual NLP infrastructure for African languages.