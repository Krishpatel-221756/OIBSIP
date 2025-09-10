📧 Email Spam Detection using Machine Learning

This project demonstrates a **Machine Learning model** to detect whether an email is **Spam** or **Not Spam** using Natural Language Processing (NLP) techniques.

🚀 Features
- Preprocesses text data (removes stopwords, punctuation, converts to lowercase)
- Uses **TF-IDF Vectorization** for feature extraction
- Implements **Multinomial Naive Bayes** classifier
- Achieves high accuracy on spam detection

📂 Dataset
The dataset used is `spam.csv`, which contains labeled emails as **spam** or **ham** (not spam).

⚙️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- NLTK
- Matplotlib, Seaborn

📊 Model Workflow
1. Data Cleaning & Preprocessing  
2. Feature Extraction using TF-IDF  
3. Model Training (Naive Bayes)  
4. Model Evaluation (Accuracy, Confusion Matrix)  

🏃 Usage
Clone the repository and run in Jupyter Notebook:
```bash
git clone https://github.com/your-username/Email-Spam-Detection.git
cd Email-Spam-Detection
jupyter notebook Email_Spam_Detection.ipynb

