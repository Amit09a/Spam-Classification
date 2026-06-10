# SMS Spam Classifier

## Overview

This project is a Machine Learning-based SMS Spam Detection System that classifies text messages as **Spam** or **Ham (Not Spam)**. The model is trained on a labeled SMS dataset and uses Natural Language Processing (NLP) techniques for text preprocessing and feature extraction.

## Features

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Text transformation using NLP
* Feature extraction using TF-IDF Vectorization
* Spam/Ham classification using Machine Learning
* Model serialization using Pickle for deployment

## Dataset

The project uses the SMS Spam Collection Dataset containing SMS messages labeled as:

* **Ham** – Legitimate messages
* **Spam** – Unwanted promotional or fraudulent messages

### Dataset Columns

| Column | Description                 |
| ------ | --------------------------- |
| target | Message category (Spam/Ham) |
| text   | SMS message content         |

## Data Preprocessing

The following preprocessing steps are performed:

1. Removal of unnecessary columns.
2. Renaming dataset columns.
3. Encoding target labels using Label Encoding.
4. Removing duplicate records.
5. Text cleaning:

   * Lowercasing
   * Tokenization
   * Removing stopwords
   * Removing punctuation
   * Stemming using Porter Stemmer

## Exploratory Data Analysis

EDA includes:

* Class distribution visualization
* Message length analysis
* Word count analysis
* Character count analysis
* Identification of frequently occurring spam and ham words

## Feature Engineering

Text messages are converted into numerical vectors using:

* **TF-IDF Vectorizer**

  * Maximum features: 3000

## Machine Learning Models

The following classifiers were explored:

* Gaussian Naive Bayes
* Multinomial Naive Bayes
* Bernoulli Naive Bayes

### Final Model

**Multinomial Naive Bayes** was selected as the final model due to its strong performance on text classification tasks.

## Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Matplotlib
* NLTK
* Scikit-learn
* Pickle

## Project Structure

```text
SMS-Spam-Classifier/
│
├── spam.csv
├── sms spam detection.ipynb
├── vectorizer.pkl
├── model.pkl
├── README.md
│
└── requirements.txt
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/SMS-Spam-Classifier.git
cd SMS-Spam-Classifier
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
sms spam detection.ipynb
```

## Model Usage

Load the saved model and vectorizer:

```python
import pickle

model = pickle.load(open("model.pkl", "rb"))
vectorizer = pickle.load(open("vectorizer.pkl", "rb"))

message = ["Congratulations! You have won a free lottery ticket."]
vector = vectorizer.transform(message)

prediction = model.predict(vector)

if prediction[0] == 1:
    print("Spam")
else:
    print("Ham")
```

## Results

The model successfully classifies SMS messages into spam and non-spam categories using TF-IDF features and Naive Bayes classification.

## Future Improvements

* Deploy as a web application using Flask or Streamlit
* Experiment with advanced models such as:

  * Random Forest
  * XGBoost
  * Support Vector Machines
* Use deep learning approaches (LSTM/BERT)
* Add real-time SMS classification interface

## Author

**Amit Meena**

If you found this project useful, consider giving it a ⭐ on GitHub.
