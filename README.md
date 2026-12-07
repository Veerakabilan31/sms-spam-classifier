# SMS Spam Classifier

Classifies SMS messages as spam or ham using Bag of Words and Naive Bayes.

## Approach
- Dataset: 5,572 SMS messages (13.4% spam)
- Text converted to numbers with CountVectorizer (7,668 unique words)
- Stratified 80/20 train-test split
- Model: Multinomial Naive Bayes

## Results
| Metric | Score |
|---|---|
| Accuracy | 98.7% |
| Spam precision | 0.99 |
| Spam recall | 0.92 |
| Baseline (always "ham") | 86.6% |

## Confusion matrix
![Confusion matrix](confusion_matrix.png)
Confusion matrix: 137 spam caught, 12 missed, 2 good messages wrongly flagged.

## Error analysis
- Missed spam looked like casual chat ("Hi babe its Jordan...") with no typical spam words
- Bag of Words counts words but cannot understand meaning or context


## Key lessons
- Accuracy alone is misleading on imbalanced data, so I compared against a baseline
- Precision and recall show different kinds of mistakes

## Limitations
- Bag of Words ignores word order and meaning
- Small, older SMS dataset

## Tools
Python, Pandas, scikit-learn
