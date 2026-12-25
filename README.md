# Phishing URL Detection with Python

This project uses logistic regression to predict whether a URL is phishing
or legitimate from three features: URL length, domain length, and whether
the host is an IP address.

## Dataset

The project uses the PhiUSIIL Phishing URL dataset by Arvind Prasad and
Shalini Chandra, available from the UCI Machine Learning Repository.
The dataset encodes phishing as `0` and legitimate as `1`.

[Download the dataset from UCI](https://archive.ics.uci.edu/dataset/967/phiusiil%2Bphishing%2Burl%2Bwebsite%2Bdataset)

## How to run

Extract `PhiUSIIL_Phishing_URL_Dataset.csv` beside
`01_phishing_url_detection.ipynb`. Open the notebook in Jupyter and run
the cells from top to bottom. The notebook uses pandas and scikit-learn.

Install the required packages by running this command in a terminal
from the project folder.

```bash
python -m pip install -r requirements.txt
```

## Evaluation

URLs with the same `Domain` value were kept in the same split. The
logistic regression model and the always-legitimate baseline were
evaluated on the same 46,721 test URLs.

| Metric | Logistic regression | Always-legitimate baseline |
|---|---:|---:|
| Accuracy | 77.80% | 57.63% |
| Phishing recall | 53.16% | 0.00% |
| Phishing precision | 90.56% | Undefined |

The model caught 10,525 phishing URLs, missed 9,273, and raised 1,097
false alarms. Baseline precision is undefined because it flagged zero URLs.

## Limitations

This is an initial experiment using three URL features and one held-out
split from a single dataset. The results describe performance on that
test set. The number of missed phishing URLs is a major limitation.
