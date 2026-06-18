# Project Report: Distributional Semantics for Character Similarity

## Objective

This project builds vector representations of character dialogue and evaluates whether held-out character documents can be matched to the correct training character documents using cosine similarity.

The core evaluation metric is **mean rank**. A lower mean rank indicates that the correct training character document is ranked closer to the corresponding held-out character document.

## Pre-processing

The preprocessing pipeline was designed to reduce textual noise and standardise the dialogue before feature extraction. The main steps were:

1. **Lowercasing** to standardise tokens.
2. **NLTK tokenisation** instead of simple whitespace splitting.
3. **Punctuation removal** to reduce noisy features.
4. **Stop-word removal** using NLTK stop words.
5. **Lemmatisation** using WordNet to reduce words to their base forms.

The best preprocessing configuration used all five steps and achieved a validation mean rank of approximately **1.38**.

## Feature Extraction

The feature-extraction pipeline converted each character document into a feature dictionary and then into a sparse document matrix.

The strongest configuration used:

- unigrams
- bigrams
- TF-IDF weighting
- no POS-tag features

POS tags were tested but did not improve performance. They appeared to introduce additional sparsity without providing enough discriminative information between characters.

The best feature-extraction configuration achieved a validation mean rank of approximately **1.375**.

## Scene Context Experiment

Scene context was tested by adding lines from other characters in the same scene to the target character's document.

This did not improve performance. The additional dialogue introduced noise because contextual lines often contained words from other characters rather than features that uniquely represented the target character.

The final configuration therefore excluded scene context.

## Similarity Analysis

The similarity matrix was used to identify closest and furthest character matches.

Notable findings included:

- The closest overall pair was **Other** and **Stacey**, suggesting that generic or widely shared dialogue can make two document vectors appear similar.
- The furthest overall pair was **Clare** and **Jane**, suggesting that their vocabulary and dialogue themes were more distinct.
- Jane appeared frequently in similarity comparisons, possibly because her dialogue contained a high number of words and therefore shared more features with other characters.

## Final Test Result

Using the final selected configuration, the system achieved:

| Metric | Result |
|---|---:|
| Mean rank | 2.375 |
| Mean cosine similarity | 0.7644 |
| Correct matches | 10 / 16 |
| Accuracy | 0.625 |

## Conclusion

The project shows that distributional semantics can capture meaningful character-level differences in dialogue. TF-IDF with unigram and bigram features provided the strongest overall representation, while context and POS tags were less effective for this dataset.

The most useful improvements came from careful preprocessing, feature engineering, and systematic parameter search rather than simply adding more features.
