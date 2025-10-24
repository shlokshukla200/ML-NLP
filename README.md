# 🎬 Movie Review Sentiment Analysis using Naive Bayes (NLTK)

🧠 **A Natural Language Processing (NLP) project that performs sentiment analysis on movie reviews using the Naive Bayes Classifier from NLTK.**  
This implementation walks through every step — from data preprocessing to feature extraction and model evaluation — entirely using classical NLP techniques.

---

## 🧩 What is Sentiment Analysis?

**Sentiment Analysis** is the process of analyzing text data to determine the underlying emotional tone —  
whether a review, tweet, or comment expresses a **positive** 😊 or **negative** 😞 sentiment.

This project uses the **Naive Bayes algorithm** — a simple yet highly effective probabilistic classifier — to detect sentiment in movie reviews from the NLTK corpus.

---

## 🏗️ Project Structure

├── sentiment_analysis_nltk.py # Main implementation script
├── README.md # Project documentation

yaml
Copy code

---

## ⚙️ Libraries Used

- 🐍 **Python 3**  
- 🗣️ **NLTK (Natural Language Toolkit)** — for tokenization, stopword removal, and the movie reviews dataset  
- 📊 **FreqDist** — for creating word frequency distributions  
- 💡 **NaiveBayesClassifier** — for training the sentiment model  

---

## 🚀 Implementation Overview

### 1️⃣ Data Loading  
Load the **movie_reviews** dataset from NLTK, containing both positive and negative reviews.

### 2️⃣ Preprocessing  
- Convert all words to lowercase  
- Remove non-alphabetic tokens  
- Eliminate stopwords  
- Shuffle the dataset for randomness  

### 3️⃣ Feature Extraction  
- Identify the top **3000 most frequent words** as features  
- Represent each review as a dictionary of `{word: True/False}` pairs  

### 4️⃣ Training and Evaluation  
- Train a **Naive Bayes Classifier** on 80% of the data  
- Evaluate accuracy on the remaining 20%  
- Display the **most informative features** (words that best separate sentiments)

### 5️⃣ Custom Predictions  
Test your own movie reviews interactively using the trained model!

---

## 💻 Example Usage

```python
# Example custom reviews
review_1 = "This movie was absolutely fantastic! The acting was brilliant and the plot was gripping."
review_2 = "It was a complete waste of time. The story was boring and predictable."

print(predict_sentiment(review_1))  # Output: pos
print(predict_sentiment(review_2))  # Output: neg
📈 Sample Output
vbnet
Copy code
Downloading NLTK data...
Total negative reviews: 1000
Total positive reviews: 1000
Accuracy: 83.50%

Most Informative Features:
    bad = True                neg : pos    = 12.6 : 1.0
    excellent = True          pos : neg    = 11.2 : 1.0
    ...
    
--- Testing with Custom Reviews ---

Review: 'This movie was absolutely fantastic! The acting was brilliant and the plot was gripping.'
Prediction: pos

Review: 'It was a complete waste of time. The story was boring and predictable.'
Prediction: neg
