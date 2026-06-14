&#x20;**Model Card**



**Model Information**



**Project:** IPL Team Sentiment Analysis Pipeline



**Task:** Multi-Class Sentiment Classification



**Model Type:** Machine Learning Classification Pipeline



**Vectorizer:** TF-IDF Character N-Grams (2–6)



**Classifier:** Logistic Regression



**Programming Language:** Python



**Framework:** Scikit-Learn







**Problem Statement**



The objective of this project is to automatically classify IPL-related social media posts into one of three sentiment categories:



\* Positive

\* Negative

\* Neutral



The model is designed to analyse noisy user-generated content containing abbreviations, slang, spelling variations, hashtags, and informal cricket discussions.







**Input Format**



The model receives:



**Subject Keyword**



Example:



RCB





**Social Media Post**



Example:



RCB bowling was absolutely fire today!



The keyword and post are combined before prediction.





&#x20;**Output Classes**



&#x20;**Class**            **Description**                                             



&#x20;Positive      Supportive, appreciative, or optimistic sentiment       

&#x20;Negative      Critical, disappointed, or unfavourable sentiment       

&#x20;Neutral       Informative or mixed sentiment without a strong opinion 



&#x20;**Feature Engineering**



In addition to text vectorization, custom engineered features were incorporated:



&#x20;**General Sentiment Features**



\* Positive word ratio

\* Negative word ratio

\* Negation detection

\* Exclamation count

\* Capitalization ratio

\* Post length



**Social Media Features**



\* Emoji count

\* Question mark count

\* Hashtag detection

\* Repeated character detection

\* All-caps word count



**Cricket-Specific Features**



\* Cricket positive score

\* Cricket negative score

\* Team keyword detection



These features were added to improve performance on IPL-related discussions.







**Model Selection**



Multiple vectorizer and classifier combinations were evaluated.



**Vectorizers Tested**



\* CountVectorizer

\* TF-IDF Word N-Grams

\* TF-IDF Character N-Grams

\* Hashing Vectorizer



**Classifiers Tested**



\* Multinomial Naive Bayes

\* Complement Naive Bayes

\* Logistic Regression

\* Linear SVM



The selected pipeline demonstrated the best balance between performance, efficiency, and robustness.



&#x20;**Strengths**



\* Handles noisy social media text effectively.

\* Robust to spelling mistakes and abbreviations.

\* Captures sentiment expressed through cricket-specific terminology.

\* Lightweight and computationally efficient.

\* Easy to interpret and reproduce.



**Limitations**



\* Limited ability to detect sarcasm and irony.

\* Performance depends on the quality and size of the training dataset.

\* May struggle with highly ambiguous or mixed-sentiment posts.

\* Does not utilise deep learning or contextual language models.



**Intended Use**



This model is intended for:



\* IPL fan sentiment monitoring

\* Sports analytics projects

\* Educational machine learning demonstrations

\* Social media opinion analysis



**Ethical Considerations**



The model predicts sentiment based solely on textual content and should not be used for high-stakes decision-making. Predictions may be affected by bias present in the training data and should be interpreted as probabilistic estimates rather than absolute truth.



**Future Improvements**



\* Larger and more diverse training dataset

\* Sarcasm detection module

\* Transformer-based models (BERT/RoBERTa)

\* Real-time deployment using Streamlit or FastAPI

\* Explainable AI visualisations for prediction analysis







