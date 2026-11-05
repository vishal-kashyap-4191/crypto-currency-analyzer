
# Crypto Trend & Volume Analyzer

> A fast Python utility that fetches real-time cryptocurrency data and generates interactive graphs for 28-day price trends and trading volumes.

---

## 📌 Overview

**Crypto Trend & Volume Analyzer** allows users to quickly inspect market performance for any cryptocurrency. By entering a coin symbol (e.g., `BTC`, `ETH`, `SOL`), the application retrieves historical market data over the past 28 days and plots dual-axis trends comparing price fluctuations alongside trading volume.

### Key Features
- **Interactive Coin Prompt:** Enter any supported cryptocurrency ticker to analyze.
- **28-Day Historical Window:** Fetches high-resolution price action and total traded volume over the last 4 weeks.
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

## 🚀 Getting Started

### Prerequisites

Make sure you have [uv](https://github.com/astral-sh/uv) installed on your system.

bash
# Install uv (if not already installed)
curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
Installation
Clone the Repository

Bash
git clone [https://github.com/your-username/crypto-trend-analyzer.git](https://github.com/your-username/crypto-trend-analyzer.git)
cd crypto-trend-analyzer
Set Up the Environment

Bash
# Create and sync the virtual environment using uv
uv sync
Configure Environment Variables (Optional)
If using an API key (e.g., CoinGecko or CoinMarketCap), create a .env file in the root directory:

Code snippet
API_KEY=your_api_key_here
## 💻 Usage
Run the main analyzer script using uv:

Bash
uv run main.py
# Interactive CLI Example
Plaintext
==================================================
        CRYPTO TREND & VOLUME ANALYZER          
==================================================

[?] Enter Crypto Coin Symbol (e.g., BTC, ETH, SOL): BTC

[INFO] Fetching 28-day market data for BTC...
[SUCCESS] Retrieved 28 data points.
[INFO] Generating price trend & volume chart...

[SUCCESS] Chart displayed/saved successfully!
## 📂 Project Structure
Plaintext
crypto-trend-analyzer/
├── docs/               # Charts and project documentation
├── src/
│   ├── api.py          # API fetching routines (requests)
│   ├── plotter.py      # Graph generation (matplotlib)
│   └── utils.py        # Data cleaning and formatting (pandas)
├── .env.example        # Environment variable template
├── .gitignore          # Git exclusion rules
├── main.py             # Main interactive application entry point
├── pyproject.toml      # Project configuration & dependencies managed by uv
└── README.md           # Project documentation