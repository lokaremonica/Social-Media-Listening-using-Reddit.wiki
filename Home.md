# Analyzing Reddit User Sentiment and Trends with Python and PySpark"
# Overview
Social media listening, also known as social media monitoring or social media intelligence, refers to the process of tracking and analyzing conversations, mentions, and trends across social media platforms. Given that Reddit is a rich source of information and the data is relatively easy to obtain compared to other social media channels, I have attempted to build a social media listening using historical data. Historical data gives a retrospective view wherein we can study trends over time and obtain aggregated metrics over a larger volume of data. This can help with planning specific campaigns across certain times of the year.

# 1. Data Source
Kaggle - The primary source of historical data was the r/technology subreddit’s historical dataset which is updated on a weekly level and is available [here](https://www.kaggle.com/datasets/curiel/rtechnology-posts-and-comments/data)

From this dataset, as of the end of April 2024, there are over 1.4M comments across 15k posts in the historical data (starting from June 2023). We used PySpark to process this data at scale.
For analysis, I have first performed exhaustive exploratory data analysis on the posts and comments data separately, after which I've calculated multiple metrics like reach, impressions, sentiment, and share of voice and visualized information that was rendered in a Streamlit web application. These metrics help products, brands, and other concerned parties to understand the pulse of customers and their perception about certain topics, brands, and products from an unfiltered open discussion on Reddit.

The flow diagram describing the set of steps involved in going from raw data to web application is shown in Figure 1.
![](https://drive.google.com/file/d/1b3xa4LhZL8HfIrQv2edC7X_WEN_IVvlv/view?usp=drive_link)

This flow diagram outlines the process of social media listening using historical data from Reddit, specifically from the r/technology subreddit. The diagram describes a sequence of operations performed on the dataset to build a keyword-search-based dashboard for social media listening and analysis. A summary of the steps are described below:
1. As referenced earlier,the raw data is obtained from the source and this is written to a Google Cloud Storage bucket using a batch-processing approach as shown in Figure 2
2. The raw data is segregated into posts and comments and each data split goes through multiple processing steps using PySpark for processing large-scale data efficiently. The processing includes filtering, text mining, text cleaning, visualization, and Machine Learning. Spark’s in-memory data processing helps in performing these steps quickly and efficiently.
3. As a standalone one-time process, an unsupervised machine learning algorithm, Latent Dirichlet Allocation (LDA), is used to dissect the posts’ title text and identify topics within it. This approach facilitates the summarizing of the post titles into key themes. We will elaborate on the approach in upcoming sections of the report.
4. After processing, the cleaned data is separated into CSV files for post titles and comments respectively and written to a Google Cloud Storage (GCS) bucket. This storage acts as a repository for the processed data, making it accessible for further analysis or downstream applications/dashboards.
5. Finally, the processed data is used to build a dashboard using Streamlit. The dashboard provides a user-friendly interactive interface to analyze social media metrics and trends based on keyword searches on posts and comments views respectively.

# 2. Data Processing & transformation using Spark
PySpark is used as the backbone for data processing due to its ability to handle large datasets efficiently. It is utilized for data cleaning, transformation, and aggregation of Reddit data, which typically involves a high volume of posts and comments. I have performed data preprocessing and transformation using PySpark which is an Apache Spark Python API open-source system for processing and analyzing Reddit datasets. As Reddit comments data was quite large, Spark was the most convenient option for us to process the large comments data. Employed for its NLP capabilities, TextBlob analyzes sentiment and subjectivity in Reddit comments, which aids in gauging public opinion and emotional tone.
* Libraries such as Pandas: Used for handling smaller subsets of data for detailed analysis and quick transformations which are less intensive than those handled by PySpark. 
* NumPy: Provides support for operations on arrays and matrices, which are essential for numerical computations in data analysis.
* Seaborn and Matplotlib: These libraries are critical for visualizing data, helping to identify trends, patterns, and outliers in social media engagement on Reddit.
* re and nltk: These are crucial for text processing and NLP tasks. They help in cleaning and preparing the textual data extracted from Reddit for deeper analysis. 
* Also, some other of the Pyspark libraries were used are StopWordsRemover, NGram, Tokenizer, SentimentIntensityAnalyzer, pyspark.sql, pyspark.sql.functions, pyspark.ml, pyspark.ml.feature. 
> These libraries together provide the necessary tools and functionalities for processing, transforming, and analyzing Reddit posts and comments data using PySpark. These libraries collectively facilitate the effective transformation and analysis of social media data from Reddit, enabling insights into user behavior, trends, and sentiment. The notebook PySpark_Reddit_DataProcessing.ipynb contains the code implementation for PySpark.




