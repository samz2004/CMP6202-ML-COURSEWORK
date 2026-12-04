# Early Prediction of Student Dropout and Academic Success Using Machine Learning

## Research question
Can we predict whether a student will drop out, stay enrolled or graduate from their enrolment and academic information, to help a university offer support early?

### Sub-questions
- RQ1: How accurately can dropout be predicted using only information available at enrolment, and how much does adding first- and second-semester performance improve the prediction?
- RQ2: Which factors, such as financial status (tuition fees, debtor status, scholarships), most strongly influence dropout prediction?
- RQ3: How does class imbalance affect the model's ability to identify the less common outcomes (especially "Enrolled"), and do techniques such as class weighting or SMOTE improve this?

## Dataset
- Name: Predict Students' Dropout and Academic Success
- Source (URL): https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Date accessed: 07/10/2026
- Academic use permitted: Yes (attribution required)
- DOI: 10.24432/C5MC89
- Size: 4,424 students (rows), 36 features, 1 target (Dropout / Enrolled / Graduate)

## How to run the project
1. Open the notebook in `notebooks/` in Google Colab.
2. Run all cells from top to bottom (Runtime → Run all).
3. _Further details to be added._

## Folders and files
| Folder / file | Contents |
|---|---|
| `data/` | Dataset, or instructions for downloading it |
| `notebooks/` | Analysis and modelling notebooks |
| `src/` | Reusable Python code |
| `report/` | Report-related files |
| `README.md` | This file |

## How to run
1. Open `notebooks/CMP6202_Coursework.ipynb` in Google Colab (use the "Open in Colab" link or upload the file).
2. Click Runtime → Run all.
3. When asked, allow access to Google Drive. A `CMP6202/datasets` folder is created automatically and a raw copy of the data is saved there.
4. The dataset is downloaded automatically from the UCI Machine Learning Repository using `ucimlrepo` (dataset id 697). A raw copy is also included in `data/students_dropout_raw.csv`.
5. Required libraries are listed in `requirements.txt` (all are pre-installed in Colab except `ucimlrepo`, which the notebook installs).

## Data and licence
Predict Students' Dropout and Academic Success (Realinho et al., 2021), UCI Machine Learning Repository, CC BY 4.0. https://doi.org/10.24432/C5MC89

## Author
Student number: [22162303]
