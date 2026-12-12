# Impact of COVID-19 on Employment, Household Income and Human Security

## 1. Project Overview

The COVID-19 pandemic significantly disrupted employment opportunities, individual earnings, household income and access to essential resources. These disruptions created considerable socioeconomic challenges, affecting financial stability, livelihoods and household food security.

This project presents a comprehensive data analytics study of the socioeconomic impact of COVID-19 using real-world survey data from the **COVID-19 and Human Security** dataset.

The project follows an end-to-end data analytics workflow, beginning with raw data ingestion and data quality assessment, followed by data cleaning, preprocessing, feature engineering, exploratory data analysis (EDA), statistical analysis and interactive data visualization.

The analysis focuses on three major reference periods:

- Before COVID-19
- During the COVID-19 lockdown
- Subsequent survey period 

The primary purpose of this project is to transform unstructured and inconsistent survey data into meaningful analytical insights that help understand economic disruption, employment recovery, demographic vulnerability and human security.

## 2. Problem Statement

The COVID-19 pandemic significantly disrupted employment opportunities, individual earnings, household income and access to essential resources. These disruptions created socioeconomic challenges for individuals and households, affecting their financial stability, livelihoods and food security.

This project aims to analyze the COVID-19 and Human Security survey dataset to understand reported socioeconomic changes before, during and after the lockdown, identify vulnerable demographic groups and examine relationships between employment, income and food insecurity.

## 3. Project Objectives

The major objectives of this project are to:

- Clean and preprocess real-world survey data containing missing values and inconsistencies.
- Transform raw questionnaire-based data into a structured analytical dataset.
- Analyze changes in individual monthly income across different pandemic reference periods.
- Evaluate changes in household employment participation.
- Examine occupational distribution and employment recovery following lockdown.
- Identify demographic groups experiencing greater economic vulnerability.
- Investigate the relationship between income reduction, employment loss and food insecurity.
- Analyze socioeconomic differences across age, gender and educational categories.
- Identify important relationships among demographic, employment and financial variables.
- Communicate meaningful findings through statistical summaries and interactive visualizations.


## 4. Dataset Description

The dataset used in this project is the **COVID-19 and Human Security** survey dataset obtained from the Mendeley Data Repository.

The original unimputed version of the dataset was selected to demonstrate practical data cleaning and preprocessing techniques using real-world data containing missing values and quality inconsistencies.

### Dataset Overview

| Attribute | Description |
|---|---|
| Dataset Name | COVID-19 and Human Security |
| Data Source | Mendeley Data Repository |
| Publication Date | 8 January 2026 |
| Dataset Type | Original unimputed survey data |
| Data Format | CSV |
| Total Raw Rows | 2,835 |
| Original Columns | 211 |
| Questionnaire Header Rows | 4 |
| Valid Respondent Records | 2,830 |
| Selected Original Features | 20 |
| Engineered Features | 8 |
| Final Cleaned Records | 2,830 |
| Final Cleaned Columns | 28 |
| Data Types | Numerical and categorical |
| Analysis Domain | Socioeconomic and human security analysis |

The raw row count includes the questionnaire header rows and other non-respondent content.

### Major Data Categories

| Category | Description |
|---|---|
| Demographic Information | Age, gender, education and location |
| Household Characteristics | Family size, household income and family employment |
| Employment Information | Employment status, current occupation, previous occupation and job recovery |
| Financial Information | Individual income before COVID-19, during lockdown and during the survey period |
| Food Security | Reduced food consumption and experiences of hunger during and after lockdown |

--------------------------------------------------------------

## 5. Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Core programming language for data analytics |
| Pandas | Data ingestion, manipulation, cleaning, aggregation and transformation |
| NumPy | Numerical operations and conditional calculations |
| Matplotlib | Statistical and exploratory data visualization |
| Seaborn | Distribution analysis, comparative visualization and correlation heatmaps |
| Plotly Express | Interactive and dynamic data visualization |
| Jupyter Notebook | Interactive development, analysis and documentation |
| IPython Display | Structured presentation of analytical outputs |
| CSV | Raw and processed dataset storage |
| GitHub | Project documentation and version control |

--------------------------------------------------------------

## 6. Project Workflow

The project follows a structured data analytics lifecycle.

