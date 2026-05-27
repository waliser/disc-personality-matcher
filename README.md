# DISC-Style Personality Match Finder

Personal exploratory notebook project using personality survey data to find people in the dataset whose trait profiles are closest to a manually defined ideal partner profile.

This is not formal psychometric research, not a validated compatibility model, and not something that should be treated as 100% true. It is a personal prototype for exploring preference matching inside a limited dataset.

## Project goal

The goal of this notebook is to:
- build four trait scores from questionnaire items
- define my own profile and my ideal partner profile
- find the nearest matches in the dataset using KNN
- visualize how close the available matches are to the ideal

This notebook is closer to a profile matcher or recommender than a classifier.

## Method

The notebook follows this workflow:
- load the dataset
- filter to female respondents (the target population for the match search)
- reverse-score selected items
- sum item responses into four trait dimensions (Assertiveness, Social Confidence, Adventurousness, Dominance)
- define my own profile using percentiles
- define an ideal partner profile manually
- standardize the trait space
- use KNN with automatic K selection via KneeLocator to retrieve the nearest matches
- visualize the comparison with a radar chart and simple age demographics

## Important caveat

The output depends directly on the ideal profile I choose. That means the matches are only meaningful relative to my own manually defined preferences and this dataset's structure. They are not proof of real-world compatibility.

## What this project is

- A personal exploratory data project
- A simple preference-matching prototype
- A notebook for testing KNN-style nearest-neighbor matching on personality traits

## What this project is not

- Formal psychometric research
- A scientifically validated dating or compatibility system
- A classifier in the strict machine learning sense
- Proof that the suggested matches would work in real life
- Something that should be treated as 100% true

## Limitations

- The ideal profile is manually chosen.
- KNN closeness in trait space does not equal real compatibility.
- The dataset is limited and may not generalize well.
- The method gives useful approximations, not validated conclusions.
- No real-world follow-up was done to verify outcomes.
- The notebook is best understood as a personal matching experiment.

## Dataset

**Source:** [openpsychometrics.org BIG5 dataset](http://openpsychometrics.org/_rawdata/BIG5.zip)

Download the zip, extract it, and place the data file in the same directory as the notebook renamed to `data.csv`. The notebook expects this exact filename and path.

The dataset uses a custom DISC-style item structure (AS, SC, AD, DO prefixes), not the standard Big Five scoring, but originates from that collection.

## Requirements

```
pandas
numpy
scikit-learn
plotly
kneed
seaborn
```

Install with:

```bash
pip install pandas numpy scikit-learn plotly kneed seaborn
```

`kneed` is also installed inline inside the notebook if missing, for Colab convenience.

## Files

- `DISC_classifier_clean.ipynb` — main notebook
- `DATA_SOURCE` — dataset download link
