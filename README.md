# AI E-Commerce Analytics

**Sentiment Analysis & Demand Forecasting for Amazon Fine Food Reviews**

## Project Structure

```
project_root/
├── data/
│   └── Reviews.csv              # Your dataset (not included)
├── ecommerce_analytics.ipynb   # Complete analysis notebook
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

## Quick Start

1. **Install dependencies:**
```bash
pip install -r requirements.txt
```

2. **Place your dataset:**
   - Copy `Reviews.csv` to `data/Reviews.csv`

3. **Run analysis:**
   - Open `ecommerce_analytics.ipynb` in Jupyter
   - Run all cells sequentially

## data Source 
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

## What It Does

### 📊 Data Processing
- Loads 100K sample reviews from Amazon Fine Food dataset
- Cleans data (removes nulls, converts timestamps)
- Uses only essential columns: Text, Score, Time, ProductId

### 🎯 Sentiment Analysis
- **VADER sentiment scoring** (-1 to +1)
- **Classification rules:**
  - `score > 0.05` → positive
  - `score < -0.05` → negative  
  - otherwise → neutral

### 📈 Demand Forecasting
- Uses **monthly review counts** as demand proxy
- **Prophet model** with yearly seasonality
- **90-day forecast** with confidence intervals

### 📊 Visualizations
- Rating & sentiment distributions
- Review trends over time
- Top positive/negative products
- Demand forecast with Prophet

### 💡 Business Insights
- Customer satisfaction metrics
- Product performance analysis
- Demand predictions
- Actionable recommendations

## Output Files

| File | Description |
|------|-------------|
| `processed_reviews.csv` | Reviews with sentiment scores |
| `product_insights.csv` | Product-level sentiment analysis |
| `demand_forecast.csv` | 90-day Prophet forecast |

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- vaderSentiment
- prophet

## Key Results

After running the notebook, you'll get:
- Total reviews analyzed: 100,000
- Average customer rating & sentiment
- Top performing/underperforming products
- 90-day demand forecast
- Business recommendations

## Notes

- Dataset not included (user provides `Reviews.csv`)
- Uses 100K sample for fast computation
- Review count serves as demand proxy
- Complete workflow in single notebook
