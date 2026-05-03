# 🧬 Cancer Prediction using Machine Learning

This project focuses on predicting whether a patient has cancer or not using machine learning models. It uses **Perceptron** and **Logistic Regression** algorithms to perform **binary classification** on a medical dataset.

---

## 🚀 Features

* Data preprocessing and cleaning
* Conversion of multi-level data into binary classification
* Implementation of:

  * Perceptron model
  * Logistic Regression model
* Model evaluation using:

  * Accuracy
  * Confusion Matrix
  * Classification Report
* Visualization using heatmaps
* Custom prediction on sample data

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* OpenPyXL (for Excel file handling)

---

## 📂 Project Structure

```id="proj-struct-cancer"
cancer-prediction-perceptron-logreg/
│
├── cancer_model.py              # Main ML script
├── cancer patient data sets.xlsx  # Dataset (local file)
├── README.md                   # Documentation
```

---

## ⚙️ How It Works

1. Load dataset from Excel file
2. Drop unnecessary columns (e.g., Patient ID)
3. Convert target variable (`Level`) into binary:

   * 0 → No Cancer
   * 1 → Cancer
4. Encode categorical features
5. Split data into training and testing sets
6. Train models:

   * Perceptron
   * Logistic Regression
7. Evaluate models using:

   * Accuracy
   * Confusion Matrix
   * Classification Report
8. Visualize results using heatmaps
9. Perform prediction on a sample input

---

## ▶️ Usage

1. Clone the repository:

```id="clone-cancer"
git clone https://github.com/your-username/cancer-prediction-perceptron-logreg.git
cd cancer-prediction-perceptron-logreg
```

2. Install dependencies:

```id="install-cancer"
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

3. Update dataset path in code:

```id="path-cancer"
df = pd.read_excel("your_dataset_path.xlsx", engine="openpyxl")
```

4. Run the script:

```id="run-cancer"
python cancer_model.py
```

---

## 📊 Example Output

```id="output-cancer"
=== PERCEPTRON RESULTS ===
Accuracy: 0.85

=== LOGISTIC REGRESSION RESULTS ===
Accuracy: 0.90
```

Confusion matrix heatmaps will be displayed for both models.

---

## 📌 Key Concepts

* Binary Classification
* Perceptron Algorithm
* Logistic Regression
* Data Preprocessing
* Feature Encoding
* Model Evaluation

---

## 💡 Future Improvements

* Add GUI (Tkinter / Streamlit)
* Perform feature selection & scaling
* Use advanced models (SVM, Random Forest)
* Hyperparameter tuning
* Deploy as a web application

---

## ⚠️ Note

* Ensure the dataset file path is correct before running
* Dataset is not included in the repository (if private data)

---

## 🤝 Contributing

Feel free to fork the project and improve it!

---

## 📜 License

This project is open-source under the MIT License.
