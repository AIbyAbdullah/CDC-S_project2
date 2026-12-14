# Google Play Store App Study

I studied Android apps and user reviews using Python.

## Project Steps

```mermaid
flowchart TD
    A[App data] --> B[Remove repeated rows]
    B --> C[Clean the data]
    C --> D[Check types and ratings]
    C --> E[Check size and price]
    C --> F[Compare free and paid]
    C --> G[Add user reviews]
    G --> H[Check good or bad reviews]
    D --> I[Tips for app makers]
    E --> I
    F --> I
    H --> I
```

## What I Found
- Family and Game have the most apps.
- The average rating is about 4.17 out of 5.
- Most paid apps cost less than $10.
- Some Medical apps cost a lot.
- Paid apps are usually downloaded less than free apps.
- Free apps get more very bad reviews.

## Files
- `Android app market on playstore.ipynb`: my code and graphs
- `datasets/`: the data

## About the Data
- Total apps: 9659
- Total categories: 33
- Apps in the 8 chosen categories: 5428
- Apps in other categories: 4231
- Apps above $200 (in the 8 categories): 17

[See the notebook with all graphs](https://nbviewer.org/github/AIbyAbdullah/CDC-S_project2/blob/main/Android%20app%20market%20on%20playstore.ipynb)
