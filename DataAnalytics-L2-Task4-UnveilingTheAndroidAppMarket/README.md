# Google Play Store Analysis

Cleaning, EDA, pricing analysis and VADER sentiment analysis of Play Store apps and reviews.

**Tech:** Python, pandas, numpy, matplotlib, seaborn, plotly, VADER, Jupyter

## Insights
1. **Competition:** FAMILY, GAME, TOOLS are the most crowded categories. A new app there needs a clear niche.
2. **Pricing:** 92.2% of apps are free and the median paid price is $2.99. Launching free with optional paid features is a sensible default.
3. **Quality and satisfaction:** EVENTS has the highest average rating (4.44) among larger categories, and AUTO_AND_VEHICLES has the most positive reviews (83%). Users there set a high quality bar.

**Run:** place both CSV files in this folder and run all cells.
Interactive chart: download and open `outputs/interactive_categories.html`.

## Graphs

### Apps per Category
![Apps per Category](outputs/category_distribution.png)

### Rating Distribution
![Rating Distribution](outputs/rating_distribution.png)

### Average Rating by Category
![Average Rating by Category](outputs/rating_by_category.png)

### Size vs Installs
![Size vs Installs](outputs/size_vs_installs.png)

### Free vs Paid
![Free vs Paid](outputs/free_vs_paid.png)

### Paid App Prices
![Paid App Prices](outputs/price_distribution.png)

### Estimated Revenue by Category
![Estimated Revenue by Category](outputs/revenue_by_category.png)

### Review Sentiment
![Review Sentiment](outputs/sentiment_distribution.png)

### Sentiment by Category
![Sentiment by Category](outputs/sentiment_by_category.png)
