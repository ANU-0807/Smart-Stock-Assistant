# Smart Stock Assistant

**Explainable AI-based Stock Analysis & Financial Decision Support System**

A beginner-friendly stock analysis project that uses historical market data and technical indicators to explain stock behaviour in simple language. The project is designed as an educational decision-support tool, not as a guarantee of investment returns.

## Features

- Fetches historical stock data using `yfinance`
- Calculates volatility, trend direction, Relative Strength Index (RSI), and moving averages
- Uses transparent, rule-based logic to classify a stock as **Suitable**, **Moderate Risk**, or **Not Suitable**
- Visualizes price trends, 20-day and 50-day moving averages, and RSI using Matplotlib
- Explains indicator results in human-readable language
- Supports user risk-profile input (Conservative, Moderate, or Aggressive), as described in the project presentation

## Tech Stack

- Python
- yfinance
- pandas
- Matplotlib

## How It Works

1. User enters a stock ticker and selects a risk profile.
2. The application retrieves historical stock data.
3. It calculates technical indicators: volatility, trend, RSI, and moving-average crossovers.
4. A rule-based analysis engine combines the indicators.
5. The system presents a risk classification with an explanation and visualizations.

## Project Structure

```text
smart-stock-assistant/
├── README.md
├── requirements.txt
├── .gitignore
└── docs/
    ├── Smart_Stock_Assistant_Report.pdf
    └── Smart_Stock_Assistant_Presentation.pptx
```

## Setup

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install packages:
```bash
pip install -r requirements.txt
```

## Dependencies

The dependencies are listed in `requirements.txt`.

## Disclaimer

This project is for educational purposes only. Its rule-based outputs are not financial advice. Always do independent research and consult a qualified financial professional before making investment decisions.

## Team

- Anoushka Saini
- Satvik Anand
- Snehal Pal
- Hritik Upadhyaya
- Dishita Bhardwaj

## Project Documents

The project report and team presentation are included in the `docs/` folder.