```text
Raw Survey Dataset
        |
        v
Data Ingestion and Initial Inspection
        |
        v
Data Understanding and Feature Selection
        |
        v
Data Cleaning and Standardization
        |
        v
Numerical and Categorical Preprocessing
        |
        v
Outlier Detection and Treatment
        |
        v
Missing Value Treatment
        |
        v
Feature Engineering
        |
        v
Data Quality Validation
        |
        v
Cleaned Dataset Export
        |
        v
Exploratory Data Analysis
        |
        v
Statistical Analysis and Visualization
        |
        v
Key Insights and Conclusion
```
--------------------------------------------------------------

## 7. Data Cleaning and Preprocessing

The original dataset contained several real-world data quality challenges that required systematic preprocessing before analysis.

### 7.1 Data Ingestion and Structural Cleaning

- Imported the original CSV dataset using Pandas.
- Examined the dimensions, structure and contents of the raw dataset.
- Identified and excluded questionnaire header rows.
- Retained valid respondent records using numerical respondent identifiers.
- Selected 20 relevant features from the original 211 columns.
- Renamed selected columns using meaningful and consistent naming conventions.
- Reset the DataFrame index after structural cleaning.

### 7.2 Missing Value and Duplicate Analysis

- Identified missing values across selected variables.
- Calculated missing-value counts and percentages.
- Examined duplicate records and repeated respondent identifiers.
- Applied duplicate-handling procedures where necessary.
- Distinguished missing responses from valid zero values.
- Applied appropriate missing-value treatment based on variable characteristics.

### 7.3 Categorical Data Standardization

Categorical variables were examined and standardized to improve consistency and analytical reliability.

The standardization process included:

- Removing unnecessary leading and trailing whitespace.
- Normalizing repeated spaces.
- Applying consistent text capitalization.
- Mapping inconsistent location names.
- Standardizing educational categories.
- Normalizing employment status and occupational categories.
- Mapping gender response codes.
- Standardizing binary survey responses.
- Assigning meaningful categories to unreported information.

### 7.4 Numerical Data Cleaning

Numerical variables were converted into appropriate formats to support statistical analysis.

The major preprocessing operations included:

- Converting numerical strings into numeric data types.
- Handling mixed textual and numerical income representations.
- Converting income ranges into representative midpoint values.
- Standardizing valid no-income responses.
- Identifying invalid and non-numerical income entries.
- Handling negative income values.
- Validating age and family size.
- Validating family employment counts.
- Applying logical consistency checks between household size and employed family members.

### 7.5 Outlier Detection and Treatment

The Interquartile Range (IQR) method was used to identify statistical outliers in income-related numerical variables.

The IQR method measures the spread of the middle 50% of observations.

```text
IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR
```

Where:

- Q1 represents the first quartile or 25th percentile.
- Q3 represents the third quartile or 75th percentile.
- IQR represents the interquartile range.

Income values outside the calculated boundaries were treated using boundary-based capping.

This approach reduced the influence of extreme values while retaining respondent records.

Numerical distributions and box plots were examined before and after outlier treatment to evaluate the effect of preprocessing.

### 7.6 Missing Value Treatment

Numerical missing values were treated using appropriate median-based imputation.

Median imputation was selected because the median is generally less sensitive to extreme values and skewed distributions than the mean.

Additional logical corrections were applied to maintain consistency between related numerical variables.

Categorical missing information was represented using meaningful categories where appropriate, rather than assigning unsupported survey responses.

### 7.7 Final Data Quality Validation

The cleaned dataset was subjected to final validation checks to ensure analytical consistency.

Validation included:

- Respondent identifier checks.
- Duplicate record checks.
- Numerical data type verification.
- Missing-value assessment.
- Age range validation.
- Non-negative income validation.
- Positive family size validation.
- Family employment consistency checks.
- Numerical precision standardization.
- Final dataset dimension verification.

The processed dataset was exported as:

```text
cleaned_covid19_human_security.csv
```

--------------------------------------------------------------

## 8. Data Dictionary

### 8.1 Original Selected Features

