📊 Sales Prediction using Machine Learning
📌 Project Overview

This project predicts Sales revenue based on advertising investments in TV, Radio, and Newspaper using Linear Regression.
The goal is to understand how different marketing channels influence sales and build a predictive model for future planning.

🚀 Features

Data Exploration & Cleaning

Correlation & Visualization of features

Train-Test Split (80-20)

Linear Regression Model Training

Model Evaluation (MSE, R² Score)

Prediction for new ad investments

🛠️ Tech Stack

Python

Pandas, NumPy – Data handling

Matplotlib, Seaborn – Visualization

Scikit-learn – Machine Learning

📂 Dataset

The dataset (Advertising.csv) contains:

TV → Advertising spend on TV (in thousands)

Radio → Advertising spend on Radio (in thousands)

Newspaper → Advertising spend on Newspaper (in thousands)

Sales → Sales generated (in thousands of units)

📈 Results & Insights

TV & Radio have a strong positive correlation with Sales.

Newspaper has less influence compared to TV & Radio.

The Linear Regression model achieved a good R² score, meaning it explains most of the variance in sales.

📊 Visualizations
🔹 Pairplot – Relationship between Ads & Sales

🔹 Correlation Heatmap

🔹 Actual vs Predicted Sales

🧪 Example Prediction
sample = pd.DataFrame({'TV':[100], 'Radio':[20], 'Newspaper':[10]})
predicted_sales = model.predict(sample)
print("Predicted Sales:", predicted_sales[0])


✅ If a company spends 100k on TV, 20k on Radio, and 10k on Newspaper, the model predicts the sales.

📌 Conclusion

TV and Radio ads are the most effective channels.

Newspaper ads contribute less to sales.

The model can be used by companies to optimize ad budgets and maximize sales revenue.

👨‍💻 Author

Patel Abhishek Omprakash

📍 Frontend Web Developer | Data Science Enthusiast

