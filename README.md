# Time-Series-Analysis-with-Bitcoin
This analysis leverages Bitcoin’s historical data to identify trends, seasonality, and volatility. By applying time-series forecasting techniques, it predicts future price movements, enabling data-driven decisions and risk management in the dynamic cryptocurrency market.

## Project Title: End-to-End Cryptocurrency Price Forecasting and Sentiment Analysis Dashboard

### Project Overview
This project is a comprehensive Data Science and Machine Learning pipeline designed to analyze, visualize, and forecast Bitcoin prices. It integrates historical financial data with real-time social media sentiment analysis to provide a holistic view of the cryptocurrency market. The project culminates in an interactive web dashboard deployed using Streamlit.

### Key Modules and Workflow

#### 1. Data Acquisition and Engineering
* **API Integration:** The project utilizes the **CoinGecko API** to fetch historical daily market data for Bitcoin (USD) over the last 365 days.
* **Real-Time Monitoring:** A script is implemented to simulate real-time monitoring by fetching live Bitcoin prices every 10 seconds.
* **Multi-Coin Support:** The pipeline is scalable, capable of fetching and storing data for multiple cryptocurrencies like Ethereum and Binance Coin.
* **Preprocessing:** Raw API data (Unix timestamps and prices) is converted into a structured Pandas DataFrame, indexed by date, and normalized using `MinMaxScaler` for deep learning models.

#### 2. Exploratory Data Analysis (EDA)
* **Trend Visualization:** Historical price trends are visualized using Matplotlib to identify market direction.
* **Volatility Analysis:** The project calculates a 7-day rolling volatility metric to assess market stability and risk over time.

#### 3. Time Series Forecasting Models
The project implements and compares three distinct forecasting approaches to predict Bitcoin prices for the next 30 days:

* **Statistical Modeling (ARIMA):**
    * Uses the **ARIMA** (AutoRegressive Integrated Moving Average) model to capture linear trends.
    * Includes a hyperparameter tuning step using `pmdarima.auto_arima` to automatically identify the optimal `(p, d, q)` parameters (result: `SARIMAX(0, 1, 0)`).
* **Deep Learning (LSTM):**
    * Utilizes a **Long Short-Term Memory (LSTM)** neural network built with TensorFlow/Keras.
    * Architecture includes bidirectional layers and dropout regularization to prevent overfitting.
    * Trained on sequences of 60 days to predict the subsequent day.
* **Additive Modeling (Facebook Prophet):**
    * Deploys **Prophet** to handle seasonality and trend changes robustly.
    * configured to analyze daily seasonality without yearly seasonality constraints.

#### 4. Model Evaluation
* **Performance Metrics:** The models are evaluated using **RMSE (Root Mean Squared Error)** to quantify prediction accuracy.
    * *Results in Notebook:* ARIMA (~5526), LSTM (~5756), and Prophet (~7748) were compared, with ARIMA showing the lowest error in this specific run.

#### 5. Sentiment Analysis (NLP)
* **Social Media Data:** Integrates with the **Twitter API (via Tweepy)** to fetch recent tweets related to "Bitcoin", "BTC", and "Cryptocurrency".
* **VADER Analysis:** Uses the **NLTK VADER** (Valence Aware Dictionary and sEntiment Reasoner) lexicon to compute sentiment polarity scores (Positive, Neutral, Negative) for each tweet.
* **Insight Generation:** Calculates an overall average market sentiment score to gauge public perception.

#### 6. Interactive Dashboard & Deployment
* **Streamlit Web App:** A user-friendly dashboard (`app.py`) is developed to visualize the analysis.
    * **Features:**
        * Interactive line charts for actual vs. forecasted prices (ARIMA, LSTM, Prophet).
        * Real-time Bitcoin price metrics.
        * Visualizations of Twitter sentiment distribution (Bar charts) and raw tweet data.
* **Deployment:** The application is hosted using **ngrok** to tunnel the local Streamlit server to a public URL, allowing for remote access to the dashboard.

### Tech Stack
* **Language:** Python 3.12
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Statsmodels (ARIMA), TensorFlow/Keras (LSTM), Prophet, Scikit-learn
* **NLP:** NLTK, Tweepy (Twitter API)
* **Web Framework:** Streamlit
* **Deployment:** pyngrok

### Conclusion
This project demonstrates a full-stack data science workflow, moving from raw API data ingestion to advanced multi-model forecasting and NLP-based sentiment analysis, finally delivering actionable insights via a deployed web interface.


---

## Validation and engineering roadmap

Use chronological splits and compare forecasting models with a naive baseline. Report MAE/RMSE, forecast horizon, and avoid look-ahead leakage.

The items below are planned improvements, **not completed or verified results**.

- [ ] Test setup in a clean environment and document exact run commands.
- [ ] Add automated tests for core behavior and common errors.
- [ ] Document dataset/source provenance and representative sample output.
- [ ] Publish reproducible evaluation metrics or explain why they are not applicable.
- [ ] Add a screenshot or demo and document limitations.
- [ ] Keep secrets and generated artifacts out of version control.