| Column Name | Description |
|---|---|
| `respondent_id` | Unique respondent identifier |
| `location` | Geographical location of the respondent |
| `age` | Age of the respondent |
| `education` | Educational qualification |
| `gender_code` | Standardized gender category |
| `family_size` | Total number of family members |
| `employed_before_covid` | Number of employed family members before COVID-19 |
| `employed_after_covid` | Number of employed family members during the survey period |
| `household_income_2021` | Monthly household income during the 2021 survey period |
| `employment_status` | Employment status of the respondent |
| `current_job` | Current occupation |
| `previous_job` | Previous occupation |
| `income_after_covid` | Individual monthly income during the subsequent survey period |
| `income_before_covid` | Individual monthly income before COVID-19 |
| `income_during_lockdown` | Individual monthly income during lockdown |
| `paid_before_lockdown` | Reported payment status before lockdown |
| `reduced_food_consumption` | Whether food consumption was reduced |
| `recovered_previous_job` | Whether the respondent recovered their previous job |
| `hunger_during_lockdown` | Reported experience of hunger during lockdown |
| `hunger_after_lockdown` | Reported experience of hunger after lockdown |

### 8.2 Engineered Features

Feature engineering was performed to create additional variables that support comparative and relationship-based analysis.

| Engineered Feature | Description |
|---|---|
| `income_change` | Absolute change in individual income between the pre-pandemic and survey periods |
| `income_change_percentage` | Percentage change in individual income |
| `income_impact` | Classification of income as decreased, increased or unchanged |
| `employment_change` | Change in the number of employed family members |
| `family_employment_share_before` | Proportion of employed family members before COVID-19 |
| `family_employment_share_after` | Proportion of employed family members during the survey period |
| `age_group` | Categorized respondent age group |
| `income_change_during_lockdown` | Difference between lockdown income and pre-pandemic income |

### Feature Engineering Calculations

**Individual Income Change**

```text
Income Change = Survey Period Income - Pre-COVID Income
```

**Income Change Percentage**

```text
Income Change Percentage =
(Income Change / Pre-COVID Income) × 100
```

Percentage change is undefined when the pre-pandemic income is zero. Such cases are retained as missing values rather than assigning misleading percentages.

**Employment Change**

```text
Employment Change =
Employed Family Members After COVID
- Employed Family Members Before COVID
```

**Family Employment Share**

```text
Family Employment Share =
Number of Employed Family Members / Total Family Members
```

**Income Change During Lockdown**

```text
Lockdown Income Change =
Income During Lockdown - Income Before COVID
```

--------------------------------------------------------------

## 9. Exploratory Data Analysis

Exploratory Data Analysis was performed using the final cleaned dataset containing 2,830 respondent records and 28 features.
The analysis was organized into three major categories.

### 9.1 Univariate Analysis

Univariate analysis examines individual variables independently to understand their distributions, frequencies and statistical characteristics.

The analysis includes:

- Descriptive statistics of numerical variables.
- Respondent age distribution.
- Gender distribution.
- Educational qualification distribution.
- Family size distribution.
- Employment status distribution.
- Occupational distribution.
- Individual income impact categories.
- Previous job recovery.
- Food consumption reduction.
- Hunger during and after lockdown.

### 9.2 Bivariate Analysis

Bivariate analysis examines relationships and differences between two variables.

The analysis includes:

- Individual income comparison across pandemic reference periods.
- Family employment comparison before COVID-19 and during the survey period.
- Income changes across age groups.
- Gender-based differences in individual income changes.
- Relationship between family size and household income.
- Relationship between income impact and hunger during lockdown.
- Comparison of employment and income recovery patterns.

### 9.3 Multivariate Analysis

Multivariate analysis examines relationships involving multiple variables to identify more complex socioeconomic patterns.

The analysis includes:

- Combined influence of age and gender on individual income changes.
- Household income differences across age and gender categories.
- Combined relationship between income change, employment change and hunger.
- Relationships among demographic, employment and income variables.
- Spearman correlation analysis.
- Household income differences across age groups and hunger categories.
- Employment recovery across gender categories.
- Income change distribution across educational categories.

---

## 10. Statistical Analysis Techniques

The following statistical and analytical techniques were applied throughout the project.

