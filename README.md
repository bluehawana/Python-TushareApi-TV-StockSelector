# Shannon Stock Analyzer

[![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A personal research tool for Chinese A-share technical analysis. It downloads daily prices from Tushare and scores 5000+ stocks with three signals: MCDX chip distribution (a Python port of the TradingView Pine Script indicator), Ichimoku Cloud breakouts and volume surges. It is a screening aid for study, not investment advice.

## Background

The project started from studying the 2024 rally of Shannon (300475). Looking back at its chart, several technical signals appeared together before the move: a high MCDX profit-chip ratio, a volume surge of about 3x, consecutive daily gains and a low share of locked chips. The question was whether that combination can be found systematically across the whole market, which is too large to screen by hand. Past patterns do not predict future prices; the tool only shows which stocks currently look similar.

## Scoring method

Each stock gets up to 100 points from four groups of signals, plus a bonus when they occur together:

```
Shannon Pattern = MCDX Golden Cross + Ichimoku Breakout + Volume Surge
```

#### 1. MCDX (Market Chip Distribution X) - 40 Points

Chip distribution analysis:

- Profit Chips >= 80% - Most chips are profitable
- SMA PC >= 85% - Trend confirmation
- Locked Chips < 15% - Active chip movement

#### 2. Ichimoku Cloud - 30 Points

Ichimoku Kinko Hyo:

- Price breaks above the cloud
- Cloud turns bullish (green)
- Tenkan > Kijun - Short-term stronger than long-term

#### 3. Volume Analysis - 20 Points

Capital flow:

- Volume ratio >= 2.5x
- Sustained for 2+ days

#### 4. Price Confirmation - 10 Points

Recent gains:

- 5-day gain >= 5%
- 10-day gain >= 10%

### Score bands

| Score  | Band            | Meaning                              |
| ------ | --------------- | ------------------------------------ |
| 80-100 | Super signal    | Matches most of the pattern criteria |
| 60-79  | Strong          | Matches several criteria             |
| 40-59  | Watch           | Matches some criteria                |

## Quick start

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/bluehawana/Python-TushareApi-TV-StockSelector.git
cd Python-TushareApi-TV-StockSelector

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure Token
cp .env.example .env
# Edit .env and add your Tushare Token
```

### Run a full scan

```bash
# Windows: download data and scan in one step
batch\run_scan.bat

# Linux/macOS
python scripts/download/download_all_stocks.py   # full market, 180 days, into data/tushare
python scripts/find_all_shannon.py               # score all stocks, CSV files into results/
```

## Usage examples

### Full Market Scan

```python
from scripts.find_all_shannon import AllMarketShannonFinder

# Create scanner
finder = AllMarketShannonFinder("data/tushare")

# Scan full market
results = finder.scan_all_stocks()

# Stocks with a score of 80 or more
super_signals = results[results['total_score'] >= 80]
print(super_signals)
```

### Single Stock Analysis

```python
from src.mcdx.calculator import MCDXCalculator
from src.indicators.ichimoku import IchimokuCalculator
import pandas as pd

# Load data
df = pd.read_csv('data/tushare/688005.csv')
df['date'] = pd.to_datetime(df['date'])
df = df.sort_values('date')

# MCDX analysis
mcdx = MCDXCalculator()
mcdx_result = mcdx.calculate(df, '688005')
print(f"PC: {mcdx_result.profit_chips:.1f}%")

# Ichimoku analysis
ichimoku = IchimokuCalculator()
ichimoku_result = ichimoku.calculate(df)
print(f"Strong Bullish: {ichimoku_result.strong_bullish}")
```

More examples in [examples/basic_usage.py](examples/basic_usage.py)

## Project structure

```
shannon-stock-analyzer/
├── src/                    # Core code
│   ├── mcdx/              # MCDX calculator
│   │   ├── calculator.py  # Chip distribution analysis
│   │   └── volume_analyzer.py
│   ├── indicators/        # Technical indicators
│   │   └── ichimoku.py    # Ichimoku Kinko Hyo
│   └── data/              # Data loaders
│
├── scripts/               # Analysis scripts
│   ├── find_all_shannon.py          # Full market scan
│   ├── find_shannon_with_ichimoku.py # 24-stock analysis
│   └── download/                    # Data download
│
├── batch/                 # Windows batch files
├── tools/                 # Utility scripts
├── docs/                  # Documentation
└── examples/              # Example code
```

## Implementation notes

### MCDX Calculator

Python port of the TradingView Pine Script MCDX indicator:

```python
class MCDXCalculator:
    """
    MCDX (Market Chip Distribution X) Calculator
    Calculates chip distribution to identify institutional behavior
    """

    def calculate(self, df: pd.DataFrame, symbol: str) -> MCDXResult:
        # Calculate Profit Chips, Float Chips, Locked Chips
        # Identify golden cross, death cross, double dragon patterns
        # Provide behavior analysis and trading recommendations
```

### Ichimoku Cloud

Full implementation of Ichimoku Kinko Hyo's 5 lines and cloud:

```python
class IchimokuCalculator:
    """
    Ichimoku Cloud Calculator
    """

    def calculate(self, df: pd.DataFrame) -> IchimokuResult:
        # Tenkan-sen (Conversion Line)
        # Kijun-sen (Base Line)
        # Senkou Span A & B (Leading Spans, forming the cloud)
        # Chikou Span (Lagging Span)

        # Identify cloud breakouts and strong bullish signals
```

### Scoring

Simplified version of the scoring in `scripts/find_all_shannon.py`:

```python
def calculate_shannon_score(mcdx, ichimoku, volume, price):
    score = 0

    # MCDX (40 points)
    if mcdx.profit_chips >= 90: score += 20
    if mcdx.sma_profit_chips >= 85: score += 15
    if mcdx.locked_chips < 10: score += 5

    # Ichimoku (30 points)
    score += ichimoku.ichimoku_score * 0.3

    # Volume (20 points)
    if volume_ratio >= 3.0: score += 20
    elif volume_ratio >= 2.5: score += 15

    # Price (10 points)
    if gain_5d >= 10: score += 10

    # Special bonus (15 points)
    if ichimoku.strong_bullish and mcdx.pc >= 80 and volume >= 2.0:
        score += 15

    return score
```

## Data sources

- **Tushare** - Chinese A-share data (Token required)
- **Supported Markets**: Shanghai Stock Exchange + Shenzhen Stock Exchange
- **Coverage**: Main Board, ChiNext, STAR Market
- **Historical Data**: 180 days (configurable)

## Use cases

### 1. Daily Monitoring

Run daily scans to see which stocks currently match the criteria.

### 2. Sector Analysis

The scan reads each stock's industry from Tushare and also exports a separate file of technology-sector matches.

### 3. Scheduled Tasks

Set to run at 22:00 (avoiding API limits):

```bash
python tools/schedule_scan.py --time 22:00
```

### 4. Research input

Use the CSV output as one input for further research.

## Documentation

- [Quick Start](QUICKSTART.md) - Get started in 5 minutes
- [Complete Guide](docs/ULTIMATE_SCAN_GUIDE.md) - Detailed usage
- [Shannon Criteria](docs/SHANNON_CRITERIA.md) - Scoring system explained
- [Ichimoku Analysis](docs/ICHIMOKU_RESULTS.md) - Cloud breakout analysis
- [Contributing Guide](CONTRIBUTING.md) - How to contribute

## Contributing

Contributions are welcome.

### How to Contribute

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Create a Pull Request

### Contribution ideas

- Add new technical indicators
- Improve the scoring
- Support more data sources
- Build a web interface
- Improve the documentation

## Acknowledgments

- **TradingView** - original MCDX indicator
- **Tushare** - market data
- **pandas** and **NumPy** - data processing

## Disclaimer

**Important Notice**:

1. This tool is for **educational and research purposes only**
2. Does not constitute any **investment advice**
3. Historical patterns do not guarantee future performance
4. Stock market involves risks, invest cautiously
5. Please combine with fundamental analysis and market conditions
6. Recommend setting stop-loss levels and controlling risk

**Users assume all risks from investment decisions made using this tool.**

## License

This project is open source under the [MIT License](LICENSE).

## Contact

- **Issues**: [GitHub Issues](https://github.com/bluehawana/Python-TushareApi-TV-StockSelector/issues)
- **Discussions**: [GitHub Discussions](https://github.com/bluehawana/Python-TushareApi-TV-StockSelector/discussions)
