**Depression Severity Detection from Social Media using Transformer Models
**
This repository contains the implementation of our research work “Detection of Depression Severity in Social Media Text Using Transformer-Based Models”, which focuses on fine-grained classification of depression severity from user-generated social media text (Reddit).

The study investigates three complementary NLP paradigms:

1. Content-based methods using N-grams (uni-, bi-, tri-grams) with classical machine learning models
2. Context-based methods leveraging Sentence Transformers combined with traditional classifiers
3. End-to-end Transformer-based architectures including BERT, RoBERTa, and DeBERTa

Our goal is to move beyond binary depression detection and accurately classify depression severity levels into:

1. Minimum
2. Moderate
3. Severe

**Key Contributions
**
1. Comprehensive comparison of N-gram, Sentence Transformer, and Transformer-based approaches
2. Evaluation of 8 Sentence Transformer models combined with 10 classical ML classifiers
3. End-to-end fine-tuning of BERT-base, RoBERTa-base, and DeBERTa-base for severity classification
4. Achieves strong performance, with DeBERTa-base demonstrating the most robust results across all severity levels
5. Provides an extensible framework suitable for real-world mental health monitoring systems

** Dataset
**
1. Reddit-based dataset containing 24,000 annotated posts
2. Labels derived from clinical assessment standards (e.g., BDI, DSM-V)
3. Covers a wide range of linguistic and emotional expressions related to depression severity

**Methods & Tools
**
1. Python, PyTorch
2. Hugging Face Transformers
3. Sentence-BERT (SBERT)
4. NLTK for preprocessing
5. Machine Learning models: RF, SVM, XGBoost, MLP, KNN, Logistic Regression, etc.

**Evaluation Metrics
**
1. Precision
2. Recall
3. F1-score (weighted)

**Reference
**
If you use this repository, please cite our paper:

Qasim, A., Hussain, N., Mehak, G., Gelbukh, A., & Sidorov, G. (2025). Detection of Depression Severity in Social Media Text Using Transformer-Based Models. Information (MDPI).
