# Amazon Fine Food Reviews – Sentiment Analysis & EDA

## Project Overview
This project focuses on analyzing Amazon Fine Food customer reviews using Exploratory Data Analysis (EDA).

The main objective is to understand customer opinions, ratings, review patterns, and customer satisfaction using Python and Power BI.

## Dataset Information
- **Dataset Name:** Amazon Fine Food Reviews
- **Total Records:** 568,454
- **Total Columns:** 10
- **Data Source:** Kaggle – Amazon Fine Food Reviews Dataset

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Jupyter Notebook

## Data Cleaning & Preprocessing
- Checked missing values and duplicate records.
- Removed reviews with missing text.
- Converted review text into lowercase.
- Removed punctuation and unnecessary characters.
- Performed stopword removal and tokenization.
- Created a new Sentiment column based on customer ratings.

## Sentiment Classification

| Star Rating | Sentiment |
|---|---|
| 1–2 Stars | Negative |
| 3 Stars | Neutral |
| 4–5 Stars | Positive |

## Exploratory Data Analysis (EDA)
The following analyses were performed:

1. Sentiment Distribution Analysis
2. Customer Rating Distribution
3. Average Rating by Sentiment
4. Year-wise Review Trend
5. Average Review Length by Sentiment
6. Top 10 Most Reviewed Products
7. Word Frequency Analysis
8. WordCloud Visualization

## Key Findings

| Sentiment | Percentage |
|---|---:|
| Positive | 78.07% |
| Negative | 14.43% |
| Neutral | 7.50% |

- Most customer reviews were classified as Positive.
- Negative reviews represented a smaller proportion of the dataset.
- Review ratings and sentiment categories showed the expected relationship.
- Review trends and frequently used words helped explore customer feedback patterns.

## Power BI Dashboard

An interactive Power BI dashboard was created to visualize:
- Total Reviews
- Positive Reviews
- Negative Reviews
- Neutral Reviews
- Sentiment Distribution
- Sentiment Percentage
- Customer Rating Distribution
- Average Rating by Sentiment
- Year-wise Review Trend
- Average Review Length
- Top 10 Most Reviewed Products

![Amazon Customer Sentiment Analysis Dashboard](Dashboard.png)

## Conclusion
The analysis indicates that most customer reviews in the dataset were classified as Positive based on star ratings.

This project demonstrates practical skills in data cleaning, text preprocessing, exploratory data analysis, data visualization, and dashboard development using Python and Power BI.

## Important Note
Sentiment categories were derived from star ratings and were not independently validated using text-based sentiment labels. Stopword removal may also affect the interpretation of negation words such as "not" and "no".

## Author
Data Analytics Portfolio Project
