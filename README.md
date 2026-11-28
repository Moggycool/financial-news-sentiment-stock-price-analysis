# Predicting Stock Price Movements with Financial News Sentiment


## Project Overview

This project investigates the relationship between financial news
sentiment and stock-market movements. Using the **Financial News and
Stock Price Integration Dataset (FNSPID)**, the analysis explores how
the tone of financial headlines relates to stock returns, price
behavior, and technical indicators.

The project is framed around the business needs of **Nova Financial
Solutions** and is designed to demonstrate practical skills in data
engineering, financial analytics, natural language processing (NLP),
statistical analysis, and machine learning.

The central idea is to transform unstructured financial headlines into
measurable sentiment signals, align those signals with stock-market
data, and evaluate whether they provide useful information for
understanding or forecasting subsequent price movements.

## Business Objective

Nova Financial Solutions aims to improve its predictive analytics
capabilities, forecasting accuracy, and operational efficiency through
advanced financial data analysis.

As a Data Analyst, the objective is to:

-   Analyze the sentiment expressed in financial news headlines.
-   Associate news sentiment with the relevant stock ticker.
-   Align news publication timestamps with corresponding market data.
-   Investigate relationships between sentiment, technical indicators,
    and stock returns.
-   Evaluate whether sentiment signals may contribute to forecasting
    future stock movements.
-   Translate the findings into clear, evidence-based recommendations.

> **Important:** Statistical association does not establish causation,
> and historical relationships do not guarantee future performance. This
> project is for analytical and educational purposes, not personalized
> investment advice.

## Key Research Questions

1.  What sentiment---positive, negative, or neutral---is expressed in
    financial news headlines?
2.  How does headline sentiment vary across stock symbols and over time?
3.  Are positive or negative news signals associated with changes in
    stock returns?
4.  Do relationships differ across stocks, market conditions, or time
    horizons?
5.  How do sentiment signals relate to technical indicators such as
    moving averages, RSI, and MACD?
6.  Does adding news sentiment improve a baseline stock-movement
    prediction model?
7.  What limitations, risks, and potential biases affect the use of
    financial news as a predictive signal?

## Project Objectives

-   Inspect, profile, and prepare the FNSPID financial news dataset.
-   Clean headline text and normalize stock symbols and timestamps.
-   Generate sentiment scores using an appropriate NLP approach.
-   Aggregate news sentiment by stock and time period.
-   Obtain or prepare compatible historical stock-price data.
-   Calculate daily returns and selected technical indicators.
-   Align news and market observations using publication time and
    trading calendars.
-   Conduct exploratory, statistical, and correlation analyses.
-   Build and evaluate suitable baseline predictive models, where
    supported by the available data.
-   Communicate findings, limitations, and actionable recommendations.

## Dataset

### Financial News and Stock Price Integration Dataset (FNSPID)

The project uses the FNSPID dataset, which combines financial news
information with stock-symbol references to support research into the
relationship between news and financial-market behavior.

