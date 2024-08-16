# Light GBM and SHAP
Risk factors of interest were identified via feature importance rankings provided using SHAP values base don the output of a Light GBM model.

Implementation of feature selection cane be found in the IPUMS mortality analysis and forecasting code workbook (/SwissRe/sri_data_source_ipums/analysis)


![image](https://github.com/user-attachments/assets/88ae3c43-0ea1-4571-bb03-df1bd46086af)


![image](https://github.com/user-attachments/assets/157cb186-835d-4532-8e34-c8befafaa38f)



# Backward feature selection
We next aimed to perform a backward selection process to identify redundant features and reduce bias sin the feature selection process. A backwrads selection pipeline can be found in R's mfp[1] package. Work on introducing this to the IMPUMS analysis remain ongoing. 

[1] https://cran.r-project.org/web/packages/mfp/mfp.pdf