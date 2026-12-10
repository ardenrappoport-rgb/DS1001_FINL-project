# Completed final project — Arden Rappoport

- [Submission PDF (6 pages)](report/Final%20Project%20-%20Arden%20Rappoport.pdf)
- [Editable Word report](report/Final%20Project%20-%20Arden%20Rappoport.docx)
- [Executed notebook](Final_Project_Notebook.ipynb)
- Results are saved in results/, figures in images/, and actual Codespace/Copilot evidence in evidence/.

The notebook was restored to the original course starter, with only the requested placeholder substitutions. All 23 code cells executed successfully. The comparison in evidence/starter_code_audit.txt verifies that original code outside placeholders, comments, markdown, and cell order are preserved. The supplied two-argument loop tests k=1 through 10; k=2 has the highest accuracy (88.4369%), versus an 88.1504% no-signup baseline, with 11.70% signup recall. Even k values permit vote ties; k=9 is the strongest tested odd alternative. Scaling remains before the split, as provided. The starter's prevalence sum prints 5,074 positive cases rather than a proportion. The MetricFrame race table uses race_white (White versus other); the supplied race ratio block uses all race dummy columns. These limitations are discussed rather than changing the supplied code.

To reproduce, create/activate a Python environment, install requirements.txt, select that environment as the notebook kernel, and run all cells from the repository root. The data path is data/raw/bank_final.csv. Codespace used Python 3.14, pandas 2.3.3, and Fairlearn 0.15.0. pandas 2.3.3 preserves the object dtype expected by the supplied categorical chart loop; pandas 3 defaults to str and skips those charts with the unchanged selector.

Prepared with AI assistance for code, analysis, and report drafting. Real Copilot exchanges are retained; personal takeaway wording should be reviewed by the student. No Canvas submission is implied.

---
# DS1001_FINL-project

## Column Descriptions

`age`: The age of the customer. It represents the customer's age at the time of data collection and can provide insights into age-based banking behaviors and preferences. 

`job`: Refers to the occupation or job type of the customer, such as management, technician, student, unemployed, etc. It helps in understanding the employment profile of customers and its influence on banking activities. 

`marital`: Indicates the marital status of the customer, such as married, single, divorced, or widowed. Marital status can impact financial decision-making and banking needs. 

`education`: Describes the educational background of the customer, such as primary, secondary, tertiary, or unknown. It provides information on the level of education attained by customers and its potential correlation with banking behaviors. 

`race`: Individuals self-identified race 

`default`: Indicates whether the customer has defaulted on any previous loans or credit. It is a binary variable, with "yes" representing a customer who has defaulted and "no" representing a customer who has not. 

`balance`: The balance or account balance of the customer. It represents the amount of money held in the customer's account at the time of data collection. 

`housing`: Specifies whether the customer has a housing loan. It is a binary variable, with "yes" indicating a customer with a housing loan and "no" indicating a customer without one. 

`contact`: Refers to the communication contact method used for the customer, such as cellular, telephone, or unknown. It provides insights into the preferred communication channels for reaching customers. 

`duration`: The duration, in seconds, of the last contact made with the customer during the campaign. It provides information on the length of customer interactions. 

`contactndays`: The number of days that passed since the customer was last contacted in a previous campaign. If the customer was not contacted previously, the value is set to -1. 

`signed up`: It indicates whether the customer subscribed to a new credit card or not.  

 `gender`: Individuals self-identified gender 
