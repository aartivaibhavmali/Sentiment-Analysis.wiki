<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Amazon Review Sentiment Analysis</h1><p><strong>Amazon Review Sentiment Analysis</strong> is a Natural Language Processing (NLP) and Machine Learning project designed to classify customer reviews into three sentiment categories: <strong>Positive, Negative, and Neutral</strong>.</p><p>The project uses <strong>text preprocessing, TF-IDF (Term Frequency–Inverse Document Frequency) vectorization, and a tuned Linear Support Vector Machine (SVM)</strong> classifier. The trained model is integrated into a <strong>Streamlit web application</strong> that allows users to enter an Amazon review and receive a sentiment prediction in real time.</p><hr><h2>Overview</h2><p>Customer reviews contain valuable information about user experiences, opinions, and satisfaction with products. Sentiment analysis uses Natural Language Processing and Machine Learning techniques to automatically identify the emotional orientation of text.</p><p>This project focuses on analyzing Amazon product reviews and automatically assigning one of three sentiment labels:</p>
Sentiment | Description
-- | --
🟢 Positive | Indicates satisfaction or a favorable opinion
🔴 Negative | Indicates dissatisfaction or an unfavorable opinion
🟡 Neutral | Indicates a relatively objective or neutral opinion

<hr><h1>Project Structure</h1><pre><code class="language-text">Amazon-Review-Sentiment-Analysis/
│
├── app.py
│   └── Main Streamlit application
│
├── sentiment_model.pkl
│   └── Serialized tuned Linear SVM model
│
├── sentiment_metrics.pkl
│   └── Serialized model evaluation metrics
│
├── requirements.txt
│   └── Required Python dependencies
│
├── P652-Dataset.xlsx
│   └── Raw Amazon review dataset
│
├── Processed_dataset.csv
│   └── Cleaned and processed dataset
│
└── README.md
    └── Project documentation
</code></pre><hr><h1>Installation</h1><h2>Clone the Repository</h2><pre><code class="language-bash">git clone https://github.com/aartivaibhavmali/Amazon-Review-Sentiment-Analysis.git
</code></pre><p>Navigate to the project directory:</p><pre><code class="language-bash">cd Amazon-Review-Sentiment-Analysis
</code></pre><p>Install the required dependencies:</p><pre><code class="language-bash">pip install -r requirements.txt
</code></pre><hr><h1>Running the Application</h1><p>Start the Streamlit application using:</p><pre><code class="language-bash">streamlit run app.py
</code></pre><p>After executing the command, Streamlit will provide a local URL where the application can be accessed through a web browser.</p><hr><h1>Deployment</h1><p>The application is deployed using <strong>Streamlit</strong>.</p><h3>Live Application</h3><p><a href="https://sentiment-analysis-review-checker.streamlit.app/">https://sentiment-analysis-review-checker.streamlit.app/</a></p><p>Users can enter an Amazon review directly into the deployed application and receive a sentiment prediction.</p><hr><h1>Advantages</h1><p>The project provides several advantages:</p><ul><li><p>Automates sentiment classification.</p></li><li><p>Processes unstructured customer review text.</p></li><li><p>Supports three sentiment categories.</p></li><li><p>Uses TF-IDF with multiple n-gram ranges.</p></li><li><p>Uses hyperparameter tuning for model optimization.</p></li><li><p>Uses stratified cross-validation.</p></li><li><p>Provides an interactive web interface.</p></li><li><p>Can generate predictions in real time.</p></li><li><p>Demonstrates an end-to-end NLP and Machine Learning workflow.</p></li></ul><hr><h1>Limitations</h1><p>Some limitations of the current system include:</p><ul><li><p>The model is trained on the available dataset and may not generalize perfectly to all types of Amazon reviews.</p></li><li><p>Sarcasm and complex language can be difficult to classify correctly.</p></li><li><p>Domain-specific terminology may affect predictions.</p></li><li><p>The current system primarily focuses on overall sentiment rather than individual product aspects.</p></li><li><p>The model does not currently provide aspect-level sentiment analysis.</p></li></ul><hr><h1>Future Improvements</h1><p>Possible future improvements include:</p><h2>Live Amazon Product Integration</h2><p>Integration with live product or review APIs could allow the system to analyze newly collected reviews.</p><h2>Multi-Language Support</h2><p>The application could be extended to support multiple languages, including:</p><ul><li><p>Hindi</p></li><li><p>Spanish</p></li><li><p>French</p></li><li><p>Other regional languages</p></li></ul><h2>Aspect-Based Sentiment Analysis</h2><p>Future versions could identify sentiment associated with specific product features.</p><p>For example:</p><pre><code class="language-text">"The battery is excellent but the camera quality is poor."
</code></pre><p>The system could produce:</p><pre><code class="language-text">Battery → Positive
Camera → Negative
</code></pre><h2>Advanced NLP Models</h2><p>More advanced transformer-based models such as BERT could be explored to improve contextual understanding.</p><hr><h1>Skills Demonstrated</h1><p>This project demonstrates practical knowledge of:</p><ul><li><p>Python</p></li><li><p>Natural Language Processing</p></li><li><p>Text preprocessing</p></li><li><p>Feature engineering</p></li><li><p>TF-IDF</p></li><li><p>N-grams</p></li><li><p>Machine Learning</p></li><li><p>Linear SVM</p></li><li><p>Multi-class classification</p></li><li><p>GridSearchCV</p></li><li><p>Stratified Cross-Validation</p></li><li><p>Model evaluation</p></li><li><p>Macro F1 optimization</p></li><li><p>Model serialization</p></li><li><p>Streamlit</p></li><li><p>Machine Learning deployment</p></li></ul><hr><h1>Disclaimer</h1><p>This project is developed for <strong>educational and demonstration purposes</strong>.</p><p>The sentiment predictions generated by the application are based on a Machine Learning model and should not be considered a definitive representation of a customer's opinion.</p><hr><h1>Author</h1><h2>Aarti Vaibhav Mali</h2><p><strong>Data Science | Machine Learning | Python | SQL | Power BI</strong></p><p>GitHub:<br><a href="https://github.com/aartivaibhavmali">https://github.com/aartivaibhavmali</a></p><hr><h1>License</h1><p>This project is open source and available for <strong>educational purposes</strong>.</p></body></html><!--EndFragment-->
</body>
</html>