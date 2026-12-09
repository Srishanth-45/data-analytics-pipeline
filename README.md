# 📊 Data Analytics Pipeline Using Python

A beginner-friendly **Data Analytics Pipeline** built using Python and Pandas to perform data extraction, cleaning, transformation, analysis, and automated result export.

The project demonstrates how raw, inconsistent data can be converted into structured and meaningful information through a step-by-step data processing workflow.

---

## 🎯 Project Overview

Real-world datasets often contain missing values, duplicate records, inconsistent formats, and invalid entries.

This project addresses these issues by building a basic automated data analytics pipeline using a student performance dataset.

The pipeline processes raw student data, performs data cleaning and transformation, generates statistical summaries, and exports the results into CSV files.

## 🔄 Pipeline Workflow

The project follows six stages:

| Stage | Description |
|---|---|
| **1. Extract** | Load the raw student dataset using Pandas. |
| **2. Clean** | Remove duplicates, handle missing values, standardize inconsistent formats, and filter invalid records. |
| **3. Transform** | Create student grade categories and attendance groups. |
| **4. Analyze** | Calculate average study hours, average exam scores, student counts, and correlations. |
| **5. Load** | Export cleaned data and analytical results into CSV files. |
| **6. Automate** | Combine the complete workflow into a single pipeline function. |

## 📁 Project Structure

```text
data-analytics-pipeline/
│
├── pipeline.ipynb
├── student_performance_messy.csv
├── cleaned_students.csv
├── analysis_results.csv
├── correlation_results.csv
├── README.md
└── requirements.txt
```

## 📂 Dataset Description

The project uses a student performance dataset containing **205 rows and 7 columns**.

| Column | Description |
|---|---|
| `id` | Student ID |
| `name` | Student name |
| `study_hrs` | Daily study hours |
| `attend` | Attendance percentage |
| `prev` | Previous examination score |
| `sleep` | Daily sleep hours |
| `exam` | Final examination score |

### Data Quality Issues

The original dataset contains:

- Missing values.
- Duplicate student records.
- Inconsistent formats such as `1.8 hrs`.
- Attendance values exceeding 100%.
- Previous scores represented in different formats.
- Invalid examination scores.

These issues provide practical examples for data cleaning operations.

## 🛠️ Technologies Used

- **Python** – Core programming language.
- **Pandas** – Data manipulation and analysis.
- **Jupyter Notebook** – Development and execution environment.
- **Git & GitHub** – Version control and project hosting.

## 📈 Analysis Performed

The pipeline performs the following analysis:

### 1. Attendance Group Analysis

Students are categorized into three attendance groups:

- Low
- Mid
- High

The analysis calculates:
- Average study hours.
- Average examination scores.
- Number of students in each group.

### 2. Correlation Analysis

A correlation matrix is generated to examine relationships between numerical attributes:

- Study hours
- Attendance
- Previous scores
- Sleep hours
- Examination scores

## 📤 Output Files

The pipeline generates three CSV files:

| File | Description |
|---|---|
| `cleaned_students.csv` | Cleaned and transformed student dataset. |
| `analysis_results.csv` | Group-wise statistical analysis. |
| `correlation_results.csv` | Correlation matrix of numerical attributes. |

## ⚙️ Installation and Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Basic understanding of Python and Pandas.

### 1. Clone the Repository

```bash
git clone https://github.com/Srishanth-45/data-analytics-pipeline.git
```

### 2. Navigate to the Project Folder

```bash
cd data-analytics-pipeline
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Pipeline

Open `pipeline.ipynb` and execute the notebook cells in order.

The complete workflow can then be executed through the `run_pipeline()` function.

## 🎓 Learning Outcomes

Through this project, I practised:

- Data loading and inspection using Pandas.
- Handling missing values and duplicate records.
- String manipulation and regular expressions.
- Data type conversion.
- Data transformation using `pd.cut()`.
- GroupBy operations and statistical aggregation.
- Correlation analysis.
- Exporting results into CSV files.
- Creating reusable Python functions.
- Automating a basic data processing workflow.
- Using Git and GitHub for version control.

## 🚀 Future Improvements

- Add data visualizations using Matplotlib and Seaborn.
- Implement better error handling and data validation.
- Make the pipeline reusable for different datasets.
- Add configurable input and output paths.
- Generate automated analytical reports.

## 👨‍💻 Author

**Srishanth**

GitHub: [@Srishanth-45](https://github.com/Srishanth-45)

---

⭐ If you find this project useful, consider giving the repository a star!

**Repository:** [Data Analytics Pipeline](https://github.com/Srishanth-45/data-analytics-pipeline)
