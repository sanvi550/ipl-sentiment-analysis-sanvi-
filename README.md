**IPL Sentiment Analysis — Machine Learning Pipeline**



A sentiment classification pipeline that predicts fan sentiment (positive, negative, neutral) toward IPL teams from short social-media-style posts. The project explores combinations of text preprocessing, engineered features, multiple vectorizers, and classifiers to handle noisy, informal language (slang, Hinglish, abbreviations, emojis).



Contents



&#x20;   Overview



&#x20;   Dataset



&#x20;   Preprocessing



&#x20;   Feature engineering



&#x20;   Vectorizers \& classifiers evaluated



&#x20;   Experiments \& evaluation



&#x20;   Best pipeline



&#x20;   Sample predictions



&#x20;   Files included



&#x20;   Future work



&#x20;   Author \& environment



**Overview**



This project builds and compares multiple NLP pipelines to classify sentiment in IPL-related social posts. The final model combines the subject keyword (team/player) with the post text to preserve context, e.g.,



keyword: rcb post: bowling was fire today



The goal is robust performance on short, noisy posts typical of fan discussion.



**Dataset**



**The dataset contains three columns:**



Column			Description

statement		Social media post or tweet text

subject\_keyword		IPL team / player / keyword discussed

sentiment		Target label: positive, negative, neutral



Notes:



&#x20;   Final input merges keyword and statement (prefixed) to keep context in each sample.



&#x20;   Data contains slang, Hinglish, abbreviations, emojis, and other social-media artifacts.



**Preprocessing (Data cleaning)**



The text cleaning pipeline performs:



&#x20;   Lowercasing



&#x20;   URL removal



&#x20;   User mention removal (e.g., @user)



&#x20;   Emoji normalization / cleaning



&#x20;   Hashtag normalization (remove # but keep keyword text)



&#x20;   Punctuation removal



&#x20;   Repeated character normalization (e.g., soooo → soo)



&#x20;   Hinglish stop-word removal



&#x20;   Whitespace normalization



These steps reduce noise while preserving signals such as team keywords, emojis and punctuation counts (tracked separately as features).



**Feature Engineering**



Alongside text vectorization, the pipeline computes handcrafted features to improve sentiment detection:



&#x20;   Positive word ratio, Negative word ratio



&#x20;   Exclamation count



&#x20;   Capitalized word ratio



&#x20;   Post length (character/word count)



&#x20;   Negation detection (presence of negation words)



&#x20;   Team keyword detection (presence/position)



&#x20;   Emoji count



&#x20;   Question mark count



&#x20;   Hashtag presence



&#x20;   Repeated-letter detection



&#x20;   All-caps word count



&#x20;   Cricket-specific positive score, Cricket-specific negative score



These features augment vectorized representations to capture short-text sentiment cues and domain-specific signals.



**Vectorizers Tested**



&#x20;   CountVectorizer (word n-grams)



&#x20;   TF-IDF (word n-grams)



&#x20;   TF-IDF (character n-grams)



&#x20;   HashingVectorizer



**Classifiers Tested**



&#x20;   Multinomial Naive Bayes



&#x20;   Complement Naive Bayes



&#x20;   Logistic Regression



&#x20;   Linear SVM



**Experiments**



&#x20;   Evaluated 16 vectorizer–classifier combinations.



&#x20;   Metrics reported per experiment: Accuracy, Precision, Recall, Weighted F1 Score, Confusion Matrix.



&#x20;   Also compared: training time and model size (disk footprint).



**Best Pipeline (Selected)**



&#x20;   Vectorizer: TF-IDF (character n-grams)



&#x20;   Classifier: Logistic Regression



Why:



&#x20;   Character n-grams handle misspellings and short noisy posts effectively.



&#x20;   Logistic Regression provides stable, interpretable performance on short-text classification.



&#x20;   The combination captures slang and informal language while remaining robust under noisy inputs.



**Sample Predictions**



&#x20;   Input: "RCB bowling was absolutely fire today!" → Prediction: Positive



&#x20;   Input: "MI batting completely collapsed today." → Prediction: Negative



&#x20;   Input: "CSK played an average match." → Prediction: Neutral



**Project Files**



&#x20;   IPL\_Sentiment\_Notebook.ipynb — EDA, preprocessing, model training and evaluation



&#x20;   trained\_model.pkl — Final serialized pipeline (vectorizer + feature transformer + classifier)



&#x20;   pipeline\_comparison.csv — Experiment results and metrics for all combinations



&#x20;   error\_analysis.ipynb — Examples of common failure cases and analysis



&#x20;   requirements.txt — Python packages and versions



&#x20;   README.md — This file



**How to run (quick)**



&#x20;   Create virtual environment and install requirements:



&#x20;       python -m venv venv



&#x20;       source venv/bin/activate (or venv\\Scripts\\activate on Windows)



&#x20;       pip install -r requirements.txt



&#x20;   Open the notebook IPL\_Sentiment\_Notebook.ipynb to reproduce training and evaluation.



&#x20;   Load trained\_model.pkl for inference:



&#x20;       pipeline.predict(\["keyword: rcb post: bowling was fire today"])



**Results summary (high level)**



&#x20;   Best performing pipeline: TF-IDF character n-grams + Logistic Regression



&#x20;   Strengths: Robust to spelling mistakes, short posts, and slang; compact model size and reasonable training time.



&#x20;   Typical metrics: (Report your actual numbers here — accuracy, weighted F1, and confusion matrix snapshot from   	pipeline\_comparison.csv.)



**Limitations \& Future Improvements**



&#x20;   Data scale: performance could improve with a larger, more balanced dataset.



&#x20;   Sarcasm and implicit sentiment remain challenging.



&#x20;   Consider transformer-based models (e.g., fine-tuned BERT variants) for better contextual understanding.



&#x20;   Build a real-time dashboard or Streamlit app for live monitoring of fandom sentiment.



&#x20;   Add domain-adaptive embeddings or Hinglish-specific tokenization to better handle code-mixed text

