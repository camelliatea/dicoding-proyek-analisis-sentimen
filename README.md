
# User Review Sentiment Analysis – Canva (Indonesia)

## Project Overview
This project analyzes Indonesian user reviews of the Canva application collected from Google Play Store. It applies Natural Language Processing (NLP) and machine learning techniques to identify sentiment patterns and classify reviews into positive, negative, and neutral categories.

The project also an experimental sentiment classification project using lexicon-based labeling, traditional machine learning, and deep learning approaches.

## Objectives
- Explore user sentiment distribution and frequently mentioned words in reviews.
- Process and prepare textual data for sentiment classification.
- Develop and compare machine learning and deep learning models.
- Evaluate model performance in classifying user reviews.

## Dataset
The dataset consists of 108,000 user reviews collected from the Canva application on Google Play Store using the google-play-scraper library.

**Dataset Information:**
- Application: Canva (com.canva.editor)
- Language: Indonesian
- Country: Indonesia
- Initial records: 108,000 reviews
- Records used for model training: 107,321 reviews after removing missing values.

## Sentiment Labeling
Sentiment labels were generated using an Indonesian sentiment lexicon (lexicon-based). Each review received a polarity score based on the positive and negative words it contained.

The resulting labels were classified into three categories:
- **Positive**: Polarity score greater than 0.
- **Negative**: Polarity score less than 0.
- **Neutral**: Polarity score equal to 0.

## Project Workflow
The project consists of two main stages:
1. Data Collection & Exploratory Analysis
   - Scraped user reviews from Google Play Store.
   - Cleaned and prepared textual data.
   - Applied text preprocessing techniques: Text cleaning, Case folding, Slang word normalization, Tokenization, Stopword removal
   - Generated sentiment labels using an Indonesian sentiment lexicon.
   - Explored sentiment distribution and frequently occurring words through visualizations.

2. Model Development & Evaluation

   Three classification models were developed:

      | Model                         | Vectorizer                         |
      |----------------------------------|---------------------------------|
      | Long Short-Term Memory           |Tokenization and sequence padding| 
      | Logistic Regression              | TF-IDF                          |
      | Random Forest                    | TF-IDF and Bag of Words         | 

   The dataset was divided into training and testing sets using 80:20 and 70:30 ratios, depending on the experiment.

   Model performance was evaluated using training and testing accuracy.

## Exploratory Data Analysis

### Sentiment Distribution
The initial dataset contains the following sentiment distribution:

| Sentiment         | Total Reviews | Percentage |
|-------------------|---------------|------------|
| Positive          |        78,263 |      72.5% |
| Negative          |        17,741 |      16.4% |
| Neutral           |        11,996 |      11.1% |
| Total             |       108,000 |       100% |

Positive sentiment dominates the dataset, followed by negative and neutral sentiment.

### Word Frequency Analysis
Word cloud visualizations highlight frequently occurring terms across different sentiment categories.
- **Positive Reviews**: Words such as membantu (helpful), bermanfaat (useful), and memudahkan (makes things easier) frequently appear in positive reviews.
- **Negative Reviews**: Terms such as error, lemot (slow), and susah masuk (difficulty logging in) frequently appear in negative reviews, indicating recurring topics related to technical issues and application performance.
- **Neutral Reviews**: Neutral reviews contain varied expressions, including general comments, suggestions, and expectations regarding the application.

## Model Performance Comparison
The following table summarizes the training and testing accuracy obtained from the experiments.

| Model                    | Configuration | Train Accuracy | Test Accuracy |
|--------------------------|---------------|----------------|---------------|
| Long Short-Term Memory   | 80:20         |         98.86% |        96.24% |
| Logistic Regression      | TF-IDF, 80:20 |         94.76% |        94.17% |
| Random Forest            | BoW, 80:20    |         98.95% |        92.51% |
| Random Forest            | TF-IDF, 70:30 |         98.43% |        92.23% |

Among the evaluated models, LSTM achieved the highest testing accuracy of 96.24%, followed by Logistic Regression at 94.17%.

LSTM was selected as the final model for sentiment prediction.

## Key Findings
- Positive reviews account for the largest proportion of the collected dataset (72.5%).
- Positive feedback frequently highlights the application's usefulness and convenience.
- Negative feedback commonly mentions technical issues and application performance.
- LSTM achieved the highest testing accuracy among the evaluated experiments, reaching 96.24%.

## Limitations
- Sentiment labels were generated using a lexicon-based approach, which may not fully capture context, sarcasm, negation, or complex expressions.
- The dataset has an imbalanced sentiment distribution, with positive reviews representing the majority class.
- Feature extraction and tokenization were performed before the train-test split, which may introduce data leakage and affect the evaluation results.
- Model evaluation relied primarily on accuracy. Additional metrics such as precision, recall, macro F1-score, and confusion matrices are needed for a more comprehensive evaluation.

## Languages and Libraries
- **Programming Language:** Python
- **Data Manipulation & Analysis**: Pandas & Numpy
- **Data Collection**: `google-play-scraper`
- **Text Preprocessing**: NLTK, Sastrawi
- **Feature Extraction**: TF-IDF, Bag of Words (BoW)
- **Visualization**: Matplotlib, Seaborn, Wordcloud
- **Machine Learning**: Scikit-learn
- **Deep Learning**: TensorFlow / Keras

## Repository Structure

dicoding_proyek_analisis_sentimen/

├── images/

├── Notebook_Pelatihan_Model_.ipynb

├── Scraping.ipynb

└── README.md

## Project Notebooks
| Notebook                        | Description | 
|---------------------------------|---------------|
| Scraping.ipynb                  |Data collection, text preprocessing, sentiment labeling, and exploratory analysis. |
| Notebook_Pelatihan_Model_.ipynb | Feature extraction, model development, performance evaluation, and sentiment prediction. |

## References
- [Google Play Store](https://play.google.com/store/apps/details?id=com.canva.editor)
- [Google Play Scraper](https://github.com/JoMingyu/google-play-scraper)
- [Positive Sentiment Lexicon](https://raw.githubusercontent.com/angelmetanosaa/dataset/main/lexicon_positive.csv)
- [Negative Sentiment Lexicon](https://raw.githubusercontent.com/angelmetanosaa/dataset/main/lexicon_negative.csv)

## Project Information

This project was completed as the final submission for the **Belajar Pengembangan Machine Learning** course by Dicoding
