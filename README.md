# Stock Sentiment Analysis
Tests whether real-time news sentiment correlates with short-term stock price movement, using live data pulled directly from an API rather than a static dataset. Result: no strong or consistent correlation over a ~30-day AAPL window — likely due to unfiltered, general-purpose headlines diluting the signal. Full analysis and reasoning below.

**What it does**
This project builds an end-to-end pipeline that:
- Pulls live news headlines about a stock (Apple/AAPL) using the NewsAPI everything endpoint
- Scores each headline's sentiment using VADER (Valence Aware Dictionary and sEntiment Reasoner), a rule-based NLP sentiment tool, producing a compound score from -1 (very negative) to +1 (very positive)
- Aggregates sentiment by day, averaging across all headlines published that day
- Pulls historical stock price data for the same time window using yfinance
- Merges sentiment and price data by date into a single table
- Visualizes both trends on a dual-axis line chart to compare them visually


**Tools & libraries**

requests — fetching data from NewsAPI
pandas — data cleaning, aggregation, and merging
vaderSentiment — headline sentiment scoring
yfinance — historical stock price data
matplotlib / seaborn — dual-axis visualization


**Key finding**

- Sentiment and price did not show a strong or consistent short-term correlation over the ~30-day window tested.
- A few isolated points lined up (e.g., a sentiment dip coinciding with a local price low in early July), but the overall pattern was noisy and inconsistent — sentiment spikes didn't reliably precede or follow price moves.
- This is consistent with real-world sentiment analysis research: unfiltered, general-purpose news headlines (mixing lawsuits, product announcements, and price-hike coverage all together) are a weak signal on their own.
- Increasing headline volume (76 → 466 articles, by paginating through more NewsAPI results) smoothed out some noise in the sentiment trend itself, but didn't reveal a hidden relationship with price.

**Limitations & next steps**

- NewsAPI's free tier caps article history at ~30 days, so this analysis couldn't test whether a longer-term relationship exists. A paid tier or a different news archive would be needed to extend the window.
- Headlines weren't filtered by relevance — a "deal on AirPods" headline and a "sued by OpenAI" headline are treated identically by sentiment scoring, even though they carry very different weight for stock outlook. Filtering to financial/business-specific sources could improve signal quality.
- A formal correlation coefficient (e.g., Pearson's r) between daily sentiment and daily price change would make this finding more rigorous than a visual read alone.


**How to run it**

- Clone this repo and open analysis.ipynb in VS Code or Jupyter
- Install dependencies:
   pip install requests pandas matplotlib seaborn vaderSentiment yfinance
- Get a free API key from newsapi.org and set it as API_KEY in the notebook
- Run all cells in order