| Technique | Application |
|---|---|
| Descriptive Statistics | Summarizing numerical characteristics |
| Mean | Measuring average income and employment levels |
| Median | Measuring central tendency in potentially skewed distributions |
| Frequency Analysis | Understanding categorical distributions |
| Percentage Analysis | Measuring proportional changes and category representation |
| Interquartile Range | Identifying and treating statistical outliers |
| Group-Based Aggregation | Comparing demographic and socioeconomic groups |
| Cross-Tabulation | Examining relationships between categorical variables |
| Pivot Tables | Summarizing multidimensional relationships |
| Spearman Correlation | Identifying monotonic relationships between numerical variables |
| Comparative Analysis | Evaluating changes across pandemic reference periods |

---

## 11. Data Visualization

The project uses Matplotlib, Seaborn and Plotly to communicate analytical findings through meaningful visual representations.

### Visualization Techniques

| Visualization | Analytical Purpose |
|---|---|
| Histograms | Understanding numerical distributions |
| Bar Charts | Comparing categories and aggregated values |
| Pie Charts | Examining proportional representation |
| Box Plots | Analyzing distributions, variability and outliers |
| Line Charts | Comparing income across pandemic reference periods |
| Grouped Bar Charts | Comparing multiple demographic and socioeconomic groups |
| Stacked Bar Charts | Examining categorical relationships and proportions |
| Scatter Plots | Exploring relationships between numerical variables |
| Heatmaps | Visualizing correlations and multidimensional patterns |
| Interactive Plotly Charts | Supporting dynamic exploration of analytical results |

### Interactive Visualizations

Plotly Express was used to provide interactive exploration of selected analytical questions, including:

- Geographical distribution of survey respondents.
- Representation of the top reported locations.
- Household income across age groups and hunger categories.
- Previous job recovery across gender categories.
- Individual income changes across educational categories.

---

## 12. Key Analytical Findings

The following findings were obtained from the final cleaned and processed dataset.

### 12.1 Widespread Reduction in Individual Income

| Income Impact | Respondents | Percentage |
|---|---:|---:|
| Decreased | 2,129 | 75.23% |
| Unchanged | 415 | 14.66% |
| Increased | 286 | 10.11% |
| **Total** | **2,830** | **100%** |

Approximately three-quarters of respondents experienced a reduction in individual monthly income in the processed dataset.

The overall average monthly income reduction was **₹4,484.92**, indicating substantial financial disruption.

### 12.2 Partial Economic Recovery Following Lockdown

| Reference Period | Average Monthly Income | Median Monthly Income |
|---|---:|---:|
| Before COVID-19 | ₹16,800.00 | ₹16,000 |
| During Lockdown | ₹5,768.39 | ₹5,000 |
| Subsequent Survey Period | ₹12,315.08 | ₹10,000 |

The analysis revealed:

- A 65.66% reduction in average individual income during lockdown.
- Partial income recovery during the subsequent survey period.
- Average survey-period income remained 26.70% below the pre-pandemic level.

These findings indicate that economic recovery remained incomplete during the survey period.

### 12.3 Decline in Household Employment

| Employment Indicator | Before COVID-19 | Survey Period |
|---|---:|---:|
| Total Employed Family Members | 6,152 | 5,440 |
| Average Employed Family Members | 2.17 | 1.92 |
| Average Family Employment Share | 49.39% | 44.04% |

The total number of employed family members declined by 712, representing an overall reduction of approximately **11.57%**.

The reduction in household employment participation indicates potential pressure on household earning capacity and financial stability.

### 12.4 Gender-Based Differences in Income Loss

Female respondents experienced greater average individual income reductions than male respondents in the processed dataset.

The average income loss among female respondents was approximately **1.83 times** that of male respondents.

The findings highlight differences in economic vulnerability across gender categories within the surveyed population.

### 12.5 Age-Based Economic Vulnerability

All age groups recorded negative average income changes.

- Respondents aged 46–60 experienced the highest average income reduction of ₹5,471.25.
- Respondents aged 18–25 experienced the lowest average income reduction of ₹3,519.33.
- Among respondents aged 18–60, average income losses progressively increased across successive age groups.

### 12.6 Combined Influence of Age and Gender

The multivariate analysis revealed that female respondents experienced greater average income reductions across most comparable age groups.

The largest gender difference was observed among respondents aged 18–25.

