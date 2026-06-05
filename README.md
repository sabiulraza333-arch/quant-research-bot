# 🤖 Quant Research Bot

> A Python bot that automatically scrapes **arXiv research papers**, extracts quantitative trading strategies using **AI**, and runs **backtests** — turning academic research into actionable trading insights.

---

## 📌 Overview

Quantitative finance research is published daily on arXiv — but reading and testing every paper manually is impossible. This bot automates the full pipeline:

1. **Scrape** — fetch the latest quant finance papers from arXiv
2. **Extract** — use AI to identify and parse trading strategies from paper content
3. **Backtest** — automatically run backtests on extracted strategies
4. **Report** — summarise results for review

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

---

## ✨ Features

- 📰 **arXiv Scraper** — fetches latest quantitative finance papers automatically
- 🧠 **AI Strategy Extractor** — uses Claude AI to read papers and extract tradeable strategy logic
- 📈 **Auto Backtester** — runs backtests on extracted strategies using historical market data
- 📊 **Results Summary** — clean output of strategy performance metrics
- 🔁 **Fully Automated Pipeline** — scrape → extract → backtest in one run

---

## ⚙️ How It Works

```
arXiv (quant-fin papers)
        ↓
   Python Scraper
        ↓
  AI Strategy Extractor (Claude)
        ↓
   Auto Backtester (Pandas / NumPy)
        ↓
  Performance Report
```

---

## 🚀 Pipeline Steps

1. Bot queries **arXiv API** for latest quantitative finance papers
2. Downloads and parses paper abstracts and content
3. **Claude AI** reads each paper and extracts:
   - Entry/exit signals
   - Asset class and timeframe
   - Risk parameters
4. Extracted strategy is coded and run through **backtesting engine**
5. Results (returns, Sharpe ratio, drawdown) are reported

---

## 📁 Structure

```
quant-research-bot/
├── scraper/
│   └── arxiv_scraper.py       # Fetches papers from arXiv API
├── extractor/
│   └── strategy_extractor.py  # AI-powered strategy extraction
├── backtester/
│   └── backtest_engine.py     # Runs backtests on strategies
├── reports/
│   └── results.py             # Formats and outputs results
└── main.py                    # Run full pipeline
```

---

## 👤 Author

**Sabiul Raza** — Python Developer | FinTech & ERP Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sabiul-raza-7b643918b)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/sabiulraza333-arch)
