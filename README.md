
# Crypto Trend & Volume Analyzer

> A fast Python utility that fetches real-time cryptocurrency data and generates interactive graphs for 30-day price trends and trading volumes.

---

## 📌 Overview

**Crypto Trend & Volume Analyzer** allows users to quickly inspect market performance for any cryptocurrency. By entering a coin symbol (e.g., `BTC`, `ETH`, `SOL`), the application retrieves historical market data over the past 30 days and plots dual-axis trends comparing price fluctuations alongside trading volume.

### Key Features
- **Interactive Coin Prompt:** Enter any supported cryptocurrency ticker to analyze.
- **30-Day Historical Window:** Fetches high-resolution price action and total traded volume over the last 30 days.
- **Visual Analytics:** Generates clear graphs showing market performance trends.
- **Fast Execution:** Powered by lightweight Python data processing libraries and the `uv` package manager.

---

## 🛠️ Tech Stack & Dependencies

- **Language:** Python `3.10+`
- **Environment & Package Manager:** `uv`
- **Data Processing:** `pandas`, `numpy`
- **Visualization:** `matplotlib`
- **Networking & Security:** `requests`, `python-dotenv`

---

## 🌐 Live Demo

A sample chart (Bitcoin, 30 days) is published as a static website on Amazon S3:
http://vishal-site-2026-xyz.s3-website-ap-southeast-2.amazonaws.com
(HTTP only for now; HTTPS via CloudFront is planned.)

## 🚀 Getting Started

### Prerequisites
Python 3.10+ and pip.

### Setup
```bash
git clone https://github.com/vishal-kashyap-4191/crypto-currency-analyzer.git
cd crypto-currency-analyzer
python3 -m venv .venv
source .venv/bin/activate
pip install matplotlib pandas numpy requests python-dotenv
```

An optional `.env` file with `API_KEY=...` is loaded by the script, but the key is not required right now.

## 💻 Usage

```bash
python3 src/stock_market_trend_analyzer/__init__.py
```

Enter a CoinGecko coin ID (for example `bitcoin`, `ethereum`, `solana`). The script prints a table with the 7-day SMA, daily returns and volatility, and saves the chart as `crypto_analysis.png`.

## 📂 Project Structure

```
crypto-currency-analyzer/
├── src/stock_market_trend_analyzer/__init__.py   # full script
├── pyproject.toml
└── README.md
```
