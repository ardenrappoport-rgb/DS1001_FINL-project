# Completed final project — Arden Rappoport

- [Submission PDF (6 pages)](report/Final%20Project%20-%20Arden%20Rappoport.pdf)
- [Editable Word report](report/Final%20Project%20-%20Arden%20Rappoport.docx)
- [Executed notebook](Final_Project_Notebook.ipynb)
- Results are saved in results/, figures in images/, and actual Codespace/Copilot evidence in evidence/.

The notebook was executed successfully in the project Codespace. Among ten tested odd k values, k=9 achieved 88.2764% accuracy, but the no-signup baseline achieved 88.1504% and signup recall was only 8.12%. This is an exploratory classroom comparison, not a deployment-ready model: k was selected on the test set, duration is unavailable before the call, and subgroup fairness requires further evaluation.

To reproduce, create/activate a Python environment, install requirements.txt, select that environment as the notebook kernel, and run all cells from the repository root. The data path is data/raw/bank_final.csv. Codespace used Python 3.14 and Fairlearn 0.15.0.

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
