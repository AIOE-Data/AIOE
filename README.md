# AIOE and Related Datasets

This repository contains the data files produced by the project "Occupational, Industry, and Geographic Exposure to Artificial Intelligence: A Novel Dataset and Its Potential Uses" by Felten, Raj, and Seamans. 

The following briefly describes the datasets contained in the excel file "AIOE_DataAppendix.xlsx". For more information regarding the construction of the datasets, please see the draft, currently located here: https://onlinelibrary.wiley.com/doi/full/10.1002/smj.3286

If you use any of the AIOE data, please include the following citation:

Felten E, Raj M, Seamans R (2021) Occupational, industry, and geographic exposure to artificial intelligence: A novel dataset and its potential uses. Strategic Management Journal 42(12):2195–2217.

Below is a list of data posted on this page:
 
Data Appendix A: AIOE Scores by Occupation. Contains the constructed AIOE scores by occupation indexed by six-digit 2010 SOC code.

Data Appendix B: AIIE Scores by Industry. Contains the constructed AIIE scores by industry indexed by four-digit NAICS code.

Data Appendix C: AIGE Scores by Geography. Contains the constructed AIGE scores by county indexed by US FIPS code.

Data Appendix D: AI Application-Occupational Ability Matrix. Contains the application-ability relatedness matrix constructed using an mTurk survey. 

Data Appendix E: Standardized Ability-Level AI Exposure. Contains the standardized ability-level exposure to AI constructed by aggregating exposure across applications within ability.

The files within the input folder contain the code and underlying files that construct the data in the Data Appendix. 

In addition, we have added data and code to produce AIOE scores for the generative AI applications of image generation and language modeling. These files use the same 2010 SOC codes.

Note that the occupation codes are from the 2010 SOC, not the 2018 SOC. 88 of the 774 codes, including all of the computer occupations (15-1111 to 15-1199), do not exist in the 2018 SOC, so data coded to the 2018 SOC should be mapped with the BLS 2010 to 2018 SOC crosswalk before merging.

For  questions and comments regarding the datasets, please feel free to reach out at manavraj@wharton.upenn.edu or rseamans@stern.nyu.edu.
