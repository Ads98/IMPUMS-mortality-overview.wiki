## Cox proportional Hazard modeling

The association between all-cause mortality and our exposures of interest were assessed via Cox proportional Hazard (CPH) analysis , weighted using sample weight 'MORTWT', provided by IMPUMS. MORWT adjusts for survey design, non-response, and post-stratification factors, ensuring that the mortality analysis is representative of the overall population.

Each CPH model was adjusted using key risk factors identified through our feature selection process, the final set of risk factors consisted of:
AGE,  SEX, Alcohol consumption, family size, health insurance status, average daily hours of sleep, BMI, Hypertension, Chicken pox, Minutes of Moderate/various physical activity per week, Education, ethnicity, Annual income, Smoker status.

## Spline representation 
We measured the hazard ratio for each exposure on a continuous scale using spline model with 3 degrees of freedom. Analysis was conducted in R using the rcs package. 

## Partial dependance
We measured the the impact of each exposure on mortality rates using partial dependance plots. The probability of motility was estimated using a light GBM model and plotted against the exposure of interest on a continuous scale.  

Example code is provided in the IPUMS mortality analysis and forecast work book (/SwissRe/sri_data_source_ipums/analysis/)