# 📚 Project Knowledge — Amazon Review Sentiment Analysis

This page explains the key Machine Learning and Natural Language Processing concepts used in the **Amazon Review Sentiment Analysis** project.

The purpose is to understand not only **how the project was built**, but also **why each technique was selected**.

---

# 1. What is Sentiment Analysis?

**Sentiment Analysis** is an NLP technique used to identify the opinion or emotional tone expressed in a text.

For this project, customer reviews are classified into three categories:

```text
Positive
Negative
Neutral
```

### Example

```text
Review:
"I absolutely love this product. The quality is excellent."

Prediction:
Positive
```

```text
Review:
"The product stopped working after two days."

Prediction:
Negative
```

```text
Review:
"The product arrived yesterday."

Prediction:
Neutral
```

---

# 2. Why is NLP Required?

Customer reviews are written in natural human language, while traditional Machine Learning algorithms work with numerical data.

Therefore, the text must first be converted into numerical features.

The basic process is:

```text
Human Language
      ↓
Text Preprocessing
      ↓
Numerical Representation
      ↓
Machine Learning Model
      ↓
Prediction
```

In this project, **TF-IDF** is used to convert text into numerical vectors.

---

# 3. Text Preprocessing

Raw customer reviews may contain unnecessary information such as:

* HTML tags
* URLs
* Special characters
* Extra spaces
* Uppercase/lowercase variations

Preprocessing helps reduce noise and creates a cleaner input for the model.

### Main preprocessing steps

```text
Raw Text
   ↓
Lowercase Conversion
   ↓
HTML Tag Removal
   ↓
URL Removal
   ↓
Special Character Removal
   ↓
Whitespace Normalization
   ↓
Clean Text
```

### Example

```text
Before:
"This PRODUCT is <b>AMAZING!</b> Visit https://example.com"

After:
"this product is amazing visit"
```

---

# 4. Why Convert Text to Lowercase?

Machine Learning models may treat uppercase and lowercase versions of the same word as different tokens.

For example:

```text
Good
good
GOOD
```

Converting everything to lowercase makes the representation more consistent.

```text
Good → good
GOOD → good
good → good
```

---

# 5. What is TF-IDF?

**TF-IDF** stands for:

> Term Frequency – Inverse Document Frequency

It is a popular technique for converting text into numerical features.

TF-IDF gives higher importance to words that are useful for distinguishing documents and lower importance to words that appear frequently across many documents.

---

# 6. Term Frequency (TF)

Term Frequency measures how frequently a word appears in a document.

For example:

```text
Review:
"good product and good quality"
```

The word **good** occurs multiple times, so its term frequency is relatively high.

---

# 7. Inverse Document Frequency (IDF)

IDF reduces the importance of words that occur in many documents.

Common words that appear in almost every review provide less information for classification.

TF-IDF therefore combines:

```text
TF × IDF
```

to calculate the importance of a term.

---

# 8. Why TF-IDF Instead of Simple Word Counts?

A simple Bag-of-Words representation mainly counts how often words occur.

TF-IDF goes one step further by considering how important a word is across the complete collection of reviews.

For sentiment analysis, this can help distinguish words such as:

```text
excellent
amazing
terrible
poor
disappointed
```

---

# 9. What are N-Grams?

An **N-gram** is a sequence of N consecutive words.

This project uses:

* Unigrams
* Bigrams
* Trigrams

### Unigram

One word:

```text
"very"
"good"
"product"
```

### Bigram

Two consecutive words:

```text
"very good"
"good product"
```

### Trigram

Three consecutive words:

```text
"very good product"
```

---

# 10. Why Use N-Grams?

Using only individual words may lose important context.

Consider:

```text
"not good"
```

The word **good** alone may indicate positive sentiment.

But:

```text
"not good"
```

is clearly negative.

Bigrams allow the model to capture this type of word combination.

Using unigrams, bigrams, and trigrams gives the model more contextual information than using individual words alone.

---

# 11. What is Sublinear TF Scaling?

Sublinear TF scaling reduces the effect of very frequent words.

Instead of using the raw term frequency directly, a logarithmic transformation can be used.

Conceptually:

```text
TF = 1 + log(TF)
```

This prevents words that occur many times in a document from receiving disproportionately high importance.

---

# 12. Why Linear SVM?

The project uses **Linear Support Vector Machine (Linear SVM)** for classification.

