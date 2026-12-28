# Python Assignments

Notebooks from my MSc Business Analytics at the University of Galway, covering Python basics, data analysis, visualisation, PySpark and machine learning.

This is a learning repository. It mixes my own practice with class exercises and course examples (see [Credits](#credits)).

## Start here

| Notebook | What it does |
|---|---|
| [stock_price_change_prediction](stock_price_change_prediction.ipynb) | Predicts whether BlackBerry (BB) shares close up or down, using the previous day's prices and volume with a Random Forest classifier. Tests on the most recent 100 trading days and measures precision. |
| [MLlib_pyspark_housing](MLlib_pyspark_housing.ipynb) | Predicts house prices with linear regression in Spark MLlib, including encoding categorical features and evaluating with R², MAE and MSE. |
| [pyspark_flights_sql](pyspark_flights_sql.ipynb) | Answers the same questions about 2012 flight data in Spark SQL and the DataFrame API, then compares the execution plans. Class notebook by Umair ul Hassan. |

## All notebooks

### Python basics

| Notebook | Topic |
|---|---|
| [interest](interest.ipynb) | Compound interest calculation with user input |
| [jobs](jobs.ipynb) | Filtering a list of jobs by salary with lists, dictionaries and functions |
| [movie_text](movie_text.ipynb) | Fetching text from the Wikipedia API and extracting dollar amounts with regular expressions |

### Data analysis and visualisation

| Notebook | Topic |
|---|---|
| [Pandas_3](Pandas_3.ipynb) | Indexing, slicing and masking pandas Series and DataFrames |
| [data_gov_ie](data_gov_ie.ipynb) | Exploring Irish homelessness figures for December 2023 |
| [stocks_summary](stocks_summary.ipynb) | Summary statistics and plots for three months of share prices |
| [Matplot](Matplot.ipynb) | Line, scatter and pie charts in Matplotlib |
| [Seaborn](Seaborn.ipynb) | Relationship, distribution and categorical plots in Seaborn |

### PySpark

| Notebook | Topic |
|---|---|
| [pyspark_setup](pyspark_setup.ipynb) | Installing and testing PySpark |
| [pyspark_basics](pyspark_basics.ipynb) | Creating and filtering a first Spark DataFrame |
| [pyspark_flights](pyspark_flights.ipynb) | Loading, sorting and inspecting flight data |
| [pyspark_flights_sql](pyspark_flights_sql.ipynb) | Spark SQL and DataFrame queries side by side |
| [flights_expressions](flights_expressions.ipynb) | Column expressions, filtering and row operations |
| [pyspark_etf_summary](pyspark_etf_summary.ipynb) | Converting market data between pandas and Spark |

### Machine learning

| Notebook | Topic |
|---|---|
| [stock_price_change_prediction](stock_price_change_prediction.ipynb) | Random Forest classification with scikit-learn |
| [MLlib_Pyspark](MLlib_Pyspark.ipynb) | Linear regression on house prices using floor area |
| [MLlib_pyspark_housing](MLlib_pyspark_housing.ipynb) | Linear regression on house prices using several features |

## Running the notebooks

1. Create an environment with Python 3.11. The PySpark setup notebook specifies Python 3.9 to 3.11.
2. Install the packages:

   ```
   conda install openjdk pyspark
   pip install notebook pandas numpy matplotlib seaborn scikit-learn yfinance requests findspark plotly pyarrow
   ```

3. For the two housing notebooks, download `Housing.csv` from the [Housing Prices Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) and save it in the main folder. It isn't included here.
4. Start Jupyter from the main folder, so the notebooks can find their data files.

The stock notebooks download live data, so results will change over time.

## Data

| File | Description |
|---|---|
| [2012-summary.csv](2012-summary.csv) | Flight counts between countries in 2012 |
| [homelessness-report-december-2023.csv](homelessness-report-december-2023.csv) | Homelessness figures by region, from [data.gov.ie](https://data.gov.ie/dataset/homelessness-report-december-2023) |

## Credits

These class notebooks are by Umair ul Hassan. I ran them as part of the course:

- `data_gov_ie`
- `pyspark_setup`
- `pyspark_etf_summary`
- `pyspark_flights`
- `pyspark_flights_sql`
- `flights_expressions`

`stock_price_change_prediction` is my adaptation of Dataquest's [stock price prediction tutorial](https://www.dataquest.io/blog/portfolio-project-predicting-stock-prices-using-pandas-and-scikit-learn/), using BlackBerry instead of Microsoft.

I wrote the other notebooks for practice and class exercises.
