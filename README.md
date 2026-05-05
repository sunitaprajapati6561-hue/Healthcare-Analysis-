<h1>🏥 Healthcare Data Analysis</h1>
<h2>🚀 Data Cleaning & Exploratory Data Analysis (EDA) using Python</h2>

<h3>📖 Project Overview</h3>

• Raw healthcare data is often inconsistent and unstructured, leading to unreliable insights.
<br>
• This project demonstrates a complete data cleaning and exploratory analysis pipeline using Python to transform raw healthcare records into meaningful and actionable insights.
<br>
💡 The focus is on improving data quality, patient understanding, and financial analysis.
<h3>🎯 Key Objectives</h3>
• 🧹 Clean and standardize inconsistent patient records
<br>

• 🔄 Convert raw data into analysis-ready format
<br>
• 📊 Perform exploratory data analysis (EDA)
<br>
• 💊 Identify trends in medical conditions & medication usage
<br>
• 💰 Analyze billing patterns and financial impact
<br>
• 📈 Visualize insights using statistical charts

<h3>📊 Dataset Summary</h3>
• 📁 Dataset: Healthcare Dataset.csv
<br>
• 📌 Records: 55,500+
<br>
• 📌 Features: 15 columns

<h4>🔹 Data Categories</h4>
• Demographics: Name, Age, Gender, Blood Type
<br>
• Clinical Info: Medical Condition, Doctor, Hospital, Test Results
<br>
• Financials: Insurance Provider, Billing Amount
<br>
• Logistics: Admission Type, Admission Date, Discharge Date, Room Number
<h3>🛠️ Tech Stack</h3>
<h4>| Tool       | Purpose                   |</h4>
| ---------- | ------------------------- |
<br>
| Python     | Data Cleaning & Analysis  |
<br>
| Pandas     | Data Manipulation         |
<br>
| Matplotlib | Data Visualization        |
<br>
| Seaborn    | Statistical Visualization |

<h3>🧹 Data Cleaning Process</h3>
• 🗑️ Removed 534 duplicate records
<br>
• 🔤 Standardized text data:
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Converted names to Title Case
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Cleaned column names (lowercase + underscores)
<br>
• 📅 Converted date columns:
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• date_of_admission
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• discharge_date → datetime format
<br>
• 🔍 Checked for missing values to ensure data quality

<h3>🔍 Key Insights</h3>
<h4>👥 Patient Demographics</h4>
• Gender distribution is almost equal
  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Male: 27,496
  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Female: 27,470
<br>
• Majority of patients fall in 50–65 age group

<h3>💊 Medical & Medication Analysis</h3>
<h4>| Condition    | Most Used Medication | Frequency |</h4>
<br>
| ------------ | -------------------- | --------- |
<br>
| Arthritis    | Aspirin              | 1,918     |
<br>
| Asthma       | Paracetamol          | 1,888     |
<br>
| Cancer       | Lipitor              | 1,922     |
<br>
| Diabetes     | Lipitor              | 1,893     |
<br>
| Hypertension | Ibuprofen            | 1,893     |
<br>
| Obesity      | Penicillin           | 1,893     |

<h3>💰 Financial Insights</h3>
• Average billing per patient: ~$25,539
<br>
• Patients with Obesity tend to have higher billing amounts

<h3>📈 Visualizations</h3>

• The project includes multiple visual insights:
<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  • 🔥 Heatmaps → Condition vs Medication correlation
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• 📉 Histograms → Age & billing distribution
<br>
<img width="580" height="491" alt="image" src="https://github.com/user-attachments/assets/8a428c3e-64ea-49f8-beae-f93e85299d53" />
<br>
<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/7242b112-60ab-48a3-b8d9-fbd65a852fca" />
<br>
<img width="627" height="455" alt="image" src="https://github.com/user-attachments/assets/fd5fa355-8a93-4823-b1c4-f6f6248dcf09" />
<br>
<img width="869" height="547" alt="image" src="https://github.com/user-attachments/assets/c8c1da6b-56ff-4898-b70f-aee522aefc48" />
<br>
<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/54a6a283-fdbc-4dfe-aea0-252c56f58d47" />
<br>
<h3>📁 Project Structure</h3>
<h4>📦 Healthcare-Data-Analysis</h4>
 ┣ 📄 Healthcare_Dataset.csv
<br>
┣ 📜 Data_Cleaning_EDA.ipynb
<br>
┣ 📊 Visualizations/
<br>
┗ 📄 README.md
<h3>🚀 How to Run</h3>
• Clone the repository
<br>
• git clone <your-repo-link>
<br>
• Install dependencies
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• pip install pandas matplotlib seaborn
<br>
• Run the notebook
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• jupyter notebook

<h3>🧠 Key Learnings</h3>
• Data cleaning is critical in healthcare analytics
<br>
• Small inconsistencies can lead to misleading conclusions
<br>
• EDA helps uncover hidden patient and financial patterns
<br>
• Visualization improves decision-making clarity
<h3>🏁 Conclusion</h3>

This project highlights the importance of transforming raw healthcare data into structured insights.
<br>
By applying proper data cleaning and EDA techniques, we gained a clearer understanding of:
<br>
• Patient demographics
<br>
• Medication trends
<br>
• Financial patterns
<h3>🧑‍💻 Author</h3>

Vikas Prajapati
<br>
📌 Aspiring Data Analyst
<br>
📌 Python | SQL | Power BI
