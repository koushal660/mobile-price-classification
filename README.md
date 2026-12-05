# Mobile Price Classification

A supervised machine-learning project that predicts one of four mobile phone price categories from hardware specifications.

## Models
- Decision Tree Classifier
- K-Nearest Neighbors (KNN)

## Dataset
`data/Mobile.csv` contains 2,000 records and 21 columns, including the target column `price_range`.

The target categories are:
- Low cost
- Medium cost
- High cost
- Very High cost

## Workflow
1. Load and inspect the dataset.
2. Clean numeric measurements that include units.
3. Encode Yes/No features and normalize target labels.
4. Split the data into training and test sets using stratification.
5. Train a Decision Tree model.
6. Train a KNN model with feature scaling inside a Scikit-learn pipeline.
7. Compare accuracy, classification reports, and confusion matrices.

## Requirements
- Python 3.9+
- pandas
- numpy
- matplotlib
- scikit-learn
- jupyter

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the notebook

From the repository root:

```bash
jupyter notebook Mobile_Price_Classification.ipynb
```

The notebook reads the dataset from `data/Mobile.csv`.

## Reproducibility
The train/test split uses `random_state=42` and stratification. The Decision Tree also uses `random_state=42`. KNN scaling is fitted only on training data through a Scikit-learn pipeline.

## Limitations
This is an academic classification exercise using the included dataset. Test-set results do not guarantee performance on other datasets or real-world mobile prices. The project is not a production pricing system.
