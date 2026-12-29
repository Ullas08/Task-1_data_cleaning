# Netflix Dataset Cleaning and Preprocessing

> Reproducible dataset preparation | Python · pandas · CSV

**Verified evidence:** 8,807 input rows → 8,797 cleaned rows; zero duplicate output rows. Reproduced the committed CSV exactly when parsed.

## 1. Problem statement
Raw datasets often contain missing values, inconsistent formats and duplicate records that can reduce the reliability of downstream analysis. This project prepares the Netflix Movies and TV Shows dataset for exploratory analysis and visualization.

## 2. Dataset and objective
The source CSV, `netflix_titles.csv`, contains 8,807 records and 12 columns, including title, type, director, cast, country, date added, release year, rating, duration, genres and description. The objective is to produce a consistent, analysis-ready CSV while documenting the cleaning decisions.

## 3. Methodology
1. Inspect data types, missing values and duplicate records.
2. Replace missing directors and cast entries with explicit placeholders; impute missing country values using the mode.
3. Remove records with missing dates and check for duplicate rows.
4. Standardize column names, convert dates to datetime and ensure release years are integers.
5. Normalize title-type and country text values and export the cleaned dataset.

### Project workflow

```mermaid
flowchart LR
    A["Raw Netflix CSV"] --> B["Inspect types and missing values"]
    B --> C["Impute and filter rows"]
    C --> D["Remove duplicates"]
    D --> E["Normalize dates and text"]
    E --> F["Export cleaned CSV"]
```

## 4. Tools and technologies
- Python
- pandas
- CSV data processing

## 5. Implementation and reproducibility
From the repository root, install pandas and run:

```bash
python -m pip install pandas
python Task_1.py
```

Input: `netflix_titles.csv`. Output: `cleaned_netflix_dataset.csv`.

## 6. Results
The recorded output contains **8,797 rows and 12 columns**. Ten fewer rows than the original dataset remain after preprocessing; the script drops records with missing dates and checks duplicates. The original report records zero duplicate rows removed. The saved output screenshot shows four missing ratings and three missing durations.

### Original output screenshots
| Before cleaning | After cleaning |
| --- | --- |
| <img src="before_cleaning.png" alt="Original dataset inspection" width="400"> | <img src="after_cleaning.png" alt="Cleaned dataset inspection" width="400"> |

### Local reproducibility check (29 December 2026)
Executed `python Task_1.py` against the committed input CSV using Python 3.12 and pandas 2.2.3 in an isolated local copy. The newly generated CSV matched the committed cleaned CSV exactly when parsed as a DataFrame:
- Input: 8,807 rows × 12 columns.
- Output: 8,797 rows × 12 columns.
- Duplicate output rows: 0.
- Remaining missing values: 4 ratings and 3 durations; all other columns have zero missing values.

No original CSV or output artifact was modified in the repository.

## 7. Limitations and next steps
- Country-mode imputation can introduce bias; consider retaining an explicit unknown category for analyses involving geography.
- Remaining rating and duration values are missing and should be handled based on the downstream analysis.
- A reproducible dependency environment and automated validation checks would improve reliability.

## 8. Repository contents
| File | Purpose |
| --- | --- |
| `Task_1.py` | Preprocessing script |
| `netflix_titles.csv` | Original dataset |
| `cleaned_netflix_dataset.csv` | Cleaned dataset |
| `before_cleaning.png`, `after_cleaning.png` | Recorded preprocessing output |

## 9. Context
This repository documents a data-cleaning task completed as part of data analytics practice. The original recorded outputs were independently reproduced in the local check described above.
