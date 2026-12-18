# IMDb Movie Reviews Sentiment Analysis

A Natural Language Processing (NLP) and machine learning project that classifies IMDb movie reviews as **positive** or **negative** based on the text of each review.

## Project Overview

Online movie reviews contain useful information about viewers' opinions. Reading and categorizing thousands of reviews manually is time-consuming. This project explores how text-processing techniques and machine learning can be used to automatically identify the sentiment expressed in a movie review.

The project uses the IMDb movie reviews dataset and a traditional NLP workflow: data exploration, text preprocessing, feature extraction with `CountVectorizer`, model training, and evaluation.

## Objectives

- Explore and understand a dataset of IMDb movie reviews.
- Clean and prepare raw review text for machine learning.
- Convert text into numerical features using a Bag-of-Words representation.
- Train machine learning classification models to predict review sentiment.
- Evaluate model performance using suitable classification metrics.

## Dataset

**Dataset:** IMDb Dataset of 50K Movie Reviews

The commonly used version of this dataset contains 50,000 movie reviews with two columns:

| Column | Description |
|---|---|
| `review` | The text of a movie review |
| `sentiment` | The sentiment label: `positive` or `negative` |

The dataset is balanced, with 25,000 positive and 25,000 negative reviews.

> **Dataset setup:** Download the dataset from Kaggle and place `IMDB Dataset.csv` in the location expected by the notebook. Update the file path in the notebook if your directory structure is different.

## Technologies and Libraries

- **Python** — programming language
- **Pandas** — loading and manipulating tabular data
- **NumPy** — numerical operations
- **NLTK** — natural language processing utilities
- **Scikit-learn** — text vectorization, machine learning, and evaluation
- **Matplotlib / Seaborn** — data visualization

## Project Workflow

### 1. Import libraries

Import the Python libraries required for data handling, visualization, natural language processing, and machine learning.

### 2. Load the dataset

Read `IMDB Dataset.csv` into a Pandas DataFrame and inspect the first few records, dataset dimensions, descriptive statistics, and sentiment distribution.

### 3. Explore the data

Explore the review and sentiment columns, check for missing or duplicate records, and examine the distribution of positive and negative reviews.

### 4. Preprocess the text

Prepare the review text for feature extraction. Text preprocessing may include operations such as:

- Converting text to lowercase
- Removing HTML tags and unwanted characters
- Cleaning punctuation and extra whitespace
- Removing stop words, where appropriate
- Applying stemming or another normalization method, if implemented in the notebook

The exact preprocessing operations should match the code in the notebook.

### 5. Convert text into numerical features

Machine learning algorithms require numerical input rather than raw text. This project uses **`CountVectorizer`** to create a Bag-of-Words representation of the reviews.

The vectorizer learns a vocabulary and converts each review into a vector of token counts. The notebook also explores n-grams, which represent sequences of adjacent words. For example:

- Unigram: `good`
- Bigram: `very good`
- Trigram: `a very good`

Using n-grams can help represent some short expressions and word combinations that individual words may not capture.

### 6. Split the data

Separate the feature matrix and sentiment labels, then divide the data into training and testing sets. The training set is used to fit the model, while the test set is used to evaluate how well it performs on unseen reviews.

### 7. Train machine learning models

Train the classification algorithm or algorithms implemented in the notebook using the vectorized review data.

The notebook's actual model choices and hyperparameters should be documented here once verified against the final code.

### 8. Evaluate the models

Evaluate predictions on the test set. Useful classification metrics include:

- **Accuracy:** The proportion of predictions that are correct.
- **Precision:** The proportion of predicted positive cases that are actually positive.
- **Recall:** The proportion of actual positive cases correctly identified.
- **F1-score:** The harmonic mean of precision and recall.
- **Confusion matrix:** A breakdown of correct and incorrect predictions by class.

## Repository Structure

A suggested GitHub repository structure is:

```text
imdb-sentiment-analysis/
│
├── README.md
├── sentiment_analysis.ipynb
├── IMDB Dataset.csv          # Keep out of Git if the file is large
└── requirements.txt
```

You can adjust the notebook filename to match the file you download from Kaggle.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn nltk scikit-learn jupyter
```

### 3. Add the dataset

Download the IMDb dataset from Kaggle and place `IMDB Dataset.csv` in the project directory, or update the dataset path in the notebook.

### 4. Run the notebook

```bash
jupyter notebook
```

Open the notebook and run the cells in order.

## Results

Add the final evaluation results from your notebook in this section. Do not report an accuracy or other score until it has been confirmed from the executed notebook.

| Metric | Test result |
|---|---:|
| Accuracy | To be added |
| Precision | To be added |
| Recall | To be added |
| F1-score | To be added |

If multiple models are evaluated, include a comparison table showing the metrics for each model.

## Key Learning Outcomes

Through this project, I explored:

- The fundamentals of Natural Language Processing.
- Text cleaning and normalization.
- Bag-of-Words feature extraction.
- Unigram, bigram, and trigram representations.
- Preparing text data for machine learning.
- Training and evaluating sentiment classification models.

## Future Improvements

- Compare Bag-of-Words with TF-IDF features.
- Experiment with different n-gram ranges and vectorizer settings.
- Tune model hyperparameters using cross-validation.
- Compare traditional machine learning models with deep learning approaches.
- Experiment with pretrained language models such as BERT.

## Acknowledgements

- **Dataset:** IMDb Dataset of 50K Movie Reviews, available on Kaggle.
- **Tools:** Python and the open-source libraries listed above.

## Author

**Your Name**

- GitHub: [Your GitHub Profile](https://github.com/YOUR-USERNAME)
- Kaggle: [Your Kaggle Profile](https://www.kaggle.com/siddikaprova)

---

*This README describes the project workflow at a high level. Update the model names, preprocessing steps, notebook filename, and evaluation results to match the final executed notebook before publishing.*
