# 🏠 House Price Prediction Project
### Python + ML Practice (Independent Work)

## 📝 Problem Statement
The objective of this project is to build a Machine Learning model using **Linear Regression** to predict house prices. This project demonstrates the full workflow: data creation, exploratory data analysis, visualization, model training, and performance experimentation.

## 📊 Dataset Description
I created a custom dataset of 20 properties with the following features:
- **Sq_Ft:** The total interior space (ranging from 1,100 to 3,200).
- **Bedrooms:** Total count of rooms (ranging from 2 to 5).
- **Age:** How many years since the house was built or renovated.
- **Luxury_Score:** A 1-10 rating of the house's quality (added during Task 5).
- **Price (Target):** The market value of the property.

## 🤖 Model Used
I utilized **Scikit-Learn's Linear Regression** model. The data was split into **80% Training** and **20% Testing** sets to evaluate how the model performs on unseen data.

## 📈 Results
- **MAE (Mean Absolute Error):** [Insert your MAE value here, e.g., 5420.50]
- **R² Score:** [Insert your R2 score here, e.g., 0.94]
- **Feature Importance:** After analyzing the coefficients, **Square Footage (Sq_Ft)** was the most important feature. While the bedroom coefficient was numerically larger, the wide range of square footage had a much higher impact on the final price prediction.



## 💡 Conclusion
1. **Feature Impact:** Removing secondary features like 'Age' decreased the model's accuracy, proving that size isn't the only factor in price.
2. **Value of Quality:** Adding the 'Luxury Score' significantly improved the R² score, showing that subjective quality is a strong price driver.
3. **Overfitting Awareness:** Training on the full dataset resulted in a higher (but misleading) score. The train-test split is vital to ensure the model doesn't just memorize the data, but actually learns the patterns.

---
