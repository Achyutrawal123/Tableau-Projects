# Netflix Data Analysis Dashboard

## Project Overview
This project focuses on analyzing Netflix movies and TV shows using Tableau. The dataset was explored, cleaned, and transformed to prepare it for visualization and dashboard creation.

## Tools Used
- Tableau
- Microsoft Excel (Power Query)
- CSV Dataset

## Dataset
The repository contains two CSV files:

- **netflix_titles_raw.csv:** Original dataset before cleaning.
- **netflix_titles_cleaned.csv:** Dataset after cleaning and transformation.

## Data Cleaning and Transformation

The following steps were performed during data preparation:

1. **Handling Multiple Countries:** Some records contained multiple countries in a single cell, separated by commas. Using Power Query in Excel, these country values were split into separate rows to make country-wise analysis easier.

2. **Handling Missing Directors:** Missing values in the Director column were replaced with "Unknown" directly in Tableau.

3. **Handling Missing Actors and Ratings:** Rows containing null values in both the Actors and Rating fields were filtered out. These records represented less than 1% of the entire dataset, so they were removed from the analysis.

4. **Dataset Preparation:** The data was cleaned and transformed to make it suitable for Tableau visualizations.

## Dashboard
The Tableau dashboard provides visual insights into Netflix content, including movies, TV shows, countries, and other relevant attributes.

## Project Files
- `Netflix_Dashboard.twbx` – Tableau packaged workbook.
- `Dashboard.png` – Dashboard preview.
- `Dataset/netflix_titles_raw.csv` – Original dataset.
- `Dataset/netflix_titles_cleaned.csv` – Cleaned dataset.

## Author
Achyut Rawal
