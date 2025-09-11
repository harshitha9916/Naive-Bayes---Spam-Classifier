# Naive Bayes Spam Classifier

## About the Project
This project implements a spam classifier using the Naive Bayes algorithm to distinguish between spam and non-spam (ham) messages.

## Dataset
- The dataset typically consists of labeled SMS or email messages.
- Each entry contains the message text and a label (spam or ham).
- Example datasets: UCI SMS Spam Collection or similar.

## Approach
**Data Preprocessing:**
- Clean and normalize the text data (lowercasing, removing punctuation, stopwords, etc.).
- Convert text to numerical features using techniques like Bag of Words or TF-IDF.

**Model Training:**
- Train a Naive Bayes classifier (e.g., MultinomialNB) on the processed data.

**Evaluation:**
- Evaluate the model using metrics such as accuracy, precision, recall, and F1-score.

**Prediction:**
- Use the trained model to classify new/unseen messages as spam or ham.

## Tech Stack
- Programming Language: Python
- Libraries: scikit-learn, pandas, numpy, nltk (for text processing)
- Jupyter Notebook (optional, for interactive development)

## How to Run
1. **Clone the repository:**
	```bash
	git clone <repo-url>
	cd Naive-Bayes---Spam-Classifier
	```

2. **Install dependencies:**
	```bash
	pip install -r requirements.txt
	```

3. **Run the main script or notebook:**
	```bash
	python spam_classifier.py
	```
	or open and run the notebook:
	```bash
	jupyter notebook Naive\ Bayes\ Spam\ Email\ Classifier.ipynb
	```

4. (Optional) Update the dataset path in the script or notebook if needed.