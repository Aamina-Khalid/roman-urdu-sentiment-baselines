# Roman Urdu Sentiment Baselines

## Research question
Do sentiment classifiers trained on generic Roman Urdu social media data generalize to academic/student-domain text?

## Dataset
Roman Urdu NLP Sentiment Corpus (TODO: add source link). The data is not included in this repo. After cleaning: 126,630 rows (NaNs, blank messages, and messages with contradictory labels removed).

## Method
- Text cleaning: lowercase, punctuation removed, extra spaces removed
- Split: 80/20 by unique cleaned message (100,946 unique messages), so duplicate messages never appear in both train and test
- Features: TF-IDF, 5,000 features
- Models: Logistic Regression, Multinomial Naive Bayes (scikit-learn)
- Metric: macro F1

## Results
| Model | Macro F1 |
|---|---|
| Logistic Regression | 0.75 |
| Naive Bayes | 0.70 |

OOV rate: 21.99% of unique test words fall outside the 5,000-feature TF-IDF vocabulary.

## Error analysis
- Neutral acts as an ambiguous middle class. Its errors lean toward Negative more than Positive, in both models.
- My first hypothesis was that academic vocabulary caused confusion. The analysis did not support it.
- The main drivers of misclassification were negation words and short, fragmentary sentences.

## Status
Closed at Phase 2. Student-domain data collection was planned but not started. These are preliminary baseline results only. They do not test the generalization question.

## Limitations
- No student-domain test set was collected, so the research question is unanswered.
- OOV is measured against the 5,000-feature vocabulary, not the full training vocabulary.
- Only two baseline models and one dataset were used.
