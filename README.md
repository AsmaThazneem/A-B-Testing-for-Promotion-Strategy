# A-B-Testing-for-Promotion-Strategy
 Dataset
- Source: Synthetic dataset  
- Size: 10,000 users  
- Columns:
  - `user_id`: Unique ID for each user  
  - `group`: Group A or B (indicating which promotion they received)  
  - `made_purchase`: 1 if the user made a purchase, 0 otherwise

---

 Exploratory Data Analysis (EDA)
- Distribution of users across groups  
- Conversion rate comparison between the two groups  
- Bar chart visualization of conversion rates  

---

 Statistical Test
 Test Used: Chi-Square Test of Independence

- Null Hypothesis (H₀): There is no difference in conversion rates between the two promotional offers.  
- Alternate Hypothesis (H₁)**: There is a difference in conversion rates between the two promotional offers.  
- p-value: 0.00017  
- Confidence Level: 95%

Since p-value < 0.05, we reject the null hypothesis.

---

Insight Based on Business Problem
The BOGO offer resulted in a **higher conversion rate** than the 10% Off offer. The difference is statistically significant, suggesting that the BOGO promotion is more effective at driving user purchases.

---

Recommendation
It is recommended that the company prioritize the BOGO promotion in future campaigns, as it has demonstrated greater success in converting users. This strategy is likely to yield better marketing outcomes and a higher return on investment.

---

 Tools Used
- Python
- Pandas
- Matplotlib / Seaborn
- SciPy (Chi-Square Test)
