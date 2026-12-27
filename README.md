# IMDB Sentiment Analysis with DistilBERT

Movie review sentiment analysis comparing DistilBERT with logistic regression.

## What it covers

- Review cleaning and exploration
- DistilBERT sentiment classification
- Logistic Regression baseline
- Accuracy, F1 and confusion matrix comparison

## Files

- `imdb_sentiment_llm.ipynb`: the notebook, with its saved outputs
- `requirements.txt`: Python packages it uses

## Data

IMDB `train.csv` and `test.csv`, read from Google Drive.

No dataset files are included in this repository.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook imdb_sentiment_llm.ipynb
```

This notebook was written for Google Colab. To run it elsewhere, replace the Google Drive or upload cells and update the file paths.

## License

Released under the [Apache License 2.0](LICENSE). Datasets and other third-party material keep their own licenses.
