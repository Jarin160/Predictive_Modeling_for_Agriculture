# Predictive Modeling for Agriculture 

## Project Goal
- To **build and evaluate machine learning models** to predict the **optimal crop type** based on various environmental and soil parameters.  
- By leveraging data-driven insights, this system helps farmers make informed decisions on crop selection to maximize yield and sustainability.

---
 

### Features:
- **N (Nitrogen):** Soil nitrogen content  
- **P (Phosphorus):** Soil phosphorus content  
- **K (Potassium):** Soil potassium content  
- **Temperature:** Average environmental temperature (°C)  
- **Humidity:** Relative humidity (%)  
- **pH:** Soil pH level  
- **Rainfall:** Annual rainfall (mm)  

### Target:
- **Label:** Type of crop suitable for the given conditions  

---

### Feature Engineering
To improve model performance, several **derived features** were created:

| Feature | Description |
|----------|--------------|
| `NPK` | Average of Nitrogen, Phosphorus, and Potassium |
| `N/P`, `N/K`, `P/K` | Ratios of nutrients to explore their relative importance |
| `temp_humid_interaction` | Interaction between temperature and humidity |
| `hum_rain_interaction` | Interaction between humidity and rainfall |
| `temp_hum_difference` | Difference between temperature and humidity |
| `rainfall_level` | Categorized rainfall into “Low”, “Medium”, “High”, “Very High” |
| `ph_category` | Classified pH as “Acidic”, “Neutral”, or “Alkaline” |
| `temp_rain_interaction` | Interaction between temperature and rainfall |
| `ph_rain_interaction` | Interaction between pH and rainfall |

---

### Data Preprocessing
Data preprocessing ensures that the dataset is clean and ready for training:

- Split data into **75% for training** and **25% for testing** sets using `train_test_split`.  
- Encode target labels using **LabelEncoder**.  
- Scale numerical features using **MinMaxScaler** to normalize ranges.  
- Encode categorical features using **OrdinalEncoder**.  

---

### Modeling
Several **classification algorithms** were implemented and evaluated:

- **Logistic Regression**  
- **Decision Tree Classifier**  
- **Random Forest Classifier**  
- **Gradient Boosting Classifier**  
- **XGBoost Classifier**

### Each model’s performance was measured using:
- Accuracy  
- Precision  
- Recall  
- F1-Score  

## Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
