# Books EDA: Exploratory Data Analysis of Book Prices

An exploratory data analysis of 1,000 book listings collected with my [book-price-scraper](https://github.com/mhamzafaisal/book-price-scraper) pipeline. The analysis checks data quality, explores distributions and relationships, and tests two hypotheses with appropriate statistical tests.

This is **Project 2** of my data analytics portfolio.

## Questions explored

1. What is the structure of the data, and what quality problems does it have?
2. How are prices distributed, and are there outliers?
3. How are star ratings distributed?
4. **H1:** Do higher-rated books cost more?
5. Which categories are largest, and **H2:** does the typical price differ between categories?
6. Does stock quantity relate to price or rating?

## Methods

| Step | Technique |
|---|---|
| Data quality | Missing values, duplicates, constant columns, placeholder categories |
| Outlier detection | 1.5 x IQR fences |
| Distribution analysis | Histograms with KDE, box plots, skewness |
| H1: price vs rating | Spearman rank correlation, Kruskal-Wallis across rating groups |
| H2: price across categories | Kruskal-Wallis with epsilon-squared effect size (categories with 15+ books, placeholder excluded) |
| Stock analysis | Spearman correlation, scatter plot, correlation heatmap |

Non-parametric tests are used because prices are not normally distributed and ratings are ordinal. Effect sizes are reported next to p-values, since statistical significance alone does not show practical importance.

## Key findings

- **Dataset:** 1,000 books across 50 categories. 15% sit in the site's placeholder `Default` category, which is excluded from category comparisons.
- **Prices:** range from £10.00 to £59.99 with a median of £35.98. The distribution is almost perfectly symmetric (skew -0.04) and has no IQR outliers, which points to prices spread evenly across a fixed range rather than a natural market distribution.
- **H1, price vs rating:** no relationship (Spearman rho = 0.029, negligible, not significant). Higher-rated books do not cost more.
- **H2, price across categories:** no meaningful difference between the 17 categories with 15+ books (Kruskal-Wallis p = 0.75, epsilon-squared = 0.018).
- **Stock:** quantity is unrelated to price (rho = -0.013) and to rating (rho = 0.019).
- **Data quality:** `availability`, `in_stock` and `num_reviews` are constant across all rows and carry no information.

**Takeaway:** every tested relationship was negligible and not statistically significant. That is a valid result: it shows the site's values are largely independent of each other, consistent with it being a practice dataset rather than real market data.

## Figures

| | |
|---|---|
| ![Price distribution](reports/figures/price_distribution.png) | ![Rating distribution](reports/figures/rating_distribution.png) |
| ![Price by rating](reports/figures/price_by_rating.png) | ![Top categories](reports/figures/top_categories.png) |
| ![Price by category](reports/figures/price_by_category.png) | ![Correlation heatmap](reports/figures/correlation_heatmap.png) |

## Project structure

```
books-eda/
├── data/
│   └── books_clean.csv        # output of book-price-scraper
├── notebooks/
│   └── 01_eda.ipynb           # the full analysis
├── reports/
│   └── figures/               # charts saved by the notebook
├── requirements.txt
└── README.md
```

## Getting started

Requires Python 3.10+.

```bash
git clone https://github.com/mhamzafaisal/books-eda.git
cd books-eda
pip install -r requirements.txt
```

The dataset is included in `data/books_clean.csv`. To regenerate it, run the [scraper](https://github.com/mhamzafaisal/book-price-scraper) with `python main.py --details` and copy `data/processed/books_clean.csv` here.

Open `notebooks/01_eda.ipynb` in VS Code or Jupyter and run all cells. The last code cell prints a summary of results computed directly from the data.

## Limitations

- books.toscrape.com is a practice site, so its values are not real market data. Findings should not be generalised to real bookstores.
- Some columns carry no information (for example the review count is 0 for every book).

## Tech stack

Python, pandas, NumPy, SciPy, Matplotlib, Seaborn, Jupyter

## License

MIT
