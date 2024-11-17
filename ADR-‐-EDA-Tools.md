**Author**: Javier Castellanos

## Table of Contents
* [Intro](#Intro)
* [Context](#Context)
* [Decision](#Decision)
* [Consequences](#Consequences)
* [Implementation](#Implementation)
* [References](#References)
* [Revision History](#Revision-History)

## Intro
**Goal**: Select the best-fit Exploratory Data Analysis (EDA) tool for our project's needs.

**Date**: 2024-11-16

**Status**: Accepted

## Context
For our project, we have three different datasets with many columns altogether. To create an excellent predictive model, we need reliable, digestible data. Data Profiling - a concept heavily linked to Exploratory Data Analysis - is a great way to understand our data and the problems that may arise.

## Decision
After carefully going through five possible EDA tools, we chose DataPrep for our EDA needs. When reading over our options, we enjoyed the features that DataPrep provides, especially considering it's a seemingly better version of the EDA tool we initially considered, ydata-profiling. The following are the tools we considered and short descriptions of them:

* ydata-profiling
    * Automatic data quality alerts
    * Supports Spark DataFrames
    * Comprehensive feature analysis
    * Analyzes missing values and duplicate records
* DataPrep
    * Build extensively over ydata-profiling
    * Ability to explore feature interactions more deeply
    * Comprehensive feature analysis
    * Compares the data before and after dropping the missing values
* SweetViz
    * Built around visualizing target values and comparing datasets
    * Unintuitive data quality alerts
    * Doesn't extensively explore feature interactions
    * Summary statistics not neatly displayed
    * Analyzes missing values
* AutoViz
    * Beginner-friendly
    * Automatic data cleaning recommendations
    * Able to perform "supervised" visualizations
* Lux
    * Beginner-friendly
    * Doesn't analyze data quality issues
    * Basic data exploration
    * Export or delete visualizations

## Consequences
When choosing DataPrep, we won't benefit from using a beginner-friendly package like AutoViz and Lux. However, we reap the benefits of a more comprehensive feature analysis. We also will not be able to have a stronger focus on feature variables and subgroups that SweetViz can provide, but it's more valuable for us to have intuitive data quality alerts. Finally, we would enjoy a better API and faster analysis than ydata-profiling.

## Implementation
We would first implement DataPrep for initial EDA on our fault, SCADA, and merged datasets to view data quality alerts and seek to understand the relationship between different features related to our goal.

## References
[Modern - Awesome Data Science Tools to Master in 2023: Data Profiling Edition](https://towardsdatascience.com/awesome-data-science-tools-to-master-in-2023-data-profiling-edition-29d29310f779)

[Modern - Comparing the Five Most Popular EDA Tools](https://towardsdatascience.com/comparing-five-most-popular-eda-tools-dccdef05aa4c)

## Revision History
2024-11-16 - Initial commit