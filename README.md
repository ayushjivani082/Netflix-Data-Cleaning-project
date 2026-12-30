[README.md](https://github.com/user-attachments/files/37000079/README.md)
# Netflix-Data-Cleaning-project



week-1 [CLEANED DATA NETFLIX] LINK : https://github.com/ayushjivani082/Netflix-Data-Cleaning-project/tree/492aa4e94020af6ab7284f21fd121413a7461f59/netflix.cleaned

week-2 [FORMULA ANALYES FOLDER] LINK : https://github.com/ayushjivani082/Netflix-Data-Cleaning-project/tree/b5823100ae1bad664ea2233ad5bc2499bcc945c7/Netflix%20Formula%20Analyes

WEEK-3 [DATA VISUALISE ] LINK : https://github.com/ayushjivani082/Netflix-Data-Cleaning-project/tree/48b2ed5034c2c957c857838aeaebfe7568561338/Netflix%20Visualise%20Data 

WEEK-4 : https://github.com/ayushjivani082/Netflix-Data-Cleaning-project/tree/7318b15c5195161aff6c2dffc6ba80e426669cfa/netflix%20finl%20report

[![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Platform](https://img.shields.io/badge/Platform-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/)
[![Dataset](https://img.shields.io/badge/Dataset-Netflix%20Titles-E50914?style=for-the-badge&logo=netflix&logoColor=white)](https://www.kaggle.com/)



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
