# analyzing-pharma-sales
Repo for analyzing pharmaceutical sales data using Python, Pandas, and Matplotlib

I'm using a Pharma sales dataset from Kaggle
https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data/data

## The Dataset

The dataset is built from the initial dataset consisted of 600000 transactional data collected in 6 years (period 2014-2019), indicating date and time of sale, pharmaceutical drug brand name and sold quantity, exported from Point-of-Sale system in the individual pharmacy. Selected group of drugs from the dataset (57 drugs) is classified to the following Anatomical Therapeutic Chemical (ATC) Classification System categories:

    M01AB - Anti-inflammatory and antirheumatic products, non-steroids, Acetic acid derivatives and related substances
    M01AE - Anti-inflammatory and antirheumatic products, non-steroids, Propionic acid derivatives
    N02BA - Other analgesics and antipyretics, Salicylic acid and derivatives
    N02BE/B - Other analgesics and antipyretics, Pyrazolones and Anilides
    N05B - Psycholeptics drugs, Anxiolytic drugs
    N05C - Psycholeptics drugs, Hypnotics and sedatives drugs
    R03 - Drugs for obstructive airway diseases
    R06 - Antihistamines for systemic use
    Sales data are resampled to the hourly, daily, weekly and monthly periods. Data is already pre-processed, where processing included outlier detection and treatment and missing data imputation.


## Project Requirements

Answer the following questions from roadmap.sh using Pandas and Matplotlib:
- What are the total sales for each drug category (ATC code)?
- Which individual drug brands ahve the highest total sales?
- Which three drugs have the highest sales in January 2015, July 2016, September 2017.
- Which drug has sold the most often in 2017?
- Which drug category has the highest average daily sales?
- Are respiratory drugs (RO3) sold more during specific months?