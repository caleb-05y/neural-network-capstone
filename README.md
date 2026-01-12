Slogan Classifier & Generator (Neural Network Capstone)# Slogan Classifier & Generator (Neural Network Capstone)

**End-to-end deep learning project building and evaluating LSTM-based models to generate industry-themed slogans and classify their corresponding industries.**

---

## 🧩 Project Overview

This project demonstrates the application of **natural language processing (NLP)** and **deep learning** to automate slogan creation and industry classification:

1. **Slogan Generator** – An LSTM-based model that generates creative, industry-specific slogans.
2. **Slogan Classifier** – An LSTM-based model that predicts the industry of a slogan.

The project combines **text preprocessing, sequence modeling, and neural network design** to produce functional NLP applications.

---

## ⚡ Key Features

- End-to-end **LSTM neural networks** for text generation and classification.
- Preprocessing with **spaCy** for tokenization and text normalization.
- **Word embedding** via Keras `Embedding` layers to capture semantic meaning.
- Handles **real-world industry slogans** and demonstrates model evaluation.
- **Integration of generator and classifier** for automated slogan creation and industry prediction.

---

## 🛠 Tools & Technologies

- **Python 3**
- **TensorFlow / Keras** – LSTM-based neural networks  
- **NumPy & Pandas** – Data manipulation and preprocessing  
- **spaCy** – Text tokenization and NLP preprocessing  
- **scikit-learn** – Train/test split and dataset preparation  

---

## 📊 Workflow

1. **Data Preprocessing**
   - Cleaned and normalized slogans
   - Combined industry context with slogans

2. **Tokenization & Sequence Generation**
   - Converted text to sequences
   - Padded sequences for neural network input

3. **Model Development**
   - Generator: 2-layer LSTM predicting next words
   - Classifier: 2-layer LSTM predicting industry labels

4. **Training & Evaluation**
   - Generator trained for 50 epochs to produce meaningful slogans
   - Classifier trained and validated with real-world data
   - Final accuracy demonstrates practical application potential

5. **Integration**
   - Generated slogans classified by industry to demonstrate full workflow

---

## 🔍 Sample Output

```text
Generated Slogan: internet web design digital marketing agency digital agency in pune india from sussex walk banbury managed
Predicted Industry: information technology and services
