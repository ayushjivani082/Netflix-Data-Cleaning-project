[README.md](https://github.com/user-attachments/files/37000079/README.md)
# Netflix-Data-Cleaning-project

[README.md](https://github.com/user-attachments/files/36956551/README.md)
# 🎬 Netflix Data Cleaning Project

```{=html}
<p align="center">
```
**A practical data-cleaning project using Microsoft Excel**

```{=html}
</p># Netflix Data Cleaning and Analysis Project

**Created by:** Ayush Ajaybhai Jivani\
**Tools:** Microsoft Excel\
**Dataset:** Netflix Movies and TV Shows

## Project Overview

This project covers two stages of work on the Netflix dataset:

1.  **Week 1 -- Data Cleaning:** cleaned the dataset in Excel by
    checking duplicate records and handling blank cells. Blank cells
    were filled with `Not Available` where required.
2.  **Week 2 -- Data Analysis:** used Excel formulas, Pivot Tables, and
    charts to summarize and understand the cleaned data.

The cleaned dataset contains **8,808 rows and 12 columns**. The
content-type summary shown in the Pivot Table contains **8,807 titles**:
6,131 Movies and 2,676 TV Shows.

## Work Completed

### Week 1 -- Data Cleaning

-   Opened the Netflix dataset in Microsoft Excel.
-   Checked the dataset for duplicate records.
-   Checked for blank cells.
-   Entered `Not Available` in blank cells where required.
-   Saved the cleaned dataset as `netflix_cleaned.xlsx`.

### Week 2 -- Excel Analysis

-   Used eight Excel functions: `SUM`, `AVERAGE`, `COUNTIF`, `SUMIF`,
    `MAX`, `MIN`, `VLOOKUP`, and `IF`.
-   Created Pivot Table summaries for content type.
-   Created a column chart to compare Movies and TV Shows.
-   Created a pie chart to show the Movies and TV Shows distribution.
-   Prepared a question-and-answer table using the analysis results.

## Formula Results

    No. Function                   Result shown in Excel
  ----- ---------- -------------------------------------
      1 SUM                                   17,765,687
      2 AVERAGE                                  2,067.9
      3 COUNTIF                                    6,769
      4 SUMIF                                  1,098,675
      5 MAX                                         2025
      6 MIN                                         1995
      7 VLOOKUP      Vendetta: Truth, Lies and The Mafia
      8 IF                                           OLD

## Pivot Table Summary

  Content Type        Number of Titles
  ----------------- ------------------
  Movies                         6,131
  TV Shows                       2,676
  **Grand Total**            **8,807**

## Chart -- Movies vs TV Shows

![Netflix content type chart](netflix_content_type_chart.png)

## Questions and Answers

1.  **How many total titles are present in the Netflix dataset?**\
    There are 8,807 titles in the Netflix content-type summary.

2.  **How many Movies are available on Netflix?**\
    There are 6,131 Movies.

3.  **How many TV Shows are available on Netflix?**\
    There are 2,676 TV Shows.

4.  **Which category has more content, Movies or TV Shows?**\
    Movies have more content than TV Shows.

5.  **Which release year has the highest number of titles?**\
    This result is not included in the current Pivot Table summary. A
    separate Pivot Table using `release_year` is needed to confirm the
    year.

## Files

-   `netflix_cleaned.xlsx` -- cleaned Netflix dataset.
-   `README.md` -- project description and summary.
-   `netflix_content_type_chart.png` -- chart for the content-type
    comparison.
-   Add the Excel work screenshots to a `screenshots` folder in this
    repository.

## Conclusion

The project includes data cleaning and basic analysis of the Netflix
dataset using Microsoft Excel. The work uses Excel functions, Pivot
Tables, and charts to summarize the dataset. The current content-type
analysis shows that Movies are more numerous than TV Shows.

```
[![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Platform](https://img.shields.io/badge/Platform-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/)
[![Dataset](https://img.shields.io/badge/Dataset-Netflix%20Titles-E50914?style=for-the-badge&logo=netflix&logoColor=white)](https://www.kaggle.com/)


## 📌 Project Overview

This project documents the cleaning and preparation of the **Netflix
Movies and TV Shows** dataset. The work was carried out in Microsoft
Excel to review data quality, check for duplicate records and blank
cells, and apply suitable date and numeric formatting.

The aim is to prepare a more consistent dataset that can be used for
further analysis and visualization.

## 🎯 Objectives

-   Understand the structure of the Netflix titles dataset.
-   Check records for duplicates.
-   Inspect columns for blank or missing values.
-   Review missing-value entries in text columns.
-   Check and standardize date formatting.
-   Format the release-year field as a whole number.
-   Review the duration field without mixing movie minutes and TV-show
    seasons.
-   Save and organize the original and cleaned files.
-   Document the workflow and evidence in GitHub.

## 🧰 Tools & Technologies

  Tool              Purpose
  ----------------- -------------------------------------------------
  Microsoft Excel   Data inspection, cleaning checks and formatting
  Kaggle            Source of the Netflix titles dataset
  GitHub            Project versioning and documentation
  README.md         Project overview and workflow documentation

## 📂 Dataset Information

  Item                    Details
  ----------------------- --------------------------------------------------
  Dataset                 Netflix Movies and TV Shows
  Original file           `netflix_titles.csv`
  Cleaned workbook        `netflix_cleaned.xlsx`
  Records observed        **8,807** data records
  Rows including header   **8,808**
  Columns                 **11** (as identified during the Excel workflow)

The dataset includes fields such as `show_id`, `type`, `title`,
`director`, `cast`, `country`, `date_added`, `release_year`, `rating`,
`duration`, and `listed_in`.

## 🔄 Data Cleaning Workflow

``` mermaid
flowchart TD
    A[Download Netflix dataset from Kaggle] --> B[Extract netflix_titles.csv]
    B --> C[Open dataset in Microsoft Excel]
    C --> D[Save editable workbook]
    D --> E[Check duplicate records]
    E --> F[Inspect blank and missing cells]
    F --> G[Review text-field missing values]
    G --> H[Check date_added formatting]
    H --> I[Format release_year as a whole number]
    I --> J[Review duration values]
    J --> K[Save cleaned workbook]
    K --> L[Organize files and document project]
```

## 🧹 Cleaning Activities Performed

### 1. Dataset inspection

-   Opened the original CSV file in Microsoft Excel.
-   Reviewed the columns and dataset structure.
-   Identified the last data record at row 8,808, including the header.

### 2. Duplicate check

-   Used Excel's duplicate-checking/removal workflow.
-   The duplicate check displayed **"No duplicate values found"** in one
    of the checks.
-   A Remove Duplicates dialog was also used with the dataset columns
    selected.

### 3. Missing and blank values

-   Used Excel's **Go To Special → Blanks** workflow to inspect blank
    cells.
-   Reviewed columns including `cast`, `director`, and `country`.
-   Entered `Not Available` for selected missing text entries during the
    cleaning process.
-   Some later blank checks returned **"No cells were found."**

### 4. Date formatting

-   Reviewed the `date_added` column.
-   Checked the date display and left the consistent date formatting in
    place.

### 5. Numeric formatting

-   Formatted `release_year` as a number with **0 decimal places**.

### 6. Duration review

-   Reviewed examples such as `90 min`, `1 Season`, and `2 Seasons`.
-   Kept the original meaning of the field because movie durations and
    TV-show season counts use different units.

### 7. Save and organize

-   Saved the editable workbook as `netflix_cleaned.xlsx`.
-   Kept the original CSV separately from the cleaned workbook.
-   Created a screenshot folder to store project evidence.

> **Data-quality note:** Exact totals for duplicate records removed and
> blank cells replaced have not been calculated from a final
> before/after comparison. They are intentionally not invented in this
> report.

## 📊 Dataset Snapshot

The following is a **project-size snapshot**, not an analysis of Netflix
content categories.

``` mermaid
xychart-beta
    title "Dataset size"
    x-axis ["Data records", "Rows including header"]
    y-axis "Count" 0 --> 9000
    bar [8807, 8808]
```

``` mermaid
xychart-beta
    title "Dataset structure"
    x-axis ["Columns"]
    y-axis "Count" 0 --> 12
    bar [11]
```

## 📁 Repository Structure

``` text
Netflix-Data-Cleaning-project/
└── netflix.cleaned/
    ├── screen shot/
    ├── netflix_cleaned.xlsx
    ├── netflix_titles.csv
    └── README.md
```

## 🖼️ Screenshots & Evidence

Project screenshots are stored in the `screen shot` folder. They
document the Excel workflow, including dataset inspection and cleaning
steps.

*Add screenshots here or link to the files in the `screen shot` folder
after uploading them to GitHub.*

## ✅ Project Outcome

The original Netflix CSV was inspected in Excel, an editable workbook
was created, and the documented duplicate, blank-cell, date,
numeric-formatting, and duration-review steps were performed. The
project files were then organized for submission and future analysis.

## 👨‍💻 Author

**Ayush Jivani**

GitHub: [@ayushjivani082](https://github.com/ayushjivani082)

------------------------------------------------------------------------

⭐ *This repository is part of my practical learning journey in data
cleaning and data analysis.*
