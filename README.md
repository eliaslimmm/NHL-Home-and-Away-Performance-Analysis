# 🏒 NHL Home and Away Performance Analysis

## 📌 Project Overview

A collaborative data engineering and analytics project completed as part of the Junior Data Engineer bootcamp at Generation Singapore, in partnership with Microsoft and Temasek Polytechnic.

The project uses NHL game data from the 2000/01 to 2019/20 seasons to investigate home and away team performance. Using Microsoft Fabric, the team developed a data pipeline to ingest, transform and organise the data into analytical layers, which were subsequently used to build a Power BI report.

## 🎯 Problem Statement

Does playing at home provide NHL teams with a measurable advantage over playing away?

The project explores differences in home and away team performance across multiple seasons, examining game outcomes, offensive statistics and other performance metrics to identify patterns and trends.

## 📊 Dataset

The project uses the [NHL Game Data dataset](https://www.kaggle.com/datasets/martinellis/nhl-game-data/data), published by Martin Ellis on Kaggle, covering NHL games from the 2000/01 to 2019/20 seasons.

The dataset contains game-level and team-level statistics, including game outcomes, goals, shots, power-play statistics and other performance metrics.

## 🏗️ Data Architecture

The team implemented a Medallion Architecture in Microsoft Fabric, using Bronze, Silver and Gold layers to organise the data processing workflow.

- **Bronze Layer:** Source CSV files were ingested using Dataflow Gen2 and Fabric notebooks, and stored in their raw form.
- **Silver Layer:** PySpark notebooks were used to clean, validate and transform the Bronze datasets into structured Delta tables. The Bronze and Silver layers were maintained in the same Lakehouse.
- **Gold Layer:** The Silver datasets were further transformed and stored as Delta tables in a separate Lakehouse, providing the foundation for the semantic model and Power BI report.

![Data Architecture](images/data-architecture.png)

## 🛠️ Individual Contributions

### 1. Bronze to Silver Transformation

Worked on transforming the Bronze dataset into a structured and validated Silver layer using PySpark in Microsoft Fabric.

- Defined an explicit schema for the dataset.
- Conducted data profiling to examine data quality and identify potential issues.
- Investigated and handled missing and invalid values.
- Identified and addressed duplicate records.
- Performed relational and consistency checks across game and team data.
- Derived and validated game outcomes based on team goals.
- Verified the transformed Silver dataset before downstream use.

### 2. Data Quality and Validation

Implemented validation checks to assess the quality and consistency of the transformed data.

- Checked for missing and invalid values in selected columns.
- Investigated duplicate records.
- Validated relationships between game and team statistics.
- Checked the consistency of game outcomes against goals scored.
- Used Python assertions to test validation functions against mock datasets containing valid and invalid scenarios.

The following screenshots illustrate selected examples of the data cleaning and validation process.

#### Schema Definition

![Schema Definition](images/schema.png)

#### Null Handling

![Null Handling](images/null-handling.png)

#### Duplicate Handling

![Duplicate Handling](images/duplicate-handling.png)

#### Relational Checks

![Relational Checks](images/relational-check.png)

![Relational Check Execution Log](images/relational-check-execution-log.png)

#### Game Result Validation

![Game Result Validation](images/game_result_validation.png)

![Game Result Execution Log](images/game-result-execution-log.png)

## 🧪 Unit Testing

Developed and tested data quality validation functions using Python assertions and mock datasets to verify whether the checks correctly identified valid and invalid data scenarios.

The tests covered selected validation rules, including game outcome consistency and other data quality checks.

![Unit Testing](images/unit-testing.png)

The mock datasets used for testing:

- `unit_test_valid_gameteamstats.csv`
- `unit_test_invalid_gameteamstats.csv`

## 📈 Project Output – Power BI

The Gold layer was used to build a semantic model and Power BI report to analyse NHL home and away performance.

The following screenshots showcase selected findings from the team's collaborative analysis. The Power BI report and analytical findings were team outputs and are not presented as my individual contributions.

### League-level Home and Away Performance

![League-level Home and Away Performance](images/league-level%20Home%20and%20Away%20Performance.png)

### Offensive Performance Comparison

![Offensive Performance Comparison](images/offensive%20Performance%20Comparison.png)

## 🔎 Analysis and Findings

The analysis revealed a noticeable home advantage across the games examined.

- **Game outcomes:** Home teams won 53.47% of games, compared with 43.89% for away teams, representing a 9.58 percentage-point difference across 23,716 games.
- **Goals scored:** Home teams averaged 2.90 goals per team-game, compared with 2.62 for away teams.
- **Power-play performance:** Home teams recorded a higher power-play conversion rate of 18.59%, compared with 17.21% for away teams.

Overall, the findings suggest that home teams performed better in terms of both game outcomes and selected offensive metrics. However, the analysis identifies observed differences in performance rather than establishing the underlying causes of home advantage.

## 💻 Technologies Used

- Microsoft Fabric
- Python
- PySpark
- Dataflow Gen2
- Delta Lake
- YData Profiling
- Power BI
