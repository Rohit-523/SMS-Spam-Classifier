# SMS Spam Classifier 📩

A Machine Learning web application that classifies SMS messages as **Spam** or **Ham (Not Spam)** using a **Naive Bayes** model. The application is built with **Python** and deployed through **Streamlit** for an interactive user experience.

---

## 🚀 Features

* Classifies SMS messages as Spam or Ham
* Simple and interactive Streamlit web interface
* Text preprocessing using NLP techniques
* Machine Learning model built with Naive Bayes
* Fast and lightweight prediction system

---

## 🛠️ Tech Stack

* **Python**
* **Streamlit**
* **Scikit-learn**
* **Pandas**
* **NumPy**
* **NLTK**
* **Naive Bayes Algorithm**

---

---

## 📊 Dataset

The model is trained on the popular SMS Spam Collection Dataset containing labeled SMS messages:

* **Spam**: Unwanted promotional or fraudulent messages
* **Ham**: Legitimate messages

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/sms-spam-classifier.git
cd sms-spam-classifier
```

### 2. Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```


---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 🧠 Model Workflow

1. Data Cleaning and Preprocessing
2. Text Tokenization
3. Stopword Removal
4. Stemming
5. TF-IDF Vectorization
6. Training using Naive Bayes
7. Spam/Ham Prediction

---

---

## 📈 Future Improvements

* Deploy on Streamlit Cloud
* Add multiple ML algorithms for comparison
* Improve UI/UX
* Support email spam detection
* Add confidence score for predictions

---