| Gender — Age 18–25 | Average Income Reduction |
|---|---:|
| Female | ₹5,073.35 |
| Male | ₹792.98 |

Female respondents aged 46–60 recorded the highest average income reduction among the age-gender combinations, amounting to ₹5,845.34.

### 12.7 Occupational Distribution and Employment Recovery

Street vendors and domestic workers were the two most frequently reported current occupations.

| Occupation | Respondent Count |
|---|---:|
| Street Vendor | 546 |
| Domestic Worker | 529 |

Regarding previous job recovery:

- 1,656 respondents reported recovering their previous jobs.
- 1,024 respondents reported not recovering their previous jobs.
- The remaining respondents had other or unreported response categories.

These findings demonstrate differences in employment recovery following lockdown.

### 12.8 Food Insecurity During and After Lockdown

| Food Security Indicator | Respondents | Percentage of Dataset |
|---|---:|---:|
| Experienced Hunger During Lockdown | 884 | 31.24% |
| Reduced Food Consumption | 1,384 | 48.90% |
| Experienced Hunger After Lockdown | 391 | 13.82% |

Although fewer respondents reported hunger after lockdown, food insecurity remained a concern during the recovery period.

Differences in missing and unreported responses should be considered when comparing these periods.

### 12.9 Relationship Between Income Reduction and Hunger

Among respondents with valid hunger information:

| Income Impact Category | Experienced Hunger During Lockdown |
|---|---:|
| Decreased Income | 40.38% |
| Increased Income | 34.85% |
| Unchanged Income | 33.78% |

Respondents experiencing income reductions reported the highest proportion of hunger during lockdown among the three income-impact categories.

### 12.10 Combined Employment and Income Losses

Within the decreased-income category:

| Indicator | Experienced Hunger | Did Not Experience Hunger |
|---|---:|---:|
| Average Income Change | -₹7,064.46 | -₹6,457.71 |
| Average Family Employment Change | -0.38 | -0.22 |

Respondents who experienced hunger recorded greater average income and employment reductions.

These findings indicate an association between economic disruption and household food insecurity.

### 12.11 Correlation Analysis

Spearman correlation analysis identified several important relationships among demographic, employment and income-related variables.

| Variable Relationship | Spearman Correlation |
|---|---:|
| Pre-COVID Income and Survey-Period Income | 0.70 |
| Survey-Period Individual Income and Household Income | 0.65 |
| Family Employment Before and After COVID-19 | 0.64 |
| Family Size and Pre-COVID Family Employment | 0.57 |
| Family Size and Survey-Period Family Employment | 0.47 |
| Family Size and Household Income | 0.21 |

The results indicate that individual earnings, household income and employment conditions are interconnected.

However, family size alone shows only a weak positive relationship with household income.

--------------------------------------------------------------

## 13. Final Dataset Quality

The preprocessing pipeline transformed the original questionnaire-based dataset into a structured dataset suitable for exploratory analysis.

| Metric | Raw Dataset | Final Cleaned Dataset |
|---|---:|---:|
| Rows | 2,835 | 2,830 |
| Columns | 211 | 28 |
| Selected Original Features | — | 20 |
| Engineered Features | — | 8 |
| Data Structure | Questionnaire-based | Structured analytical dataset |
| Categorical Values | Inconsistent | Standardized |
| Numerical Values | Mixed formats | Converted and validated |
| Income Outliers | Untreated | IQR-based treatment |
| Missing Values | Original missing responses | Treated according to variable characteristics |

The final dataset retains five undefined values in the income-change percentage feature where percentage calculations cannot be meaningfully performed.

--------------------------------------------------------------

## 14. Project Repository Structure

```text
COVID19-Human-Security-Data-Analytics/
│
├── COVID19_Human_Security.ipynb
│
├── Dataset with original missing values-Covid-19 and Human Security.csv
│
├── cleaned_covid19_human_security.csv
│
└── README.md
```

### File Description

| File | Description |
|---|---|
| `COVID19_Human_Security.ipynb` | Complete data cleaning, preprocessing, feature engineering, exploratory analysis, statistical analysis, visualizations and conclusions |
| `Dataset with original missing values-Covid-19 and Human Security.csv` | Original unimputed survey dataset |
| `cleaned_covid19_human_security.csv` | Final processed dataset containing 2,830 records and 28 columns |
| `README.md` | Project documentation, methodology, analytical findings and execution instructions |

