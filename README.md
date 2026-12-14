# Google Play Store App Market Analysis

This project studies Android apps and user reviews using Python, pandas, plotly, seaborn and matplotlib.

## Project Flow

```mermaid
flowchart TD
    A[apps.csv] --> B[Load and remove duplicates]
    B --> C[Clean data and fix data types]
    C --> D[Categories and ratings]
    C --> E[Size and price]
    C --> F[Free vs paid installs]
    C --> G[Merge with user_reviews.csv]
    G --> H[Review sentiment]
    D --> I[Insights for app developers]
    E --> I
    F --> I
    H --> I
```

## Key Findings
- Family and Game have the most apps.
- The average app rating is about 4.17.
- Most paid apps are priced under $10.
- Medical apps include some of the higher prices.
- Paid apps usually get fewer installs than free apps.
- Free apps receive more very negative reviews.

## Files
- `Android app market on playstore.ipynb`: the analysis
- `datasets/`: the data
  
## INFO About data
Total apps: 9659
Total categories: 33
In 8 categories: 5428
In other categories: 4231
Apps above $200: 17
