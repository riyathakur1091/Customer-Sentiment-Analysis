# Customer Sentiment Analysis – iPhone 15 (128GB) on Flipkart

## Project Overview

This project analyzes customer sentiment for the iPhone 15 (128GB) based on product reviews scraped from Flipkart. The goal is to determine whether customers are generally satisfied with the product and to identify key themes from their feedback.

The analysis includes:

- Web scraping reviews using Selenium and BeautifulSoup
- Text preprocessing (cleaning, tokenizing, lemmatizing)
- Sentiment analysis using TextBlob
- Data visualization and insights
- Final business recommendations

---

## Tasks Completed

### Task 1: Data Collection
- Used Selenium and BeautifulSoup to scrape at least 300 reviews.
- Collected: Username, Rating, Review Text, Region
- Handled pagination and Flipkart’s dynamic elements.

### Task 2: Data Cleaning and Preprocessing
- Removed duplicates and missing values.
- Lowercased text, removed special characters.
- Removed stopwords and lemmatized tokens.
- Added a `Word_Count` feature for each review.

### Task 3: Sentiment Analysis
- Used TextBlob to compute sentiment polarity scores.
- Classified each review as Positive, Negative, or Neutral based on polarity threshold.

### Task 4: Data Analysis and Visualization
- Visualized sentiment distribution (pie chart).
- Analyzed average polarity vs rating (bar plot).
- Generated word clouds for positive and negative reviews.
- Explored review length vs sentiment polarity (scatter plot).

### Task 5: Summary and Recommendations
- Most reviews are positive.
- Common complaints include heating and battery life.
- Recommendations include marketing strong features and addressing common issues.

---

## Sample Output

**Scraped Review Sample:**

| Username | Rating | Review                         | Region   |
|----------|--------|--------------------------------|----------|
| Aakash   | 5      | Amazing phone, very fast.      | Delhi    |
| Neha     | 4      | Camera is great but pricey.    | Pune     |

**Sentiment Breakdown:**
- Positive: 72%
- Negative: 18%
- Neutral: 10%

---

## Tools Used

- Python
- Selenium
- BeautifulSoup
- Pandas
- TextBlob
- NLTK
- Matplotlib / Seaborn
- WordCloud

---

## How to Run

1. Clone the repository
2. Install requirements:  
   `pip install -r requirements.txt`
3. Run the Jupyter notebook:  
   `jupyter notebook iPhone15_Final_Sentiment_Analysis_Project.ipynb`

Note: Web scraping may be blocked by Flipkart. Use the sample CSV if scraping fails.

---

## Author

This project was developed as part of a Data Analysis milestone assignment by [Riya Kumari].

