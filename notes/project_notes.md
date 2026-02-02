Project: Personal Allergy \& Environmental Trigger Analytics System



This file will contain:

\- ideas

\- doubts

\- decisions

\- future modifications 

 	aqi integration

 	more columns

 	try vibecoding the gui if possible

 	try looking for pollen measures in that city for predictions based on prev experiences

 	see how diff seasons diff factors are affecting like the food and the pollution pollen n stuff



\- future column ideas

 	more foods

 	stuff about physical activity to know if that also triggers breathing difficulty

 	about any experience around flowers (for pollen)

 	about any exposure with heavy fragrances or lint or dust

 	add nose irritation column

 	add any sounds in the lung region and its severity on a scale of 0-5



\- Environment Dataset Schema (Frozen):

 	date (YYYY-MM-DD)

 	city

 	AQI

 	PM2\_5

 	PM10

 	temperature

 	humidity









### **Day 1 – Initial Observations:**



* Data loaded successfully
* All symptom severity values are within 0–5
* Dataset currently has 5 rows
* No missing values observed yet







### **Day 2 – Data Types:**



* Date column was stored as object
* Symptom severity columns are numeric
* Converted date column to datetime format using pd.to\_datetime() which now made it in datetime format and used dayfirst=True for DD-MM-YYYY format :P.
* Sorted data by date and reset index.
* Added data validation checks using assertions for symptom ranges and binary columns.
* Created rolling average and lag-based features to capture symptom trends over time.
* Initial comparison shows difference in average symptom score between citrus-consumed and non-consumed days. This is observational and not causal.







### **Day 3 – EDA Questions:**

* How do symptoms change over time?
* Are there visible trends or spikes?
* Do symptom scores differ on food-consumed days?
* Does medication usage coincide with symptom severity?
* Which symptom contributes most to total score?



* Plotted total symptom score over time to observe trends and fluctuations.
* Visualized distribution of total symptom scores to understand severity spread.
* Visual comparison between medication and non-medication days performed to observe symptom severity differences.
* Correlation matrix computed to understand relationships between individual symptoms and total score.







### **Day 4 – ENVIRONMENTAL DATA (AQI) DESIGN \& INTEGRATION:**

* AQI is used as a high-level indicator of air pollution, along with PM2.5 and PM10 for finer-grained analysis. These variables are used for correlation and risk pattern analysis, not medical diagnosis.
* Loaded environment dataset and converted date column to datetime.
* Merged symptom and environmental datasets using date and city as keys.
* Validated merged dataset for row consistency and missing environmental values.







### **Day 5 – AQI EDA + INTERACTION EFFECTS:**

* Verified AQI and particulate ranges using summary statistics.
* Scatter and trendline used to visually assess relationship between AQI and symptom severity.
* Explored lagged AQI to assess delayed environmental effects on symptoms.
* Interaction plot suggests AQI–symptom relationship may differ based on citrus consumption status.
* Visual interaction analysis performed to explore whether medication usage moderates AQI-related symptom severity.
* Computed correlation matrix to preview relationships between environmental variables and symptom measures.
* Visual exploration suggests AQI is associated with changes in symptom severity.
* Lagged AQI analysis indicates potential delayed environmental effects.
* Interaction plots suggest symptom responses may vary based on food intake and medication usage.
* All findings are observational and do not imply causation.





