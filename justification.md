&#x20;**Model Selection Justification and Experimental Analysis**



**Project Objective**



The goal of this project was to develop a machine learning pipeline capable of accurately classifying IPL-related social media posts into three sentiment categories:



**\* Positive**

**\* Negative**

**\* Neutral**



To achieve this objective, multiple vectorization techniques, classification algorithms, and feature engineering strategies were evaluated and compared.





**Experimental Approach**



Rather than selecting a model based on assumptions, a systematic experimentation process was followed.



The project evaluated multiple combinations of:



**Text Vectorization Methods**



\* CountVectorizer

\* TF-IDF Word N-Grams

\* TF-IDF Character N-Grams

\* Hashing Vectorizer



**Classification Algorithms**



\* Multinomial Naive Bayes

\* Complement Naive Bayes

\* Logistic Regression

\* Linear Support Vector Machine (Linear SVM)



Each vectorizer-classifier combination was trained and evaluated using the same dataset and evaluation methodology to ensure a fair comparison.



**Feature Engineering Decisions**



A major objective of this project was to move beyond standard text classification and incorporate domain-specific knowledge.



Several custom features were engineered, including:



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



**IPL and Cricket Specific Features**



\* Cricket positive score

\* Cricket negative score

\* Team keyword detection



These features were designed to capture sentiment signals commonly found in IPL fan discussions and online cricket conversations.







**Why TF-IDF Character N-Grams?**



Traditional word-based approaches often struggle with:



\* Spelling mistakes

\* Informal abbreviations

\* Slang

\* Hashtags

\* Social media language variations



**Examples:**





**fireeeee**

**goattt**

**rcbbbb**

**winnnn**





Character n-grams help capture meaningful patterns even when words are misspelled or intentionally modified.



This makes them particularly effective for noisy social media data.



**Why Logistic Regression?**



Several classifiers were tested during experimentation.



Logistic Regression was selected because it offered:



\* Strong predictive performance

\* Stable behaviour across experiments

\* Fast training time

\* Efficient memory usage

\* Good generalisation capability



In addition, Logistic Regression provides probability estimates, allowing confidence scores to be generated for predictions.



**This improves model interpretability and usability.**







**Performance Evaluation**



The models were compared using:



\* Accuracy

\* Precision

\* Recall

\* Weighted F1 Score



The Weighted F1 Score was considered the most important evaluation metric because it balances precision and recall while accounting for class distribution.



This provides a more reliable assessment than accuracy alone.



**Trade-Off Analysis**



Although some alternative models achieved competitive performance, they presented trade-offs such as:



\* Increased training time

\* Higher model complexity

\* Reduced interpretability

\* Larger model size



**The selected pipeline achieved the most balanced combination of:**



**\* Performance**

**\* Efficiency**

**\* Simplicity**

**\* Reproducibility**



&#x20;**Limitations**



**The current solution has several limitations:**



1\. Limited ability to detect sarcasm and irony.

2\. Performance depends on dataset quality and diversity.

3\. Very short or ambiguous posts may be difficult to classify correctly.

4\. The model does not utilise contextual language understanding available in modern transformer-based architectures.



**Future Improvements**



**Potential future enhancements include:**



\* Expanding the dataset size

\* Collecting more diverse IPL discussions

\* Incorporating transformer models such as BERT

\* Adding sarcasm detection features

\* Building a real-time sentiment monitoring dashboard

\* Deploying the model through Streamlit or FastAPI



**Conclusion**



Through systematic experimentation and evaluation, the combination of TF-IDF Character N-Grams and Logistic Regression was selected as the final model.



The model demonstrated strong performance on IPL-related social media text while remaining computationally efficient, interpretable, and easy to deploy. The addition of custom cricket-specific features further improved the model's ability to understand domain-specific sentiment patterns, making it a practical solution for sports sentiment analysis tasks.



