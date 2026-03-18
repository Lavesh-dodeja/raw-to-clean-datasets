# Raw to Clean - Healthcare Dataset

Clinical trial data of 500 patients comparing oral insulin (Auralin) 
vs injectable insulin (Novodra). Raw & cleaned datasets included.

## About the Dataset
- **Total Patients:** 500 (350 participated in clinical trial)
- **Goal:** Compare effectiveness of Auralin (oral insulin) vs Novodra (injectable insulin)
- **Condition:** All patients had elevated HbA1c levels
- **Trial Duration:** 4 weeks baseline + 24 weeks treatment
  - 175 patients → Auralin (oral insulin)
  - 175 patients → Novodra (injectable insulin)

---

## Issues Found in Raw Data

### 1. Dirty Data

#### Table - `Patients`
| # | Issue | Type |
|---|-------|------|
| 1 | patient_id 9 has misspelled name 'Dsvid' instead of 'David' | Accuracy |
| 2 | State column has full names and abbreviations mixed | Consistency |
| 3 | Zip code column has 4-digit entries (should be 5) | Validity |
| 4 | 12 patients have missing address, city, state, zip, country, contact | Completeness |
| 5 | Incorrect data types for sex, zip code, birthdate columns | Validity |
| 6 | Duplicate entries for 'John Doe' | Accuracy |
| 7 | One patient has weight = 48 pounds (outlier) | Accuracy |
| 8 | One patient has height = 27 inches (outlier) | Accuracy |

#### Table - `Treatments` & `Treatments_cut`
| # | Issue | Type |
|---|-------|------|
| 1 | given_name and surname columns are all lowercase | Consistency |
| 2 | Typos: 'Auralin' and 'Novodra' spelled incorrectly in columns | Validity |
| 3 | '-' in Novodra and Auralin columns treated as NaN | Validity |
| 4 | Missing values in hba1c_change column | Completeness |
| 5 | Duplicate entry for 'Joseph Day' | Accuracy |
| 6 | hba1c_change has value 9 instead of 4 | Accuracy |

#### Table - `Adverse_reactions`
| # | Issue | Type |
|---|-------|------|
| 1 | given_name and surname are all lowercase | Consistency |

---

### 2. Messy Data (Structural Issues)

#### Table - `Patients`
- `contact` column contains both phone number and email mixed together
  - **Fix:** Split into two separate columns → `phone` and `email`

#### Table - `Treatments` & `Treatments_cut`
- `Auralin` and `Novodra` columns contain both start and end dose in one cell
  - **Fix:** Split each into two columns → `start_dose` and `end_dose`
- `Treatments` and `Treatments_cut` are the same data split into two tables
  - **Fix:** Merged both tables into one

#### Table - `Adverse_reactions`
- This table should not exist as a separate table
  - **Fix:** Merged into the main Treatments table

---

## ✅ Cleaning Steps Applied
| Issue | Action Taken |
|-------|-------------|
| Misspelled names | Corrected manually |
| Inconsistent state format | Standardized to abbreviations |
| Invalid zip codes | Fixed 4-digit entries |
| Missing values | Filled or dropped based on context |
| Wrong data types | Reassigned correct data types |
| Duplicate records | Removed duplicate entries |
| Outliers (height/weight) | Identified and removed |
| Lowercase names | Applied proper title casing |
| Typos in drug names | Corrected Auralin & Novodra |
| Mixed contact info | Split into phone & email columns |
| Dose columns | Split into start_dose & end_dose |
| Merged tables | Combined Treatments + Treatments_cut + Adverse_reactions |

---

## 📁 Dataset Structure

### Raw Data
- `clinical_trials.xlsx` — Original dirty dataset with 4 sheets:
  - Sheet 1: `patients`
  - Sheet 2: `treatments`
  - Sheet 3: `treatment_cut`
  - Sheet 4: `adverse_reactions`

### Cleaned Data
- `clean_patient_dataset.xlsx` — Cleaned patient records
- `clean_treatment_datasets.xlsx` — Cleaned & merged treatment records

---

## 🛠 Tools Used
- Microsoft Excel / Python (Pandas)

---

## 👤 Author
Lavesh-Kumar — [LinkedIn Profile](www.linkedin.com/in/lavesh-dodeja-b566422a1)

