# Social Media Engagement Analytics Using Python

## Project Overview

This project focuses on analysing social media engagement data using Python. The main objective is to understand how different types of posts, content categories, user demographics, devices and sentiments influence social media engagement.

The analysis explores important engagement metrics such as likes, comments, shares, impressions, watch time and engagement rate to identify patterns and generate meaningful insights.

## Dataset Description

**Dataset:** `social_media_engagement_5000.csv`

- Total Records: 5,000
- Total Columns: 19

The dataset contains information about:

- User demographics: Age, Gender and Country
- Post details: Post ID, Post Type and Post Category
- Engagement metrics: Likes, Comments, Shares and Engagement Rate
- User interactions: Impressions, Watch Time and Follower Count
- Other details: Posted Date, Device Type, Verification Status, Sentiment and Hashtags

## Project Objectives

- Analyse social media engagement metrics.
- Clean and preprocess the dataset.
- Identify engagement patterns across post types and categories.
- Explore the relationship between user demographics and engagement.
- Perform statistical analysis using Python.
- Create meaningful visualizations to communicate findings.
- Generate data-driven insights about social media performance.

## Tools and Technologies

- **Python** – Programming and data analysis
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Jupyter Notebook** – Development environment

## Project Workflow

### 1. Data Import and Setup
- Imported the dataset using Pandas.
- Checked dataset structure and data types.
- Converted the date column into datetime format.
- Performed basic NumPy array operations.

### 2. Data Cleaning
- Identified missing values.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using mode imputation.
- Checked duplicate records.
- Standardized categorical values.
- Checked for unrealistic engagement values.
- Extracted hashtag counts.
- Cleaned sentiment labels.

### 3. Exploratory Data Analysis (EDA)
- Examined dataset structure using `head()`, `tail()`, `shape` and `info()`.
- Generated descriptive statistics.
- Analysed categorical distributions.
- Created a correlation matrix.
- Used `groupby()` to compare engagement metrics across categories.

### 4. Data Wrangling
- Created an engagement score using likes, comments and shares.
- Generated log-transformed metrics.
- Extracted month and day of the week.
- Created age groups for further analysis.
- Performed grouped summaries.

### 5. Statistical Analysis
Calculated:
- Mean, Median and Mode
- Standard Deviation and Variance
- Percentiles
- Skewness and Kurtosis

### 6. Data Visualization

**Matplotlib**
- Scatter Plot – Likes vs Impressions
- Line Chart – Daily Engagement Trend
- Bar Chart – Posts by Category
- Pie Chart – Gender Distribution
- Histogram – Age Distribution
- Box Plot – Engagement Rate

**Seaborn**
- Count Plot – Post Type Distribution
- Bar Plot – Average Likes by Category
- Violin Plot – Followers vs Sentiment
- Pair Plot – Numeric Features
- Heatmap – Correlation Matrix
- Swarm Plot – Engagement Rate vs Device Type

**Plotly**
- Interactive Scatter Chart – Impressions vs Likes

## Key Findings and Insights

### Content Performance
- Image posts recorded the highest median engagement rate (approximately 0.264).
- Education recorded the highest median likes among content categories.
- UAE, Australia and Germany showed the highest median engagement rates among the countries analysed.
- Differences between post types and categories were relatively small.

### User Trends
- Younger age groups showed slightly higher engagement.
- Verified accounts did not outperform non-verified accounts in median engagement rate.
- Non-verified accounts recorded a slightly higher median engagement rate.

### Behavioral Insights
- The dataset contains posting dates but does not provide meaningful time-of-day variation.
- Tuesday recorded the highest average impressions by day of the week.
- Mobile users recorded the highest average watch time compared with desktop and tablet users.

### Sentiment Analysis
- Negative sentiment posts recorded a slightly higher median engagement rate than positive and neutral posts.
- Neutral posts recorded the lowest median engagement rate.
- Differences between sentiment groups were small.

## Conclusion

The analysis indicates that no single factor strongly determines social media engagement in this dataset. Differences across post types, content categories, devices and sentiment groups are generally small.

The findings suggest that social media performance should be evaluated using multiple engagement metrics rather than relying on a single factor. Median engagement rate is also useful for understanding typical performance because extreme values can influence the mean.

## Repository Contents

- `Social Media Engagement Analytics.ipynb` – Jupyter Notebook containing data cleaning, analysis, visualizations and findings.
- `social_media_engagement_5000.csv` – Dataset used for the analysis (if included in the repository).
- `README.md` – Project documentation.

## How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

3. Keep the dataset in the project folder.
4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Social Media Engagement Analytics.ipynb`.
6. Update the CSV file path in the data-loading cell if necessary.
7. Run the notebook cells to reproduce the analysis.

## Author

**Data Analytics Project**

Skills Demonstrated: Python, Pandas, NumPy, Data Cleaning, Exploratory Data Analysis, Statistical Analysis and Data Visualization.# Social-Media-Engagement-Analytics