SVM attempts to find a decision boundary that separates different classes.

For this project, the classes are:

```text
Positive
Negative
Neutral
```

After TF-IDF converts the reviews into numerical vectors, Linear SVM learns boundaries between these classes.

---

# 13. How Linear SVM Works

Conceptually:

```text
             TF-IDF Features
                    ↓
            Linear SVM Model
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Positive      Neutral     Negative
```

The model learns from labelled training examples and uses the learned decision boundaries to classify new reviews.

---

# 14. Why Linear SVM is Suitable for Text Classification?

Text datasets can contain a very large number of features because every word or n-gram can become a feature.

TF-IDF can therefore create a **high-dimensional feature space**.

Linear SVM is commonly useful for this type of problem because it can work effectively with high-dimensional sparse text features.

---

# 15. What is GridSearchCV?

**GridSearchCV** is used to find the best hyperparameter combination for a Machine Learning model.

Instead of manually selecting parameters, GridSearchCV tests multiple combinations.

Conceptually:

```text
Parameter Combination 1
Parameter Combination 2
Parameter Combination 3
Parameter Combination 4
          ↓
      GridSearchCV
          ↓
Best Configuration
```

This helps optimize the model systematically.

---

# 16. What is Cross-Validation?

Cross-validation is a technique used to evaluate how well a Machine Learning model is likely to perform on unseen data.

This project uses:

**5-Fold Stratified Cross-Validation**

The data is divided into five folds.

```text
Fold 1
Fold 2
Fold 3
Fold 4
Fold 5
```

The model is trained and validated multiple times using different folds.

---

# 17. Why Stratified Cross-Validation?

In classification problems, different classes may not have exactly the same number of examples.

Stratification helps maintain approximately the same class distribution in each fold.

For this three-class problem:

```text
Positive
Negative
Neutral
```

each fold attempts to preserve the class proportions.

This makes the evaluation more reliable.

---

# 18. Why Macro F1-Score?

The project uses **Macro F1-Score** as the optimization metric.

Macro F1 calculates the F1-Score separately for each class and then calculates the average.

Conceptually:

```text
Macro F1 =
(F1 Positive + F1 Negative + F1 Neutral) / 3
```

This gives equal importance to each sentiment class.

---

# 19. Precision vs Recall

### Precision

Precision answers:

> "Of the reviews predicted as a particular class, how many were actually that class?"

### Recall

Recall answers:

> "Of all the actual reviews belonging to a class, how many did the model correctly identify?"

Both metrics are important for evaluating a classification model.

---

# 20. What is F1-Score?

F1-Score combines Precision and Recall.

It is useful when we want a balance between:

* Precision
* Recall

Formula:

```text
F1 = 2 × (Precision × Recall)
     ----------------------------
       Precision + Recall
```

A higher F1-Score generally indicates a better balance between Precision and Recall.

---

# 21. Why Not Use Accuracy Alone?

Accuracy tells us the overall percentage of correct predictions.

However, for multi-class classification, looking only at Accuracy may hide poor performance on an individual class.

For example, a model could achieve good overall Accuracy while performing poorly on the Neutral class.

Therefore, this project considers:

```text
Accuracy
Precision
Recall
F1-Score
```

and specifically uses **Macro F1-Score** for model optimization.

---

# 22. What is a Confusion Matrix?

A confusion matrix shows how predictions are distributed across the actual classes.

For a three-class problem:

```text
                 Predicted
              P       N       Ne
Actual P      ✓       ✗       ✗
Actual N      ✗       ✓       ✗
Actual Ne     ✗       ✗       ✓
```

It helps identify which sentiment classes the model is confusing with each other.

---

# 23. What is Model Serialization?

After training, the model does not need to be trained every time the application starts.

The trained model is saved using **Joblib**.

```text
Trained Model
      ↓
Serialization
      ↓
sentiment_model.pkl
```

The Streamlit application can then load the saved model and make predictions.

---

# 24. Why Save the Model?

Saving the trained model provides several advantages:

* No need to retrain every time.
* Faster application startup.
* Easy deployment.
* Consistent predictions.
* Model can be reused in another application.

---

# 25. How the Streamlit Application Works

The deployed application follows this workflow:

```text
User enters review
        ↓
Text preprocessing
        ↓
TF-IDF transformation
        ↓
Saved Linear SVM model
        ↓
Sentiment prediction
        ↓
Confidence visualization
        ↓
Result displayed
```

