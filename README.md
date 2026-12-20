# Nigeria's Economic Performance: A Data-Driven Analysis (2000–2024)

## 1. Project Overview

This project examines Nigeria's economic performance between 2000 and 2024 using selected macroeconomic indicators obtained from the World Bank.

The analysis explores trends in GDP growth, inflation, GDP per capita and population. It also investigates the relationship between inflation and GDP growth using correlation analysis and simple linear regression.

The project demonstrates the application of Python, statistical methods and data visualization in understanding economic trends.

## 2. Research Questions

1. How has Nigeria's GDP growth changed between 2000 and 2024?
2. What patterns can be observed in Nigeria's inflation rate?
3. How has real GDP per capita evolved?
4. How has Nigeria's population changed?
5. Is there an observable relationship between inflation and GDP growth?

## 3. Project Objectives

- Collect Nigerian economic indicators from the World Bank.
- Organize and examine the collected dataset.
- Analyze historical trends in selected economic indicators.
- Apply descriptive and inferential statistical techniques.
- Visualize economic trends and interpret the findings.

## 4. Data Source

**Source:** World Bank Open Data

**Country:** Nigeria

**Study Period:** 2000–2024

### Selected Indicators

| Indicator | World Bank Code |
|---|---|
| GDP Growth (annual %) | NY.GDP.MKTP.KD.ZG |
| Inflation (annual %) | FP.CPI.TOTL.ZG |
| GDP per Capita (constant US$) | NY.GDP.PCAP.KD |
| Population, Total | SP.POP.TOTL |
| Unemployment (% of labour force) | SL.UEM.TOTL.ZS |

## 5. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- GitHub
- World Bank API

## 6. Methodology

The analysis followed these stages:

1. Data collection through the World Bank API.
2. Data organization and transformation using Pandas.
3. Data quality assessment.
4. Descriptive statistical analysis using `describe()`.
5. Exploratory data analysis and visualization.
6. Correlation analysis.
7. Simple linear regression examining inflation and GDP growth.

## 7. Key Findings

### GDP Growth

Nigeria's GDP growth experienced considerable fluctuations throughout the study period. Growth was relatively strong in the early 2000s but generally weakened during the 2010s. Negative growth was observed in 2016 and 2020, followed by a return to positive growth.

### Inflation

Inflation fluctuated considerably over the period. A particularly sharp increase occurred from 2020, with the inflation rate reaching approximately 33% in 2024.

### GDP per Capita

Real GDP per capita generally increased between 2000 and 2014–2015. It subsequently declined, reaching a lower level around 2021, before showing some recovery towards 2024.

### Population

Nigeria's population increased consistently throughout the study period, rising from approximately 126 million in 2000 to approximately 233 million in 2024.

### Decade Comparison

| Indicator | 2000s Mean | 2010s Mean | 2020s Mean |
|---|---:|---:|---:|
| GDP Growth (%) | 7.68 | 3.65 | 1.29 |
| Inflation (%) | 12.33 | 11.80 | 21.39 |
| GDP per Capita (US$) | 1,823.57 | 2,454.16 | 2,258.98 |
| Population | 143.5m | 188.2m | 223.2m |

The decade comparison indicates declining average GDP growth and higher average inflation in the 2020s. Average GDP per capita increased in the 2010s but was lower in the 2020s.

The 2020s figures cover only five years (2020–2024), compared with ten years for each preceding decade.

## 8. Correlation and Regression Analysis

Pearson and Spearman correlation methods were used to investigate the relationship between inflation and GDP growth.

| Statistical Measure | Result |
|---|---:|
| Pearson Correlation | -0.143 |
| Pearson P-value | 0.496 |
| Spearman Correlation | -0.199 |
| Spearman P-value | 0.340 |
| Regression Slope | -0.098 |
| R-squared | 0.0204 |
| Regression P-value | 0.496 |

The results indicate a weak negative association between inflation and GDP growth.

However, both correlation tests and the regression analysis produced p-values greater than 0.05. Therefore, the analysis did not establish a statistically significant relationship between the two indicators.

The regression model explained approximately 2.04% of the observed variation in GDP growth.

These results do not establish a causal relationship.

## 9. Visualizations

The project includes visualizations of:

- Nigeria's GDP growth trend.
- Nigeria's inflation rate.
- Nigeria's GDP per capita.
- Nigeria's population growth.

## 10. Limitations

- The analysis is based on selected macroeconomic indicators.
- Some economic indicators may have missing observations or methodological limitations.
- The study uses historical data and does not establish causal relationships.
- The regression analysis examines only a simple relationship between inflation and GDP growth.

## 11. Conclusion

This project explored Nigeria's economic performance between 2000 and 2024 using selected economic indicators.

The analysis revealed considerable fluctuations in GDP growth and inflation, sustained population expansion, and changes in real GDP per capita over the study period.

Correlation and regression results indicated a weak negative association between inflation and GDP growth, without sufficient statistical evidence of a significant relationship.

Overall, the project demonstrates how statistical analysis and data visualization can be applied to investigate economic trends and communicate findings.

## 12. Author

**Adelakin Sodiq Bolaji**

Statistics Graduate | Data Analyst and Aspiring Data Scientist

This project forms part of my practical learning journey in Data Analytics and Data Science.
