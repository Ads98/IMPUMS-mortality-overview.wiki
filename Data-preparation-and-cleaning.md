By default all data is stored in a parquet. Codework books will automatically convert this into a Pysaprk or pandas data frame for python analysis and an R data frame for R. Due to memory constraints impose by foundry all initial analysis is conducted in using Pysaprk. 

## Coding of IMPUMS variables 
Initial data ingestion and cleaning takes place in IIPUMS mortality analysis and forecasting under the analysis subsection (/SwissRe/sri_data_source_ipums/analysis/IPUMS mortality analysis and forecast).

More information on each individual data item can be found on the IPUMS portal: https://variable-search.ipums.org/#/
All continuous variables are stored in a float format whilst categorical data is One hot encoded 

## Mortailty status
The key outcome of interest was time to event for all-accuse mortality. Mortality status is given by the column MORTSTAT, whilst the time to event column is given by MORTDODY, which provides the year of death or censoring date. 

Due to changes in how morality status was obtained all individuals are right censored after 2014.

We calculate follow up (fu_time) time as censoring date or date of event - year of entry (YEAR).

# Invalid data entries

IPUMS uses inconsistent encodings for invalid and missing data, Depending on the value of interest and the data provider, IMPUMS using various. This can create challenges in ensuring data accuracy and uniformity during analysis. 

In order to ensure compellability across data sources and analysis models all invalid entries must be flagged as missing with a na or null value. 
A dictionary of key variable of interest along with the exited range and missing flag is provided as impums_dict.csv.
Encoding of missing values can be found in the cleaning and censoring workbook.

## Dichotomizing key variables
### Income
Income, given by INCIMP1, is categorized into distinct groups based on predefined income range. However, these values must first be adjusted for inflation to ensure a fair comparison across different recruitment periods. Based on IMPUMS guidelines all income values are adjusted based on the CPI for 2009 provided in the initial dataset. 

cleaning and censoring provides a customized UDF function to adjust each income bracket and reallocate individual into the appropriate group based on the adjusted vale ('Adjusted income')

### Education
Due to high collinearity and missing values education is further Dichotomized into broader categories to capture more induvial. These are defined as
1. School leaver
2. Elementary 
3. middle SCHOOL
4. high SCHOOL
5. bachelor degree
6. Post graduate degree

### Ethnicity
Ethnicity is provided in the 'RACEA' column of IMPUMS. Due to high collinearity between various encodings we Dichotomies ethnicity into 6 broad categories 
1. white
2. black
3. asian
4. mixed 
5. other
6. alaskan/native
 

### Smoking
Smoking status is provided under 'SMOKESTATUS2'. Missing values are encoded as na and we further stratify smokers into 3 groups
1. Never
2. Former 
3. Current

## Imputation of missing data
Due to large size of the dataset and computational constraints with imputing a large number of covariates we opted to perform single imputation using R's MICE package.

This is provided by the r_impute function in the feature subset selection notebook (<provide hyper link <>).
Ideally in the future we would like to perform multiple imputation for at least 5 iterations. This can be acavid by simply adjusting the M value, for the number of imputations, in the mice function. Figure 1 provides a propose framework for multiple imputation and subsequent analysis of the IPUMS data.


![image](https://github.com/user-attachments/assets/7fcc1fac-9871-438f-bf7e-7625a58a8342)
Figure 1: Conceptual overview of multiple imputation framework

