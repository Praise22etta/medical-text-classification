# Medical abstract classification

MSc Data Science coursework, Robert Gordon University (2026). A natural language processing pipeline that sorts medical abstracts into five condition categories, so a publisher (fictional, from the brief) can send each submission to the right department.

## Objectives met
- **Analysed the client's need** and chose supervised text classification.
- **Built the pipeline:** text cleaning, two TF-IDF representations and four classifiers, with tuning.
- **Evaluated it** on 2,888 unseen abstracts.
- **Made the business case:** automate routine routing and keep human review for unclear cases.

## Results
The tuned Linear SVM reached **0.574 accuracy and 0.560 macro F1** on the test set. Always guessing the largest category would give 0.333 accuracy.

## Data
[Medical-Abstracts-TC-Corpus](https://github.com/sebischair/Medical-Abstracts-TC-Corpus) by Schopf, Braun and Matthes: 11,550 training and 2,888 test abstracts. The data is not copied here.

## Run it
Put `medical_tc_train.csv`, `medical_tc_test.csv` and `medical_tc_labels.csv` from the dataset repository into a `data/` folder, then:

```bash
pip install -r requirements.txt
jupyter notebook medical_text_classification.ipynb
```