**Dataset source:** [Download FNSPID from Google
Drive](https://drive.google.com/file/d/1kV1w6iOqdLBCdbeqg1V-3I1kJNKbmz30/view?usp=sharing)

### Dataset fields

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `headline`                          Financial news headline. Headlines
                                      may refer to company performance,
                                      earnings, stock-price targets,
                                      market events, or other financial
                                      developments.

  `url`                               Link to the original news article.

  `publisher`                         Publisher, author, or source
                                      associated with the article.

  `date`                              Article publication timestamp,
                                      including timezone information. The
                                      supplied description identifies
                                      UTC-4.

  `stock`                             Stock ticker symbol associated with
                                      the news item, such as `AAPL` for
                                      Apple Inc.
  -----------------------------------------------------------------------

The supplied dataset description identifies the news publication
timestamp as UTC-4. The actual timestamp values and timezone
representation should be inspected and validated during data
preparation.

### Additional market-price data

The analysis requires historical stock-price observations to calculate
returns and technical indicators. If these fields are not included in
the supplied files, a compatible market-price dataset must be obtained
from a documented source.

Potential market fields include:

-   Open
-   High
-   Low
-   Close
-   Adjusted close
-   Trading volume
-   Trading date

Document the market-data provider, retrieval date, ticker coverage,
currency, frequency, and any licensing or usage restrictions. Ensure
that the selected source is appropriate for the intended analysis.

## Analytical Methodology

### 1. Data Engineering and Preparation

The data preparation stage should establish reliable, reproducible
inputs for analysis.

Activities include:

-   Inspect file formats, file sizes, record counts, and column data
    types.
-   Identify missing headlines, timestamps, publishers, URLs, and stock
    symbols.
-   Detect duplicate news records and investigate repeated headlines.
-   Normalize stock ticker symbols and text fields.
-   Parse publication timestamps and handle timezone conversion
    consistently.
-   Validate timestamp ranges and identify malformed or implausible
    records.
-   Preserve raw data and write cleaned outputs separately.
-   Record cleaning decisions and data-quality limitations.

For large files, consider chunked processing, efficient data types, and
column selection to control memory use.

### 2. Financial News Sentiment Analysis

Analyze the `headline` text to estimate its sentiment.

Possible approaches include:

-   **VADER:** a lexicon and rule-based sentiment analyzer that can
    serve as a lightweight baseline.
-   **FinBERT:** a finance-oriented transformer model designed for
    financial language and sentiment classification.
-   Other suitable NLP models, if justified and documented.

The analysis may produce:

-   Sentiment label: positive, negative, or neutral.
-   Sentiment probabilities or confidence scores, when supported by the
    model.
-   A numeric sentiment score suitable for aggregation and comparison.

Compare model behavior on a sample of headlines where feasible.
Financial headlines can contain domain-specific language, abbreviations,
company names, and context-dependent expressions; generic sentiment
tools may misinterpret them.

### 3. Sentiment Aggregation

Individual news items should be converted into time-aligned features for
each stock.

Potential aggregation features include:

-   Mean sentiment per stock per trading day.
-   Positive, negative, and neutral headline counts.
-   Net sentiment or positive-minus-negative sentiment.
-   Number of news articles published per stock per day.
-   Sentiment dispersion or variability.
-   Lagged sentiment features for subsequent trading sessions.

The aggregation method and time window should be stated clearly. Avoid
allowing news published after a market close to influence a prediction
for a period that has already ended.

### 4. Stock Returns and Technical Indicators

Calculate market measures from historical price data.

Daily simple return:

\[ R_t = `\frac{P_t-P_{t-1}}{P_{t-1}}`{=tex} \]

where (P_t) is the selected price at time (t). State whether the
calculation uses close or adjusted close.

Potential technical indicators include:

-   Simple Moving Average (SMA)
-   Exponential Moving Average (EMA)
-   Relative Strength Index (RSI)
-   Moving Average Convergence Divergence (MACD)
-   Daily trading volume changes
-   Rolling volatility

Specify indicator parameters and ensure that each feature uses only
information available at the prediction time.

### 5. News and Market Data Integration

News and market data must be aligned carefully.

Key considerations:

-   Convert timestamps to a consistent timezone while retaining the
    original timestamp where useful.
-   Account for the exchange's local timezone, market opening and
    closing times, weekends, and public holidays.
-   Define how pre-market, intraday, and after-market headlines are
    assigned to trading sessions.
-   Avoid assigning a headline to a trading period that occurred before
    the headline was available.
-   Handle multiple headlines for the same stock and trading session
    using a documented aggregation method.
-   Investigate missing trading days and ticker-symbol mismatches.

A time-aware join is preferable to a simple date-only join when
publication times are available and materially affect the analysis.

### 6. Exploratory and Statistical Analysis

Explore the distribution and behavior of sentiment and market variables.

Suggested analyses:

-   Sentiment distributions by stock and publisher.
-   News volume over time.
-   Daily stock-return distributions.
-   Sentiment versus same-day and subsequent-day returns.
-   Correlation matrices for sentiment, returns, and technical
    indicators.
-   Rolling correlations to assess whether relationships change over
    time.
-   Comparisons across positive, negative, and neutral news periods.

Choose statistical tests based on the data distribution, sample size,
dependence structure, and research question. Report effect sizes and
uncertainty where possible, not only statistical significance.

### 7. Predictive Modeling

If the data supports it, build models to test whether sentiment adds
predictive value.

Possible target definitions:

-   Future return as a regression target.
-   Direction of the next trading session's return as a classification
    target.
-   A defined positive/negative movement threshold, justified in the
    analysis.

Potential baseline models include:

-   Naive or majority-class baseline.
-   Linear or logistic regression.
-   Random forest.
-   Gradient-boosted trees.

Compare a price/technical-indicator baseline with a model that also
includes news sentiment. This helps assess whether sentiment contributes
incremental predictive information.

Use chronological or walk-forward validation rather than random
shuffling. Prevent data leakage by ensuring that features are available
before the target period begins. Select evaluation metrics appropriate
to the task, such as MAE/RMSE for regression and precision, recall,
F1-score, ROC-AUC, or balanced accuracy for classification.

## Suggested Repository Structure

The structure below is a recommended starting point. Update it to
reflect the actual files and notebooks in the repository.

``` text
financial-news-sentiment-stock-price-analysis/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_news_sentiment_analysis.ipynb
│   ├── 04_stock_technical_analysis.ipynb
│   ├── 05_sentiment_stock_correlation.ipynb
│   └── 06_predictive_modeling.ipynb
│
├── src/
│   ├── data/
│   ├── sentiment/
│   ├── features/
│   ├── analysis/
│   └── models/
│
├── reports/
│   └── figures/
│
├── tests/
│
├── .gitignore
├── requirements.txt
└── README.md
```

Do not commit large datasets, private data, credentials, or files whose
redistribution is not permitted. Use `data/README.md` to explain how
authorized users can obtain the source data and reproduce the processing
steps. Commit small example data only when permitted and useful.

## Technology Stack

Select tools according to the final implementation. A suitable stack may
include:

  -----------------------------------------------------------------------
  Area                                Tools
  ----------------------------------- -----------------------------------
  Programming                         Python

  Data manipulation                   Pandas, NumPy

  Visualization                       Matplotlib, Seaborn, Plotly

  NLP and sentiment                   NLTK/VADER, Hugging Face
                                      Transformers, FinBERT

  Financial data                      Documented historical market-data
                                      source and API/library

  Technical indicators                Pandas-based calculations or a
                                      suitable technical-analysis library

  Statistics                          SciPy, statsmodels

  Machine learning                    Scikit-learn

  Notebooks                           Jupyter Notebook

  Version control                     Git and GitHub
  -----------------------------------------------------------------------

Only list packages in `requirements.txt` that are actually used by the
project.

## Environment Setup

Clone the repository:

``` bash
git clone https://github.com/Moggycool/financial-news-sentiment-stock-price-analysis.git
cd financial-news-sentiment-stock-price-analysis
```

Create and activate a virtual environment on Windows:

``` bash
python -m venv venv
venv\Scripts\activate
```

On macOS or Linux:

``` bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

``` bash
pip install -r requirements.txt
```

If `requirements.txt` has not yet been created, install the packages
required by the notebooks and scripts, then generate a dependency list
for reproducibility.

Start Jupyter:

``` bash
jupyter notebook
```

## Reproducibility and Data Governance

For a reproducible project:

-   Record the source and version of every dataset.
-   Keep raw data unchanged and create processed copies.
-   Document market-data retrieval and ticker coverage.
-   Record timezone assumptions and trading-session assignment rules.
-   Set random seeds where applicable.
-   Record model names, versions, parameters, and evaluation periods.
-   Avoid committing API keys, passwords, or other credentials.
-   Respect dataset licenses, provider terms, and redistribution
    restrictions.

## Results and Key Findings

> **Complete this section after running the analysis. Do not report
> assumed results or unsupported stock recommendations.**

Summarize the actual findings under the following headings:

### Data Quality and Coverage

-   Number of news records analyzed.
-   Date range and number of unique stock symbols.
-   Missing-value and duplicate-record findings.
-   Market-price data coverage and any limitations.

### Sentiment Analysis

-   Sentiment model(s) evaluated.
-   Distribution of positive, negative, and neutral headlines.
-   Differences across stocks, publishers, and time periods.
-   Model limitations and examples of ambiguous financial language.

### Sentiment and Stock Performance

-   Relationships between sentiment and contemporaneous returns.
-   Relationships between sentiment and subsequent returns.
-   Results of statistical tests and effect-size estimates.
-   Differences across stocks and market conditions.

### Predictive Model Evaluation

-   Baseline model performance.
-   Performance after adding sentiment features.
-   Validation approach and evaluation metrics.
-   Evidence of improvement, lack of improvement, or instability.

### Business Recommendations

Provide recommendations supported by the measured results. Discuss
potential use cases such as news monitoring, risk alerts, or additional
research signals. Include uncertainty, transaction costs, data delays,
and the possibility that market expectations are already reflected in
prices.

## Limitations and Responsible Interpretation

-   News sentiment is only one possible influence on stock prices.
-   Headlines may omit important context contained in the full article.
-   Publisher coverage and article volume may be uneven across
    companies.
-   Duplicate or syndicated articles can distort sentiment counts.
-   Publication timestamps and market-session alignment can introduce
    errors.
-   Historical correlations may be unstable and may not generalize to
    future periods.
-   Backtests can be misleading if they contain look-ahead bias,
    survivorship bias, or unrealistic trading assumptions.
-   Predictive performance does not by itself establish a profitable
    trading strategy.

This project should be interpreted as financial analytics research
rather than investment advice.

## Expected Business Value

The analysis can help Nova Financial Solutions:

-   Convert financial news into structured, measurable information.
-   Explore whether sentiment provides useful context for market
    movements.
-   Identify stocks or periods that may warrant closer monitoring.
-   Evaluate whether news-derived features improve analytical or
    predictive models.
-   Develop a foundation for further research into explainable,
    time-aware financial forecasting.

## Skills Demonstrated

-   Data engineering and data-quality assessment
-   Financial data analysis
-   Natural language processing
-   Financial sentiment analysis
-   Time-series analysis
-   Technical indicator calculation
-   Statistical testing and correlation analysis
-   Machine learning and model evaluation
-   Data visualization and communication
-   Reproducible research and Git-based collaboration

## Author

**Moggycool**

-   GitHub profile: [github.com/Moggycool](https://github.com/Moggycool)
-   Repository:
    [financial-news-sentiment-stock-price-analysis](https://github.com/Moggycool/financial-news-sentiment-stock-price-analysis)

## Acknowledgments

-   **10 Academy** -- challenge learning context and project activities.
-   **Nova Financial Solutions** -- business scenario used to frame the
    analysis.
-   **FNSPID** -- Financial News and Stock Price Integration Dataset.

------------------------------------------------------------------------

*This README describes the project scope and a recommended analytical
workflow. Update the repository structure, dependencies, data
instructions, findings, and recommendations to match the implemented
work and verified results.*
