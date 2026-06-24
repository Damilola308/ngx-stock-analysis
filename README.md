# 📈 Nigerian Stock Exchange (NGX) Price Analysis

An exploratory analysis of 15 major NGX-listed equities across Banking, Consumer Goods, Telecoms, Oil & Gas, and Cement sectors — using 3+ years of daily price data pulled directly from Yahoo Finance via `yfinance`.

---

## 📊 Key Questions Explored

- Which NGX stocks delivered the best and worst returns between 2020–2023?
- Which stocks were most volatile, and does higher volatility mean higher return?
- How correlated are stocks within and across sectors?
- What do moving average signals tell us about momentum on the NGX?

---

## 📁 Project Structure

```
ngx-stock-analysis/
│
├── ngx_stock_analysis.ipynb        # Main analysis notebook
├── ngx_normalised_performance.png  # All stocks indexed to 100
├── ngx_returns.png                 # Total return bar chart
├── ngx_volatility.png              # Annualised volatility ranking
├── mtn_moving_averages.png         # MTN Nigeria MA chart
├── ngx_correlation.png             # Returns correlation heatmap
├── ngx_sector_returns.png          # Average return by sector
└── README.md
```

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|---|---|
| `yfinance` | Pull historical OHLCV data from Yahoo Finance |
| `pandas` | Data wrangling, rolling calculations |
| `NumPy` | Returns and volatility calculations |
| `Matplotlib` | Static charts (performance, MA, volatility) |
| `seaborn` | Correlation heatmap |
| `Plotly` | Interactive candlestick chart with volume |
| `Jupyter Notebook` | Analysis environment |

---

## 📦 Stocks Analysed

| Ticker | Company | Sector |
|---|---|---|
| GTCO.LG | Guaranty Trust | Banking |
| ZENITHBANK.LG | Zenith Bank | Banking |
| UBA.LG | United Bank for Africa | Banking |
| ACCESSCORP.LG | Access Holdings | Banking |
| FBNH.LG | FBN Holdings | Banking |
| NESTLE.LG | Nestle Nigeria | Consumer Goods |
| DANGSUGAR.LG | Dangote Sugar | Consumer Goods |
| NB.LG | Nigerian Breweries | Consumer Goods |
| FLOURMILL.LG | Flour Mills Nigeria | Consumer Goods |
| MTNN.LG | MTN Nigeria | Telecoms |
| AIRTELAFRI.LG | Airtel Africa | Telecoms |
| SEPLAT.LG | Seplat Energy | Oil & Gas |
| OANDO.LG | Oando | Oil & Gas |
| DANGCEM.LG | Dangote Cement | Cement |

---

## 🚀 How to Run

```bash
# 1. Clone this repository
git clone https://github.com/YOUR_USERNAME/ngx-stock-analysis.git
cd ngx-stock-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn plotly yfinance jupyter

# 3. Launch Jupyter
jupyter notebook ngx_stock_analysis.ipynb
```

> Data is fetched live from Yahoo Finance on each run. An internet connection is required.

---

## 📌 Key Findings

- **MTN Nigeria** and **Seplat Energy** were among the strongest performers over the period.
- **Oil & Gas** stocks carried the highest annualised volatility but also higher potential upside.
- **Banking stocks** showed strong positive correlation with each other — they tend to move in tandem with market sentiment.
- The **COVID-19 dip in Q1 2020** is clearly visible across all stocks, with recovery by Q3 2020.
- **30-day/90-day MA crossovers** on MTNN.LG aligned with key momentum shifts in the stock.

---

## ⚠️ Disclaimer

This project is for educational and portfolio purposes only. It does not constitute financial or investment advice.

---

## 👤 Author

**Opeyemi Ogunbona** — Junior Data Scientist  
[LinkedIn](https://www.linkedin.com/in/opeyemi-ogunbona-29a45a231/) · [GitHub](https://github.com/Damilola308)

