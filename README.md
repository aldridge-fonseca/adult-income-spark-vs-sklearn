# Adult Income Prediction: PySpark MLlib vs. scikit-learn

A side-by-side comparison of two ways to build a logistic regression classifier
on the UCI Adult dataset, predicting whether someone earns more than $50K per
year. One pipeline uses PySpark MLlib (`StringIndexer`, `OneHotEncoder`,
`VectorAssembler`, `LogisticRegression`); the other uses pandas and scikit-learn
(`pd.get_dummies`, `MinMaxScaler`, `LogisticRegression`).

## Results at a glance

| Approach | Test accuracy | Notes |
|---|---|---|
| scikit-learn | 19.2% | Broken by a label-formatting bug (see report) |
| PySpark | not computed | 10-row preview: 8/10 correct |
| Majority-class baseline | ~76.4% | Always predict `<=50K` |

The scikit-learn accuracy is the actual value from the notebook output
(`0.19206436951047232`). It is far below the majority-class baseline because the
test file's income labels carry a trailing period (`<=50K.` vs `<=50K`) that the
manual label mapping does not account for, so every test label is mis-encoded.
The Spark pipeline avoids this because `StringIndexer` indexes labels by
frequency rather than by exact string match. The full analysis is in
[`report/report.pdf`](report/report.pdf).

![sklearn accuracy](figures/sklearn_accuracy.png)

## Dataset

The UCI Adult dataset from the 1994 US Census. 32,561 training records and
16,281 test records, 14 input features plus a binary income label. Classes are
imbalanced (~76% `<=50K`, ~24% `>50K`).

![Class distribution](figures/class_distribution.png)

The data files are not included in this repository. See
[`data/README.md`](data/README.md) for the source and download instructions.

## Tech stack

- PySpark (MLlib pipelines: `StringIndexer`, `OneHotEncoder`, `VectorAssembler`,
  `LogisticRegression`)
- pandas
- scikit-learn (`MinMaxScaler`, `LogisticRegression`, `accuracy_score`)
- matplotlib (figures)

## Repository structure

```
adult-income-spark-vs-sklearn/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── data/
│   └── README.md
├── figures/
│   ├── class_distribution.png
│   ├── sklearn_accuracy.png
│   └── spark_pipeline.png
├── notebooks/
│   ├── 01_spark_pipeline.ipynb
│   └── 02_sklearn_baseline.ipynb
└── report/
    └── report.pdf
```

## Getting started

### 1. Clone

```bash
git clone <repo-url>
cd adult-income-spark-vs-sklearn
```

### 2. Download the data

Fetch `adult.data` and `adult.test` from the UCI repository and place them in
the folder where you will run the notebooks. Instructions and exact URLs are in
[`data/README.md`](data/README.md).

### 3. Set up an environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

PySpark requires Java 8 or 11 installed and `JAVA_HOME` set.

### 4. Run the notebooks

Start Jupyter from the repository root (or wherever the data files live):

```bash
jupyter notebook
```

Run `notebooks/02_sklearn_baseline.ipynb` first. It reads `adult.data` and
`adult.test`, cleans them, and writes the headerless `train.csv` and `test.csv`
that the Spark notebook consumes. Then run `notebooks/01_spark_pipeline.ipynb`.

## Usage notes

- The scikit-learn notebook writes `train.csv` and `test.csv` to its working
  directory. The Spark notebook reads those same files, so run the sklearn
  notebook first (or produce equivalent headerless, whitespace-stripped CSVs).
- The scikit-learn test accuracy (19.2%) reflects a real preprocessing bug and
  is intentionally left in place. See the report for the explanation and the
  one-line fix.

## Report

The full write-up, including methodology, results, and the comparison between
the two pipelines, is in [`report/report.pdf`](report/report.pdf).

## License

MIT. See [`LICENSE`](LICENSE).
