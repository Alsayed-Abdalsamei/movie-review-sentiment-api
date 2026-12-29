# 🎬 Movie Review Sentiment API

A Flask API and web page that classify English text as **positive** or **negative**, trained on IMDB movie reviews.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST%20API-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-text%20processing-154F5B)

![A sentence classified as positive](docs/images/positive.png)

## Features

- **Simple web page:** type a sentence and see the result straight away.
- **JSON API:** one endpoint that any app can call, with CORS enabled.
- **Ready to run:** the trained model and vectorizer are included.
- **Negation kept:** "not" and "no" stay in the text, and the model reads phrases of up to three words.

![A sentence classified as negative](docs/images/negative.png)

## Getting started

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Language data, needed once
python -c "import nltk; [nltk.download(p) for p in ('punkt', 'punkt_tab', 'stopwords', 'wordnet')]"

python app.py
```

Then open <http://127.0.0.1:5000>.

## API

`POST /predict`

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "I absolutely love this product, it exceeded my expectations."}'
```

```json
{"sentiment": "positive"}
```

More sentences to try are in [`sent.txt`](sent.txt).

## Results

The notebook samples 10,000 reviews from the [IMDB 50K dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) and tests on 2,000 of them.

| Model | TF-IDF accuracy | TF-IDF F1 | N-gram accuracy | N-gram F1 |
|---|---:|---:|---:|---:|
| **Logistic Regression** | **86.1%** | **86.5%** | 84.4% | 84.6% |
| Naive Bayes | 84.7% | 84.9% | 83.8% | 83.9% |
| Linear SVM | 84.6% | 84.9% | 82.3% | 82.3% |

> The model shipped in this repository is the **n-gram Logistic Regression** (84.4% in the notebook). TF-IDF scored slightly higher and is the notebook's recommended choice.

| TF-IDF vs n-grams | Confusion matrix of the n-gram model |
|---|---|
| ![Score comparison](docs/images/tfidf-vs-ngram.png) | ![Confusion matrix](docs/images/confusion-matrix-ngram.png) |

## How it works

```text
text → clean (HTML, links, symbols) → tokenize → remove stop words → lemmatize → 1–3 word n-grams → Logistic Regression
```

## Project structure

```text
├── app.py                       # Flask app and /predict endpoint
├── model.pkl                    # Trained Logistic Regression
├── vectorizer.pkl               # N-gram vectorizer (5,000 features)
├── NLP_project_updated.ipynb    # Analysis and training
├── templates/index.html         # Web page
├── sent.txt                     # Example sentences
├── docs/images/                 # README images
└── requirements.txt
```

## Limitations

- It was trained on movie reviews, so other topics can be misread. For example, "I'm really happy with the results." comes back as negative.
- There are only two classes, with no neutral result or confidence score.
- The notebook prepares text with spaCy while the app uses NLTK, so accuracy in the app may differ from the table.
