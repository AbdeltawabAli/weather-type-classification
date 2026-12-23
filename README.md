# Weather Type Classification

Tabular ML comparison for assigning weather-type labels to observations.

## How it works

1. Explore the weather features, then encode and scale the fields used by the notebook.
2. Create a train/test split and fit decision tree, random forest, nearest-neighbor, logistic regression, and naive Bayes models.
3. Review classification reports and confusion matrices against the table's labels.

## Run locally

**Stack:** Python, Jupyter Notebook, numpy, pandas, matplotlib, seaborn, scikit-learn.

1. Open a local copy of the repository in a terminal.
2. Supply an authorized `weather_classification_data.csv` and change the Kaggle input path to your local copy.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install notebook numpy pandas matplotlib seaborn scikit-learn
   jupyter notebook weather-type-classification.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`weather-type-classification.ipynb`](weather-type-classification.ipynb): Project notebook.

## Scope

No data or performance results are bundled. It is a label-classification exercise, not a future weather forecast.

## Source

Public Kaggle notebooks by Abdeltawab Ali, licensed under Apache-2.0:

- https://www.kaggle.com/code/abdeltawabali/weather-type-classification

Code cells match the public notebook views. Saved outputs, environment metadata, datasets and model files are not included. Text cells were reconstructed from their public rendering where applicable.
