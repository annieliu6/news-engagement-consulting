# News Engagement Analysis

**Statistical Consulting Project | STAT 443 | University of Illinois Urbana-Champaign | Fall 2026**

## Project Overview

This project investigates the characteristics associated with social media engagement in online entertainment articles. Working as a five-member statistical consulting team, we analyzed historical article performance to develop data-driven recommendations for editorial decisions, content planning, and publication strategies.

The primary objectives were to:

- Identify article characteristics associated with higher social media shares.
- Understand what highly shared articles have in common.
- Develop and evaluate statistical models for predicting article performance.
- Translate analytical findings into actionable business recommendations.

## Dataset

The project uses the [Online News Popularity dataset](https://archive.ics.uci.edu/dataset/332/online+news+popularity) from the UCI Machine Learning Repository, containing articles published by Mashable between 2013 and 2015.

| Dataset characteristic | Value |
|---|---:|
| Original observations | 39,644 |
| Entertainment articles | 7,057 |
| Final cleaned observations | 7,056 |
| Median shares | 1,200 |
| Maximum shares | 210,300 |

Predictors include publication timing, article length, images, videos, hyperlinks, historical keyword popularity, subjectivity, and sentiment polarity.

## Methodology

### Data Preparation and Exploratory Analysis

- Filtered the dataset to focus on entertainment articles.
- Identified invalid observations and redundant variables.
- Applied a logarithmic transformation to address the highly skewed distribution of shares.
- Examined relationships between article characteristics and sharing performance.

### Statistical Modeling

- Multiple linear regression
- Polynomial regression
- Logistic regression
- LASSO regression
- Multicollinearity assessment using VIF and GVIF
- HC3 heteroskedasticity-robust confidence intervals
- Sensitivity analysis across different popularity thresholds
- Model-based editorial scenario comparisons

### Classification of Highly Shared Articles

Logistic regression was used to estimate the probability of an article becoming highly shared.

| Popularity threshold | Minimum shares | Number of articles |
|---|---:|---:|
| Top 5% | 10,700 | 356 |
| Top 10% | 5,600 | 709 |
| Top 25% | 2,100 | 1,824 |

The top 10% threshold was used as the primary classification target, while the other thresholds were used to evaluate the consistency of findings.

## Key Findings

### Publication Timing

- Sunday publication was associated with 52.4% higher typical shares than Monday publication, after controlling for other article characteristics.
- Weekend publication was associated with 47.5% higher typical shares than weekday publication.
- Sunday publication was associated with a 5.40 percentage-point increase in the probability of reaching the top 10%, compared with Monday.

### Historical Keyword Popularity

- The top 10% rate increased from 6.3% in the lowest keyword popularity group to 18.4% in the highest group.
- Articles associated with historically popular keywords were approximately 2.9 times as likely to reach the top 10% when comparing the highest and lowest groups.

### Article Length

- Highly shared articles had a 14.5% shorter median content length than other articles.
- Shorter content showed a consistent negative relationship between article length and the odds of becoming highly shared across all three popularity thresholds.

### Multimedia and Sentiment

- Articles containing one video had a top 10% rate of 12.2%, compared with 7.8% for articles without videos.
- No clear optimal number of images was identified.
- Moderate content subjectivity was positively associated with typical shares.
- Sentiment polarity showed weaker and less consistent associations.

## Model Performance

Models were evaluated using an 80/20 training and testing split.

### Predicting Log-Transformed Shares

| Model | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|
| Baseline | 0.9700 | 0.7089 | 0.00% |
| Full linear regression | 0.9378 | 0.6725 | 6.53% |
| Full polynomial regression | 0.9348 | 0.6720 | 7.12% |
| Reduced polynomial regression | 0.9376 | 0.6747 | 6.57% |
| LASSO regression | 0.9364 | 0.6734 | 6.81% |

The full polynomial regression model achieved the best predictive performance, reducing RMSE by approximately 3.6% relative to the baseline.

### Predicting Top 10% Membership

| Evaluation metric | Result |
|---|---:|
| Test ROC AUC | 0.67 |
| AUC 95% confidence interval | 0.63–0.71 |
| Baseline Brier score | 0.1051 |
| Logistic regression Brier score | 0.1009 |

The models demonstrated useful predictive information but limited ability to accurately predict individual article performance.

## Business Application

We constructed two editorial scenarios to illustrate how combining several article characteristics could be associated with improved sharing performance.

| Editorial characteristic | Baseline | Alternative |
|---|---|---|
| Publication day | Monday | Sunday |
| Images | 1 | 3 |
| Videos | 0 | 1 |
| Content length | 400 tokens | 200 tokens |
| Headline | Relatively factual and negative | More opinionated and positive |

### Model-Based Estimates

| Metric | Baseline | Alternative |
|---|---:|---:|
| Predicted typical shares | 1,359 | 2,209 |
| Probability of reaching the top 10% | 9.56% | 16.88% |

The alternative scenario was associated with:

- **62.62% higher predicted typical shares** (95% CI: 46.25%–80.83%).
- **7.33 percentage-point increase in the predicted probability of reaching the top 10%** (95% CI: 3.44–11.21 percentage points).

These estimates illustrate potential editorial strategies rather than guaranteed improvements or causal effects.

## Business Recommendations

- Experiment with publishing more entertainment articles on weekends, particularly Sundays.
- Incorporate historical keyword performance into topic selection.
- Keep articles concise without compromising content quality.
- Include relevant video content when appropriate.
- Conduct controlled A/B experiments before implementing major editorial changes.
- Collect audience reach and advertising revenue data to measure business performance more directly.

## Technologies

- **Language:** R
- **Data manipulation:** dplyr
- **Data visualization:** ggplot2, scales
- **Statistical modeling:** glmnet, car
- **Statistical inference:** sandwich, lmtest, marginaleffects, broom
- **Model evaluation:** pROC
- **Documentation:** R Markdown

## Repository Contents

| File | Description |
|---|---|
| `Code - General.Rmd` | Data preparation, regression models, Top 10% analysis, sensitivity analysis, and model evaluation |
| `Code - Day of Week.Rmd` | Publication timing analysis |
| `Code - Visuals.Rmd` | Image and video analysis |
| `CodeFile2-Subjectivity.pdf` | Supporting subjectivity and sentiment analysis |
| `Group5Data.csv` | Article-level dataset |
| `Final Report.pdf` | Complete statistical consulting report |
| `Final Presentation.pdf` | Client-facing presentation of findings and recommendations |

## Reproducing the Analysis

Install the required R packages:

```r
install.packages(c(
  "dplyr", "ggplot2", "glmnet", "sandwich",
  "broom", "marginaleffects", "pROC", "car",
  "scales", "lmtest", "rmarkdown"
))
```

Place `Group5Data.csv` in the same directory as the R Markdown files. Open the files in RStudio and run the analysis.

## Limitations

- The dataset is observational, so estimated relationships should not be interpreted as causal effects.
- The models explain only a small proportion of variation in article shares.
- Historical article performance may not reflect current publishing trends.
- Revenue data was unavailable, so social media shares were used as a proxy for engagement and potential business performance.

## Contributors

This project was completed collaboratively by:

- Zhiyou (Annie) Liu
- Maya Szymczak
- Nishika Girish
- Mingxuan Yu
- Jinyou Han

### My Contributions — Zhiyou Liu

- Data cleaning and exploratory data analysis
- Linear and logistic regression modeling
- Analysis of characteristics associated with top-performing articles
- Predictive model evaluation
- Statistical interpretation and business recommendations
- Midpoint and final report development

## Data Source

UCI Machine Learning Repository (2015). [Online News Popularity](https://archive.ics.uci.edu/dataset/332/online+news+popularity).
