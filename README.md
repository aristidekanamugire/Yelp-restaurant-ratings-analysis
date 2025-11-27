# Yelp-restaurant-ratings-analysis
Fully automated Yelp-style restaurant review analysis – supports CSV &amp; JSON. Computes descriptive stats, correlations, linear regressions, and generates a multi-page PDF report with plots.

### Features
- Auto-detects CSV or JSON (including Yelp Academic Dataset format)
- Handles both review.json and business.json
- Calculates full descriptive statistics (mean, median, mode, variance, std, 5-number summary)
- Computes correlations (rating ↔ review length, rating ↔ cool votes)
- Runs two simple linear regressions:
  - Rating ~ Review Length
  - Cool Votes ~ Review Length
- Generates beautiful plots (histograms + scatter plots)
- Exports everything to a downloadable **PDF report** (`yelp_analysis_plots.pdf`)
