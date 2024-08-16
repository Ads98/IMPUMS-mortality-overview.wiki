# G computation 


G computation is a statistical technique used in counterfactual analysis to estimate causal effects in observational studies. It provides a framework for estimating the effect of a treatment or intervention by comparing outcomes that would occur under different treatment scenarios. An overview of the G computation pipeline for a counterfactual analysis in insured vs uninsured population is provided in figure 1.  

Results from the G computation remain preliminary and more work is required to ensure the code is robust and stable. 
An implantation o G computation for IPUMS can be found in the regression_counter_factual function inside the IPUMS mortality analysis and forecasting work book (/SwissRe/sri_data_source_ipums/analysis/).Ideally we will need to form some form of propensity matching or randomization to Bette meet the underlying assumptions for counterfactual analysis. 

![image](https://github.com/user-attachments/assets/a1e07ebd-11b1-4af4-825d-f56cfaf1c023)