--------------------------------------------------------------

## 15. Installation and Execution

### Prerequisites

Ensure that Python and Jupyter Notebook are installed on your system.

### Step 1: Clone the Repository

Clone this repository using the HTTPS URL available under the GitHub Code option.

```bash
git clone <repository-url>
```

Navigate to the downloaded project directory.

### Step 2: Install Required Libraries

Install the required Python libraries using the following command:

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter ipython
```

### Step 3: Verify Dataset Availability

Ensure that the original dataset and Jupyter Notebook are available in the same project directory.

The original dataset filename should be:

```text
Dataset with original missing values-Covid-19 and Human Security.csv
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
COVID19_Human_Security.ipynb
```

### Step 5: Execute the Notebook

Run all notebook cells sequentially from top to bottom.

The notebook performs:

1. Data ingestion and initial inspection.
2. Data cleaning and preprocessing.
3. Missing-value and outlier treatment.
4. Feature engineering.
5. Final data quality validation.
6. Cleaned dataset generation.
7. Exploratory data analysis.
8. Statistical analysis.
9. Static and interactive visualization.
10. Interpretation of analytical findings.

### Expected Output

Successful execution generates the cleaned dataset:

```text
cleaned_covid19_human_security.csv
```

The notebook also displays statistical summaries, analytical tables, visualizations and corresponding insights.

Interactive Plotly charts can be explored by executing the notebook in a compatible Jupyter environment.

--------------------------------------------------------------

## 16. Project Deliverables

The project delivers:

- A complete end-to-end data analytics notebook.
- A structured and cleaned socioeconomic survey dataset.
- Data dictionary and schema documentation.
- Documented data cleaning and preprocessing methodology.
- Statistical outlier detection and treatment.
- Missing-value analysis and treatment.
- Eight engineered analytical features.
- Univariate, bivariate and multivariate analysis.
- Static and interactive data visualizations.
- Statistical correlation analysis.
- Analytical insights and conclusions.
- Professional project documentation.
--------------------------------------------------------------
## 18. Conclusion

This project investigated the socioeconomic impact of COVID-19 on employment, individual income, household income and human security through comprehensive exploratory data analysis of 2,830 survey respondents.

The analysis revealed substantial reductions in individual earnings and household employment participation during the pandemic. Although income and employment showed signs of recovery during the subsequent survey period, economic recovery remained incomplete.

Demographic analysis identified differences in economic vulnerability across age and gender categories, while occupational analysis highlighted the representation of street vendors, domestic workers and platform-associated workers within the surveyed population.

The findings also demonstrated important associations between income reductions, employment losses and food insecurity, emphasizing the multidimensional nature of socioeconomic vulnerability.

Through systematic data cleaning, preprocessing, feature engineering, statistical analysis and visualization, this project demonstrates the practical application of Python-based data analytics techniques to real-world socioeconomic data.

The project highlights how data analytics can transform complex and inconsistent survey data into meaningful insights that support evidence-based understanding of social and economic challenges.

--------------------------------------------------------------

## 19. Skills Demonstrated

- Python Programming
- Data Cleaning
- Data Preprocessing
- Data Quality Assessment
- Missing Value Treatment
- Statistical Outlier Detection
- Feature Engineering
- Exploratory Data Analysis
- Descriptive Statistics
- Correlation Analysis
- Data Aggregation and Transformation
- Data Visualization
- Interactive Visualization
- Analytical Thinking
- Data Interpretation
- Technical Documentation
--------------------------------------------------------------

## 21. Dataset Source and Acknowledgements

**Dataset:** COVID-19 and Human Security

**Repository:** Mendeley Data

**Publication Date:** 8 January 2026

The original dataset and associated survey documentation are credited to their respective researchers and contributors.

This project uses the original unimputed survey dataset for educational and analytical purposes.

The data cleaning, preprocessing, feature engineering, statistical analysis, visualizations and interpretations presented in this repository were developed as part of the Data Analytics Final Project.

--------------------------------------------------------------

*Transforming raw data into meaningful insights through systematic data analytics, statistical exploration and effective visualization.*
