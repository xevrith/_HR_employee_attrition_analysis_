# HR Employee Attrition Analysis

An exploratory data analysis (EDA) project that investigates employee attrition and explores how workplace and employee characteristics are associated with employees leaving an organization.

The project uses **Python, NumPy, Pandas, Matplotlib, and Seaborn** to inspect the dataset, calculate attrition rates, and build visualizations that can help HR teams identify areas worth investigating.

## Project Objective

The goal is to answer a practical HR question:

> What employee and workplace characteristics are associated with employee attrition?

This is a descriptive analysis project. It explores patterns in the available data; it does not establish causation or build a machine-learning prediction model.

## Dataset

- **File:** `WA_Fn-UseC_-HR-Employee-Attrition.csv`
- **Subject:** Employee information and attrition status
- **Target column:** `Attrition`
  - `Yes`: employee left the organization
  - `No`: employee stayed with the organization

The dataset includes employee demographics, department and job information, compensation, job satisfaction, overtime, work-life balance, business travel, and tenure-related fields.

## Tools and Libraries

- **Python** – analysis workflow
- **NumPy** – numerical operations and grouping
- **Pandas** – data loading, inspection, aggregation, and cross-tabulation
- **Matplotlib** – chart creation and formatting
- **Seaborn** – statistical visualizations

## Analysis Workflow

### 1. Data loading and inspection
- Load the CSV dataset into a Pandas DataFrame.
- Inspect sample records, shape, columns, and data types.
- Review dataset information and descriptive statistics.

### 2. Data quality checks
- Check for missing and null values.
- Check for duplicate records.
- Inspect unique values in important categorical columns.

### 3. Initial exploration
- Review numerical variables such as Age, MonthlyIncome, YearsAtCompany, and YearsInCurrentRole.
- Count employees who left and employees who stayed.
- Calculate the overall attrition percentage.
- Explore categorical and numerical distributions.

### 4. Attrition analysis
The notebook and exported charts examine attrition across several dimensions:

- Overall employee attrition
- Department
- Overtime
- Job satisfaction
- Monthly income
- Years at the company and tenure groups
- Work-life balance
- Age groups
- Gender and marital status
- Job role
- Business travel
- Income groups

### 5. Visualization
The project uses:
- Histograms with KDE curves to inspect numerical distributions
- Count plots to compare employee counts
- Bar plots to compare attrition percentages
- Box plots to compare numerical distributions between employees who stayed and left
- A correlation heatmap to inspect linear relationships among numerical variables

For group comparisons, attrition rates are calculated within each group so that groups of different sizes can be compared more fairly.

## Repository Structure

```text
HR-Employee-Attrition-Analysis/
├── Employees Analysis.ipynb
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── charts/
│   ├── employee_attrition_distribution.png
│   ├── employee_attrition_by_department.png
│   ├── attrition_rate_by_department.png
│   ├── Employee_attirition_by_overtime.png
│   ├── job_satisfaction_attrition_count.png
│   ├── attrition_rate_by_job_satisfaction.png
│   ├── monthly_income_attrition_boxplot.png
│   ├── average_income_by_attrition.png
│   ├── years_at_company_attrition_boxplot.png
│   ├── attrition_rate_by_tenure.png
│   ├── worklife_balance_attrition_count.png
│   ├── attrition_by_age_group.png
│   ├── attrition_by_gender.png
│   ├── attrition_by_marital_status.png
│   ├── attrition_by_job_role.png
│   ├── attrition_by_business_travel.png
│   ├── attrition_by_income_group.png
│   └── employee_correlation_heatmap.png
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Open `Employees Analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Keep the CSV file in the project directory.
5. In the notebook's data-loading cell, use a relative path so the notebook works on another computer:

   ```python
   df = pd.read_csv('WA_Fn-UseC_-HR-Employee-Attrition.csv')
   ```

6. Run the notebook cells in order.

## Important Notes

- The notebook currently contains a machine-specific Windows path in its CSV loading cell. Replace it with the relative path shown above before running the notebook on another computer.
- Some exported charts are present in the `charts/` directory. Run the corresponding analysis cells to regenerate visualizations.
- The analysis is observational. A relationship or correlation does not prove that a factor causes employee attrition.
- Group percentages should be interpreted alongside group sizes, especially when a category contains relatively few employees.
- Any business recommendation should be based on verified results from the analysis, not on chart appearance alone.

## Future Improvements

- Add a concise findings section with verified metrics and business insights.
- Add a final recommendations section supported by the analysis.
- Improve notebook portability and organize the notebook into clearly titled sections.
- Add a reproducible environment file such as `requirements.txt`.

---

**Project focus:** Exploratory Data Analysis | HR Analytics | Employee Attrition | Python
