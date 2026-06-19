# Data: UCI Adult Dataset

The dataset files are **not included** in this repository. Download them
manually using the instructions below.

## Source

UCI Machine Learning Repository: Adult Data Set
https://archive.ics.uci.edu/ml/datasets/adult

## Files to download

You need two files:

| File | Role | Approx. size |
|---|---|---|
| `adult.data` | training set | 3.8 MB (32,561 rows) |
| `adult.test` | test set | 1.9 MB (16,281 rows) |

## How to download

Download both files from the UCI repository data folder:

```
https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.data
https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.test
```

With `curl`:

```bash
curl -o adult.data https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.data
curl -o adult.test https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.test
```

Place both files in the directory where you run the notebooks (the repository
root works fine).

## Format

Both files are CSV with no header row. Fields are comma-separated and the
categorical values contain leading spaces (e.g. ` State-gov`). The 15 columns,
in order, are:

```
age, workclass, fnlwgt, education, education-num, marital-status,
occupation, relationship, race, sex, capital-gain, capital-loss,
hours-per-week, native-country, income
```

The target column `income` is `<=50K` or `>50K` in the training file, and
`<=50K.` or `>50K.` (with a trailing period) in the test file. The test file
also begins with a non-data header row (`|1x3 Cross validator`). The notebooks
handle whitespace stripping and the header row during preprocessing.

Missing values are encoded as `?` in `workclass`, `occupation`, and
`native-country`.

## How the notebooks use these files

1. `notebooks/02_sklearn_baseline.ipynb` reads `adult.data` and `adult.test`
   directly with pandas, assigns the column names above, strips whitespace,
   removes the test header row, drops the single `Holand-Netherlands` training
   row, and writes the cleaned, headerless `train.csv` and `test.csv`.
2. `notebooks/01_spark_pipeline.ipynb` reads those cleaned `train.csv` and
   `test.csv` files with an explicit Spark schema.

So run the scikit-learn notebook first, or produce equivalent headerless,
whitespace-stripped CSVs yourself.
