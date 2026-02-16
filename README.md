📊 Users Data Analysis Capstone Project
📌 Project Overview

This project performs an end-to-end data analysis on user data retrieved from the DummyJSON Users API.

The goal is to demonstrate:

Data Collection from API

Data Cleaning & Preparation

Exploratory Data Analysis (EDA)

Statistical Insights

Data Visualization

Correlation Analysis

Dataset Source:
DummyJSON Users API
https://dummyjson.com/users?limit=100

🛠️ Technologies Used

Python

Pandas

Requests

Matplotlib

Seaborn

📥 Data Collection

Data was collected using the requests library with pagination to retrieve 100 users from the API.

The JSON response was normalized using pd.json_normalize() to flatten nested structures.

🧹 Data Cleaning & Preparation

The following steps were performed:

Removed unnecessary columns (e.g., maidenName)

Removed sensitive data:

password

ssn

ein

bank.cardNumber

bank.iban

crypto.wallet

macAddress

ip

Converted birthDate to datetime format

Checked and handled missing values in:

age

height

weight

Validated age accuracy by recalculating age from birthDate

📊 Key Insights

Average Age: ~31.70 years

Average Age by Gender:

Female: ~29.73

Male: ~33.83

Gender distribution analyzed

Top 10 cities identified (Phoenix ranked highest)

Average Height and Weight calculated

Correlation between age and height/weight:

Age vs Height: Weak negative correlation

Age vs Weight: Weak negative correlation

This indicates no strong linear relationship between age and height or weight in this dataset.

📈 Visualizations

The project includes:

Age distribution histogram

Average age by gender (bar chart)

Gender count plot

Top 10 cities (bar chart)

Height vs Weight comparison

Regression plots for:

Age vs Height

Age vs Weight

📌 Conclusion

The analysis shows:

Balanced gender distribution

Most users located in Phoenix

No significant correlation between age and height/weight

Clean and well-structured dataset ready for further modeling

This project demonstrates practical data analysis workflow including API integration, cleaning, EDA, and visualization.

💼 Author

Ahmed
Junior Data Engineer