The application provides an interactive interface for real-time sentiment analysis.

---

# 26. What Happens When a User Enters a New Review?

Suppose the user enters:

```text
"The product is excellent and I really love it."
```

The application performs the following steps:

### Step 1 — Preprocessing

The text is cleaned.

### Step 2 — TF-IDF

The cleaned text is converted into the same feature representation used during training.

### Step 3 — Prediction

The saved Linear SVM model receives the numerical representation.

### Step 4 — Result

The application displays the predicted sentiment.

```text
Positive
```

---

# 27. Training vs Prediction

An important Machine Learning concept is that preprocessing during prediction must be consistent with preprocessing during training.

### Training

```text
Training Reviews
      ↓
Preprocessing
      ↓
TF-IDF
      ↓
Model Training
```

### Prediction

```text
New Review
      ↓
Same Preprocessing
      ↓
Same TF-IDF Transformation
      ↓
Trained Model
      ↓
Prediction
```

Using the same preprocessing and feature transformation prevents inconsistencies between training and deployment.

---

# 28. End-to-End Project Architecture

```text
                   AMAZON REVIEWS
                         ↓
                DATA PREPROCESSING
                         ↓
                CLEAN REVIEW TEXT
                         ↓
                 TF-IDF VECTORIZER
                 /      |       \
          Unigram    Bigram    Trigram
                 \      |       /
                         ↓
                  LINEAR SVM MODEL
                         ↓
                 SENTIMENT CLASS
              /          |          \
         POSITIVE     NEUTRAL     NEGATIVE
                         ↓
                    STREAMLIT
                         ↓
                  USER INTERFACE
```

---

# 29. Important Interview Questions from This Project

### Q1. Why did you use TF-IDF?

**Answer:**

I used TF-IDF to convert textual reviews into numerical features based on the importance of words in the documents. It reduces the importance of very common words and gives more weight to informative words.

---

### Q2. Why did you use unigrams, bigrams, and trigrams?

**Answer:**

I used n-grams to capture both individual words and combinations of words. Bigrams and trigrams help the model understand phrases and provide additional context for sentiment classification.

---

### Q3. Why did you choose Linear SVM?

**Answer:**

Linear SVM works well with high-dimensional and sparse TF-IDF features, which are common in text classification problems. I selected it after model optimization and evaluation.

---

### Q4. Why did you use GridSearchCV?

**Answer:**

I used GridSearchCV to systematically test different hyperparameter combinations and select the configuration that gave the best Macro F1-Score using 5-fold stratified cross-validation.

---

### Q5. Why did you use Macro F1 instead of only Accuracy?

**Answer:**

Because this is a three-class classification problem. Macro F1 gives equal importance to Positive, Negative, and Neutral classes, whereas Accuracy only measures the overall percentage of correct predictions.

---

### Q6. Why did you use Stratified Cross-Validation?

**Answer:**

I used Stratified Cross-Validation to maintain the class distribution across the folds. This provides a more reliable evaluation for a multi-class classification problem.

---

### Q7. How does your application make predictions?

**Answer:**

The user enters a review, the application preprocesses the text, converts it into TF-IDF features, passes those features to the trained Linear SVM model, and then displays the predicted sentiment.

---

### Q8. How did you deploy your model?

**Answer:**

I saved the trained model using Joblib and integrated it into a Streamlit application. The Streamlit application was then deployed so users can perform real-time sentiment predictions through a web interface.

---

# 30. Key Takeaway

This project demonstrates a complete NLP and Machine Learning workflow:

```text
Understand the Problem
        ↓
Prepare the Data
        ↓
Clean the Text
        ↓
Convert Text to Features
        ↓
Train Machine Learning Model
        ↓
Tune Hyperparameters
        ↓
Validate the Model
        ↓
Evaluate Performance
        ↓
Save the Model
        ↓
Build Streamlit Application
        ↓
Deploy the Model
```

The main concepts demonstrated by this project are:

**NLP + Text Preprocessing + TF-IDF + N-Grams + Linear SVM + GridSearchCV + Cross-Validation + Macro F1 + Model Serialization + Streamlit Deployment**

---

## 👩‍💻 Author

**Aarti Vaibhav Mali**

Data Science | Machine Learning | NLP | Python | SQL | Power BI

---

*This document is intended for educational and project documentation purposes.*
