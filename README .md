# HR Workforce Analytics

## Project Overview

This project analyzes employee attrition using an HR dataset to identify patterns that may influence employee retention. The goal is to answer practical business questions through data analysis and provide insights that can help HR teams make better decisions.

The analysis focuses on exploring relationships between employee attrition and factors such as department, overtime, salary, age, job role, and job satisfaction.

## Dataset

The dataset contains employee information, including:

* Employee attrition
* Department
* Job role
* Monthly income
* Overtime
* Age
* Job satisfaction
* Education
* Work-life balance
* Years at the company
* Other employee-related attributes

## Business Questions

This project answers the following business questions:

* Which departments have the highest attrition?
* Does overtime relate to employee attrition?
* Does salary affect employee attrition?
* Which age groups have the highest attrition?
* Which job roles have the highest attrition?
* Does job satisfaction affect employee attrition?
* Which departments should HR prioritize?

## Project Workflow

* Loaded and explored the dataset
* Performed exploratory data analysis (EDA)
* Assessed data quality by checking missing values, duplicates, and unique values
* Removed columns that did not provide useful information for the analysis
* Analyzed employee attrition across different business factors
* Created visualizations to support the findings
* Summarized insights and business recommendations

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## Key Findings

* The Sales department had the highest employee attrition rate.
* Employees who worked overtime were more likely to leave the company.
* Employees in the lowest salary group experienced the highest attrition.
* Younger employees, particularly those aged 18–25, showed the highest attrition rate.
* Sales Representatives had the highest attrition among job roles.
* Lower job satisfaction was associated with higher employee attrition.
* The Sales department should be the primary focus for retention initiatives.

## Business Recommendations

* Review retention strategies within the Sales department.
* Monitor employee workload and reduce excessive overtime where possible.
* Evaluate compensation for lower-paid employees.
* Improve career development and support for younger employees.
* Increase employee engagement and job satisfaction through regular feedback and development opportunities.

## Repository Structure

```text
HR_Workforce_Analytics.ipynb
README.md
WA_Fn-UseC_-HR-Employee-Attrition.csv
```

## How to Run

1. Clone or download this repository.
2. Open `HR_Workforce_Analytics.ipynb` using Jupyter Notebook or Google Colab.
3. Ensure the dataset file is in the same folder as the notebook.
4. Run the notebook from top to bottom to reproduce the analysis.

## Conclusion

This project demonstrates how exploratory data analysis can be used to answer business questions and support HR decision-making. Rather than predicting employee attrition, the focus is on understanding patterns in the data and identifying areas where organizations can improve employee retention.
